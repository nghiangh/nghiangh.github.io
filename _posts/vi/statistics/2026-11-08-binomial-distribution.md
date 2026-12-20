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

Phân phối nhị thức mô tả số lần thành công trong $$n$$ [phép thử Bernoulli]({{ '/vi/writing/statistics/bernoulli-distribution/' | relative_url }}) độc lập có cùng xác suất thành công $$p$$. Chẳng hạn, để tính xác suất có đúng hai lần thành công, ta xét tất cả các cách chọn hai vị trí thành công trong dãy $$n$$ phép thử.

Trong bài này, đặt $$q=1-p$$. Việc đếm các vị trí thành công cho hàm khối xác suất. Cách viết số lần thành công dưới dạng tổng các biến Bernoulli cho phép tính kỳ vọng, phương sai và các hàm sinh.

## Định nghĩa và hàm khối xác suất {#definition-and-probability-mass-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối nhị thức)</p>

Cho số nguyên $$n\ge0$$ và tham số $$p\in[0,1]$$. Nếu $$X_1,\ldots,X_n$$ là các biến độc lập, mỗi biến có phân phối $$\operatorname{Bernoulli}(p)$$, thì số lần thành công $$S_n=\sum_{j=1}^n X_j$$ có **phân phối nhị thức** với tham số $$n,p$$, ký hiệu $$S_n\sim\operatorname{Bin}(n,p)$$. Với $$n=0$$, quy ước tổng rỗng là $$S_0=0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm khối xác suất của phân phối nhị thức)</p>

Với $$n\ge1$$, $$0<p<1$$ và $$k\in\{0,\ldots,n\}$$, ta có

$$
f_n(k)=\mathbb P(S_n=k)=\binom nk p^kq^{n-k}.
$$

Hàm khối xác suất bằng $$0$$ ngoài tập $$\{0,1,\ldots,n\}$$. Nếu $$p=0$$ thì $$S_n=0$$ a.s. Nếu $$p=1$$ thì $$S_n=n$$ a.s.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định một tập $$J\subseteq\{1,\ldots,n\}$$ có $$k$$ phần tử. Biến cố $$A_J$$ xảy ra khi mọi phép thử ở vị trí thuộc $$J$$ thành công và mọi phép thử ở vị trí ngoài $$J$$ thất bại. Theo tính độc lập, $$\mathbb P(A_J)=p^kq^{n-k}$$.

Hai tập vị trí khác nhau cho hai biến cố rời nhau vì chúng đòi hỏi hai kết quả khác nhau ở ít nhất một phép thử. Biến cố $$\{S_n=k\}$$ là hợp của $$\binom nk$$ biến cố như vậy. Cộng các xác suất bằng nhau cho $$f_n(k)=\binom nk p^kq^{n-k}$$. Định lý nhị thức cũng cho $$\sum_{k=0}^n f_n(k)=(p+q)^n=1$$.

</details>

**Ví dụ.** Giả sử kết quả kiểm tra của mười sản phẩm độc lập và mỗi sản phẩm có xác suất $$0.2$$ không đạt yêu cầu. Quy ước biến cố thành công là phát hiện sản phẩm không đạt. Số sản phẩm không đạt có phân phối $$\operatorname{Bin}(10,0.2)$$. Xác suất có đúng hai sản phẩm không đạt là $$\binom{10}{2}(0.2)^2(0.8)^8\approx0.302$$. Xác suất có ít nhất một sản phẩm không đạt bằng $$1-(0.8)^{10}\approx0.893$$, tính bằng cách lấy $$1$$ trừ xác suất cả mười sản phẩm đều đạt.

Với $$0<p<1$$ và $$0\le x<n$$, vì $$S_n$$ nhận giá trị nguyên nên biến cố $$\{S_n\le x\}$$ trùng với $$\{S_n\le\lfloor x\rfloor\}$$. Hàm phân phối được tính bằng tổng các xác suất từ $$0$$ đến $$\lfloor x\rfloor$$.

$$
F_n(x)=\mathbb P(S_n\le x)=\sum_{k=0}^{\lfloor x\rfloor}\binom nk p^kq^{n-k}.
$$

