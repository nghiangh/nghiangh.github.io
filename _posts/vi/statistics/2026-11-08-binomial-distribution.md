---
title: "Phân phối nhị thức"
slug: binomial-distribution
topics: [statistics]
order: 25
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Phân phối nhị thức mô tả số lần thành công trong một số cố định [phép thử Bernoulli]{{ '/vi/writing/statistics/bernoulli-distribution/' | relative_url }}. Các phép thử độc lập và có cùng xác suất thành công $$p$$. Khi xét dãy có thứ tự, ta chỉ rõ những lần thử nào thành công. Khi chỉ xét số đếm, ta gộp mọi dãy có cùng số lần thành công.

Trong toàn bài, đặt $$q=1-p$$. Trước hết, ta suy ra hàm khối xác suất, rồi biểu diễn số đếm dưới dạng tổng các biến Bernoulli để tính mômen, thiết lập các hệ thức phân phối và xây dựng phép xấp xỉ.

## Định nghĩa và hàm khối xác suất {#definition-and-probability-mass-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối nhị thức)</p>

Cho $$X_1,\ldots,X_n$$ là các biến $$\operatorname{Bernoulli}(p)$$ độc lập. Tổng $$S_n=\sum_{j=1}^n X_j$$ có phân phối nhị thức với số phép thử $$n$$ và xác suất thành công $$p$$, ký hiệu $$S_n\sim\operatorname{Bin}(n,p)$$. Quy ước tổng rỗng là $$S_0=0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm khối xác suất của phân phối nhị thức)</p>

Đối với $$n\ge1$$, $$0<p<1$$ và $$k=0,\ldots,n$$,

$$
f_n(k)=\mathbb P(S_n=k)=\binom nk p^kq^{n-k}.
$$

khối lượng là không bên ngoài $$\{0,1,\ldots,n\}$$. Nếu $$p=0$$ thì $$S_n=0$$ hầu chắc chắn, và nếu $$p=1$$ thì $$S_n=n$$ hầu chắc chắn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định một tập gồm $$k$$ vị trí thành công. Do tính độc lập, xác suất để thành công đúng tại các vị trí đó là $$p^kq^{n-k}$$. Có $$\binom nk$$ cách chọn tập vị trí, và các biến cố tương ứng đôi một rời nhau. Cộng xác suất của các biến cố cho công thức trên. Theo định lý nhị thức, $$\sum_{k=0}^n f_n(k)=(p+q)^n=1$$.

</details>

**Ví dụ.** Nếu mười mục độc lập mỗi kiểm tra thất bại với xác suất $$0.2$$, số lượng thất bại có luật $$\operatorname{Bin}(10,0.2)$$. Tương lai của chính xác hai thất bại là $$\binom{10}{2}(0.2)^2(0.8)^8\approx0.302$$. Tỷ lệ khả năng ít nhất một sự cố là $$1-(0.8)^{10}\approx0.893$$, được lấy bằng cách loại bỏ sự kiện không có sự cố.

Đối với $$0\le x<n$$, CDF là

$$
F_n(x)=\mathbb P(S_n\le x)=\sum_{k=0}^{\lfloor x\rfloor}\binom nk p^kq^{n-k}.
$$

Nó là 0 cho $$x<0$$ và 1 cho $$x\ge n$$. Đối với số nguyên $$0\le a\le b\le n$$, xác suất khoảng thời gian bao gồm đáp ứng $$\mathbb P(a\le S_n\le b)=F_n(b)-F_n(a-1)$$. Tương tự, $$\mathbb P(S_n\ge k)=1-F_n(k-1)$$. Phân vị của thứ tự $$u\in(0,1)$$ là số nguyên nhất $$k$$ với $$F_n(k)\ge u$$.

<!-- Đối với một số nguyên $$0\le k<n$$, CDF cũng là khả năng biến $$\operatorname{Beta}(n-k,k+1)$$ tối đa là $$1-p$$. Trong hình thức toàn diện,

$$
F_n(k)=\frac{n!}{(n-k-1)!\,k!}
\int_0^{1-p}t^{n-k-1}(1-t)^k\,dt.
$$

