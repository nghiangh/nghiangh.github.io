---
title: "Nền tảng – Không gian mêtric"
slug: metric-space
topics: [probability]
order: 10
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Mêtric gán một khoảng cách cho mỗi cặp điểm. Các điểm có thể là số thực, vectơ, hàm số hoặc đỉnh của một đồ thị. Ta bắt đầu từ các tiên đề khoảng cách rồi dùng chúng để định nghĩa tập mở, sự hội tụ và tính compact. Trong toàn bài, đặt $$\mathbb N=\{1,2,\ldots\}$$.

## Mêtric và hình cầu {#metrics-and-balls}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian mêtric)</p>

Cho $$E\ne\varnothing$$. Một **mêtric** là một hàm $$d:E\times E\to[0,\infty)$$ thỏa mãn các điều kiện sau với mọi $$x,y,z\in E$$.

1. **Định dạng của những người không thể nhận ra.** $$d(x,y)=0$$ nếu và chỉ khi $$x=y$$.
2. **Tương đối.** $$d(x,y)=d(y,x)$$.
3. **Sự bất đẳng thức trong tam giác.** $$d(x,z)\le d(x,y)+d(y,z)$$.

Cặp $$(E,d)$$ là một **không gian mêtric**.

</div>

Nếu ta bắt đầu với một hàm giá trị thực, ba định nghĩa đã liên quan đến không âm tính. Thật vậy, $$0=d(x,x)\le d(x,y)+d(y,x)=2d(x,y)$$ và chia bằng $$2$$ cho ra $$d(x,y)\ge0$$. Cả hai hướng của chủ đề đầu tiên. Trên một tập hợp ít nhất có hai yếu tố, hàm không giống nhau đáp ứng $$d(x,x)=0$$, đối xứng và bất đẳng thức tam giác, nhưng nó chỉ định khoảng cách không cho các điểm khác nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Những hình cầu mở và đóng)</p>

Đối với $$x\in E$$ và $$r>0$$, **hình cầu mở** và **hình cầu đóng** là:

$$
B_d(x,r)=\{y\in E:d(x,y)<r\},\qquad
\bar B_d(x,r)=\{y\in E:d(x,y)\le r\}.
$$

Ta bỏ qua chữ phụ khi métric rõ ràng. Một bộ $$N\subseteq E$$ là một bộ **lân cận** của $$x$$ nếu có $$r>0$$ như $$B(x,r)\subseteq N$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất đẳng thức tam giác ngược)</p>

Đối với mỗi $$x,y,z\in E$$, $$\lvert d(x,z)-d(y,z)\rvert\le d(x,y)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự bất đẳng thức tam giác mang lại $$d(x,z)\le d(x,y)+d(y,z)$$, do đó là $$d(x,z)-d(y,z)\le d(x,y)$$. Thay đổi $$x$$ và $$y$$ sẽ mang lại $$d(y,z)-d(x,z)\le d(y,x)=d(x,y)$$. Giá trị tuyệt đối là lớn hơn hai sự khác biệt, vì vậy nó có cùng một giới hạn trên.

</details>

## Tập mở, tập đóng và tôpô cảm sinh {#open-sets-closed-sets-and-the-induced-topology}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập mở/bỏ)</p>

- Một tập con $$U\subseteq E$$ là **mở** nếu nó là một khu vực của mỗi điểm nó chứa.

- Một tập con $$F\subseteq E$$ là **đóng** nếu bổ sung của nó $$E\setminus F$$ mở.

</div>

### Các phép toán tập hợp trên tập mở {#set-operations-on-open-sets}

Áo trong định nghĩa của một tập hợp mở có thể phụ thuộc vào điểm. Để nghiên cứu một hợp, chỉ cần tìm thấy một hình cầu trong một thành viên trong gia đình. Để có giao, cùng một hình cầu phải phù hợp với mỗi thành viên.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các hợp và giao thông của các tập mở)</p>

Cho $$(E,d)$$ là một không gian mêtric và để $$(\Omega_i)_{i\in I}$$ là một họ các tập con mở của $$E$$, được lập chỉ mục bởi một bộ tự do $$I$$. Đối với bất kỳ họ con hữu hạn nào, hãy dán nhãn lại thành viên của nó là $$\Omega_1,\ldots,\Omega_N$$. Vậy thì

1. $$\varnothing$$ và $$E$$ đang mở.
2. Hợp hữu hạn $$\displaystyle\bigcup_{i=1}^{N}\Omega_i$$ đã mở.
3. Hợp $$\displaystyle\bigcup_{i\in I}\Omega_i$$ là mở, bao gồm cả khi $$I$$ là vô hạn.
4. Đường giao cắt $$\displaystyle\bigcap_{i=1}^{N}\Omega_i$$ đã mở.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Không có điểm nào để kiểm tra ở $$\varnothing$$. Đối với bất kỳ $$x\in E$$, hình cầu $$B(x,1)$$ nằm trong $$E$$.

Để $$U=\bigcup_{i\in I}\Omega_i$$ và lấy $$x\in U$$. Có ít nhất một chỉ số $$j\in I$$ với $$x\in\Omega_j$$. Vì $$\Omega_j$$ mở, hãy chọn $$r>0$$ như là $$B(x,r)\subseteq\Omega_j$$. Sau đó là $$B(x,r)\subseteq U$$, và $$U$$ mở. Điều này chứng minh vụ việc hợp tự do. Nguyên lý tương tự được áp dụng cho họ con $$(\Omega_i)_{i=1}^{N}$$ chứng minh trường hợp hợp hữu hạn. Khi $$I=\varnothing$$, hợp là $$\varnothing$$.

Để $$x\in\bigcap_{i=1}^{N}\Omega_i$$, nơi $$N\ge1$$. Đối với mỗi $$i$$, chọn $$r_i>0$$ với $$B(x,r_i)\subseteq\Omega_i$$. Vì gia đình là hữu hạn, $$r=\min_{1\le i\le N}r_i$$ là dương tính. Nếu $$y\in B(x,r)$$, thì $$d(x,y)<r\le r_i$$ cho mỗi $$i$$, và $$y\in\Omega_i$$ cho mỗi $$i$$. Do đó là $$B(x,r)\subseteq\bigcap_{i=1}^{N}\Omega_i$$. Điểm giao điểm của các tập có độ đo không là $$E$$.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ứng: Một giao đếm được được của các tập hợp mở</summary>

Ở $$\mathbb R$$ với khoảng cách bình thường, để $$\Omega_n=(-1/n,1/n)$$. Để xem $$\Omega_n$$ mở, lấy $$x\in\Omega_n$$ và đặt $$r=1/n-\lvert x\rvert>0$$. Nếu $$\lvert y-x\rvert<r$$, sự bất đẳng thức tam giác sẽ là $$\lvert y\rvert\le\lvert x\rvert+\lvert y-x\rvert<1/n$$, vì vậy $$B(x,r)\subseteq\Omega_n$$.

Mỗi $$\Omega_n$$ chứa $$0$$. Đối với bất kỳ $$x\ne0$$ nào, chọn $$n>1/\lvert x\rvert$$. Sau đó là $$1/n<\lvert x\rvert$$, tức là $$x\notin\Omega_n$$. Do đó, $$\bigcap_{n=1}^\infty\Omega_n=\{0\}$$. Mỗi hình cầu $$B(0,r)$$ chứa $$r/2\ne0$$, vì vậy giao không mở. Ở đây các bán kính $$1/n$$ ở $$0$$ có tối thiểu 0 và lập luận giao hữu hạn không thể tạo ra một bán kính tích cực chung.

</details>

### Các phép toán tập hợp trên tập đóng {#set-operations-on-closed-sets}

Một tập đóng có một bộ bổ sung mở. Các luật của De Morgan trao đổi các hợp và giao khi thực hiện bổ sung, vì vậy các quy tắc cho tập hợp mở cung cấp các quy tắc tương ứng cho tập hợp đóng.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các hợp và giao thông của các tập đóng)</p>

Cho $$(E,d)$$ là một không gian mêtric và để $$(\Theta_i)_{i\in I}$$ là một họ của các tập con đóng của $$E$$, được lập chỉ mục bởi một bộ tùy ý $$I$$. Đối với bất kỳ họ con hữu hạn nào, hãy dán nhãn lại thành viên của nó là $$\Theta_1,\ldots,\Theta_N$$. Vậy thì

1. $$\varnothing$$ và $$E$$ đã đóng.
2. Hợp hữu hạn $$\displaystyle\bigcup_{i=1}^{N}\Theta_i$$ đã đóng.
3. Đường giao cắt $$\displaystyle\bigcap_{i=1}^{N}\Theta_i$$ đã đóng.
4. Đường giao cắt $$\displaystyle\bigcap_{i\in I}\Theta_i$$ bị đóng, bao gồm cả khi $$I$$ là vô hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các tập $$\varnothing$$ và $$E$$ là bổ sung cho nhau, và cả hai đều được mở bởi định lý trước đó.

Vì $$\Theta_1,\ldots,\Theta_N$$ đóng, bộ $$E\setminus\Theta_i$$ mở. Theo luật của De Morgan,

$$
E\setminus\bigcup_{i=1}^{N}\Theta_i=\bigcap_{i=1}^{N}(E\setminus\Theta_i).
$$

Bên phải là một giao hữu hạn của các tập hợp mở, vì vậy nó là mở. Do đó, $$\bigcup_{i=1}^{N}\Theta_i$$ đã đóng.

Đối với toàn bộ gia đình $$(\Theta_i)_{i\in I}$$, định luật De Morgan cho

$$
E\setminus\bigcap_{i\in I}\Theta_i=\bigcup_{i\in I}(E\setminus\Theta_i).
$$

Bên phải là một sự hợp nhất tùy tiện của các tập mở, vì vậy nó là mở. Do đó, $$\bigcap_{i\in I}\Theta_i$$ đã đóng. Việc áp dụng kết quả này cho họ con $$(\Theta_i)_{i=1}^{N}$$ cho thấy độ đóng của $$\bigcap_{i=1}^{N}\Theta_i$$. Khi $$I=\varnothing$$, giao là $$E$$.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ứng: Một hợp có khả năng đếm các tập hợp đóng</summary>

Ở $$\mathbb R$$ để $$\Theta_n=\{1/n\}$$. Đối với bất kỳ $$x\ne 1/n$$ nào, bán kính $$r=\lvert x-1/n\rvert$$ là dương và $$B(x,r)$$ không chứa $$1/n$$. Do đó $$\mathbb R\setminus\Theta_n$$ mở, và mỗi $$\Theta_n$$ đóng.

Các bổ sung của $$\bigcup_{n=1}^\infty\Theta_n$$ chứa $$0$$. Đối với mỗi $$r>0$$, chọn $$n>1/r$$. Sau đó là $$1/n\in B(0,r)\cap\Theta_n$$, vì vậy không có hình cầu nào về $$0$$ nằm trong bộ phận này. Sự bổ sung không mở, chứng minh rằng hợp không đóng.

</details>

### Không gian tôpô {#topological-spaces}

Tôpô nghiên cứu các tính chất bảo vệ sự mở và gần gũi của tập hợp hoặc có thể được thể hiện bằng cách sử dụng tập hợp mở và đóng, bao gồm hội tụ và liên tục. Một điểm khởi đầu là hỏi các hoạt động nào giữ được sự mở hay đóng. Hai định lý trước đây cung cấp các quy tắc bổ sung. Các hiệp hội tùy tiện và giao thông hữu hạn giữ sự cởi mở, trong khi các giao thông tùy tiện và hợp hữu hạn giữ bao đóng. Việc bổ sung chuyển đổi giữa hai quy tắc theo luật của De Morgan. Do đó, nó đủ để xác định các tập mở và yêu cầu họ tuân thủ các quy tắc mở.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian tôpô)</p>

A **Tôpô** trên $$E$$ là một họ $$\mathcal T\subseteq\mathcal P(E)$$, trong đó $$\mathcal P(E)$$ là họ mọi tập tiểu tập thể của $$E$$, đáp ứng ba định nghĩa.

1. $$\varnothing\in\mathcal T$$ và $$E\in\mathcal T$$.
2. Nếu $$\Omega_i\in\mathcal T$$ cho mỗi $$i\in I$$, thì $$\displaystyle\bigcup_{i\in I}\Omega_i\in\mathcal T$$ cho bất kỳ bộ chỉ số nào là $$I$$.
3. Nếu $$\Omega_1,\ldots,\Omega_N\in\mathcal T$$, thì $$\displaystyle\bigcap_{i=1}^{N}\Omega_i\in\mathcal T$$ cho mỗi $$N\ge1$$.

Cặp $$(E,\mathcal T)$$ là một **không gian topological**, trong đó $$\mathcal T$$ là tập hợp của tất cả các tập hợp mở. Một bộ $$U\subseteq E$$ mở trong không gian này nếu $$U\in\mathcal T$$, và một bộ $$F\subseteq E$$ đóng nếu $$E\setminus F\in\mathcal T$$.

</div>

### Tôpô cảm sinh bởi mêtric {#the-topology-induced-by-a-metric}

Một số liệu cho ta một cách để chọn các tập mở trong tôpô. Một tập con mở khi mỗi điểm của nó là trung tâm của một hình cầu mở chứa trong tập con.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tôpô được tạo ra bởi một metric)</p>

Đối với không gian métric $$(E,d)$$, hãy