Ta có $$F_n(x)=0$$ khi $$x<0$$ và $$F_n(x)=1$$ khi $$x\ge n$$. Với $$0\le a\le b\le n$$ nguyên, xác suất $$\mathbb P(a\le S_n\le b)=F_n(b)-F_n(a-1)$$. Tương tự, $$\mathbb P(S_n\ge k)=1-F_n(k-1)$$ với $$k$$ nguyên. Phân vị mức $$u\in(0,1)$$ là số nguyên nhỏ nhất $$k$$ sao cho $$F_n(k)\ge u$$.

<!-- Với số nguyên $$0\le k<n$$, giá trị $$F_n(k)$$ cũng bằng xác suất một biến có phân phối $$\operatorname{Beta}(n-k,k+1)$$ không vượt quá $$1-p$$. Viết dưới dạng tích phân,

$$
F_n(k)=\frac{n!}{(n-k-1)!\,k!}
\int_0^{1-p}t^{n-k-1}(1-t)^k\,dt.
$$

<details class="math-proof" markdown="block">
<summary>Chứng minh đẳng thức beta</summary>

Xem tổng hữu hạn $$F_n(k)$$ là hàm của $$p$$. Lấy đạo hàm theo $$p$$ từng số hạng rồi áp dụng $$j\binom nj=n\binom{n-1}{j-1}$$ và $$(n-j)\binom nj=n\binom{n-1}{j}$$, ta được

$$
\begin{aligned}
\frac{d}{dp}F_n(k)
&=n\sum_{j=1}^k\binom{n-1}{j-1}p^{j-1}(1-p)^{n-j}\\
&\quad-n\sum_{j=0}^k\binom{n-1}{j}p^j(1-p)^{n-1-j}\\
&=-n\binom{n-1}{k}p^k(1-p)^{n-k-1}.
\end{aligned}
$$

Đổi chỉ số $$i=j-1$$ trong tổng thứ nhất. Các số hạng của tổng này triệt tiêu với các số hạng từ $$j=0$$ đến $$j=k-1$$ trong tổng thứ hai. Vì $$F_n(k)=0$$ tại $$p=1$$ khi $$k<n$$, tích phân của đạo hàm đổi dấu từ $$p$$ đến $$1$$ bằng $$F_n(k)$$. Đổi biến $$t=1-u$$ với $$u$$ là biến tích phân. Hệ số $$n\binom{n-1}{k}$$ là nghịch đảo của hằng số chuẩn hóa beta.

</details> -->

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mốt của phân phối nhị thức)</p>

Với $$n\ge1$$ và $$0<p<1$$, đặt $$m=(n+1)p$$. Nếu $$m$$ không nguyên, phân phối có một mốt duy nhất tại $$\lfloor m\rfloor$$. Nếu $$m$$ nguyên, phân phối có hai mốt tại $$m-1$$ và $$m$$. Mốt là giá trị có xác suất lớn nhất.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với $$1\le k\le n$$, lấy tỷ số giữa hai xác suất liên tiếp và rút gọn hệ số nhị thức.

$$
\frac{f_n(k)}{f_n(k-1)}
=\frac{\binom nk}{\binom n{k-1}}\frac pq
=\frac{n-k+1}{k}\frac pq.
$$

Tỷ số lớn hơn $$1$$ khi $$(n-k+1)p>kq$$, tức $$k<(n+1)p$$ vì $$p+q=1$$. Tương tự, tỷ số bằng $$1$$ khi $$k=m$$ và nhỏ hơn $$1$$ khi $$k>m$$. Nếu $$m$$ không nguyên, xác suất lớn nhất tại $$\lfloor m\rfloor$$. Nếu $$m$$ nguyên, hai xác suất tại $$m-1$$ và $$m$$ bằng nhau và cùng đạt giá trị lớn nhất.

</details>

## Moment, hàm sinh và hàm đặc trưng {#moments-and-generating-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kỳ vọng, phương sai, hàm sinh và hàm đặc trưng)</p>

Nếu $$S_n\sim\operatorname{Bin}(n,p)$$ thì

$$
\mathbb E[S_n]=np,\qquad \operatorname{Var}(S_n)=npq.
$$

Hàm sinh xác suất (PGF), hàm sinh moment (MGF) và hàm đặc trưng lần lượt là