<details class="math-proof" markdown="block">
<summary>Chứng minh đẳng thức beta</summary>

Đúng thời gian coi số tiền hữu hạn $$F_n(k)$$ là hàm của $$p$$. Việc phân biệt các thuật ngữ của nó và sử dụng $$j\binom nj=n\binom{n-1}{j-1}$$ và $$(n-j)\binom nj=n\binom{n-1}{j}$$ cho

$$
\begin{aligned}
\frac{d}{dp}F_n(k)
&=n\sum_{j=1}^k\binom{n-1}{j-1}p^{j-1}(1-p)^{n-j}\\
&\quad-n\sum_{j=0}^k\binom{n-1}{j}p^j(1-p)^{n-1-j}\\
&=-n\binom{n-1}{k}p^k(1-p)^{n-k-1}.
\end{aligned}
$$

Số tiền đầu tiên hủy bỏ tất cả trừ thời hạn cuối cùng của thứ hai. Vì $$F_n(k)=0$$ ở $$p=1$$ khi $$k<n$$, tích hợp dẫn xuất âm từ $$p$$ đến $$1$$ và thay thế $$t=1-u$$, nơi $$u$$ là biến tích hợp. Tỷ lệ $$n\binom{n-1}{k}$$ là định lượng chuẩn hóa beta ngược.

</details> -->

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mốt của phân phối nhị thức)</p>

Đối với $$n\ge1$$ và $$0<p<1$$, đặt $$m=(n+1)p$$. Nếu $$m$$ không phải là một số nguyên, có một chế độ độc đáo ở $$\lfloor m\rfloor$$. Nếu $$m$$ là một số nguyên, hai chế độ là $$m-1$$ và $$m$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$1\le k\le n$$, so sánh khối lượng lân cận:

$$
\frac{f_n(k)}{f_n(k-1)}
=\frac{n-k+1}{k}\frac pq.
$$

Tỷ lệ này lớn hơn một khi $$(n-k+1)p>kq$$, đơn giản hóa thành $$k<(n+1)p$$. Nó bằng với một ở $$k=(n+1)p$$ và là ít hơn một sau đó. Do đó, khối lượng tăng lên đến chế độ được nêu hoặc cặp chế độ liên kết.

</details>

## Mômen và các hàm sinh {#moments-and-generating-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kỳ vọng, phương sai và các phép biến đổi)</p>

Đối với $$S_n\sim\operatorname{Bin}(n,p)$$,

$$
\mathbb E[S_n]=np,\qquad \operatorname{Var}(S_n)=npq.
$$

PGF, MGF và hàm đặc trưng là

$$
G_{S_n}(z)=(q+pz)^n,\qquad
M_{S_n}(t)=(q+pe^t)^n,\qquad
\varphi_{S_n}(t)=(q+pe^{it})^n.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tỷ lệ trung bình là tổng của phương tiện Bernoulli. Sự độc lập làm cho mọi sự khác biệt chéo biến mất, vì vậy sự khác biệt là tổng số các sự khác biệt Bernoulli. Để có được PGF, viết $$z^{S_n}=\prod_{j=1}^n z^{X_j}$$ và tính toán kỳ vọng thành $$n$$ bản $$q+pz$$. Thay thế $$z=e^t$$ hoặc $$z=e^{it}$$ tạo ra hai biến đổi còn lại.

</details>

### Mômen giai thừa và hình dạng phân phối {#factorial-moments-and-distribution-shape}

Hãy viết $$(s)_r=s(s-1)\cdots(s-r+1)$$ cho yếu tố giảm, với $$(s)_0=1$$. Việc phân biệt PGF $$r$$ lần ở $$z=1$$ sẽ cho ra

$$
\mathbb E[(S_n)_r]=(n)_r p^r\qquad(0\le r\le n).
$$

Đối với $$r>n$$, cả phái sinh và khoảnh khắc thực tế đều là không. Kể từ $$S_n^2=(S_n)_2+S_n$$, điều này cung cấp một dẫn xuất thứ hai của sự khác biệt:

$$
\mathbb E[S_n^2]-(\mathbb E[S_n])^2
=n(n-1)p^2+np-n^2p^2=npq.
$$

Đối với $$n\ge1$$ và $$0<p<1$$, độ lệch là $$(1-2p)/\sqrt{npq}$$ và độ nhọn vượt mức là $$(1-6pq)/(npq)$$. Các thước hình dạng này không được xác định khi sự khác biệt là không.

<details class="math-proof" markdown="block">
<summary>Suy ra từ logarit của hàm sinh mômen</summary>

Đối với một thử nghiệm, đặt $$K(t)=\log(q+pe^t)$$ và $$v(t)=pe^t/(q+pe^t)$$. Sau đó là $$K'=v$$ và $$v'=v(1-v)$$. Sự phân biệt liên tục cho ra

$$
\begin{aligned}
K''&=v(1-v),\\
K'''&=v(1-v)(1-2v),\\
K^{(4)}&=v(1-v)\bigl(1-6v(1-v)\bigr).
\end{aligned}
$$

Vì $$v(0)=p$$ và log MGF của $$S_n$$ là $$nK(t)$$, bộ tích tụ thứ ba và thứ tư của nó là $$npq(1-2p)$$ và $$npq(1-6pq)$$. Chia chúng bằng $$(npq)^{3/2}$$ và $$(npq)^2$$, tương ứng, để có được sự ngơ và độ nhọn vượt mức. Điểm tích tụ thứ tư là khoảnh khắc trung tâm thứ tư trừ ba lần sự biến đổi bình phương, vì vậy việc tăng kurtosis là curtosis bình thường trừ ba.

</details>

### Công thức truy hồi cho mômen thô {#a-recursion-for-raw-moments}

Đối với số nguyên $$n,r\ge1$$, một cách thứ hai để tính toán các khoảnh khắc thô là

$$
\mathbb E[S_n^r]=np\,\mathbb E[(1+S_{n-1})^{r-1}].
$$

Thật vậy, mở rộng một nhân tố của $$S_n$$ thành $$\sum_{j=1}^n X_j$$ và sử dụng đối xứng để có được $$\mathbb E[S_n^r]=n\mathbb E[X_n S_n^{r-1}]$$. Khi $$X_n=0$$, sản phẩm biến mất. Khi $$X_n=1$$, ta có $$S_n=1+S_{n-1}$$. Sự độc lập của $$X_n$$ và $$S_{n-1}$$ mang lại sự tái phát, bắt đầu từ $$\mathbb E[S_n^0]=1$$ và $$\mathbb E[S_0^r]=0$$ cho $$r\ge1$$. Ví dụ, cài đặt $$r=3$$ cho ra giây nguyên liệu thứ ba từ hai giây đầu tiên của $$S_{n-1}$$:

$$
\begin{aligned}
\mathbb E[S_n^3]
&=np\bigl(1+2\mathbb E[S_{n-1}]+\mathbb E[S_{n-1}^2]\bigr)\\
&=np+3n(n-1)p^2+n(n-1)(n-2)p^3.
\end{aligned}
$$

## Biến bù, tổng độc lập và số gia {#complement-independent-sums-and-increments}

Các lỗi đếm cho $$n-S_n\sim\operatorname{Bin}(n,q)$$, bởi vì mỗi $$1-X_j$$ là một biến Bernoulli độc lập với tham số $$q$$. Khi $$p=1/2$$ thì căn tính này tạo ra đối xứng khoảng $$n/2$$.

Nếu $$U\sim\operatorname{Bin}(m,p)$$ và $$V\sim\operatorname{Bin}(n,p)$$ là độc lập, PGF của chúng nhân lên $$(q+pz)^{m+n}$$. Đây là PGF của $$\operatorname{Bin}(m+n,p)$$. Một $$p$$ chung là điều cho phép các yếu tố kết hợp thành một lực duy nhất của cùng một đa nguyên tuyến tính.

Đối với một chuỗi Bernoulli vô hạn, số $$S_n$$ tạo thành một quá trình tổng phần. Đối với số nguyên $$0\le m<n$$,

$$
S_n-S_m=\sum_{j=m+1}^{n}X_j\sim\operatorname{Bin}(n-m,p).
$$

Số lượng trên các khối thử nghiệm rời nhau là độc lập vì chúng phụ thuộc vào các nhóm chỉ số độc lập khác nhau. Các con số tích lũy chia sẻ thử nghiệm, và $$\operatorname{Cov}(S_m,S_n)=mpq$$, bằng cách viết $$S_n=S_m+(S_n-S_m)$$ và sử dụng độc lập của hai thuật ngữ.

### Xác suất đồng thời của các số đếm tích lũy {#joint-probabilities-of-cumulative-counts}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối đồng thời tại nhiều mốc số phép thử)</p>

Để $$0=n_0<n_1<\cdots<n_r$$ và $$s_0=0$$. Đối với số nguyên $$s_1,\ldots,s_r$$ với $$0\le s_j-s_{j-1}\le n_j-n_{j-1}$$,

$$
\mathbb P(S_{n_1}=s_1,\ldots,S_{n_r}=s_r)
=p^{s_r}q^{n_r-s_r}
\prod_{j=1}^{r}\binom{n_j-n_{j-1}}{s_j-s_{j-1}}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự kiện ở bên trái chỉ ra chính xác $$s_j-s_{j-1}$$ thành công trong khối $$j$$. Bội số xác suất nhị phân cho các khối độc lập. Các nhân tố của $$p$$ cộng với $$s_r$$ và các nhân tố của $$q$$ cộng với $$n_r-s_r$$.

</details>

Ví dụ, sự kiện $$S_3=1,\ S_7=3$$ đòi hỏi một thành công trong thử nghiệm 1 – 3 và hai trong thử nghiệm 4 – 7. Có thể là $$\binom31\binom42p^3q^4$$.

### Lấy điều kiện theo tổng số lần thành công {#conditioning-on-the-total-number-of-successes}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Vị trí các lần thành công khi biết tổng số)</p>

Đối với $$0<p<1$$, tùy thuộc vào $$S_n=k$$, mỗi lựa chọn của $$k$$ vị trí thành công trong số $$n$$ cũng có khả năng tương tự. Nếu $$0\le m\le n$$, số lượng điều kiện trong các thử nghiệm đầu tiên $$m$$ là siêu hình học:

$$
\mathbb P(S_m=j\mid S_n=k)
=\frac{\binom m j\binom{n-m}{k-j}}{\binom nk}
=\frac{\binom k j\binom{n-k}{m-j}}{\binom n m}.
$$

khối lượng là không cho các giá trị không thể thực hiện được của $$j$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi chuỗi bit với $$k$$ có xác suất vô điều kiện $$p^kq^{n-k}$$. Chia số này bằng $$\mathbb P(S_n=k)=\binom nk p^kq^{n-k}$$ để có được khối lượng điều kiện $$1/\binom nk$$ tương tự cho mỗi chuỗi. Để có $$S_m=j$$, chọn $$j$$ vị trí thành công từ $$m$$ đầu tiên và còn lại $$k-j$$ từ $$n-m$$ cuối cùng. Điều này cho ra tỷ lệ đầu tiên. Việc mở rộng các hệ số sinh tố trong các yếu tố cung cấp tỷ lệ thứ hai, dạng siêu hình học thông thường.

</details>

Ví dụ, nếu có chính xác ba thành công trong tám thử nghiệm, khả năng bốn thử nghiệm đầu tiên chứa chính xác hai trong số đó là $$\binom42\binom41/\binom83=3/7$$. Giá trị $$p$$ bị hủy bỏ khi tổng số được đưa ra.

<!-- ## Lấy mẫu không hoàn lại

Giả sử một dân số hữu hạn kích thước $$M$$ chứa $$R$$ mục được đánh dấu. Một mẫu kích thước $$n$$ được vẽ một cách đồng nhất có hoàn lại tạo ra số lượng nhị phân với $$p=R/M$$. Đối với một mẫu được rút ra mà không hoàn lại, số $$H$$ có hàm khối lượng **siêu hình học**.

$$
\mathbb P(H=k)=\frac{\binom Rk\binom{M-R}{n-k}}{\binom Mn},
$$

Đối với số nguyên $$k$$ với $$0\le k\le R$$ và $$0\le n-k\le M-R$$. Bộ số chọn các mục được đánh dấu và không đánh dấu, và bộ chỉ số đếm tất cả các tập con kích thước-$$n$$.

Đối với $$M>1$$, hai mô hình cho cùng một trung bình $$np$$. Trong mô hình không hoàn lại, sự khác biệt là $$npq(M-n)/(M-1)$$. Thật vậy, các chỉ số của hai lần rút thăm khác nhau có xác suất thành công chung là $$R(R-1)/(M(M-1))$$, vì vậy sự tương đương của chúng là $$-pq/(M-1)$$. Thêm các điều khoản biến động biên $$n$$ và điều khoản biến động đồng $$n(n-1)$$ cho ra kết quả. Nếu $$n$$ được cố định và $$R/M\to p$$ là $$M\to\infty$$, luật siêu hình học hội tụ với $$\operatorname{Bin}(n,p)$$. Mỗi mô hình kết quả cố định sau đó có yếu tố thành công và thất bại có điều kiện có xu hướng đến $$p$$ và $$q$$, vì chỉ có một số lượng cuối cùng của các draw trước đó.

## Tỉ lệ mẫu và các phép xấp xỉ

Tỷ lệ mẫu $$\widehat p_n=S_n/n$$ lấy các giá trị $$0,1/n,\ldots,1$$, với $$\mathbb P(\widehat p_n=k/n)=f_n(k)$$. Nó có kỳ vọng $$p$$ và biến thể $$pq/n$$. Đặc biệt, xác suất mẫu hữu hạn chính xác của nó theo sau bằng cách viết lại các biến cố về số lượng. Ví dụ: $$\mathbb P(\widehat p_n\ge u)=\mathbb P(S_n\ge\lceil nu\rceil)$$. [Luật số lớn]({{ '/vi/writing/probability/law-of-large-numbers/' | relative_url }}) là $$\widehat p_n\to p$$ hầu chắc chắn.

### Ước lượng xác suất thành công

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính đủ và hợp lý cực đại)</p>

Đối với mẫu của IID Bernoulli kích thước $$n\ge1$$, số $$S_n$$ là đủ cho $$p$$. Nếu số lượng được quan sát là $$s$$, ước tính xác suất tối đa duy nhất trên $$0\le p\le1$$ là $$\widehat p=s/n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

1. Luật điều kiện của toàn bộ mẫu được đặt hàng cho $$S_n=s$$ là đồng nhất đối với các sắp xếp của $$s$$ thành công, như đã được hiển thị ở trên. Nó không phụ thuộc vào $$p$$, vì vậy số lượng là đủ. Khi $$p=0$$ hoặc $$p=1$$, mẫu có thể duy nhất là chuỗi liên tục tương ứng.
2. Tương lai có thể ghi lại một hồ sơ đã được sắp xếp là $$L(p)=p^s(1-p)^{n-s}$$. Nếu chỉ số được ghi lại, khả năng của nó bao gồm nhân $$\binom ns$$, là liên tục trong $$p$$. Đối với $$0<s<n$$, phân biệt khả năng log cho

   $$
   \ell'(p)=\frac{s}{p}-\frac{n-s}{1-p}=\frac{s-np}{p(1-p)},
   \qquad
   \ell''(p)=-\frac{s}{p^2}-\frac{n-s}{(1-p)^2}<0.
   $$

   Máy tối đa hóa độc đáo là $$p=s/n$$. Với $$s=0$$, khả năng $$(1-p)^n$$ được tối đa hóa ở 0 và với $$s=n$$, khả năng $$p^n$$ được tối đa hóa ở 1.

</details>

Bởi vì ước tính là không thiên vị, lỗi trung bình vuông của nó là $$pq/n$$ và lỗi trung bình vuông gốc của nó là $$\sqrt{pq/n}$$. Sự bất đẳng thức của Chebyshev cho một bảo đảm mẫu hữu hạn cho bất kỳ $$\varepsilon>0$$:

$$
\mathbb P(\lvert\widehat p_n-p\rvert\ge\varepsilon)
\le \frac{pq}{n\varepsilon^2}
\le \frac{1}{4n\varepsilon^2}.
$$

Đường thứ hai sử dụng $$pq\le 1/4$$ và giữ đồng nhất trong $$p$$. Ví dụ, $$n=500$$ làm cho điều này bị ràng buộc tối đa là $$0.05$$ cho lỗi $$0.1$$ hoặc hơn. Xem [Kỳ vọng]({{ '/vi/writing/probability/expectation/#probability-inequalities' | relative_url }}) cho Chebyshev và đường Hoeffding biểu thức.

Để biết xác suất thành công cố định và số phép thử lớn, xem [Xấp xỉ phân phối nhị thức bằng phân phối chuẩn]({{ '/vi/writing/statistics/normal-distribution/#normal-approximation-to-the-binomial' | relative_url }}) để sửa đổi liên tục và ví dụ được làm việc.

### Xấp xỉ Poisson khi xác suất thành công nhỏ

Đối với những thành công hiếm, hãy để $$p=p_n$$ thay đổi với $$n$$ để $$np_n\to\lambda>0$$. Đối với mỗi số nguyên cố định $$k\ge0$$,

$$
\begin{aligned}
\mathbb P(S_n=k)
&=\frac{(np_n)^k}{k!}
  \left(\prod_{j=0}^{k-1}\left(1-\frac jn\right)\right)
  (1-p_n)^{n-k}\\
&\longrightarrow e^{-\lambda}\frac{\lambda^k}{k!}.
\end{aligned}
$$

Sản phẩm hữu hạn có xu hướng là một, và $$(1-p_n)^{n-k}\to e^{-\lambda}$$ kể từ $$p_n\to0$$ và $$n\log(1-p_n)\to-\lambda$$. Các khối lượng giới hạn là $$\operatorname{Pois}(\lambda)$$, vì vậy các số lượng hội tụ trong phân phối với luật Poisson đó. Xem [Hội tụ của biến ngẫu nhiên]({{ '/vi/writing/probability/convergence-of-random-variables/#integer-valued-laws-and-the-poisson-limit' | relative_url }}).

**Một ví dụ đã được thực hiện.** Đối với một đếm các biến cố hiếm gặp với $$n=100$$ và $$p=0.03$$, xác suất chính xác của hai sự kiện là $$\binom{100}{2}(0.03)^2(0.97)^{98}\approx0.22515$$. Sử dụng luật Poisson với trung bình $$np=3$$ sẽ cho ra $$e^{-3}3^2/2!\approx0.22404$$.

## Ứng dụng và bài toán minh họa

### So sánh hai phép gieo xúc xắc của De Méré

So sánh khả năng quay ít nhất một sáu trong bốn cuộn của một cái đốm công bằng với khả năng quay ít nhất một đôi sáu trong 24 cuộn của hai cái đốm công bằng. Các xác suất thành công cho mỗi thử nghiệm là $$1/6$$ và $$1/36$$, tương ứng. Lấy bổ sung cho

$$
\begin{aligned}
\mathbb P(\text{at least one six in four rolls})
&=1-(5/6)^4\approx0.51775,\\
\mathbb P(\text{at least one double six in 24 rolls})
&=1-(35/36)^{24}\approx0.49140.
\end{aligned}
$$

Cả hai số thành công đều có kỳ vọng $$2/3$$. Cơ hội của họ ít nhất một thành công khác nhau bởi vì các xác suất thành công không khác nhau. Trong thí nghiệm thứ hai, một thử nghiệm bổ sung làm tăng xác suất lên $$1-(35/36)^{25}\approx0.50553$$.

### Độ tin cậy của hệ thống theo ngưỡng

Giả sử một hệ thống hoạt động nếu ít nhất $$r$$ trong số $$n$$ thành phần hoạt động. Giả sử các trạng thái thành phần độc lập và để $$p$$ là xác suất chung cho một thành phần hoạt động. Sự tin cậy của hệ thống là binomial đuôi trên

$$
\sum_{k=r}^n \binom nk p^kq^{n-k}.
$$

Điều này bao gồm hệ thống hàng loạt tại $$r=n$$ và hệ thống song song ở $$r=1$$. Đối với năm thành phần với $$p=0.9$$, một hệ thống yêu cầu ít nhất ba thành phần làm việc có độ tin cậy

$$
\binom53(0.9)^3(0.1)^2
+\binom54(0.9)^4(0.1)
+(0.9)^5=0.99144.
$$

### Xác suất lỗi của mã lặp

Giả sử một bit được truyền tải năm lần và giải mã bằng phiếu bầu đa số. Nếu mỗi bản sao tự do quay lại với xác suất $$0.1$$, số lượng các bản sao đã quay lại có luật $$\operatorname{Bin}(5,0.1)$$. Các bit được giải mã là không chính xác khi ít nhất ba bản sao quay lại. Theo danh tính bổ sung, khả năng sai lầm này là $$1-0.99144=0.00856$$. Các mô hình tính toán độc lập xoay qua các bản sao và sử dụng năm truyền tải cho mỗi bit ban đầu.

## Đa thức Bernstein

Tỷ lệ mẫu cũng cho phép ước tính một hàm liên tục bằng nhiều chữ số. Với $$f:[0,1]\to\mathbb R$$, lấy $$S_n\sim\operatorname{Bin}(n,p)$$ và xác định

$$
B_n f(p)=\mathbb E_p[f(S_n/n)]
=\sum_{k=0}^n f(k/n)\binom nk p^k(1-p)^{n-k}.
$$

Các hệ số $$f(k/n)$$ là các giá trị hàm cố định trên lưới. Các khối lượng nhị phân phục vụ như trọng lượng và tập trung gần $$k/n=p$$ khi $$n$$ tăng lên. Đối với $$f(x)=x^2$$, công thức cho sự biến đổi của tỷ lệ mẫu là:

$$
B_n f(p)=\mathbb E_p[(S_n/n)^2]=p^2+\frac{p(1-p)}n.
$$

Do đó, lỗi gần gũi là tối đa $$1/(4n)$$ trong toàn bộ khoảng thời gian.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hội tụ đều của các đa thức Bernstein)</p>

Nếu $$f$$ là liên tục trên $$[0,1]$$, thì $$B_n f\to f$$ đồng đều trên $$[0,1]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Để $$M=\max_{x\in[0,1]}\lvert f(x)\rvert$$ Với $$\varepsilon>0$$, tính liên tục đều mang lại $$\delta>0$$ như vậy là $$\lvert f(x)-f(y)\rvert<\varepsilon/2$$ bất cứ khi nào $$\lvert x-y\rvert<\delta$$. Chia kỳ vọng theo tỷ lệ mẫu là trong vòng $$\delta$$ của $$p$$:

$$
\begin{aligned}
\lvert B_n f(p)-f(p)\rvert
&\le\mathbb E_p[\lvert f(S_n/n)-f(p)\rvert]\\
&\le \frac{\varepsilon}{2}
  +2M\,\mathbb P_p(\lvert S_n/n-p\rvert\ge\delta)\\
&\le \frac{\varepsilon}{2}+\frac{2M}{4n\delta^2}.
\end{aligned}
$$

Bước cuối cùng sử dụng Chebyshev và $$p(1-p)\le1/4$$. Đường giới hạn là dành cho mỗi $$p\in[0,1]$$ với cùng $$\delta$$ và $$n$$. Đối với $$n$$ đủ lớn, thuật ngữ cuối cùng là dưới $$\varepsilon/2$$, chứng minh sự hội tụ đồng nhất.

</details> -->

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