$$
\mathcal T_d=\bigl\{U\subseteq E\mid
  \forall x\in U,\ \exists r>0\ \text{such that } B_d(x,r)\subseteq U\bigr\}.
$$

Các định lý về các tập mở chứng minh rằng $$\mathcal T_d$$ chứa $$\varnothing$$ và $$E$$, đóng trong các hợp tùy tiện, và đóng đối với giao hữu hạn. Do đó $$(E,\mathcal T_d)$$ là một không gian topological, và $$\mathcal T_d$$ là **Tôpô được tạo ra bởi** $$d$$.

</div>

Bây giờ ta sử dụng bóng để mô tả các tập mở trong $$\mathcal T_d$$ và tôpô trên một tập con của $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hình cầu, lân cận và không gian con)</p>

Mỗi hình cầu mở đều mở, và mỗi hình cầu đóng đều đóng. Các hình cầu mở tạo thành một **cơ sở** cho $$\mathcal T_d$$, nghĩa là mỗi tập mở là một hợp của các hình cầu mở. Đối với một tập con khác rỗng $$A\subseteq E$$, chỉ số giới hạn $$d_A=d\restriction_{A\times A}$$ tạo ra tôpô vùng $$\{A\cap U:U\in\mathcal T_d\}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hãy lấy $$y\in B(x,r)$$ và đặt $$s=r-d(x,y)>0$$. Đối với $$z\in B(y,s)$$, sự bất đẳng thức tam giác mang lại $$d(x,z)\le d(x,y)+d(y,z)<d(x,y)+s=r$$. Do đó là $$B(y,s)\subseteq B(x,r)$$.

Hãy lấy $$y\notin \bar B(x,r)$$ và đặt $$s=d(x,y)-r>0$$. Đối với $$z\in B(y,s)$$, bất đẳng thức tam giác ngược sẽ là $$d(x,z)\ge d(x,y)-d(y,z)>d(x,y)-s=r$$. $$B(y,s)$$ nằm trong bổ sung của $$\bar B(x,r)$$, chứng minh rằng bổ sung là mở.

Nếu $$U$$ mở, các hình cầu chứa trong $$U$$ bao phủ nó bởi vì mỗi $$x\in U$$ có một hình cầu như vậy tập trung vào $$x$$. Ngược lại, mọi hiệp hội của những hình cầu mở đều mở. Nó cũng theo sau rằng $$N$$ là một khu vực của $$x$$ chính xác khi một số tập hợp mở $$U$$ đáp ứng $$x\in U\subseteq N$$. Một hình cầu hoạt động theo một hướng, và định nghĩa mở cung cấp một hình cầu trong hướng khác.

Tất cả các định nghĩa số liệu vẫn còn hợp lệ khi các điểm bị giới hạn ở $$A$$. Đối với $$x\in A$$, hình cầu trong bán kính $$r$$ ở $$A$$ là $$A\cap B_d(x,r)$$. Nếu $$U$$ mở trong $$E$$, thì một hình cầu khoảng mỗi $$x\in A\cap U$$ chứa trong $$U$$ tạo ra một hình cầu hạn chế chứa trong $$A\cap U$$. Ngược lại, nếu $$V$$ mở trong $$A$$, cho mỗi $$x\in V$$ chọn $$r_x>0$$ với $$A\cap B_d(x,r_x)\subseteq V$$. Bộ $$U=\bigcup_{x\in V}B_d(x,r_x)$$ mở ở $$E$$. Mỗi $$x\in V$$ thuộc về $$A\cap U$$, và mỗi điểm của $$A\cap U$$ thuộc về một trong những hình cầu hạn chế và do đó là $$V$$. Do đó, $$V=A\cap U$$.

</details>

### Bao đóng và tính tách Hausdorff {#closure-and-hausdorff-separation}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Bao đóng)</p>

Cho $$(E,\mathcal T)$$ là một không gian topological và để $$A\subseteq E$$. **đóng** $$\overline A$$ là điểm giao nhau của tất cả các tập con đóng của $$E$$ chứa $$A$$.

$$
\overline A
=\bigcap_{\substack{A\subseteq F\subseteq E\\ E\setminus F\in\mathcal T}} F.
$$

</div>

Gia đình ở giao có $$E$$ vì $$E\setminus E=\varnothing\in\mathcal T$$. Mỗi thành viên chứa $$A$$, do đó là $$A\subseteq\overline A$$. Đường giao cắt được đóng bởi định lý tập hợp đóng, và nó nằm trong mỗi tập hợp đóng chứa $$A$$. Do đó, $$\overline A$$ là tập đóng nhỏ nhất có chứa $$A$$, liên quan đến việc bao gồm.

Một không gian là **Hausdorff** nếu hai điểm khác nhau có lân cận mở tách rời.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bao đóng và tính tách bằng hình cầu)</p>

Một điểm $$x$$ thuộc về $$\overline A$$ chính xác khi mỗi $$B(x,r)$$ với $$r>0$$ đáp ứng $$A$$. Mỗi không gian mêtric là Hausdorff.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$x\notin\overline A$$, tập mở $$E\setminus\overline A$$ chứa $$x$$ và tách khỏi $$A$$. Một hình cầu đủ nhỏ khoảng $$x$$ nằm trong tập mở đó. Ngược lại, nếu $$B(x,r)\cap A=\varnothing$$, tập đóng $$E\setminus B(x,r)$$ chứa $$A$$ và bỏ qua $$x$$. Vì $$\overline A$$ được chứa trong tập đóng, nó cũng bỏ qua $$x$$.

Đối với $$x,y$$ khác nhau đặt $$r=d(x,y)/2>0$$. Nếu $$z$$ thuộc về cả $$B(x,r)$$ và $$B(y,r)$$, thì $$d(x,y)\le d(x,z)+d(z,y)<2r=d(x,y)$$ là một mâu thuẫn. Do đó, hai hình cầu mở là rời nhau.

</details>

Một hình cầu đóng lại có thể chứa đúng cách việc đóng lại hình cầu mở tương ứng. Ví dụ, trên $$E=\{0,1\}$$ với khoảng cách thông thường, $$B(0,1)=\{0\}$$ và $$\bar B(0,1)=E$$. Vì $$B(1,1)=\{1\}$$ mở, $$\{0\}$$ đóng và là khóa của riêng nó.

## So sánh các mêtric và tính mêtric hóa {#comparing-metrics-and-metrizability}

Một tôpô trên $$E$$ là **Metrizable** nếu nó là $$\mathcal T_d$$ cho một số metric $$d$$ trên $$E$$. Ví dụ, tôpô $$\{\varnothing,E\}$$ trên một tập với ít nhất hai yếu tố thất bại trong điều kiện Hausdorff vì khu vực mở duy nhất của một điểm là $$E$$. Do đó nó không thể đến từ một số liệu. Hai số liệu trên cùng một bộ là **Topologically equivalent** nếu chúng tạo ra cùng một tập mở. Sự bình đẳng của các tôpô được tạo ra làm cho mối quan hệ này phản xạ, đối xứng và chuyển tiếp.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (So sánh hai tôpô sinh bởi mêtric)</p>

Đối với các chỉ số $$d,e$$ trên $$E$$, tôpô $$\mathcal T_e$$ là tốt hơn $$\mathcal T_d$$, nghĩa là $$\mathcal T_d\subseteq\mathcal T_e$$, nếu và chỉ khi cho mỗi $$x\in E$$ và mỗi $$r>0$$ có $$s>0$$ với $$B_e(x,s)\subseteq B_d(x,r)$$. Các số liệu là tương đương về mặt tôpô khi điều kiện bóng giữ vững trong cả hai hướng.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử là $$\mathcal T_d\subseteq\mathcal T_e$$. Mỗi $$B_d(x,r)$$ là $$d$$ mở, do đó $$e$$ mở. Đưa ra $$e$$ mở ở trung tâm của nó sẽ đưa đến hình cầu $$B_e(x,s)$$.

Ngược lại, giả sử điều kiện bóng giữ và để $$U\in\mathcal T_d$$. Đối với mỗi $$x\in U$$, chọn $$r>0$$ với $$B_d(x,r)\subseteq U$$, sau đó chọn $$s>0$$ với $$B_e(x,s)\subseteq B_d(x,r)$$. Vì vậy, mỗi $$x\in U$$ có một hình cầu $$e$$ bên trong $$U$$, chứng minh là $$U\in\mathcal T_e$$.

Đặc biệt, nếu các định vị $$a,b>0$$ đáp ứng $$a d(x,y)\le e(x,y)\le b d(x,y)$$ cho tất cả $$x,y$$, thì $$B_e(x,ar)\subseteq B_d(x,r)$$ và $$B_d(x,r/b)\subseteq B_e(x,r)$$. Hai sự bao gồm tiếp theo là chia ranh giới dưới bằng $$a$$ và áp dụng ranh giới trên bằng $$d(x,y)<r/b$$, tương ứng. Do đó, các số liệu tạo ra cùng một tôpô.

</details>

<!-- ### Điều kiện đủ cho khả năng đo lường

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Urysohn metri)</p>

Một không gian Hausdorff có thể đo được nếu nó là **chính quy**, nghĩa là một điểm và một tập hợp đóng bỏ qua nó có lân cận mở tách rời, và **thứ hai tính toán**, nghĩa là tôpô của nó có một cơ sở đếm được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong chứng minh này, các kết thúc đề cập đến tôpô được đưa ra. Đối với một tập mở $$O$$ và $$x\in O$$, sử dụng chính quy để tìm các tập mở tách rời $$W$$ chứa $$x$$ và $$V$$ chứa $$E\setminus O$$. Tập đóng $$E\setminus V$$ chứa $$W$$, do đó là $$\overline W\subseteq E\setminus V\subseteq O$$. Kết luận tương tự cũng áp dụng cho một yếu tố cơ bản có trong $$W$$ và chứa $$x$$.

Cho $$F,G$$ là các bộ khép kín rời nhau. Bằng cách thu hẹp ở mỗi điểm của $$F$$, ta có được một họ đếm được các nguyên tố cơ bản $$U_n$$ bao gồm $$F$$ với $$\overline{U_n}\cap G=\varnothing$$. Tương tự, chọn các yếu tố cơ bản $$V_n$$ bao gồm $$G$$ với $$\overline{V_n}\cap F=\varnothing$$. Một họ hữu hạn có thể được lấp đầy với các tập rỗng. Định nghĩa

$$
U=\bigcup_{n\ge1}\left(U_n\setminus\bigcup_{k=1}^{n}\overline{V_k}\right),\qquad
V=\bigcup_{m\ge1}\left(V_m\setminus\bigcup_{k=1}^{m}\overline{U_k}\right).
$$

Mỗi thuật ngữ là mở bởi vì nó loại bỏ một hợp hữu hạn của các tập hợp đóng từ một tập hợp mở. Các hợp có $$F$$ và $$G$$ tương ứng, bởi vì các khóa bị xóa bỏ các tập hợp đóng tương ứng. Nếu một điểm nằm trong thời gian $$n$$ của $$U$$ và thời gian $$m$$ của $$V$$, thì đối với $$m\le n$$ thời gian đầu tiên sẽ loại bỏ nó khỏi $$V_m$$, và đối với $$n\le m$$ thời gian thứ hai sẽ loại bỏ nó khỏi $$U_n$$. Do đó, $$U$$ và $$V$$ rời nhau. Đây là **bình thường**. Đặc biệt, đối với bất kỳ $$K$$ đóng nào trong một tập hợp mở $$O$$, tách ra $$K$$ và $$E\setminus O$$ bằng các tập hợp mở rời nhau. Kết quả khu vực mở $$W$$ của $$K$$ thỏa mãn $$K\subseteq W\subseteq\overline W\subseteq O$$ bằng cùng một lập luận bổ sung.

Đối với khép kín $$F,G$$, đặt $$W_1=E\setminus G$$ và chọn mở $$W_0$$ với $$F\subseteq W_0\subseteq\overline{W_0}\subseteq W_1$$. Ở giai đoạn $$j$$, hãy chèn một tập mở tại mỗi điểm trung bình diadic mới $$q=(a+b)/2$$ giữa các chỉ số liên tiếp của giai đoạn trước đó. Sử dụng tính năng thu hẹp đóng vào $$\overline{W_a}\subseteq W_b$$ để có được $$\overline{W_a}\subseteq W_q\subseteq\overline{W_q}\subseteq W_b$$. Sau tất cả các giai đoạn, $$\overline{W_a}\subseteq W_b$$ bất cứ khi nào $$a<b$$ là chỉ số diadic trong $$[0,1]$$.

Viết $$D$$ cho các chỉ số này và xác định $$f(x)=\inf\bigl(\{q\in D:x\in W_q\}\cup\{1\}\bigr)$$. Trên $$F$$ chỉ số $$0$$ có sẵn, do đó $$f=0$$. Trên $$G$$ không có chỉ số nào có sẵn, vì vậy $$f=1$$. Đối với $$0<t\le1$$, $$\{f<t\}=\bigcup_{q<t}W_q$$ theo định nghĩa của infimum. Đối với $$0\le t<1$$,

$$
\{f>t\}=\bigcup_{\substack{q\in D\\t<q<1}}(E\setminus\overline{W_q}).
$$