$$
G_{S_n}(z)=(q+pz)^n,\qquad
M_{S_n}(t)=(q+pe^t)^n,\qquad
\varphi_{S_n}(t)=(q+pe^{it})^n.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**Kỳ vọng và phương sai.** Từ $$S_n=\sum_{j=1}^n X_j$$, tính tuyến tính cho $$\mathbb E[S_n]=\sum_{j=1}^n\mathbb E[X_j]=np$$. Khi khai triển phương sai của tổng, mọi hiệp phương sai $$\operatorname{Cov}(X_i,X_j)$$ với $$i\ne j$$ đều bằng $$0$$ vì các biến độc lập. Do đó $$\operatorname{Var}(S_n)=\sum_{j=1}^n\operatorname{Var}(X_j)=npq$$.

**Hàm sinh và hàm đặc trưng.** Viết $$z^{S_n}=\prod_{j=1}^n z^{X_j}$$. Theo tính độc lập và công thức cho từng biến Bernoulli,

$$
G_{S_n}(z)
=\mathbb E\!\left[\prod_{j=1}^n z^{X_j}\right]
=\prod_{j=1}^n\mathbb E[z^{X_j}]
=(q+pz)^n.
$$

Thế $$z=e^t$$ cho hàm sinh moment và thế $$z=e^{it}$$ cho hàm đặc trưng.

</details>

### Moment giai thừa và hình dạng phân phối {#factorial-moments-and-distribution-shape}

Ký hiệu $$(s)_r=s(s-1)\cdots(s-r+1)$$ là giai thừa giảm bậc $$r$$, với $$(s)_0=1$$. Từ $$G_{S_n}(z)=\mathbb E[z^{S_n}]$$, lấy đạo hàm bậc $$r$$ theo từng số hạng rồi thế $$z=1$$ để được $$G_{S_n}^{(r)}(1)=\mathbb E[(S_n)_r]$$. Mặt khác, lấy đạo hàm bậc $$r$$ của $$(q+pz)^n$$ cho $$(n)_r p^r(q+pz)^{n-r}$$ khi $$1\le r\le n$$. Suy ra

$$
\mathbb E[(S_n)_r]=(n)_r p^r\qquad(1\le r\le n).
$$

Với $$r=0$$, moment bằng $$1$$. Với $$r>n$$, đạo hàm và moment giai thừa đều bằng $$0$$. Từ $$S_n^2=(S_n)_2+S_n$$, ta có thêm một cách tính phương sai.

$$
\mathbb E[S_n^2]-(\mathbb E[S_n])^2
=n(n-1)p^2+np-n^2p^2=npq.
$$

Với $$n\ge1$$ và $$0<p<1$$, hệ số bất đối xứng bằng $$(1-2p)/\sqrt{npq}$$ và độ nhọn dư bằng $$(1-6pq)/(npq)$$. Hai đại lượng này chỉ xác định khi phương sai dương.

<details class="math-proof" markdown="block">
<summary>Suy ra từ logarit của hàm sinh moment</summary>

Với một phép thử, đặt $$K(t)=\log(q+pe^t)$$ và $$v(t)=pe^t/(q+pe^t)$$. Lấy đạo hàm của $$K$$ cho $$K'=v$$. Quy tắc đạo hàm thương cho $$v'=v(1-v)$$. Áp dụng công thức này khi lấy đạo hàm liên tiếp, ta được