Nếu là $$f(x)>t$$, chọn chỉ số diadic $$t<q<b<f(x)$$. Sau đó là $$x\notin W_b$$, tức là $$x\notin\overline{W_q}$$. Ngược lại, nếu $$x\notin\overline{W_q}$$, nó không thuộc về bất kỳ $$W_a$$ nào với $$a\le q$$ và do đó là $$f(x)\ge q>t$$. Các bộ cấp dưới và siêu cấp khác trống hoặc tất cả $$E$$. Cả hai loại bộ đều mở, do đó hình ảnh ngược của khoảng mở thực là mở và $$f$$ là liên tục.

Viết cơ sở đếm là $$\{O_i\}$$. Đối với mỗi cặp với $$\overline{O_i}\subseteq O_j$$, sử dụng cấu trúc chức năng tách ở trên để có được một chức năng liên tục là $$1$$ trên $$\overline{O_i}$$ và $$0$$ trên $$E\setminus O_j$$, lấy các giá trị trong $$[0,1]$$. Đăng số các chức năng như là $$(f_k)_{k\ge1}$$, đệm với không chức năng nếu cần thiết. Định nghĩa

$$
d(x,y)=\sum_{k=1}^{\infty}2^{-k}\lvert f_k(x)-f_k(y)\rvert.
$$

Tổng này là hữu hạn vì nó bị chặn bởi $$\sum_{k\ge1}2^{-k}=1$$. Nó đối xứng và không âm tính, và cộng các bất đẳng thức tam giác thực tế cho ra sự bất đẳng thức tam giác cho $$d$$. Đối với $$x,y$$ khác nhau, chọn một yếu tố cơ bản $$O_j$$ chứa $$x$$ và bỏ qua $$y$$ bằng cách sử dụng phân tách Hausdorff. Sau đó thu nhỏ một yếu tố cơ bản $$O_i$$ khoảng $$x$$ để $$\overline{O_i}\subseteq O_j$$. Các phối hợp liên quan có giá trị $$1$$ tại $$x$$ và $$0$$ tại $$y$$, do đó $$d(x,y)>0$$. Đối với $$x=y$$, mọi thuật ngữ biến mất.

Đối với một số cố định $$x$$ và bán kính $$r>0$$, chọn $$N$$ với $$\sum_{k>N}2^{-k}<r/2$$. Lân cận mở ban đầu của $$x$$ nơi $$\lvert f_k(y)-f_k(x)\rvert<r/2$$ cho mỗi $$k\le N$$ được chứa trong $$B_d(x,r)$$ vì tổng ban đầu là tối đa $$r/2$$ và đuôi nhỏ hơn $$r/2$$. Việc áp dụng điều này tại mọi điểm của một tập hợp mở $$d$$ cho thấy nó mở trong tôpô ban đầu. Ngược lại, nếu $$O$$ mở và $$x\in O$$, chọn các yếu tố cơ sở với $$x\in O_i\subseteq\overline{O_i}\subseteq O_j\subseteq O$$. Đối với phối hợp $$f_k$$, mỗi $$y\notin O_j$$ đều có $$d(x,y)\ge2^{-k}$$. Do đó $$B_d(x,2^{-k})\subseteq O_j\subseteq O$$, và tập mở ban đầu là $$d$$-open.

</details> -->

## Sự hội tụ và tính đầy đủ {#convergence-and-completeness}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hội tụ của dãy)</p>

Cho $$(x_n)$$ là một chuỗi trong không gian métric $$(E,d)$$ và để $$x\in E$$. Dòng **hội tụ** đến $$x$$ nếu nó cuối cùng là trong mọi lân cận của $$x$$. Tương tự, đối với bất kỳ dung nạp khoảng cách nào $$\varepsilon>0$$, tất cả các thuật ngữ từ một số chỉ số $$N$$ trở lên nằm trong dung nạp $$x$$.

$$
x_n\to x
\quad\Longleftrightarrow\quad
\forall\varepsilon>0,\ \exists N\in\mathbb N,\ \forall n\in\mathbb N,\quad
n\ge N\ \Longrightarrow\ d(x_n,x)<\varepsilon.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Các tính chất của sự hội tụ métric)</p>

1. Đối với một chuỗi $$(x_n)$$ trong $$(E,d)$$ và $$x\in E$$, sự hội tụ theo nghĩa hàng xóm, điều kiện métric $$\varepsilon$$ và giới hạn thực $$d(x_n,x)\to0$$ tương đương.
2. Biên của một chuỗi hội tụ trong không gian mêtric là duy nhất. Nếu $$x_n\to x$$ và $$x_n\to y$$, thì $$x=y$$.
3. Nếu $$d$$ và $$e$$ là các chỉ số tương đương trên topologies trên $$E$$, thì $$x_n\to x$$ đối với $$d$$ nếu và chỉ khi $$x_n\to x$$ đối với $$e$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$x_n\to x$$ trong ý nghĩa hàng xóm, áp dụng định nghĩa cho $$B(x,\varepsilon)$$ để có được $$d(x_n,x)<\varepsilon$$ cho tất cả $$n$$ đủ lớn. Ngược lại, nếu điều kiện métric là đúng và $$U$$ là một khu vực của $$x$$, chọn $$\varepsilon>0$$ với $$B(x,\varepsilon)\subseteq U$$. Điều kiện số liệu cho $$x_n\in B(x,\varepsilon)\subseteq U$$ cho tất cả $$n$$ đủ lớn. Kể từ $$d(x_n,x)\ge0$$, điều kiện tương tự tương đương với giới hạn thực $$d(x_n,x)\to0$$.

Giả sử $$x_n\to x$$ và $$x_n\to y$$ với $$x\ne y$$. Đặt $$\varepsilon=d(x,y)/2>0$$. Chọn $$N_1,N_2$$ như là $$d(x_n,x)<\varepsilon$$ cho $$n\ge N_1$$ và $$d(x_n,y)<\varepsilon$$ cho $$n\ge N_2$$. Đối với $$n\ge\max(N_1,N_2)$$, sự bất đẳng thức tam giác mang lại $$d(x,y)\le d(x,x_n)+d(x_n,y)<2\varepsilon=d(x,y)$$, một mâu thuẫn. Do đó, giới hạn là duy nhất.

Các số liệu tương đương có cùng các tập hợp mở và do đó là cùng các lân cận. Vì sự hội tụ phụ thuộc vào thành viên cuối cùng trong các lân cận này, các métrics tương đương cho ra các chuỗi hội tụ tương tự với cùng giới hạn.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Dãy Cauchy)</p>

Một chuỗi $$(x_n)$$ trong $$(E,d)$$ là **Chất khói** nếu, cho mỗi dung lượng khoảng cách $$\varepsilon>0$$, bất kỳ hai thuật ngữ nào từ một số chỉ số $$N$$ trở lên là ít hơn $$\varepsilon$$ khác nhau. Tương tự $$N$$ phải làm việc cho tất cả các cặp chỉ số trong đuôi đó.

$$
\forall\varepsilon>0,\ \exists N\in\mathbb N,\ \forall m,n\in\mathbb N,\quad
(m\ge N\ \text{and}\ n\ge N)\ \Longrightarrow\ d(x_m,x_n)<\varepsilon.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tính chất của chuỗi Cauchy)</p>

1. Mỗi chuỗi hội tụ là Cauchy.
2. Một chuỗi Cauchy với một chuỗi phụ hội tụ hội tụ đến giới hạn của chuỗi đó.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử là $$x_n\to x$$ và xác định $$\varepsilon>0$$. Chọn $$N$$ với $$d(x_n,x)<\varepsilon/2$$ cho mỗi $$n\ge N$$. Đối với $$m,n\ge N$$, sự bất đẳng thức tam giác và đối xứng mang lại $$d(x_m,x_n)\le d(x_m,x)+d(x,x_n)<\varepsilon$$.

Giả sử là $$x_{n_k}\to x$$. Đối với một $$\varepsilon>0$$ cố định, lấy $$N$$ từ tình trạng Cauchy với dung nạp $$\varepsilon/2$$. Chỉ số $$n_k$$ tăng chặt chẽ, vì vậy ta có thể chọn $$k$$ đủ lớn để thỏa mãn cả $$n_k\ge N$$ và $$d(x_{n_k},x)<\varepsilon/2$$. Đối với mỗi $$n\ge N$$ ta có $$d(x_n,x)\le d(x_n,x_{n_k})+d(x_{n_k},x)<\varepsilon$$.

</details>

Khi nào điều kiện Cauchy duy nhất đảm bảo sự hội tụ với một điểm trong không gian?

Hãy xem xét $$x_n=1/(n+1)$$ trong $$(0,1)$$ và $$[0,1]$$, cả hai với khoảng cách thông thường. Với $$\varepsilon>0$$, chọn một số nguyên $$N>1/\varepsilon$$. Đối với tất cả $$m,n\ge N$$, cả $$x_m$$ và $$x_n$$ nằm trong $$(0,\varepsilon)$$, do đó $$\lvert x_m-x_n\rvert<\varepsilon$$. Điều này làm cho chuỗi Cauchy trong cả hai không gian. Các thuật ngữ có xu hướng đến $$0$$ trong dòng thực bởi vì $$\lvert x_n-0\rvert=1/(n+1)\to0$$. Điểm $$0$$ thuộc về $$[0,1]$$, vì vậy chuỗi hội tụ ở đó. Bất kỳ giới hạn nào trong $$(0,1)$$ cũng sẽ là một giới hạn thực, vì khoảng cách là giống nhau. Theo tính duy nhất nó sẽ phải là $$0$$, loại trừ khỏi $$(0,1)$$.

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-completeness.png' | relative_url }}" alt="Hai đường số cho thấy cùng một chuỗi gần bằng không. Một điểm cuối hố loại trừ không khỏi khoảng trống mở. Một điểm cuối được lấp đầy bao gồm không trong khoảng thời gian đóng." width="1584" height="720">
  <figcaption>Các chấm xanh là các thuật ngữ của chuỗi Cauchy. Các điểm cuối trống và đầy cho thấy điểm giới hạn có thuộc về từng không gian.</figcaption>
</figure>

Câu hỏi bây giờ liên quan đến không gian nói chung. Nếu mỗi chuỗi Cauchy trong không gian có giới hạn của nó trong không gian đó, ta gọi thuộc tính này là **hoàn chỉnh**.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian đầy đủ)</p>

Một không gian métric $$(E,d)$$ là **hoàn chỉnh** nếu mỗi chuỗi Cauchy $$(x_n)$$ trong $$E$$ hội tụ với khoảng $$x\in E$$.

</div>

Dòng trong hình cho thấy rằng $$(0,1)$$ là không đầy đủ. Để xem tại sao $$[0,1]$$ là hoàn chỉnh, hãy lấy bất kỳ chuỗi Cauchy nào trong $$[0,1]$$. Nó cũng là Cauchy trong $$\mathbb R$$ bởi vì khoảng cách là giống nhau. Do đó, nó có một giới hạn thực về độ hoàn chỉnh là $$\mathbb R$$, và giới hạn đó nằm ở $$[0,1]$$ vì khoảng cách bị đóng.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính năng theo trình tự của việc đóng)</p>

Cho $$(E,d)$$ là không gian métric, $$A\subseteq E$$ và $$x\in E$$. Một điểm $$x$$ thuộc vào việc đóng của $$A$$ nếu và chỉ khi có một chuỗi trong $$A$$ hội tụ với $$x$$.

$$
x\in\overline A
\quad\Longleftrightarrow\quad
\exists (x_n)\in A^{\mathbb N}\ \text{such that }x_n\to x.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử là $$x\in\overline A$$. Các đặc điểm bóng của đóng lại cho $$B(x,1/n)\cap A\ne\varnothing$$ cho mỗi $$n\ge1$$, vì vậy chọn $$x_n$$ trong giao này. Với $$\varepsilon>0$$, chọn $$N>1/\varepsilon$$. Đối với mỗi $$n\ge N$$ ta có $$d(x_n,x)<1/n\le1/N<\varepsilon$$. Do đó $$x_n\to x$$.

Giả sử một chuỗi $$(x_n)$$ trong $$A$$ hội tụ với $$x$$. Đối với bất kỳ $$r>0$$ nào, sự hội tụ cho một chỉ số $$N$$ như vậy là $$d(x_n,x)<r$$ cho tất cả $$n\ge N$$. Đặc biệt là $$x_N\in B(x,r)\cap A$$, vì vậy mỗi hình cầu mở tập trung vào $$x$$ sẽ đáp ứng với $$A$$. Charakterization bóng của việc đóng cho $$x\in\overline A$$.

</details>

Do đó, $$A$$ được đóng chính xác khi nó chứa giới hạn trong $$E$$ của tất cả các chuỗi hội tụ trong $$A$$. Thật vậy, định lý xác định các giới hạn đó với $$\overline A$$, và $$A$$ được đóng chính xác khi $$\overline A=A$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Không gian con đầy đủ và tập đóng)</p>

Cho $$(E,d)$$ là một không gian métric và để $$A\subseteq E$$ là khác rỗng. Đơn vị $$A$$ với số liệu giới hạn $$d_A=d\restriction_{A\times A}$$, và đóng $$\overline A$$ trong $$E$$.

1. Một không gian phụ hoàn chỉnh được đóng lại trong không gian xung quanh.

   $$
   (A,d_A)\text{ is complete}\ \Longrightarrow\ \overline A=A.
   $$

2. Trong một không gian hoàn chỉnh, một tiểu không gian hoàn chỉnh chính xác khi nó đóng.

   $$
   (E,d)\text{ is complete}
   \ \Longrightarrow\
   \bigl((A,d_A)\text{ is complete}\ \Longleftrightarrow\ \overline A=A\bigr).
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$(A,d_A)$$ là hoàn chỉnh, và lấy một chuỗi $$(x_n)$$ trong $$A$$ hội tụ vào $$E$$ đến $$x$$. Các định lý về chuỗi Cauchy làm cho $$(x_n)$$ Cauchy trong $$E$$. Đối với tất cả $$m,n$$ ta có $$d_A(x_m,x_n)=d(x_m,x_n)$$, vì vậy chuỗi cũng là Cauchy trong $$A$$. Sự hoàn chỉnh cho ra giới hạn $$a\in A$$. Kể từ $$d(x_n,a)=d_A(x_n,a)$$, chuỗi cũng hội tụ với $$a$$ trong $$E$$. Tính riêng của giới hạn trong $$E$$ cho ra $$x=a\in A$$. Do đó, $$A$$ chứa giới hạn trong $$E$$ của chuỗi tương thích của nó. Bằng cách mô tả theo trình tự của các tập hợp đóng, $$A$$ được đóng trong $$E$$, do đó là $$\overline A=A$$.

Giả sử $$(E,d)$$ đã hoàn thành. Ta đã chứng minh rằng tính toàn diện của $$A$$ đồng nghĩa với bao đóng. Đối với ngược lại, giả định $$\overline A=A$$ và để $$(x_n)$$ là một chuỗi Cauchy trong $$A$$. Bởi vì $$d$$ và $$d_A$$ đồng ý về $$A\times A$$, chuỗi cũng là Cauchy trong $$E$$. Sự hoàn chỉnh của $$E$$ cho ra một giới hạn $$x\in E$$. Vì $$A$$ được đóng vào $$E$$ và tất cả các thuật ngữ nằm trong $$A$$, đặc trưng theo trình tự mang lại $$x\in A$$. Sau đó là $$d_A(x_n,x)=d(x_n,x)\to0$$, và $$(x_n)$$ hội tụ vào $$A$$. Điều này chứng minh rằng $$(A,d_A)$$ đã hoàn thành.

</details>

## Hàm liên tục {#continuous-function}

Hãy để $$(E,d)$$ và $$(F,e)$$ là không gian métric. Một ánh xạ $$f:E\to F$$ là **liên tục tại** $$x$$ nếu hình ảnh ngược của mỗi lân cận của $$f(x)$$ là một lân cận của $$x$$. Nó là **liên tục** nếu nó liên tục ở mọi điểm của $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ba hình thức liên tục)</p>

Sự liên tục tại $$x$$ tương đương với mỗi số sau:

1. Đối với mỗi $$\varepsilon>0$$ có $$\delta>0$$ như vậy mà $$d(x,y)<\delta$$ có nghĩa là $$e(f(x),f(y))<\varepsilon$$.
2. Đối với mỗi chuỗi $$x_n\to x$$ trong $$E$$, chuỗi hình ảnh thỏa mãn $$f(x_n)\to f(x)$$ trong $$F$$.

Trên toàn cầu, $$f$$ là liên tục chính xác khi hình ảnh ngược của mỗi tập con mở của $$F$$ được mở trong $$E$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$f$$ là liên tục ở $$x$$. Đối với một $$\varepsilon>0$$, $$f^{-1}(B_e(f(x),\varepsilon))$$ là một lân cận của $$x$$, vì vậy nó chứa $$B_d(x,\delta)$$ cho khoảng $$\delta>0$$. Sự bao gồm này là sự liên quan được khẳng định. Ngược lại, nếu hàm ý là đúng và $$V$$ là một khu vực của $$f(x)$$, chọn $$\varepsilon>0$$ với $$B_e(f(x),\varepsilon)\subseteq V$$. $$\delta$$ tương ứng cho ra $$B_d(x,\delta)\subseteq f^{-1}(V)$$, do đó $$f^{-1}(V)$$ là một lân cận của $$x$$.

Giả sử điều kiện $$\varepsilon$$ – $$\delta$$ và để cho $$x_n\to x$$. Với $$\varepsilon>0$$, chọn $$\delta$$ tương ứng. Đối với mọi tập phận đủ lớn $$n$$, $$d(x_n,x)<\delta$$, do đó là $$e(f(x_n),f(x))<\varepsilon$$. Ngược lại, nếu điều kiện $$\varepsilon$$ – $$\delta$$ thất bại, có một điều kiện $$\varepsilon_0>0$$ như vậy cho mỗi $$\delta>0$$ khoảng $$y$$ đáp ứng $$d(x,y)<\delta$$ và $$e(f(x),f(y))\ge\varepsilon_0$$. Lấy $$\delta=1/n$$ sẽ tạo ra một chuỗi $$y_n\to x$$ mà hình ảnh không bao giờ vào $$B_e(f(x),\varepsilon_0)$$. Điều này mâu thuẫn với điều kiện theo trình tự.

Nếu $$f$$ là liên tục ở khắp mọi nơi và $$V\subseteq F$$ là mở, thì mỗi $$x\in f^{-1}(V)$$ có một hình cầu bên trong $$f^{-1}(V)$$ bằng liên tục hướng điểm. Do đó hình ảnh trước đã mở ra. Ngược lại, nếu hình ảnh trước của các tập mở được mở, bất kỳ khu vực $$V$$ của $$f(x)$$ có chứa một hình cầu mở khoảng $$f(x)$$. Hình trước của nó mở và chứa $$x$$, vì vậy bộ lớn hơn $$f^{-1}(V)$$ là một lân cận của $$x$$.

</details>

### Tính liên tục đều {#uniform-continuity}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính liên tục đều)</p>

Một ánh xạ $$f:E\to F$$ giữa các không gian métric $$(E,d)$$ và $$(F,e)$$ là **liên tục một cách đồng nhất** nếu

$$
\forall\varepsilon>0,\ \exists\delta>0,\ \forall x,y\in E,\qquad
d(x,y)<\delta\ \Longrightarrow\ e(f(x),f(y))<\varepsilon.
$$

Đối với mỗi dung lượng đầu ra $$\varepsilon$$, dung lượng đầu vào duy nhất $$\delta$$ hoạt động cho mỗi cặp $$x,y$$. Trong thứ tự định lượng, $$\delta$$ được chọn trước khi các điểm được xác định.

</div>

Đối với $$f(x)=x^2$$ trên $$[0,1]$$ với khoảng cách thông thường,

$$
\lvert f(x)-f(y)\rvert
=\lvert x-y\rvert\lvert x+y\rvert
\le2\lvert x-y\rvert.
$$

Với $$\varepsilon>0$$, chọn $$\delta=\varepsilon/2$$. Sau đó $$\lvert x-y\rvert<\delta$$ nghĩa là $$\lvert f(x)-f(y)\rvert<\varepsilon$$ ở khắp mọi nơi trên khoảng. Việc cố định một trong những điểm trong định nghĩa cũng cho thấy rằng tính liên tục đồng nhất có nghĩa là tính liên tục ở mỗi điểm.

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-uniform-continuity.png' | relative_url }}" alt="Hai biểu đồ x bình phương trên khoảng cách đơn vị cho thấy cùng một bán kính đầu vào 0,15 và dung lượng đầu ra tương tự là 0,30 xung quanh các điểm khác nhau. Trong cả hai tấm, đường cong được nhấn mạnh vẫn nằm bên trong hình chữ nhật tương ứng." width="1440" height="720">
  <figcaption>Cả hai hình chữ nhật đều sử dụng cùng một bán kính đầu vào và dung lượng đầu ra. Phần nổi bật của biểu đồ vẫn nằm trong băng thông đầu ra trong mỗi bảng.</figcaption>
</figure>

<details class="math-proof" markdown="block">
<summary>Phản ví dụ: liên tục hướng điểm của x bình phương trên đường thực</summary>

Ánh xạ liên tục $$f(x)=x^2$$ trên $$\mathbb R$$ là một ví dụ khi các lựa chọn hướng điểm của $$\delta$$ không đủ cho sự liên tục đồng nhất. Ở số cố định $$x$$, lấy $$\delta=\min(1,\varepsilon/(2\lvert x\rvert+1))$$. Đối với $$\lvert y-x\rvert<\delta$$, ta có $$\lvert y+x\rvert\le2\lvert x\rvert+\lvert y-x\rvert<2\lvert x\rvert+1$$, vì vậy $$\lvert y^2-x^2\rvert=\lvert y-x\rvert\lvert y+x\rvert<\varepsilon$$. Đối với điều kiện đồng nhất lấy $$x_n=n$$ và $$y_n=n+1/n$$. Khoảng cách của họ là $$1/n\to0$$, trong khi $$\lvert y_n^2-x_n^2\rvert=2+1/n^2>1$$ cho mỗi $$n$$. Do đó không có $$\delta$$ hoạt động cho dung nạp $$1$$.

</details>

### Tính liên tục Hölder {#hölder-continuity}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính liên tục Hölder)</p>

Xác định một số biểu diễn $$\alpha>0$$. Một ánh xạ $$f:E\to F$$ là **Hölder liên tục với nhân tố** $$\alpha$$ nếu

$$
\exists L>0,\ \forall x,y\in E,\qquad
e(f(x),f(y))\le L\,d(x,y)^\alpha.
$$

Hằng số $$L$$ hoạt động cho mỗi cặp. Tỷ lệ biểu hiện kiểm soát tốc độ ranh giới trên khoảng cách đầu ra có xu hướng đến không như khoảng cách nhập vào có xu hướng đến không.

</div>

Đối với $$f(x)=\sqrt{x}$$ trên $$[0,1]$$ với khoảng cách thông thường, viết $$a=\sqrt{x}$$ và $$b=\sqrt{y}$$. Từ $$a,b\ge0$$, ta có $$\lvert a-b\rvert\le a+b$$, và do đó

$$
\lvert\sqrt{x}-\sqrt{y}\rvert^2
=\lvert a-b\rvert^2
\le \lvert a-b\rvert(a+b)
=\lvert x-y\rvert.
$$

Lấy rễ vuông cho Hölder kết nối với $$\alpha=\tfrac12$$ và $$L=1$$.

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-holder-continuity.png' | relative_url }}" alt="Khúc đường hình vuông nằm trong một băng tần có ranh giới là f của một phần tư cộng hoặc trừ gốc vuông của khoảng cách đến một phần tư." width="1440" height="720">
  <figcaption>Đối với điểm tham chiếu ở một phần tư, sự lệch thẳng đứng được cho phép tăng lên với gốc vuông của khoảng cách ngang.</figcaption>
</figure>

### Tính liên tục Lipschitz {#lipschitz-continuity}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính liên tục Lipschitz)</p>

Một ánh xạ $$f:E\to F$$ là **Lipschitz liên tục** nếu

$$
\exists L>0,\ \forall x,y\in E,\qquad
e(f(x),f(y))\le L\,d(x,y).
$$

Một $$L$$ như vậy được gọi là **Hằng số Lipschitz**. Nó giới hạn khoảng cách đầu ra bằng một số liên tục cố định của khoảng cách đầu vào. Một ánh xạ cho phép một liên tục Lipschitz $$0<L<1$$ là **thu hẹp**.

</div>

Đối với $$f(x)=\lvert x\rvert$$ trên $$\mathbb R$$, sự bất đẳng thức tam giác mang lại $$\lvert x\rvert\le\lvert x-y\rvert+\lvert y\rvert$$ và $$\lvert y\rvert\le\lvert x-y\rvert+\lvert x\rvert$$. Hai giới hạn này cho $$\bigl\lvert\,\lvert x\rvert-\lvert y\rvert\,\bigr\rvert\le\lvert x-y\rvert$$, vì vậy $$L=1$$ hoạt động.

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-lipschitz-continuity.png' | relative_url }}" alt="Hình đồ giá trị tuyệt đối nằm trong một băng tần bóng xung quanh một điểm tham chiếu. Biên phía trên và bên dưới giá trị tham chiếu mở rộng theo đường thẳng khi xa xôi từ đầu vào tham chiếu." width="1440" height="720">
  <figcaption>Đối với một điểm tham chiếu cố định, Lipschitz liên kết với một liên tục cho ra một băng có ranh giới thẳng. Chữ đồ thị giá trị tuyệt đối vẫn ở bên trong nó, bao gồm cả qua góc ở mức không.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính liên tục Lipschitz và Hölder kéo theo tính liên tục đều)</p>

Sự liên tục Lipschitz tương đương với sự liên tục Hölder với số nhân $$1$$. Hölder liên tục với bất kỳ nhân tố $$\alpha>0$$ nào có nghĩa là liên tục đồng nhất. Đặc biệt, mỗi ánh xạ Lipschitz đều liên tục.

$$
\begin{aligned}
\text{Lipschitz} &\ \Longleftrightarrow\ \text{Hölder with exponent }1,\\
\text{Hölder with exponent }\alpha>0
&\ \Longrightarrow\ \text{uniformly continuous}.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Thay thế $$\alpha=1$$ trong bất đẳng thức Hölder chính xác tạo ra bất đẳng thức Lipschitz. Một liên tục $$L$$ hoạt động cho một điều kiện nào đó do đó hoạt động cho điều kiện khác.

Giả sử $$f$$ là Hölder liên tục với hàm số $$\alpha>0$$ và định vị $$L>0$$. Với $$\varepsilon>0$$, chọn $$\delta=(\varepsilon/L)^{1/\alpha}>0$$. Nếu $$d(x,y)<\delta$$, thì