$$
\begin{aligned}
K''&=v(1-v),\\
K'''&=v(1-v)(1-2v),\\
K^{(4)}&=v(1-v)\bigl(1-6v(1-v)\bigr).
\end{aligned}
$$

Hàm sinh tích lũy (cumulant generating function) của $$S_n$$ là $$\log M_{S_n}(t)=nK(t)$$. Các đạo hàm tại $$t=0$$ là các cumulant. Vì $$v(0)=p$$, cumulant bậc ba và bậc tư lần lượt là $$npq(1-2p)$$ và $$npq(1-6pq)$$.

Cumulant bậc ba bằng moment trung tâm bậc ba. Cumulant bậc tư bằng moment trung tâm bậc tư trừ ba lần bình phương phương sai. Có thể thấy hai hệ thức này bằng cách đặt $$Y=S_n-np$$, khai triển $$M_Y(t)$$ tại $$t=0$$ rồi dùng $$\log(1+u)=u-u^2/2+O(u^3)$$ với $$u=M_Y(t)-1=O(t^2)$$. Do đó, chia hai cumulant lần lượt cho $$(npq)^{3/2}$$ và $$(npq)^2$$ cho hệ số bất đối xứng và độ nhọn dư.

</details>

### Công thức truy hồi cho moment thô {#a-recursion-for-raw-moments}

Với các số nguyên $$n,r\ge1$$, moment thô của $$S_n$$ thỏa hệ thức truy hồi

$$
\mathbb E[S_n^r]=np\,\mathbb E[(1+S_{n-1})^{r-1}].
$$

Tách một thừa số $$S_n$$ trong $$S_n^r$$ thành tổng $$\sum_{j=1}^n X_j$$. Do phân phối của dãy không đổi khi hoán vị các chỉ số, ta có $$\mathbb E[S_n^r]=n\mathbb E[X_nS_n^{r-1}]$$. Khi $$X_n=0$$, tích bằng $$0$$. Khi $$X_n=1$$, $$S_n=1+S_{n-1}$$. Vì vậy $$X_nS_n^{r-1}=X_n(1+S_{n-1})^{r-1}$$. Dùng tính độc lập của $$X_n$$ và $$S_{n-1}$$, rồi thế $$\mathbb E[X_n]=p$$, ta thu được công thức trên.

Điều kiện khởi đầu là $$\mathbb E[S_n^0]=1$$ và $$\mathbb E[S_0^r]=0$$ với $$r\ge1$$. Chẳng hạn, đặt $$r=3$$ rồi khai triển $$(1+S_{n-1})^2$$. Thế các công thức kỳ vọng và phương sai của $$S_{n-1}$$ cho kết quả

$$
\begin{aligned}
\mathbb E[S_n^3]
&=np\bigl(1+2\mathbb E[S_{n-1}]+\mathbb E[S_{n-1}^2]\bigr)\\
&=np+3n(n-1)p^2+n(n-1)(n-2)p^3.
\end{aligned}
$$

## Số lần thất bại, tổng độc lập và số gia {#complement-independent-sums-and-increments}

Số lần thất bại là $$n-S_n=\sum_{j=1}^n(1-X_j)$$. Các biến $$1-X_j$$ độc lập và có phân phối Bernoulli tham số $$q$$, nên $$n-S_n\sim\operatorname{Bin}(n,q)$$. Khi $$p=1/2$$, $$S_n$$ và $$n-S_n$$ có cùng phân phối. Vì vậy phân phối của $$S_n$$ đối xứng qua $$n/2$$.

Nếu $$U\sim\operatorname{Bin}(m,p)$$ và $$V\sim\operatorname{Bin}(n,p)$$ độc lập, hàm sinh xác suất của tổng là tích $$(q+pz)^m(q+pz)^n=(q+pz)^{m+n}$$. Đây là hàm sinh xác suất của $$\operatorname{Bin}(m+n,p)$$, nên $$U+V\sim\operatorname{Bin}(m+n,p)$$. Cùng tham số $$p$$ bảo đảm hai thừa số có chung cơ số $$q+pz$$.

Với một dãy phép thử Bernoulli độc lập vô hạn, $$S_n$$ đếm số lần thành công tính đến phép thử thứ $$n$$. Với hai số nguyên $$0\le m<n$$, số gia $$S_n-S_m$$ đếm số lần thành công từ phép thử thứ $$m+1$$ đến thứ $$n$$.

$$
S_n-S_m=\sum_{j=m+1}^{n}X_j\sim\operatorname{Bin}(n-m,p).
$$

Số lần thành công trong các nhóm phép thử rời nhau là độc lập vì chúng được tính từ các tập biến Bernoulli rời nhau. Cụ thể, $$S_m$$ và $$S_n-S_m$$ độc lập. Viết $$S_n=S_m+(S_n-S_m)$$, ta có $$\operatorname{Cov}(S_m,S_n)=\operatorname{Var}(S_m)+\operatorname{Cov}(S_m,S_n-S_m)=mpq$$.

### Xác suất đồng thời của các số đếm tích lũy {#joint-probabilities-of-cumulative-counts}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối đồng thời tại nhiều mốc số phép thử)</p>

Cho các mốc nguyên $$0=n_0<n_1<\cdots<n_r$$ và giả sử $$0<p<1$$. Đặt $$s_0=0$$. Với các số nguyên $$s_1,\ldots,s_r$$ thỏa $$0\le s_j-s_{j-1}\le n_j-n_{j-1}$$ với mọi $$j=1,\ldots,r$$, ta có

$$
\mathbb P(S_{n_1}=s_1,\ldots,S_{n_r}=s_r)
=p^{s_r}q^{n_r-s_r}
\prod_{j=1}^{r}\binom{n_j-n_{j-1}}{s_j-s_{j-1}}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Biến cố ở vế trái tương đương với việc nhóm phép thử từ $$n_{j-1}+1$$ đến $$n_j$$ có đúng $$s_j-s_{j-1}$$ lần thành công, với mọi $$j$$. Các nhóm độc lập nên xác suất đồng thời bằng tích các xác suất nhị thức tương ứng. Tổng số mũ của $$p$$ là $$\sum_{j=1}^r(s_j-s_{j-1})=s_r$$. Tổng số mũ của $$q$$ bằng tổng số phép thử trừ tổng số lần thành công, tức $$n_r-s_r$$.

</details>

**Ví dụ.** Biến cố $$\{S_3=1,\ S_7=3\}$$ đòi hỏi đúng một lần thành công trong các phép thử từ $$1$$ đến $$3$$ và đúng hai lần trong các phép thử từ $$4$$ đến $$7$$. Xác suất của biến cố là $$\binom31\binom42p^3q^4$$.

### Phân phối có điều kiện khi biết tổng số lần thành công {#conditioning-on-the-total-number-of-successes}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Vị trí các lần thành công khi biết tổng số)</p>

Giả sử $$0<p<1$$, $$0\le k\le n$$ và $$0\le m\le n$$, với $$k,m$$ nguyên. Với điều kiện $$S_n=k$$, mọi cách chọn $$k$$ vị trí thành công trong $$n$$ phép thử đều có cùng xác suất. Số lần thành công $$S_m$$ trong $$m$$ phép thử đầu tiên có [phân phối siêu bội]({{ '/vi/writing/statistics/hypergeometric-distribution/' | relative_url }}) với hàm khối xác suất

$$
\mathbb P(S_m=j\mid S_n=k)
=\frac{\binom m j\binom{n-m}{k-j}}{\binom nk}
=\frac{\binom k j\binom{n-k}{m-j}}{\binom n m}.
$$

Các giá trị $$j$$ có thể xảy ra là các số nguyên từ $$\max(0,k-(n-m))$$ đến $$\min(m,k)$$. Xác suất bằng $$0$$ ngoài khoảng này.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi dãy có đúng $$k$$ lần thành công có xác suất $$p^kq^{n-k}$$. Chia cho $$\mathbb P(S_n=k)=\binom nk p^kq^{n-k}$$, ta được xác suất có điều kiện $$1/\binom nk$$ cho mỗi tập vị trí thành công.

Để $$S_m=j$$, chọn $$j$$ vị trí thành công trong $$m$$ phép thử đầu và $$k-j$$ vị trí trong $$n-m$$ phép thử còn lại. Cách đếm này cho tỷ số thứ nhất. Để thấy dạng siêu bội ở tỷ số thứ hai, giữ cố định $$k$$ vị trí đã đánh dấu là thành công rồi chọn đều $$m$$ trong $$n$$ vị trí để quan sát. Theo tính đối xứng, số vị trí thành công được chọn có cùng phân phối với số lần thành công trong $$m$$ phép thử đầu. Có $$\binom k j\binom{n-k}{m-j}$$ cách chọn đúng $$j$$ vị trí thành công trong số $$\binom n m$$ cách chọn.

</details>

**Ví dụ.** Biết có đúng ba lần thành công trong tám phép thử. Xác suất có đúng hai lần thành công trong bốn phép thử đầu là $$\binom42\binom41/\binom83=3/7$$. Tham số $$p$$ được triệt tiêu khi lấy điều kiện theo tổng số lần thành công.

<!-- ## Lấy mẫu không hoàn lại

Xét một tổng thể hữu hạn gồm $$M$$ phần tử, trong đó $$R$$ phần tử được đánh dấu. Nếu lấy đều $$n$$ lần có hoàn lại thì số phần tử được đánh dấu có phân phối nhị thức với $$p=R/M$$. Nếu lấy mẫu không hoàn lại thì số phần tử được đánh dấu $$H$$ có phân phối siêu bội với hàm khối xác suất

$$
\mathbb P(H=k)=\frac{\binom Rk\binom{M-R}{n-k}}{\binom Mn},
$$

với số nguyên $$k$$ thỏa $$0\le k\le R$$ và $$0\le n-k\le M-R$$. Tử số đếm các cách chọn $$k$$ phần tử được đánh dấu và $$n-k$$ phần tử còn lại. Mẫu số đếm tất cả các tập con gồm $$n$$ phần tử.

Với $$M>1$$, hai mô hình có cùng kỳ vọng $$np$$. Khi lấy mẫu không hoàn lại, xác suất hai lần rút khác nhau cùng cho phần tử được đánh dấu là $$R(R-1)/(M(M-1))$$. Hiệp phương sai giữa hai biến chỉ thị tương ứng bằng hiệu của xác suất này và $$p^2$$, tức $$-pq/(M-1)$$. Cộng $$n$$ số hạng phương sai biên và $$n(n-1)$$ số hạng hiệp phương sai, ta được $$\operatorname{Var}(H)=npq(M-n)/(M-1)$$.

Nếu $$n$$ cố định và $$R/M\to p$$ khi $$M\to\infty$$, phân phối siêu bội hội tụ theo phân phối về $$\operatorname{Bin}(n,p)$$. Với mỗi dãy kết quả cố định, các xác suất thành công và thất bại có điều kiện ở từng lần rút lần lượt tiến về $$p$$ và $$q$$ vì số lần rút trước đó là hữu hạn.

## Tỉ lệ mẫu và các phép xấp xỉ

Tỷ lệ thành công trong mẫu $$\widehat p_n=S_n/n$$ nhận các giá trị $$0,1/n,\ldots,1$$ và $$\mathbb P(\widehat p_n=k/n)=f_n(k)$$. Từ kỳ vọng và phương sai của $$S_n$$, ta được $$\mathbb E[\widehat p_n]=p$$ và $$\operatorname{Var}(\widehat p_n)=pq/n$$. Có thể tính xác suất chính xác ở cỡ mẫu hữu hạn bằng cách quy về số lần thành công. Ví dụ, $$\mathbb P(\widehat p_n\ge u)=\mathbb P(S_n\ge\lceil nu\rceil)$$. [Luật số lớn]({{ '/vi/writing/probability/law-of-large-numbers/' | relative_url }}) cho $$\widehat p_n\xrightarrow{\mathrm{a.s.}}p$$.

### Ước lượng xác suất thành công

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thống kê đủ và ước lượng hợp lý cực đại)</p>

Với mẫu Bernoulli IID cỡ $$n\ge1$$, $$S_n$$ là thống kê đủ cho $$p$$. Nếu quan sát được $$S_n=s$$ thì ước lượng hợp lý cực đại duy nhất trên $$[0,1]$$ là $$\widehat p=s/n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

1. Khi biết $$S_n=s$$, phân phối có điều kiện của cả dãy quan sát là phân phối đều trên các cách sắp xếp $$s$$ lần thành công. Phân phối này không phụ thuộc vào $$p$$, nên $$S_n$$ là thống kê đủ. Tại $$p=0$$ hoặc $$p=1$$, mẫu chỉ có thể là dãy hằng tương ứng.
2. Hàm hợp lý của một dãy quan sát có thứ tự với $$s$$ lần thành công là $$L(p)=p^s(1-p)^{n-s}$$. Nếu chỉ quan sát $$S_n=s$$ thì hàm hợp lý có thêm thừa số $$\binom ns$$, là hằng số theo $$p$$. Với $$0<s<n$$, lấy đạo hàm của logarit hàm hợp lý trên $$(0,1)$$, ta được

   $$
   \ell'(p)=\frac{s}{p}-\frac{n-s}{1-p}=\frac{s-np}{p(1-p)},
   \qquad
   \ell''(p)=-\frac{s}{p^2}-\frac{n-s}{(1-p)^2}<0.
   $$

   Đạo hàm bậc hai âm và đạo hàm bậc nhất bằng $$0$$ tại $$p=s/n$$, nên đây là điểm cực đại duy nhất. Với $$s=0$$, hàm hợp lý $$(1-p)^n$$ đạt cực đại tại $$p=0$$. Với $$s=n$$, hàm hợp lý $$p^n$$ đạt cực đại tại $$p=1$$.

</details>

Vì $$\widehat p_n$$ không chệch, sai số bình phương trung bình (MSE) bằng phương sai $$pq/n$$ và căn sai số bình phương trung bình bằng $$\sqrt{pq/n}$$. Với mọi $$\varepsilon>0$$, bất đẳng thức Chebyshev cho

$$
\mathbb P(\lvert\widehat p_n-p\rvert\ge\varepsilon)
\le \frac{pq}{n\varepsilon^2}
\le \frac{1}{4n\varepsilon^2}.
$$

Cận thứ hai dùng $$pq\le1/4$$, nên có hiệu lực với mọi $$p\in[0,1]$$. Chẳng hạn, với $$n=500$$ và $$\varepsilon=0.1$$, xác suất sai số tuyệt đối từ $$0.1$$ trở lên không vượt quá $$0.05$$. Xem các bất đẳng thức Chebyshev và Hoeffding trong bài [Kỳ vọng]({{ '/vi/writing/probability/expectation/#probability-inequalities' | relative_url }}).

Với xác suất thành công cố định và số phép thử lớn, xem [Xấp xỉ phân phối nhị thức bằng phân phối chuẩn]({{ '/vi/writing/statistics/normal-distribution/#normal-approximation-to-the-binomial' | relative_url }}) để biết cách hiệu chỉnh liên tục.

### Xấp xỉ Poisson khi xác suất thành công nhỏ

Cho $$S_n\sim\operatorname{Bin}(n,p_n)$$ với $$np_n\to\lambda>0$$. Với mỗi số nguyên cố định $$k\ge0$$, tách hệ số nhị thức thành tích để viết

$$
\begin{aligned}
\mathbb P(S_n=k)
&=\frac{(np_n)^k}{k!}
  \left(\prod_{j=0}^{k-1}\left(1-\frac jn\right)\right)
  (1-p_n)^{n-k}\\
&\longrightarrow e^{-\lambda}\frac{\lambda^k}{k!}.
\end{aligned}
$$

Tích hữu hạn tiến đến $$1$$ vì $$k$$ cố định. Do $$p_n\to0$$ và $$\log(1-p_n)/p_n\to-1$$, ta có $$n\log(1-p_n)\to-\lambda$$, nên $$(1-p_n)^{n-k}\to e^{-\lambda}$$. Vậy xác suất tại từng giá trị nguyên hội tụ về xác suất tương ứng của $$\operatorname{Pois}(\lambda)$$. Điều này cho $$S_n\xrightarrow{d}\operatorname{Pois}(\lambda)$$ vì tổng các xác suất giới hạn bằng $$1$$. Xem bài [Hội tụ của biến ngẫu nhiên]({{ '/vi/writing/probability/convergence-of-random-variables/#integer-valued-laws-and-the-poisson-limit' | relative_url }}).

**Ví dụ.** Với $$n=100$$ và $$p=0.03$$, xác suất có đúng hai lần thành công là $$\binom{100}{2}(0.03)^2(0.97)^{98}\approx0.22515$$. Khi xấp xỉ bằng phân phối Poisson với kỳ vọng $$np=3$$, xác suất tương ứng là $$e^{-3}3^2/2!\approx0.22404$$.

## Ứng dụng và bài toán minh họa

### So sánh hai phép gieo xúc xắc của De Méré

So sánh hai thí nghiệm của De Méré. Trong thí nghiệm thứ nhất, gieo một xúc xắc cân đối bốn lần và gọi $$A$$ là biến cố xuất hiện ít nhất một mặt sáu. Trong thí nghiệm thứ hai, gieo đồng thời hai xúc xắc cân đối trong mỗi lượt, thực hiện $$24$$ lượt và gọi $$B$$ là biến cố có ít nhất một lượt cả hai cùng ra mặt sáu. Xác suất thành công mỗi lượt lần lượt là $$1/6$$ và $$1/36$$. Tính qua các biến cố đối, ta có

$$
\begin{aligned}
\mathbb P(A)
&=1-(5/6)^4\approx0.51775,\\
\mathbb P(B)
&=1-(35/36)^{24}\approx0.49140.
\end{aligned}
$$

Số lần thành công trong mỗi thí nghiệm đều có kỳ vọng $$2/3$$. Tuy vậy, hai xác suất không có lần thành công nào lần lượt là $$(5/6)^4$$ và $$(35/36)^{24}$$, nên xác suất có ít nhất một lần thành công cũng khác nhau. Ở thí nghiệm thứ hai, tăng lên $$25$$ lượt cho xác suất $$1-(35/36)^{25}\approx0.50553$$.

### Độ tin cậy của hệ thống theo ngưỡng

Xét hệ thống gồm $$n$$ linh kiện, hoạt động khi có ít nhất $$r$$ linh kiện hoạt động. Giả sử các trạng thái linh kiện độc lập và mỗi linh kiện hoạt động với xác suất $$p$$. Độ tin cậy của hệ thống là xác suất số linh kiện hoạt động đạt ngưỡng $$r$$.

$$
\sum_{k=r}^n \binom nk p^kq^{n-k}.
$$

Khi $$r=n$$, ta có hệ thống nối tiếp. Khi $$r=1$$, ta có hệ thống song song. Chẳng hạn, hệ thống gồm năm linh kiện, mỗi linh kiện hoạt động với xác suất $$0.9$$, và cần ít nhất ba linh kiện hoạt động. Độ tin cậy của hệ thống là

$$
\binom53(0.9)^3(0.1)^2
+\binom54(0.9)^4(0.1)
+(0.9)^5=0.99144.
$$

### Xác suất lỗi của mã lặp

Giả sử một bit được truyền năm lần và được giải mã theo đa số. Nếu mỗi bản sao bị lật bit độc lập với xác suất $$0.1$$, số bản sao bị lật có phân phối $$\operatorname{Bin}(5,0.1)$$. Giải mã sai khi ít nhất ba bản sao bị lật. Biến cố đối là ít nhất ba bản sao được truyền đúng, có xác suất $$0.99144$$ như trong ví dụ về độ tin cậy. Vậy xác suất giải mã sai bằng $$1-0.99144=0.00856$$.

## Đa thức Bernstein

Có thể dùng tỷ lệ thành công trong mẫu để xấp xỉ một hàm liên tục bằng đa thức. Cho $$f\colon[0,1]\to\mathbb R$$. Với mỗi $$p\in[0,1]$$, lấy $$S_n\sim\operatorname{Bin}(n,p)$$ và định nghĩa đa thức Bernstein bậc không quá $$n$$ bởi

$$
B_n f(p)=\mathbb E_p[f(S_n/n)]
=\sum_{k=0}^n f(k/n)\binom nk p^k(1-p)^{n-k}.
$$

Các giá trị $$f(k/n)$$ được lấy tại những điểm lưới cố định. Các xác suất nhị thức là trọng số và tập trung quanh $$k/n=p$$ khi $$n$$ tăng. Với $$f(x)=x^2$$, dùng $$\mathbb E_p[(S_n/n)^2]=\operatorname{Var}_p(S_n/n)+(\mathbb E_p[S_n/n])^2$$, ta được

$$
B_n f(p)=\mathbb E_p[(S_n/n)^2]=p^2+\frac{p(1-p)}n.
$$

Vậy sai số xấp xỉ không vượt quá $$1/(4n)$$ trên toàn bộ $$[0,1]$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hội tụ đều của các đa thức Bernstein)</p>

Nếu $$f$$ liên tục trên $$[0,1]$$ thì $$B_n f\to f$$ đều trên $$[0,1]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$M=\max_{x\in[0,1]}\lvert f(x)\rvert$$. Với $$\varepsilon>0$$, tính liên tục đều cho $$\delta>0$$ sao cho $$\lvert f(x)-f(y)\rvert<\varepsilon/2$$ khi $$\lvert x-y\rvert<\delta$$. Tách kỳ vọng theo hai trường hợp. Khi $$\lvert S_n/n-p\rvert<\delta$$, sai số của giá trị hàm nhỏ hơn $$\varepsilon/2$$. Trong trường hợp còn lại, sai số không vượt quá $$2M$$.

$$
\begin{aligned}
\lvert B_n f(p)-f(p)\rvert
&\le\mathbb E_p[\lvert f(S_n/n)-f(p)\rvert]\\
&\le \frac{\varepsilon}{2}
  +2M\,\mathbb P_p(\lvert S_n/n-p\rvert\ge\delta)\\
&\le \frac{\varepsilon}{2}+\frac{2M}{4n\delta^2}.
\end{aligned}
$$

Bước cuối dùng Chebyshev với phương sai $$p(1-p)/n\le1/(4n)$$. Cận thu được dùng cùng một $$\delta$$ cho mọi $$p\in[0,1]$$. Chọn $$n$$ đủ lớn sao cho $$2M/(4n\delta^2)<\varepsilon/2$$, ta có $$\sup_{p\in[0,1]}\lvert B_n f(p)-f(p)\rvert<\varepsilon$$, chứng minh hội tụ đều.

</details> -->

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