$$
e(f(x),f(y))
\le Ld(x,y)^\alpha
< L\delta^\alpha
=\varepsilon.
$$

Cùng $$\delta$$ hoạt động cho mỗi cặp $$x,y\in E$$. Đây là sự liên tục đồng nhất. Đối với một ánh xạ Lipschitz, sự lựa chọn giảm xuống còn $$\delta=\varepsilon/L$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Giảm số mũ Hölder trên miền bị chặn)</p>

Nếu $$E$$ bị chặn và $$f:E\to F$$ là Hölder liên tục với hàm số $$\alpha>0$$, thì nó là Hölder liên tục với mỗi hàm số $$\beta$$ đáp ứng $$0<\beta\le\alpha$$. Đặc biệt, trên một miền bị giới hạn một ánh xạ Lipschitz là Hölder liên tục với mỗi nhân tố trong $$(0,1]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Chọn một số $$D\ge1$$ hữu hạn với $$d(x,y)\le D$$ cho mỗi $$x,y\in E$$. Nếu $$\beta=\alpha$$, giới hạn ban đầu áp dụng. Nếu $$0<\beta<\alpha$$, thì cho tất cả $$x,y\in E$$,

$$
e(f(x),f(y))
\le Ld(x,y)^\alpha
= Ld(x,y)^\beta d(x,y)^{\alpha-\beta}
\le LD^{\alpha-\beta}d(x,y)^\beta.
$$

Điều này cho một liên tục cho số biểu thức $$\beta$$. Lấy $$\alpha=1$$ đưa ra trường hợp Lipschitz.

Trên miền không giới hạn $$\mathbb R$$, danh tính $$f(x)=x$$ là Lipschitz với vĩnh viễn $$1$$. Nếu là Hölder liên tục cho bất kỳ cố định $$0<\beta<1$$, lấy $$x=t>0$$ và $$y=0$$ sẽ đưa ra $$t\le L t^\beta$$, hoặc $$t^{1-\beta}\le L$$. Mặt trái không giới hạn là $$t\to\infty$$, vì vậy $$L$$ như vậy không thể tồn tại.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự nghiêm ngặt của các tác động liên tục)</p>

Có các ánh xạ liên tục Hölder không thể là Lipschitz, và các ánh xạ liên tục đồng nhất không thể là Hölder liên tục cho mỗi biểu thức $$\alpha>0$$. Cả hai ví dụ có thể được chọn trên $$[0,1]$$ với khoảng cách thông thường.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các hàm $$f(x)=\sqrt{x}$$ là Hölder liên tục với số nhân $$\tfrac12$$ theo ước tính trên. Đối với $$x>0$$,

$$
\frac{\lvert f(x)-f(0)\rvert}{\lvert x-0\rvert}
=\frac{1}{\sqrt{x}}\longrightarrow\infty
\qquad\text{as }x\downarrow0.
$$

Một định mệnh Lipschitz sẽ ràng buộc tỷ lệ này cho tất cả $$x>0$$, do đó $$f$$ thất bại trong điều kiện Lipschitz.

Định nghĩa $$g(0)=0$$ và $$g(x)=1/(1-\log x)$$ cho $$0<x\le1$$. Chức năng không âm và tăng, và $$g(x)\to0$$ là $$x\downarrow0$$. Để chứng minh tính liên tục đồng nhất trực tiếp, đặt $$\varepsilon>0$$. Chọn $$0<\eta<1/2$$ với $$g(2\eta)<\varepsilon$$, và đặt $$\delta=\min\{\eta,\eta\varepsilon\}$$. Giả sử là $$\lvert x-y\rvert<\delta$$.

Nếu là $$\min\{x,y\}<\eta$$, thì là $$\max\{x,y\}<2\eta$$. Cả hai giá trị hàm nằm giữa $$0$$ và $$g(2\eta)$$, do đó sự khác biệt của chúng trong giá trị tuyệt đối là ít hơn $$\varepsilon$$.

Nếu $$\min\{x,y\}\ge\eta$$, thì dọc theo khoảng cách giữa các điểm ta có

$$
0<g'(t)=\frac{1}{t(1-\log t)^2}\le\frac{1}{\eta}.
$$

Nếu các điểm khác nhau, định lý giá trị trung bình sẽ đưa ra $$\lvert g(x)-g(y)\rvert\le\lvert x-y\rvert/\eta<\varepsilon$$. Nếu các điểm trùng nhau, sự khác biệt là không.

Do đó, một $$\delta$$ làm việc cho tất cả $$x,y\in[0,1]$$. Để kiểm tra một Hölder kết nối, cố định bất kỳ $$\alpha>0$$ và lấy $$x_n=\exp(-n)$$ và $$y=0$$. Vậy thì

$$
\frac{\lvert g(x_n)-g(0)\rvert}{\lvert x_n-0\rvert^\alpha}
=\frac{\exp(\alpha n)}{1+n}\longrightarrow\infty.
$$

Ví dụ, $$\exp(\alpha n)\ge(\alpha n)^2/2$$ cho một ranh giới dưới khác nhau. Do đó không có bất kỳ liên tục hữu hạn nào làm việc cho nhân tố này. Vì $$\alpha>0$$ là tùy tiện, $$g$$ thất bại trong mọi điều kiện Hölder có hàm tích cực, bao gồm tính liên tục Lipschitz.

</details>

### Ánh xạ đẳng cự {#isometries}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phép đẳng cự)</p>

Hãy để $$(E,d)$$ và $$(F,e)$$ là không gian métric. Một ánh xạ $$f:E\to F$$ là một **Isometry** nếu nó giữ lại khoảng cách giữa mỗi cặp điểm.

$$
\forall x,y\in E,\qquad e(f(x),f(y))=d(x,y).
$$

Hai không gian métric là **isometric** nếu có một isometry phụ thuộc giữa chúng.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính đẳng cự và tính liên tục)</p>

1. Mỗi đồng trắc học là tiêm và Lipschitz với vĩnh viễn $$1$$. Do đó, nó là Hölder với số biểu thức $$1$$ và liên tục đồng nhất, với lựa chọn $$\delta=\varepsilon$$. Nếu $$E$$ bị chặn, nó là Hölder với mỗi biểu thức $$0<\alpha\le1$$.
2. Một isometry có một ngược được xác định trên hình ảnh $$f(E)$$. Với số liệu giới hạn trên $$f(E)$$, ngược lại đó cũng là một isometry. Đặc biệt, một isometry phụ thuộc là một phép đồng phôi, một đợt đếm liên tục với một ngược liên tục.
3. Đối với một ánh xạ tiêm $$f:E\to F$$, đủ là cả $$f$$ và $$f^{-1}:f(E)\to E$$ đều đáp ứng sự bất đẳng thức Lipschitz với vĩnh viễn $$1$$. Cùng với hai ranh giới đó có nghĩa là $$f$$ là một isometry.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu là $$f(x)=f(y)$$, thì là $$d(x,y)=e(f(x),f(y))=0$$, và đó là $$x=y$$. Sự bình đẳng của khoảng cách cho ra $$e(f(x),f(y))\le 1\cdot d(x,y)$$, đó là cả hai Lipschitz liên kết với vĩnh viễn $$1$$ và Hölder liên kết với nhân tố $$1$$. Đối với mỗi $$\varepsilon>0$$, khi dùng $$\delta=\varepsilon$$ sẽ có $$e(f(x),f(y))=d(x,y)<\varepsilon$$ bất cứ khi nào $$d(x,y)<\delta$$. Kết quả trên các nhân tố Hölder thấp hơn áp dụng khi $$E$$ bị chặn.

Theo tính tiêm, mỗi $$u\in f(E)$$ đến từ chính xác một $$x\in E$$. Đối với $$u=f(x)$$ và $$v=f(y)$$,

$$
d(f^{-1}(u),f^{-1}(v))=d(x,y)=e(u,v).
$$

Do đó, ngược lại bảo tồn khoảng cách và liên tục một cách đồng nhất vì nó bảo vệ khoảng cách. Nếu $$f$$ là tính tự chủ, thì $$f(E)=F$$, và các ánh xạ liên tục $$f$$ và $$f^{-1}$$ cho ra chủ nghĩa phép đồng phôi được tuyên bố.

Nếu $$f$$ và ngược của nó trên hình ảnh đáp ứng hai giới hạn Lipschitz, thì cho tất cả $$x,y\in E$$,

$$
d(x,y)=d(f^{-1}(f(x)),f^{-1}(f(y)))
\le e(f(x),f(y))
\le d(x,y).
$$

Các giới hạn dưới và trên đồng ý, vì vậy $$e(f(x),f(y))=d(x,y)$$.

</details>

Ánh xạ $$f(x)=x/2$$ trên $$\mathbb R$$ minh họa lý do tại sao liên kết ngược lại quan trọng. Nó là phun và Lipschitz với vĩnh viễn $$1/2$$, vì vậy nó cũng là Hölder với biểu thức $$1$$ và liên tục một cách đồng đều. Đối với $$x,y$$ khác nhau, nó đáp ứng $$\lvert f(x)-f(y)\rvert=\tfrac12\lvert x-y\rvert<\lvert x-y\rvert$$. Nó thay đổi khoảng cách và do đó thất bại trong điều kiện đồng đo.

Là đồng tính là một quan hệ tương đương trên không gian mêtric. Sự xác định là một isometry phụ, và ngược lại của một isometry phụ là một isometry phụ bằng phần 2. Đối với các đồng trắc $$f:(E,d)\to(F,e)$$ và $$g:(F,e)\to(G,\rho)$$, thành phần của chúng là tổng thể và đáp ứng $$\rho(g(f(x)),g(f(y)))=e(f(x),f(y))=d(x,y)$$ cho mỗi $$x,y\in E$$.

<!-- ### Thuyết định điểm cố định của Banach

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý điểm bất động Banach)</p>

Cho $$(E,d)$$ là hoàn chỉnh và để $$f:E\to E$$ là một sự suy giảm với vĩnh viễn $$q\in(0,1)$$. Có một $$x^*\in E$$ với $$f(x^*)=x^*$$. Bắt đầu từ bất kỳ $$x_0\in E$$, sự tái phát $$x_{n+1}=f(x_n)$$ hội tụ với $$x^*$$ và đáp ứng

$$
d(x_n,x^*)\le \frac{q^n}{1-q}\,d(x_1,x_0).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$n=0$$, ước tính $$d(x_{n+1},x_n)\le q^n d(x_1,x_0)$$ là bình đẳng. Nếu nó giữ cho $$n$$, giới hạn thu hẹp sẽ là $$d(x_{n+2},x_{n+1})\le qd(x_{n+1},x_n)\le q^{n+1}d(x_1,x_0)$$. Sự thấm nhuần chứng minh ước tính cho mỗi $$n\ge0$$.

Đối với $$m>n$$, áp dụng lặp lại sự bất đẳng thức tam giác và sau đó ước tính cho

$$
d(x_m,x_n)\le\sum_{j=n}^{m-1}d(x_{j+1},x_j)
\le d(x_1,x_0)\sum_{j=n}^{m-1}q^j
\le \frac{q^n}{1-q}d(x_1,x_0).
$$

Như $$n\to\infty$$ giới hạn trên có xu hướng là không. Bằng đối xứng, lý luận tương tự cũng áp dụng khi $$m<n$$ với vai trò của chúng đảo ngược. Do đó $$(x_n)$$ là Cauchy, và tính toàn diện cho một giới hạn $$x^*\in E$$.

Vì sự thu hẹp là liên tục, $$x_{n+1}=f(x_n)\to f(x^*)$$. Cũng $$x_{n+1}\to x^*$$ bởi vì nó là một đuôi của chuỗi hội tụ. Tính riêng của giới hạn cho ra $$f(x^*)=x^*$$.

Nếu là $$y^*=f(y^*)$$, thì là $$d(x^*,y^*)=d(f(x^*),f(y^*))\le qd(x^*,y^*)$$. Như $$1-q>0$$, điều này buộc $$d(x^*,y^*)=0$$ và do đó $$x^*=y^*$$.

Đối với cố định $$n$$, sự bất đẳng thức tam giác ngược sẽ mang lại $$\lvert d(x_m,x_n)-d(x^*,x_n)\rvert\le d(x_m,x^*)\to0$$. Lấy $$m\to\infty$$ trong ước tính khoảng cách ở trên chứng minh đường lỗi.

</details> -->

## Tính bị chặn và tính compact {#boundedness-and-compactness}

Trong phần này, $$A\subseteq E$$ nơi $$(E,d)$$ là một không gian mêtric.

### Đường kính và tính bị chặn {#diameter-and-boundedness}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đường kính)</p>

**đường kính** đo khoảng cách lớn nhất có thể giữa các cặp điểm trong một tập hợp, sử dụng tối cao ngay cả khi không có cặp nào đạt được nó. Đối với $$A\ne\varnothing$$,

$$
\operatorname{diam}(A)=\sup\{d(x,y)\mid x,y\in A\}\in[0,\infty].
$$

Đặt $$\operatorname{diam}(\varnothing)=0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập bị chặn)</p>

Một tập $$A$$ là **giới hạn** nếu tất cả các khoảng cách đôi trong $$A$$ có ranh giới chung hữu hạn trên.

$$
A\text{ is bounded}
\quad\Longleftrightarrow\quad
\exists M\in[0,\infty),\ \forall x,y\in A,\ d(x,y)\le M
\quad\Longleftrightarrow\quad
\operatorname{diam}(A)<\infty.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đường kính và điều kiện nằm trong một hình cầu)</p>

1. Nếu là $$A\subseteq B\subseteq E$$, thì là $$\operatorname{diam}(A)\le\operatorname{diam}(B)$$.
2. Một tập hợp bị chặn chính xác khi nó chứa trong một hình cầu bán kính hữu hạn.

   $$
   A\text{ is bounded}
   \quad\Longleftrightarrow\quad
   \exists a\in E,\ \exists r>0,\ A\subseteq B(a,r).
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với khác rỗng $$A$$, mỗi khoảng cách $$d(x,y)$$ với $$x,y\in A$$ cũng là khoảng cách giữa các điểm của $$B$$. Lấy quyền tối cao là tạo ra sự bất đẳng thức. Nó giữ cho $$A=\varnothing$$ bởi vì đường kính của nó là không.

Giả sử $$A$$ khác rỗng và bị giới hạn, với đường kính $$D<\infty$$. Chọn $$a\in A$$. Đối với mỗi $$x\in A$$, $$d(a,x)\le D<D+1$$, do đó là $$A\subseteq B(a,D+1)$$. Nếu $$A=\varnothing$$, bất kỳ hình cầu nào trong $$E$$ đều chứa nó. Ngược lại, nếu $$A\subseteq B(a,r)$$, thì cho tất cả $$x,y\in A$$,

$$
d(x,y)\le d(x,a)+d(a,y)<2r.
$$

Do đó, $$2r$$ là ranh giới trên cùng hữu hạn trên các khoảng cách đôi trong $$A$$.

</details>

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-boundedness.png' | relative_url }}" alt="Một tập hợp màu xanh A nằm hoàn toàn bên trong một hình cầu mở xanh tập trung vào a. Một mũi tên đánh dấu bán kính r, vì vậy đường kính của A là tối đa hai lần r." width="1440" height="720">
  <figcaption>Một hình cầu bán kính hữu hạn chứa toàn bộ tập hợp. Sự bất đẳng thức tam giác qua trung tâm giới hạn mọi khoảng cách đôi bằng hai lần bán kính.</figcaption>
</figure>

### Phủ và tính hoàn toàn bị chặn {#covers-and-total-boundedness}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phủ và phủ con)</p>

Một họ $$(U_i)_{i\in I}$$ của các tập con thuộc của $$E$$ là một **bìa** của $$A$$ nếu

$$
A\subseteq\bigcup_{i\in I} U_i.
$$

Đó là **bìa mở** nếu mỗi $$U_i$$ mở. A **bìa phụ** là một họ con $$(U_i)_{i\in J}$$, với $$J\subseteq I$$, vẫn còn bao gồm $$A$$. Căn hộ dưới là hữu hạn nếu $$J$$ là hữu hạn.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Bộ hoàn toàn bị giới hạn)</p>

Một bộ $$A$$ là **hoàn toàn bị giới hạn** nếu nó có thể được bao phủ bởi nhiều hình cầu mở hữu hạn của bất kỳ bán kính tích cực nào được quy định.

$$
\forall r>0,\ \exists m\in\mathbb N,\ \exists c_1,\ldots,c_m\in E,\qquad
A\subseteq\bigcup_{i=1}^{m}B(c_i,r).
$$

Các trung tâm và số lượng hình cầu có thể phụ thuộc vào $$r$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự giới hạn toàn diện nghĩa là sự giới hạn)</p>

Đối với mỗi $$A\subseteq E$$,

$$
A\text{ is totally bounded}\quad\Longrightarrow\quad
\operatorname{diam}(A)<\infty.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tập rỗng có đường kính bằng không. Đối với khác rỗng $$A$$, áp dụng giới hạn tổng tại bán kính $$1$$ và chọn một lớp phủ hữu hạn bằng bóng có trung tâm $$c_1,\ldots,c_m$$. Hãy để $$M=\max_{1\le i,j\le m}d(c_i,c_j)$$, là hữu hạn bởi vì danh sách các trung tâm là hữu hạn.

Với $$x,y\in A$$, chọn $$i,j$$ với $$x\in B(c_i,1)$$ và $$y\in B(c_j,1)$$. Sử dụng sự bất đẳng thức tam giác hai lần cho

$$
d(x,y)\le d(x,c_i)+d(c_i,c_j)+d(c_j,y)<2+M.
$$

Lấy quyền tối cao sẽ là $$\operatorname{diam}(A)\le 2+M<\infty$$.

</details>

### Tính compact và tính compact theo dãy {#compactness-and-sequential-compactness}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập compact)</p>

Một bộ $$A$$ là **nhỏ compact** nếu mỗi trang bìa mở của $$A$$ có một trang bìa phụ hữu hạn. Trong biểu tượng, cho mỗi gia đình $$(U_i)_{i\in I}$$ của các tập con mở của $$E$$,

$$
A\subseteq\bigcup_{i\in I}U_i
\quad\Longrightarrow\quad
\exists\, J\subseteq I\ \text{finite such that }\
A\subseteq\bigcup_{j\in J}U_j.
$$

Người ta có thể sử dụng tương đương các tập hợp mở trong tiểu không gian $$A$$. Giữa mỗi tập mở môi trường với $$A$$ tạo ra một bộ tương đối mở, và mỗi bộ tương đối mở có hình thức này. Các chỉ số tương tự bao gồm $$A$$ trước và sau khi đi qua các giao thông đó.

</div>

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-compactness.png' | relative_url }}" alt="Hai tấm hiển thị một hình elip màu nâu giống nhau được phủ bởi các tập mở xanh tươi chồng chéo. Phong bảng bên trái cho thấy trang bìa gốc. Phanele bên phải giữ lại năm thành viên vẫn còn bao phủ toàn bộ hình elip." width="1440" height="594">
  <figcaption>Năm bộ từ trang bìa mở ban đầu vẫn bao phủ toàn bộ hình elip. Các đường vạch của chúng đánh dấu ranh giới không được bao gồm trong các tập mở.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Bộ sưu tập nhỏ compact theo trình tự)</p>

Một bộ $$A$$ là **Dòng nhỏ compact theo trình tự** nếu mỗi chuỗi trong $$A$$ có một phần sau tương ứng với điểm $$A$$.

$$
\forall (x_n)\in A^{\mathbb N},\
\exists x\in A,\ \exists n_1<n_2<\cdots\text{ in }\mathbb N,\qquad
\lim_{k\to\infty}d(x_{n_k},x)=0.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự hợp nhất, hoàn chỉnh và hoàn toàn giới hạn theo trình tự)</p>

Đối với khác rỗng $$A\subseteq E$$, hãy để cho $$d_A=d\restriction_{A\times A}$$. Vậy thì

$$
A\text{ is sequentially compact}
\quad\Longleftrightarrow\quad
(A,d_A)\text{ is complete and }A\text{ is totally bounded}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cho $$(x_n)$$ là một chuỗi Cauchy trong $$(A,d_A)$$. Sự nhỏ compact theo trình tự cung cấp một chuỗi tương ứng với khoảng $$x\in A$$. Vì $$d_A$$ đồng ý với $$d$$ trên $$A\times A$$, đây là sự hội tụ trong số liệu giới hạn. Các định lý về chuỗi Cauchy với một sự tiếp theo hội tụ sau đó đưa ra $$x_n\to x$$ trong $$A$$.

Nếu sự giới hạn tổng thể không thành công, có một $$r>0$$ mà không có gia đình bóng hữu hạn bán kính-$$r$$ bao gồm $$A$$. Chọn $$x_1\in A$$. Sau khi chọn $$x_1,\ldots,x_n$$, chọn

$$
x_{n+1}\in A\setminus\bigcup_{i=1}^{n}B(x_i,r).
$$

Sau đó $$d(x_i,x_j)\ge r$$ cho mỗi $$i\ne j$$. Sự tách biệt tương tự được giữ trong mọi hậu tố, vì vậy không có một Cauchy ở dung lượng $$r$$. Mỗi chuỗi hội tụ là Cauchy, mâu thuẫn với sự nhỏ compact theo trình tự.

Ngược lại, giả sử $$A$$ là hoàn chỉnh và hoàn toàn giới hạn. Cho $$(x_n)$$ là một chuỗi trong $$A$$ và đặt $$I_0=\mathbb N$$. Đối với mỗi $$k\ge1$$, bao gồm $$A$$ bằng một số bóng hữu hạn trong bán kính $$2^{-k}$$. Ít nhất một trong số đó chứa các thuật ngữ $$x_n$$ cho vô số chỉ số $$n\in I_{k-1}$$. Cho $$I_k\subseteq I_{k-1}$$ là tập hợp vô hạn của các chỉ số này. Chọn $$n_k\in I_k$$ theo cách lặp lại với $$n_k>n_{k-1}$$ cho $$k\ge2$$. Đối với $$j,\ell\ge k$$, cả $$n_j$$ và $$n_\ell$$ đều thuộc về $$I_k$$, do đó $$x_{n_j}$$ và $$x_{n_\ell}$$ nằm trong cùng một bóng bán kính-$$2^{-k}$$. Khoảng cách của chúng là ít hơn $$2^{1-k}$$ bởi sự bất đẳng thức tam giác. Vì đường này có xu hướng đến không, hậu quả là Cauchy. Sự hoàn chỉnh của $$(A,d_A)$$ cho phép giới hạn ở $$A$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính compact và tính compact theo dãy)</p>

Đối với mỗi $$A\subseteq E$$,

$$
A\text{ is compact}\quad\Longleftrightarrow\quad A\text{ is sequentially compact}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tập rỗng là nhỏ compact bởi vì các bộ phận trống bao phủ nó, và nó liên tục nhỏ compact bởi vì nó không có chuỗi. Giả sử là $$A\ne\varnothing$$.

Giả sử $$A$$ là nhỏ compact. Cho $$(x_n)$$ là một chuỗi trong $$A$$. Giả sử mỗi $$a\in A$$ có một hình cầu chứa các thuật ngữ của chuỗi chỉ cho số chỉ số hữu hạn. Những hình cầu này bao phủ $$A$$, vì vậy sự nhỏ compact cung cấp một lớp phủ dưới hữu hạn. Một sự kết hợp hữu hạn của các tập hợp chỉ số hữu hạn là hữu hạn, nhưng các phụ bao gồm $$x_n$$ cho mỗi $$n\in\mathbb N$$. Đây là một mâu thuẫn. Do đó, khoảng $$a\in A$$ có vô số chỉ số với $$x_n\in B(a,r)$$ cho mỗi $$r>0$$. Đối với mỗi $$k$$ chọn $$n_k>n_{k-1}$$, với $$n_0=0$$, như là $$x_{n_k}\in B(a,1/k)$$. Đường $$d(x_{n_k},a)<1/k$$ cho $$x_{n_k}\to a$$.

Ngược lại, giả sử $$A$$ là liên tục nhỏ compact. Cho $$\mathcal U$$ là một trang bìa mở của $$A$$.

Đầu tiên ta cho thấy rằng khoảng $$r>0$$ đáp ứng

$$
\forall a\in A,\ \exists U\in\mathcal U,\qquad A\cap B(a,r)\subseteq U.
$$

Nếu không có $$r$$ như vậy, cho mỗi $$n\ge1$$ chọn $$a_n\in A$$ để $$A\cap B(a_n,1/n)$$ không được chứa trong bất kỳ thành viên nào của $$\mathcal U$$. Sự nhỏ compact theo trình tự tạo ra một phần sau $$a_{n_k}\to a\in A$$. Chọn $$U\in\mathcal U$$ chứa $$a$$ và lấy $$s>0$$ với $$B(a,s)\subseteq U$$. Đối với $$k$$, $$d(a_{n_k},a)<s/2$$ và $$1/n_k<s/2$$ đủ lớn. Đối với bất kỳ $$y\in B(a_{n_k},1/n_k)$$, sự bất đẳng thức tam giác sẽ mang lại $$d(a,y)<s$$. Do đó $$A\cap B(a_{n_k},1/n_k)\subseteq U$$, mâu thuẫn với sự lựa chọn của $$a_{n_k}$$.

Các định lý trước cho phép tổng giới hạn của $$A$$. Lấy một lớp phủ hữu hạn bằng các hình cầu trong bán kính $$r/2$$, loại bỏ những hình cầu thiếu $$A$$, và chọn $$a_i\in A\cap B(c_i,r/2)$$ cho mỗi hình cầu còn lại. Nếu là $$y\in A\cap B(c_i,r/2)$$, thì là $$d(y,a_i)\le d(y,c_i)+d(c_i,a_i)<r$$. Do đó $$A\cap B(c_i,r/2)\subseteq A\cap B(a_i,r)$$. Theo thuộc tính của $$r$$, bộ cuối cùng được chứa trong một thành viên của $$\mathcal U$$. Chọn một thành viên như vậy cho mỗi hình cầu còn lại sẽ tạo ra một lớp phủ phụ hữu hạn của $$A$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tập compact có tính đầy đủ, đóng và bị chặn)</p>

Đối với khác rỗng $$A\subseteq E$$ với số liệu giới hạn $$d_A$$,

$$
A\text{ is compact}
\quad\Longleftrightarrow\quad
(A,d_A)\text{ is complete and }A\text{ is totally bounded}.
$$

Mỗi tập con nhỏ compact của $$E$$ được đóng vào $$E$$ và giới hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các định lý trước đây xác định sự nhỏ compact với sự nhỏ compact theo trình tự, và sự nhỏ compact theo trình tự với sự hoàn chỉnh và giới hạn tổng thể. Một tiểu không gian hoàn chỉnh được đóng lại trong không gian métric xung quanh của nó bởi định lý về các tiểu không gian hoàn chỉnh. Tổng giới hạn nghĩa là giới hạn bằng đường kính ước tính ở trên. Tập rỗng cũng đóng và bị giới hạn.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ứng: Một không gian đóng kín, bị giới hạn mà không có độ nét</summary>

Trên một bộ vô hạn $$E$$ với métric phân định (sự cách $$1$$ giữa các yếu tố khác nhau và $$0$$ nếu không), toàn bộ không gian bị đóng và có đường kính $$1$$. Mỗi hình cầu trong bán kính $$1/2$$ là một đơn vị. Bất kỳ sự kết hợp hữu hạn nào của những hình cầu này chỉ chứa rất nhiều điểm. Do đó, $$E$$ không hoàn toàn bị chặn và theo tiêu chí nhỏ compact trên, không phải là nhỏ compact.

</details>

<!-- ## Mức và kích thước Hausdorff

Mức Hausdorff gán một kích thước bằng cách bao phủ một tập với các mảnh có đường kính nhỏ tùy tiện. Cho phép các lớp phủ hữu hạn và vô hạn bằng các bộ khác rỗng. Gia đình trống rỗng sẽ bao phủ tập rỗng rỗng. Đối với $$s\ge0$$ và $$\delta>0$$, đặt

$$
\mathcal H^s_\delta(A)
=\inf\left\{\sum_i (\operatorname{diam}U_i)^s:
 A\subseteq\bigcup_i U_i,\quad
 \operatorname{diam}U_i<\delta\text{ for all }i\right\}.
$$

Sử dụng $$\inf\varnothing=+\infty$$, và cho $$s=0$$ đếm mỗi thành viên khác rỗng là có chi phí $$1$$, bao gồm cả đơn. Các **Đường pháp Hausdorff** ở kích thước $$s$$ và **Kích thước Hausdorff** là

$$
\mathcal H^s(A)=\lim_{\delta\downarrow0}\mathcal H^s_\delta(A),\qquad
\dim_H A=\inf\{s\ge0:\mathcal H^s(A)=0\}.
$$

Một số quy ước nhân $$\mathcal H^s$$ bằng một liên tục tích cực tùy thuộc vào $$s$$. Điều này thay đổi các giá trị số của các biện pháp và bảo vệ chiều kích.

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$0<\delta<\eta$$, mỗi bảo hiểm $$\delta$$ được chấp nhận cũng là một bảo hiểm $$\eta$$ được chấp nhận. Do đó $$\mathcal H^s_\eta(A)\le\mathcal H^s_\delta(A)$$. Khi $$\delta$$ giảm xuống không giá trị tăng lên, do đó giới hạn tồn tại ở $$[0,\infty]$$ và bằng với tối đa của họ trên $$\delta>0$$.

Bức phủ trống cho thấy $$\mathcal H^s(\varnothing)=0$$. Nếu $$A\subseteq B$$, mỗi trang bìa của $$B$$ bao gồm $$A$$, thì lấy infima và sau đó suprema sẽ đưa ra $$\mathcal H^s(A)\le\mathcal H^s(B)$$. Đối với tính năng phụ gia đáng kể, đủ để xem xét $$\sum_j\mathcal H^s(A_j)<\infty$$. Xây dựng $$\delta,\varepsilon>0$$. Đối với mỗi $$j\ge1$$, chọn một trang bìa $$\delta$$ của $$A_j$$ với chi phí tối đa là $$\mathcal H^s_\delta(A_j)+\varepsilon 2^{-j}$$. Những bảo hiểm như vậy tồn tại theo định nghĩa của giới hạn, kể từ $$\mathcal H^s_\delta(A_j)\le\mathcal H^s(A_j)<\infty$$. Họ họ kết hợp đếm được, bao gồm $$\bigcup_j A_j$$, và có chi phí tối đa là $$\sum_j\mathcal H^s(A_j)+\varepsilon$$. Đường giới hạn là độc lập với $$\delta$$. Việc đưa mức tối cao của nó lên trên $$\delta$$ và để cho $$\varepsilon\downarrow0$$ cung cấp sự phụ gia đáng kể. Cùng nhau đây là các định nghĩa của một thước đo bên ngoài.

Ngoài ra còn có tính phụ gia cho các bộ tách biệt tích cực. Giả sử $$A,B$$ khác rỗng và $$\rho=\inf_{x\in A,y\in B}d(x,y)>0$$. Bất kỳ trang bị nào của $$A\cup B$$ bằng các bộ đường kính dưới $$\delta<\rho$$ được chia thành các thành viên họp $$A$$, các thành viên họp $$B$$, và có thể là các thành viên không gặp. Không có thành viên nào gặp cả hai. Hai gia đình đầu tiên bao gồm $$A$$ và $$B$$ riêng biệt, do đó tổng chi phí là ít nhất $$\mathcal H^s_\delta(A)+\mathcal H^s_\delta(B)$$. Lấy số infimum rồi giới hạn $$\delta\downarrow0$$ chứng minh ranh giới dưới là $$\mathcal H^s(A\cup B)\ge\mathcal H^s(A)+\mathcal H^s(B)$$. Subadditivity cung cấp đường ngược.

</details>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$0\le s<t$$, mỗi bảo hiểm được chấp nhận đáp ứng

$$
\sum_i(\operatorname{diam}U_i)^t
\le \delta^{t-s}\sum_i(\operatorname{diam}U_i)^s.
$$

Điều này theo sau cho mỗi cuộc gọi từ $$\operatorname{diam}U_i<\delta$$, bao gồm các thành viên đường kính bằng không bởi công ước được nêu. Tiêu chuẩn infima cho ra $$\mathcal H_\delta^t(A)\le\delta^{t-s}\mathcal H_\delta^s(A)$$. Nếu $$\mathcal H^s(A)<\infty$$, thì bên phải bị chặn bởi $$\delta^{t-s}\mathcal H^s(A)\to0$$. Do đó, $$\mathcal H^t(A)=0$$. Nếu $$t>\dim_H A$$, có một $$s<t$$ với $$\mathcal H^s(A)=0$$ theo định nghĩa của infimum, do đó $$\mathcal H^t(A)=0$$. Nếu $$s<\dim_H A$$ và $$\mathcal H^s(A)<\infty$$, chọn $$t$$ nghiêm ngặt giữa $$s$$ và $$\dim_H A$$. ước tính cho $$\mathcal H^t(A)=0$$, mâu thuẫn với $$t<\dim_H A$$. Do đó, $$\mathcal H^s(A)=+\infty$$ dưới ngưỡng.

Đối với $$s=0$$ và bất kỳ $$m$$ các điểm khác nhau của $$A$$, chọn $$\delta>0$$ tối đa là khoảng cách tích cực nhỏ nhất giữa chúng, hoặc bất kỳ $$\delta>0$$ Nếu $$m=1$$. Mỗi thành viên bảo hiểm có thể chứa tối đa một điểm được chọn, vì vậy bảo hiểm của nó phải có ít nhất $$m$$ thành viên và chi phí là ít nhất $$m$$. Đối với $$A$$ hữu hạn, một tấm bìa bằng các đơn vị của nó cung cấp chi phí chính xác là $$\lvert A\rvert$$, và giới hạn dưới cho $$\mathcal H^0(A)=\lvert A\rvert$$. Đối với vô hạn $$A$$, ranh giới dưới là giữ cho mỗi kết thúc $$m$$, đưa ra $$+\infty$$. Đặc biệt, một điểm duy nhất có chiều kích không vì lớp phủ đơn của nó có chi phí không cho mỗi $$s>0$$.

</details>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hãy viết $$\mu=\mathcal H^s$$. Theo tiêu chí Carathéodory, một bộ $$F$$ có thể đo được nếu $$\mu(A)=\mu(A\cap F)+\mu(A\setminus F)$$ cho mỗi $$A\subseteq E$$. Ta xác minh điều này cho mỗi $$F$$ đóng. Các trường hợp $$F=\varnothing$$ và $$F=E$$ tiếp theo ngay lập tức, và ta có thể giả định $$\mu(A)<\infty$$ bởi vì sự phụ gia buộc phía bên phải là vô hạn bất cứ khi nào $$\mu(A)=\infty$$.

Định nghĩa $$h(x)=\inf_{z\in F}d(x,z)$$. Đối với mỗi $$z\in F$$, $$d(x,z)\le d(x,y)+d(y,z)$$, nên lấy infimum sẽ là $$h(x)\le d(x,y)+h(y)$$. Chuyển đổi $$x,y$$ mang lại $$\lvert h(x)-h(y)\rvert\le d(x,y)$$. Giá trị của $$h$$ là không trên $$F$$. Ở bất kỳ điểm nào bên ngoài bộ $$F$$ đóng có một hình cầu bán kính $$r>0$$ tách khỏi $$F$$, cho ra $$h(x)\ge r>0$$.

Hãy để $$A_n=A\cap\{h\ge1/n\}$$ và $$S_n=A\cap\{1/(n+1)\le h<1/n\}$$ cho $$n\ge1$$. Vì $$A_n$$ được tách biệt với $$A\cap F$$ bằng khoảng cách ít nhất là $$1/n$$, tính đơn vị và độ gia tăng đối với các bộ tách biệt tích cực sẽ là $$\mu(A)\ge\mu(A\cap F)+\mu(A_n)$$. Nếu $$m\ge n+2$$, các giá trị $$h$$ trên $$S_n$$ và $$S_m$$ khác nhau ít nhất $$1/(n+1)-1/(n+2)>0$$, do đó các tập hợp này được tách ra tích cực. Mỗi bộ sưu tập hữu hạn của các vỏ được lập chỉ số bằng nhau có tổng số đo tối đa là $$\mu(A)$$ bằng sự phụ gia và đơn vị phân biệt lặp đi lặp lại. Điều này cũng đúng với các vỏ có chỉ số kỳ lạ. Do đó, $$\sum_n\mu(S_n)\le2\mu(A)<\infty$$.

Giờ là $$A\setminus F=A_n\cup\bigcup_{j\ge n}S_j$$. Subadditivity là $$\mu(A\setminus F)\le\mu(A_n)+\sum_{j\ge n}\mu(S_j)$$. Chân ngòi có xu hướng đến không, trong khi $$A_n\subseteq A\setminus F$$ cho đường ngược $$\mu(A_n)\le\mu(A\setminus F)$$. Do đó là $$\mu(A_n)\to\mu(A\setminus F)$$. Việc vượt qua giới hạn ở $$\mu(A)\ge\mu(A\cap F)+\mu(A_n)$$ chứng minh ranh giới dưới trong tiêu chí. Subadditivity chứng minh giới hạn trên. Theo định lý độ đo ngoài của Carathéodory, các bộ đo tạo thành một đại số sigma và hạn chế $$\mu$$ đối với chúng là một thước đo. Vì hệ số sigma này chứa tất cả các tập hợp đóng và do đó tất cả các tập hợp mở, nó chứa hệ số sigma Borel.

</details> -->

<!-- ## Ví dụ và cấu trúc

### Nhân mêtric với một hệ số, cộng và cắt ngọn các mêtric

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cho $$d,e$$ là số liệu trên $$E$$ và $$c>0$$. Hàm $$cd$$ là không âm và đối xứng, và $$cd(x,y)=0$$ chính xác khi $$d(x,y)=0$$. Bội số bất đẳng thức tam giác cho $$d$$ bằng $$c$$ chứng minh nó cho $$cd$$. Tôpô là giống nhau bởi vì $$B_{cd}(x,r)=B_d(x,r/c)$$.

Tổng $$d+e$$ là không âm và đối xứng. Giá trị của nó là không chính xác khi cả hai tổng số không âm đều là không, tương đương với $$x=y$$. Thêm hai bất đẳng thức tam giác cho

$$
(d+e)(x,z)\le(d+e)(x,y)+(d+e)(y,z).
$$

Khoảng cách cắt ngắn $$\rho(x,y)=\min\{1,d(x,y)\}$$ giữ lại không âm tính, đối xứng và tập có độ đo không của $$d$$. Đối với $$a,b\ge0$$, sự bất đẳng thức là $$\min(1,a+b)\le\min(1,a)+\min(1,b)$$. Nếu $$a$$ hoặc $$b$$ là ít nhất $$1$$, thì bên phải là ít nhất $$1$$, và nếu cả hai đều nhỏ hơn $$1$$, thì bên phải là $$a+b$$. Đưa ra với $$a=d(x,y)$$ và $$b=d(y,z)$$ sau khi sử dụng bất đẳng thức tam giác cho $$d$$ để kết nối $$\rho(x,z)$$ bằng $$\min(1,a+b)$$. Điều này chứng minh sự bất đẳng thức tam giác cho $$\rho$$. Đối với các bán kính $$0<r\le1$$, các hình cầu cho $$\rho$$ và $$d$$ đồng ý, do đó mỗi tôpô có cùng một cơ sở của các hình cầu nhỏ.

</details>

### Mêtric sinh bởi chuẩn

Một **chuẩn** $$\lVert \cdot\rVert$$ trên không gian vectơ gán một số thực không âm cho mỗi vectơ, biến mất chính xác ở mức không, thỏa mãn $$\lVert a x\rVert=\lvert a\rvert\lVert x\rVert$$, và tuân thủ $$\lVert x+y\rVert\le\lVert x\rVert+\lVert y\rVert$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các chỉ số được tạo ra bởi các chuẩn và các chuẩn p)</p>

Một chuẩn xác định một métric bằng $$d(x,y)=\lVert x-y\rVert$$. Đối với $$\mathbb R^n$$, các tiêu chuẩn sau đây là cho $$1\le p<\infty$$ và cho $$p=\infty$$, tương ứng.

$$
\lVert x\rVert_p=\left(\sum_{i=1}^{n}\lvert x_i\rvert^p\right)^{1/p},
\qquad
\lVert x\rVert_\infty=\max_{1\le i\le n}\lvert x_i\rvert.
$$

Khoảng cách được tạo ra là $$d_p(x,y)=\lVert x-y\rVert_p$$. Vụ $$p=2$$ là khoảng cách Euclidean.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tỷ lệ là không âm, và $$\lVert x-y\rVert=0$$ chính xác khi $$x-y=0$$. Sự đồng nhất với scalar $$-1$$ mang lại $$\lVert x-y\rVert=\lVert y-x\rVert$$. Cuối cùng, viết $$x-z=(x-y)+(y-z)$$ và áp dụng tiêu chuẩn bất đẳng thức tam giác. Đây là các định nghĩa metric.

Đối với mỗi công thức được hiển thị, không âm tính và đồng nhất theo sau từ các giá trị tuyệt đối, và tổng hoặc tối đa biến mất chính xác khi mọi điều phối là không. Đối với $$p=1$$, tổng $$\lvert x_i+y_i\rvert\le\lvert x_i\rvert+\lvert y_i\rvert$$ trên $$i$$. Đối với $$p=\infty$$, buộc mỗi $$\lvert x_i+y_i\rvert$$ bằng $$\lVert x\rVert_\infty+\lVert y\rVert_\infty$$ và lấy tối đa.

Đối với $$1<p<\infty$$, lấy $$q=p/(p-1)$$, vì vậy $$1/p+1/q=1$$. Đầu tiên ta thiết lập sự bất đẳng thức Hölder với tổng hữu hạn. Đối với $$u,v\ge0$$, $$uv\le u^p/p+v^q/q$$. Đối với $$v>0$$ cố định, dẫn xuất của $$u^p/p-uv$$ là $$u^{p-1}-v$$, thay đổi từ âm xuống dương tính ở $$u=v^{1/(p-1)}$$. Thay thế cho máy giảm thiểu đó là tối thiểu $$-v^q/q$$. Đối với $$v=0$$, sự bất đẳng thức được giữ bởi không âm tính. Nếu $$\lVert a\rVert_p$$ và $$\lVert b\rVert_q$$ không phải là 0, áp dụng sự bất đẳng thức quy mô cho $$u=\lvert a_i\rvert/\lVert a\rVert_p$$ và $$v=\lvert b_i\rvert/\lVert b\rVert_q$$ và tổng. Bên phải tổng cộng là $$1/p+1/q=1$$. Bội nhân bằng cả hai tên gọi cho ra $$\sum_i \lvert a_i b_i\rvert\le\lVert a\rVert_p\lVert b\rVert_q$$. Nếu bất kỳ tên gọi nào là không, vectơ của nó là không và sự bất đẳng thức giữ nguyên với bình đẳng.

Hãy viết $$z=x+y$$. Nếu $$z=0$$, sự bất đẳng thức tam giác vẫn còn. Nếu không,

$$
\begin{aligned}
\lVert z\rVert_p^p
&=\sum_i \lvert z_i\rvert\,\lvert z_i\rvert^{p-1}\\
&\le\sum_i (\lvert x_i\rvert+\lvert y_i\rvert)\lvert z_i\rvert^{p-1}\\
&\le(\lVert x\rVert_p+\lVert y\rVert_p)
       \left(\sum_i \lvert z_i\rvert^{(p-1)q}\right)^{1/q}\\
&=(\lVert x\rVert_p+\lVert y\rVert_p)\lVert z\rVert_p^{p-1}.
\end{aligned}
$$

Sự bất đẳng thức thứ hai áp dụng Hölder riêng cho $$x$$ và $$y$$. Sự bình đẳng cuối cùng sử dụng $$(p-1)q=p$$ và $$p/q=p-1$$. Chia bằng $$\lVert z\rVert_p^{p-1}>0$$ chứng minh sự bất đẳng thức tam giác. Điều này hoàn thành việc xác minh chuẩn.

</details>

Các giới hạn $$\lVert x\rVert_\infty\le\lVert x\rVert_p\le n^{1/p}\lVert x\rVert_\infty$$ tiếp theo là giữ một thuật ngữ lớn nhất trong tổng cho giới hạn dưới và giới hạn mỗi thuật ngữ bằng $$\lVert x\rVert_\infty^p$$ cho giới hạn trên. Từ $$n^{1/p}\to1$$, giới hạn cho $$\lVert x\rVert_p\to\lVert x\rVert_\infty$$ là $$p\to\infty$$. Việc áp dụng chúng cho sự khác biệt cũng cho thấy rằng tất cả các số liệu này tạo ra cùng một tôpô theo tiêu chí so sánh định lượng.

### Hàm bị chặn và chuẩn supremum

Hãy để $$X\ne\varnothing$$ và $$\mathcal B(X)$$ là không gian vectơ của các hàm giá trị thực bị chặn trên $$X$$, với việc cộng và nhân hóa quy mô được xác định theo hướng điểm. Điểm số tối cao của nó là

$$
d_\infty(f,g)=\sup_{x\in X}\lvert f(x)-g(x)\rvert.
$$

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự giới hạn làm cho $$\lVert f\rVert_\infty=\sup_x\lvert f(x)\rvert$$ hữu hạn. Nó không âm và bằng với 0 chính xác khi mỗi $$f(x)$$ là 0. Sự đồng nhất quy mô tiếp theo là lấy vĩnh viễn $$\lvert a\rvert$$ bên ngoài tối cao cho $$a\ne0$$, và cho $$a=0$$ cả hai mặt biến mất. Điểm $$\lvert f(x)+g(x)\rvert\le\lVert f\rVert_\infty+\lVert g\rVert_\infty$$ cho mỗi $$x$$ chứng minh sự bất đẳng thức tam giác chuẩn sau khi lấy tối cao. Do đó, chuẩn dẫn đến số liệu được hiển thị.

Nếu $$(f_n)$$ là Cauchy cho phép đo này, thì tại mỗi $$x\in X$$, $$\lvert f_m(x)-f_n(x)\rvert\le d_\infty(f_m,f_n)$$ làm cho $$(f_n(x))$$ là một chuỗi Cauchy thực sự. Sử dụng tính đầy đủ của $$\mathbb R$$ để xác định $$f(x)=\lim_n f_n(x)$$. Với $$\varepsilon>0$$, chọn $$N$$ với $$d_\infty(f_m,f_n)<\varepsilon/2$$ cho tất cả $$m,n\ge N$$. Đặt $$n\ge N$$, áp dụng đường dây này cho mỗi $$x$$, và để $$m\to\infty$$. Điều này cho $$\lvert f(x)-f_n(x)\rvert\le\varepsilon/2$$ cho tất cả $$x$$. Với $$\varepsilon=1$$ và $$n=N$$ theo đó $$\lvert f(x)\rvert\le\lVert f_N\rVert_\infty+1/2$$, do đó $$f$$ bị chặn. Đối với $$\varepsilon$$ tùy ý cùng một giới hạn đưa ra $$d_\infty(f_n,f)\le\varepsilon/2<\varepsilon$$ cho mỗi $$n\ge N$$. Do đó, chuỗi hội tụ trong $$\mathcal B(X)$$. Dự báo cũng giải thích sự hội tụ đồng nhất: cùng một chỉ số hoạt động cho mỗi $$x$$.

</details>

### Tích hữu hạn

Cho $$(E_i,d_i)$$ là không gian métric cho $$1\le i\le n$$. Trên $$E_1\times\cdots\times E_n$$, sử dụng một chuẩn $$N$$ trên $$\mathbb R^n$$ là đơn điệu trên không âm orthant. Điều này có nghĩa là $$N(a)\le N(b)$$ bất cứ khi nào $$0\le a_i\le b_i$$ cho tất cả $$i$$. Các chuẩn $$p$$ trên đáp ứng tính chất này bằng cách so sánh tổng hoặc tối đa. Định nghĩa

$$
D(x,y)=N\bigl(d_1(x_1,y_1),\ldots,d_n(x_n,y_n)\bigr).
$$

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Không tiêu cực là kết quả của quy tắc. Một chuẩn số không buộc mọi khoảng cách phối hợp phải là không, tương đương với sự bình đẳng của các điểm sản phẩm. Sự đối xứng theo sau từ sự đối xứng trong mỗi tọa độ. Đối với sự bất đẳng thức tam giác hãy cho $$a_i=d_i(x_i,y_i)$$, $$b_i=d_i(y_i,z_i)$$ và $$c_i=d_i(x_i,z_i)$$. Ta có $$0\le c_i\le a_i+b_i$$ cho mỗi $$i$$. Monotonicity đưa ra $$N(c)\le N(a+b)$$, và sự bất đẳng thức tam giác chuẩn cho ra $$N(a+b)\le N(a)+N(b)$$. Cùng nhau, đây là những gì cần thiết.

Để xem điều gì có thể sai với một chuẩn chung, hãy lấy $$N(a,b)=\lvert a-b\rvert+\tfrac12\lvert b\rvert$$. Đây là một chuẩn vì nó là chuẩn tổng của biến đổi tuyến tính đảo ngược $$(a,b)\mapsto(a-b,b/2)$$. Trên $$\mathbb R\times\mathbb R$$ với các khoảng cách phối hợp thông thường, chọn $$x=(0,0)$$, $$y=(1,1)$$ và $$z=(2,0)$$. Hai chân mỗi cung cấp các đường phối hợp $$(1,1)$$ và do đó $$D(x,y)=D(y,z)=1/2$$. Khoảng cách trực tiếp là $$D(x,z)=N(2,0)=2$$, vì vậy sự bất đẳng thức tam giác thất bại.

</details>

Đối với số liệu tối đa, $$B_D(x,r)=\prod_i B_{d_i}(x_i,r)$$, bởi vì số tối đa là ít hơn $$r$$ chính xác khi mỗi khoảng cách phối hợp là ít hơn $$r$$. Ngược lại, một sản phẩm của các hình cầu phối hợp khác nhau tập trung ở $$x_i$$ chứa hình cầu métric tối đa với bán kính bằng với tối thiểu số bán kính hữu hạn của chúng. Những sự kiện này cho ra tôpô sản phẩm hữu hạn thông thường, cơ sở của nó bao gồm các sản phẩm của các tập hợp mở trong các yếu tố.

### Khoảng cách trên đồ thị và mêtric rời rạc

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trên đỉnh của biểu đồ không hướng kết nối, định nghĩa $$d(x,y)$$ là chiều dài tối thiểu của một bước đi kết hợp với $$x$$ và $$y$$, nơi chiều dài là số cạnh. Kết nối cung cấp ít nhất một bước đi hữu hạn, và một bộ khác rỗng của số nguyên tích không âm có yếu tố ít nhất. Một bước đi dài bằng không bắt đầu và kết thúc ở cùng một đỉnh. Do đó $$d(x,y)=0$$ chính xác khi $$x=y$$. Trở lại một bước đi cho ra một bước đi cùng chiều dài theo hướng ngược lại, do đó hai tối thiểu là bằng nhau. Đối với sự bất đẳng thức tam giác, kết nối một bước đi ngắn nhất từ $$x$$ đến $$y$$ và một bước đi ngắn nhất từ $$y$$ đến $$z$$. Nó có chiều dài $$d(x,y)+d(y,z)$$, vì vậy chiều dài tối thiểu từ $$x$$ đến $$z$$ không lớn hơn.

</details>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**metric phân biệt** trên $$E$$ là $$d(x,y)=0$$ khi $$x=y$$ và $$d(x,y)=1$$ khác. Nó là khoảng cách biểu đồ của biểu đồ hoàn chỉnh, trong đó mỗi cặp đỉnh khác nhau là lân cận. Thường, đối xứng và điều kiện cho khoảng cách không theo sau từ sự bình đẳng của các điểm. Nếu $$x=z$$, sự bất đẳng thức tam giác được giữ bởi không âm tính. Nếu $$x\ne z$$ có ít nhất một trong số $$x\ne y$$ hoặc $$y\ne z$$ giữ, thì $$d(x,y)+d(y,z)\ge1=d(x,z)$$.

Nói chung hơn, giả sử một số liệu chỉ số đáp ứng $$d(x,y)\ge c>0$$ cho tất cả các $$x,y$$ khác nhau. Sau đó là $$B(x,c)=\{x\}$$ bởi vì sự bất đẳng thức xác định một hình cầu mở là nghiêm ngặt. Mỗi đơn vị là mở, và mỗi tập con là một hợp của các đơn vị và do đó mở. Sự bổ sung của nó cũng mở, vì vậy mỗi tập con cũng đóng. Đây là **tôpô phân biệt**. Đặc biệt, trên một không gian mẫu đếm được với métrics phân định mỗi tập con là Borel đo được bởi vì các Borel sigma-đại số chứa tất cả các tập mở. -->

<!-- </details> -->

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
