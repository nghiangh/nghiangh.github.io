---
title: "Lý thuyết Ước lượng - Phương pháp moment"
slug: method-of-moments
topics: [statistics]
order: 75
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Phương pháp ước lượng moment biến việc tìm một bộ ước lượng thành bài toán giải phương trình. Ta tính các moment của phân phối theo tham số chưa biết, thay chúng bằng các moment tính được từ mẫu, rồi giải hệ theo tham số. Việc chọn moment quyết định hệ có nghiệm hay không và có phân biệt được các giá trị tham số hay không. Bài này tiếp nối các khái niệm về độ chệch, MSE và tính nhất quán. [Ước lượng]({{ '/vi/writing/statistics/estimation/' | relative_url }})

## Moment tổng thể, moment mẫu và phương trình ước lượng {#moment-equations}

Cho $$X_1,\ldots,X_n$$ là mẫu IID từ phân phối $$P_{\boldsymbol\theta}$$, với vector tham số $$\boldsymbol\theta\in\Theta\subseteq\mathbb R^k$$. Với số nguyên $$j\ge1$$ và $$\mathbb E_{\boldsymbol\theta}[\lvert X\rvert^j]<\infty$$, moment thô bậc $$j$$ của tổng thể và của mẫu lần lượt là

$$
m_j(\boldsymbol\theta)=\mathbb E_{\boldsymbol\theta}[X^j],
\qquad
\widehat m_{j,n}=\frac1n\sum_{i=1}^n X_i^j.
$$

Moment thô là moment quanh $$0$$. Chẳng hạn $$\widehat m_{1,n}=\bar X_n$$ và $$\widehat m_{2,n}=n^{-1}\sum_i X_i^2$$. Vì $$\widehat m_{j,n}$$ là trung bình mẫu của $$X_i^j$$, tính tuyến tính của kỳ vọng và luật mạnh số lớn lần lượt cho

$$
\mathbb E_{\boldsymbol\theta}[\widehat m_{j,n}]
=m_j(\boldsymbol\theta),
\qquad
\widehat m_{j,n}\longrightarrow m_j(\boldsymbol\theta)\quad\text{a.s.}
$$

Nếu moment tuyệt đối bậc $$2j$$ hữu hạn, tính độc lập còn cho $$\operatorname{Var}_{\boldsymbol\theta}(\widehat m_{j,n})=[m_{2j}(\boldsymbol\theta)-m_j(\boldsymbol\theta)^2]/n$$. Điều kiện moment bậc $$j$$ đủ cho luật mạnh, còn công thức phương sai đòi hỏi moment bậc $$2j$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Bộ ước lượng theo phương pháp moment)</p>

Chọn $$k$$ hàm đo được $$g_1,\ldots,g_k$$ có kỳ vọng hữu hạn trên mô hình. Đặt $$M_\ell(\boldsymbol\theta)=\mathbb E_{\boldsymbol\theta}[g_\ell(X)]$$ và $$\overline g_{\ell,n}=n^{-1}\sum_{i=1}^n g_\ell(X_i)$$. Bộ ước lượng moment là một nghiệm thuộc $$\Theta$$ của hệ

$$
M_\ell(\widehat{\boldsymbol\theta}_n)=\overline g_{\ell,n},
\qquad \ell=1,\ldots,k.
$$

</div>

Lựa chọn thường gặp là $$g_\ell(x)=x^\ell$$. Ta cũng có thể chọn các bậc khác, dùng biến chỉ báo hoặc dùng tích $$XY$$ khi dữ liệu là cặp $$(X,Y)$$. Số phương trình bằng số ẩn chỉ cho biết kích thước của hệ. Để nghiệm duy nhất, vector moment phải phân biệt được các giá trị tham số. Để có nghiệm trên một mẫu cụ thể, vector moment mẫu phải thuộc ảnh của ánh xạ moment trên $$\Theta$$.

**Cách tính.** Trước hết, viết từng moment tổng thể theo tham số và tính moment mẫu cùng dạng. Sau đó, đặt hai bên bằng nhau và giải hệ. Cuối cùng, thay nghiệm vào phương trình và kiểm tra điều kiện của mô hình, như tham số dương, xác suất thuộc $$[0,1]$$ hay tham số nguyên. Nếu hệ có nhiều nghiệm, cần quy tắc chọn nghiệm. Nếu moment mẫu nằm ngoài ảnh của ánh xạ, hệ moment chính xác không có nghiệm trên mẫu đó.

### Khi nào bộ ước lượng nhất quán? {#consistency-of-moment-estimators}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Nhất quán mạnh của bộ ước lượng moment)</p>

Gọi $$\boldsymbol\theta_0$$ là tham số thật và $$\boldsymbol M$$ là vector các kỳ vọng của $$g_1,\ldots,g_k$$. Giả sử $$\mathbb E_{\boldsymbol\theta_0}[\lvert g_\ell(X)\rvert]<\infty$$ với mọi $$\ell$$. Giả sử tồn tại một lân cận $$V$$ của $$\boldsymbol M(\boldsymbol\theta_0)$$ sao cho mỗi vector thuộc $$V$$ có đúng một nghịch ảnh trong $$\Theta$$, và hàm nghịch đảo này liên tục tại $$\boldsymbol M(\boldsymbol\theta_0)$$. Khi đó hệ moment có nghiệm duy nhất với mọi $$n$$ đủ lớn a.s. và $$\widehat{\boldsymbol\theta}_n\to\boldsymbol\theta_0$$ a.s.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Luật mạnh số lớn áp dụng cho từng dãy $$g_\ell(X_i)$$. Vì chỉ có hữu hạn tọa độ, các hội tụ xảy ra đồng thời trên một biến cố xác suất $$1$$. Trên biến cố đó, vector trung bình mẫu $$\overline{\boldsymbol g}_n$$ hội tụ về $$\boldsymbol M(\boldsymbol\theta_0)$$ và từ một chỉ số nào đó nằm trong $$V$$. Khi ấy nghiệm là $$\boldsymbol M^{-1}(\overline{\boldsymbol g}_n)$$. Lấy giới hạn qua hàm nghịch đảo liên tục cho

$$
\widehat{\boldsymbol\theta}_n
=\boldsymbol M^{-1}(\overline{\boldsymbol g}_n)
\longrightarrow\boldsymbol M^{-1}(\boldsymbol M(\boldsymbol\theta_0))
=\boldsymbol\theta_0\qquad\text{a.s.}
$$

</details>

Với các mẫu chưa có nghiệm, có thể quy ước một giá trị cố định trong $$\Theta$$ để định nghĩa dãy trên toàn bộ không gian mẫu. Dưới giả thiết của mệnh đề, quy ước này chỉ được dùng hữu hạn lần a.s. Tính không chệch của từng moment mẫu cũng chưa bảo đảm tính không chệch của nghiệm vì hàm nghịch đảo có thể phi tuyến.

## Ghép kỳ vọng và phương sai {#mean-and-variance-matching}

Đặt $$\bar X_n=\widehat m_{1,n}$$, $$Q_n=\widehat m_{2,n}$$ và

$$
V_n=Q_n-\bar X_n^2=\frac1n\sum_{i=1}^n(X_i-\bar X_n)^2.
$$

Nếu $$\mu=\mathbb E[X]$$ và $$\sigma^2=\operatorname{Var}(X)$$, thì $$m_2=\sigma^2+\mu^2$$. Khi cả hai chưa biết, hai phương trình $$\widehat\mu=\bar X_n$$ và $$\widehat\sigma^2+\widehat\mu^{\,2}=Q_n$$ tương đương với $$\widehat\mu=\bar X_n$$ và $$\widehat\sigma^2=V_n$$. Chiều thuận thu được bằng cách trừ bình phương phương trình thứ nhất khỏi phương trình thứ hai. Chiều ngược lại thu được bằng cách cộng lại cùng bình phương. Vì vậy các ví dụ hai tham số có thể dùng $$\bar X_n,V_n$$ để giải hệ ngắn hơn.

Với $$n\ge2$$, đặt $$S_n^2=nV_n/(n-1)$$ như trong bài [Ước lượng]({{ '/vi/writing/statistics/estimation/#estimating-variance' | relative_url }}). Vì $$\mathbb E[S_n^2]=\sigma^2$$, ta có $$\mathbb E[V_n]=(1-1/n)\sigma^2$$ và độ chệch $$-\sigma^2/n$$. Mẫu số $$n$$ xuất hiện trực tiếp từ phương trình moment. Tính nhất quán mạnh của $$V_n$$ theo luật mạnh cho $$X_i$$ và $$X_i^2$$ chỉ cần moment bậc hai hữu hạn.

Nếu moment trung tâm bậc bốn $$\mu_4=\mathbb E[(X-\mu)^4]$$ hữu hạn, ta có thể dùng phương sai của $$S_n^2$$ và phân rã MSE để tính

$$
\begin{aligned}
\operatorname{MSE}(V_n)
&=\left(\frac{n-1}{n}\right)^2\operatorname{Var}(S_n^2)
  +\frac{\sigma^4}{n^2}\\
&=\frac{(n-1)^2\mu_4-(n^2-5n+3)\sigma^4}{n^3}.
\end{aligned}
$$

Nếu $$\mu$$ đã biết, ghép $$\sigma^2=\mathbb E[(X-\mu)^2]$$ với $$W_n=n^{-1}\sum_i(X_i-\mu)^2$$. Đây là trung bình mẫu của các độ lệch bình phương quanh tâm đã biết, nên $$\mathbb E[W_n]=\sigma^2$$. Khi $$\mu_4<\infty$$, $$\operatorname{Var}(W_n)=(\mu_4-\sigma^4)/n$$.

## Ví dụ một tham số {#one-parameter-examples}

### Bernoulli và hình học {#bernoulli-and-geometric}

Nếu $$X\sim\operatorname{Bernoulli}(p)$$, thì $$X^j=X$$ với mọi $$j\ge1$$. Mọi moment thô đều bằng $$p$$ và mọi moment mẫu tương ứng đều bằng $$\bar X_n$$. Do đó $$\widehat p=\bar X_n$$, với $$\mathbb E_p[\widehat p]=p$$ và $$\operatorname{Var}_p(\widehat p)=p(1-p)/n$$. Bộ ước lượng có thể nhận $$0$$ hoặc $$1$$ khi mọi quan sát trùng nhau. Hai giá trị này là nghiệm trong mô hình có không gian tham số đóng $$[0,1]$$.

#### Ví dụ Bernoulli với sáu phép thử {#bernoulli-worked-example}

Quan sát $$(1,0,1,1,0,1)$$, trong đó $$1$$ biểu thị thành công. Có bốn lần thành công trong sáu phép thử. Tính trung bình của các biến chỉ báo rồi giải phương trình $$\mathbb E_{\widehat p}[X]=\bar x$$.

$$
\bar x=\frac{1+0+1+1+0+1}{6}=\frac23,\qquad
\mathbb E_{\widehat p}[X]=\widehat p
\quad\Longrightarrow\quad \widehat p=\frac23.
$$

Nghiệm nằm trong $$(0,1)$$. Phân phối đã khớp có xác suất thất bại bằng $$1/3$$ và phương sai bằng $$(2/3)(1/3)=2/9$$. Nếu ghép moment bậc hai thì $$6^{-1}\sum_i x_i^2=2/3$$ vì $$x_i^2=x_i$$, nên vẫn thu được cùng nghiệm.

#### Phân phối hình học

Với phân phối hình học, công thức phụ thuộc vào đại lượng được đếm.

$$
\begin{aligned}
\mathbb E[X]=\frac1p
&\quad\Longrightarrow\quad \widehat p=\frac1{\bar X_n},\\
\mathbb E[X]=\frac{1-p}{p}=\frac1p-1
&\quad\Longrightarrow\quad \widehat p=\frac1{1+\bar X_n}.
\end{aligned}
$$

Dòng thứ nhất đếm số lần thử đến khi thành công lần đầu, kể cả lần thành công. Dòng thứ hai chỉ đếm số lần thất bại trước đó. Khi đổi cách đếm, mỗi quan sát giảm $$1$$, nên hai công thức cho cùng kết quả trên cùng dữ liệu gốc. Luật mạnh và tính liên tục cho nhất quán mạnh. Hơn nữa, $$x\mapsto1/x$$ lồi nghiêm trên miền dương, nên Jensen cho $$\mathbb E[1/\bar X_n]>1/\mathbb E[\bar X_n]=p$$ khi đếm số lần thử và $$0<p<1$$. Đây là ví dụ một moment mẫu không chệch cho ra bộ ước lượng tham số chệch dương sau phép lấy nghịch đảo. Nếu mọi quan sát đều là số lần thử $$1$$ hoặc số lần thất bại $$0$$, nghiệm nằm ở biên $$p=1$$, tương ứng với thành công chắc chắn. [Phân phối hình học]({{ '/vi/writing/statistics/geometric-distribution/' | relative_url }})

#### Ví dụ hình học với hai cách đếm {#geometric-worked-example}

Trong bốn chuỗi phép thử, lần thành công đầu tiên xuất hiện ở các lượt $$(1,2,4,3)$$. Ký hiệu $$T$$ là số lượt thử và $$F=T-1$$ là số thất bại. Cùng bộ dữ liệu đó được ghi thành $$(0,1,3,2)$$ nếu đếm thất bại. Hai trung bình mẫu dẫn đến hai phương trình.

$$
\begin{aligned}
\bar t=\frac{1+2+4+3}{4}=\frac52
&\quad\Longrightarrow\quad \frac1{\widehat p}=\frac52
\quad\Longrightarrow\quad \widehat p=\frac25,\\
\bar f=\frac{0+1+3+2}{4}=\frac32
&\quad\Longrightarrow\quad \frac{1-\widehat p}{\widehat p}=\frac32
\quad\Longrightarrow\quad 2=5\widehat p
\quad\Longrightarrow\quad \widehat p=\frac25.
\end{aligned}
$$

Thế $$\widehat p=2/5$$ cho kỳ vọng số lượt thử bằng $$5/2$$ và kỳ vọng số thất bại bằng $$3/2$$. Nếu ghép $$1/p$$ với dữ liệu đếm thất bại, ta sẽ được $$2/3$$ vì đã gán sai ý nghĩa của moment tổng thể.

## Mô hình chuẩn và MSE chính xác {#normal-model}

Với $$X_i\sim\mathcal N(\mu,\sigma^2)$$ độc lập, bộ ước lượng moment của $$\mu$$ là $$\bar X_n$$. Với $$\mu$$ chưa biết, bộ ước lượng moment của $$\sigma^2$$ là $$V_n$$. Với $$\mu$$ đã biết, dùng $$W_n$$. Từ phân phối chi bình phương của tổng bình phương chuẩn hóa và quan hệ giữa $$S_n^2$$ với $$V_n$$, ta có

$$
\frac{nW_n}{\sigma^2}\sim\chi_n^2,\qquad
\frac{nV_n}{\sigma^2}=\frac{(n-1)S_n^2}{\sigma^2}\sim\chi_{n-1}^2
\quad(n\ge2).
$$

Một biến $$\chi_d^2$$ có phương sai $$2d$$. Từ đó $$\operatorname{Var}(V_n)=2(n-1)\sigma^4/n^2$$. Cộng bình phương độ chệch của $$V_n$$, còn hai bộ ước lượng kia không chệch, ta được

$$
\operatorname{MSE}(V_n)=\frac{2n-1}{n^2}\sigma^4,\qquad
\operatorname{MSE}(S_n^2)=\frac{2\sigma^4}{n-1},\qquad
\operatorname{MSE}(W_n)=\frac{2\sigma^4}{n}.
$$

Với $$n\ge2$$, hệ số $$(2n-1)/n^2$$ nhỏ hơn $$2/n$$ đúng $$1/n^2$$, và $$2/n<2/(n-1)$$. Vì vậy $$V_n$$ có MSE nhỏ nhất trong ba quy tắc này dưới mô hình chuẩn. Tỷ số giữa bất kỳ hai MSE ở trên tiến về $$1$$. [Phân phối chi bình phương của phương sai mẫu]({{ '/vi/writing/statistics/chi-distribution/#normal-sample-variance' | relative_url }})

### Ví dụ mẫu chuẩn với tâm đã biết và chưa biết {#normal-worked-example}

Xét mẫu $$(2,4,4,6)$$. Khi cả $$\mu$$ và $$\sigma^2$$ chưa biết, tính hai moment thô rồi ghép với $$\mathbb E[X]=\mu$$ và $$\mathbb E[X^2]=\mu^2+\sigma^2$$.

$$
\begin{aligned}
m&=\frac{2+4+4+6}{4}=4,\qquad
Q_n=\frac{2^2+4^2+4^2+6^2}{4}=18,\\
\widehat\mu&=4,\qquad
\widehat\sigma^2=18-4^2=2,\qquad
\widehat\sigma=\sqrt2.
\end{aligned}
$$

Phân phối đã khớp là $$\mathcal N(4,2)$$, với moment thô bậc hai đúng bằng $$4^2+2=18$$. Trên cùng mẫu này, phương sai hiệu chỉnh bằng $$S_n^2=(4/3)V_n=8/3$$. Nếu trước khi lấy mẫu đã biết $$\mu=3$$, ta ghép phương sai với trung bình bình phương độ lệch quanh $$3$$.

$$
W_n=\frac{(2-3)^2+(4-3)^2+(4-3)^2+(6-3)^2}{4}
=\frac{1+1+1+9}{4}=3.
$$

Hiệu giữa hai phương sai moment là $$W_n-V_n=(\bar x-3)^2=1$$. Tâm đã biết $$3$$ cách trung bình mẫu $$4$$ một đơn vị, nên tổng bình phương quanh tâm đó lớn hơn.

### Ước lượng độ lệch chuẩn {#normal-standard-deviation}

Đặt $$c_d=\sqrt{2/d}\,\Gamma((d+1)/2)/\Gamma(d/2)$$. Nếu $$U\sim\chi_d^2$$, dùng moment bậc $$1/2$$ của $$U$$ cho $$\mathbb E[\sqrt{U/d}]=c_d$$. Vì $$\mathbb E[U/d]=1$$, Jensen với hàm căn bậc hai lõm nghiêm cho $$0<c_d<1$$. Áp dụng vào hai tổng bình phương đã chuẩn hóa ở trên.

$$
\mathbb E[\sqrt{W_n}]=c_n\sigma,\qquad
\mathbb E[S_n]=c_{n-1}\sigma,\qquad
\mathbb E[\sqrt{V_n}]=\sqrt{\frac{n-1}{n}}\,c_{n-1}\sigma.
$$

Với mỗi quy tắc $$D$$ trong ba quy tắc trên, viết $$\mathbb E[D]=d_1\sigma$$ và $$\mathbb E[D^2]=d_2\sigma^2$$. Ở đây $$d_2=1$$ cho $$\sqrt{W_n},S_n$$ và $$d_2=(n-1)/n$$ cho $$\sqrt{V_n}$$. Khi đó

$$
\operatorname{Bias}(D)=(d_1-1)\sigma,\qquad
\operatorname{Var}(D)=(d_2-d_1^2)\sigma^2,\qquad
\operatorname{MSE}(D)=(d_2-2d_1+1)\sigma^2.
$$

Trong mỗi trường hợp $$d_1<1$$, nên độ chệch âm. Dưới mô hình chuẩn, $$d_1$$ chỉ phụ thuộc vào $$n$$, vì vậy $$D/d_1$$ là một bộ ước lượng không chệch của $$\sigma$$. Xấp xỉ Stirling cho tỷ số Gamma cho $$c_d\to1$$, nên độ chệch của ba quy tắc ban đầu đều tiến về $$0$$.

**Hiệu chỉnh độ lệch chuẩn trên mẫu chuẩn ở trên.** Với $$n=4$$, ta đã tính được $$S_n^2=8/3$$. Hệ số hiệu chỉnh của $$S_n$$ dùng $$d=n-1=3$$, nên

$$
c_3=\sqrt{\frac23}\frac{\Gamma(2)}{\Gamma(3/2)}
=\sqrt{\frac8{3\pi}},
\qquad
\frac{S_n}{c_3}=\frac{\sqrt{8/3}}{\sqrt{8/(3\pi)}}=\sqrt{\pi}.
$$

Trên mẫu này, độ lệch chuẩn theo phương pháp moment là $$\sqrt{V_n}=\sqrt2\approx1.414$$. Giá trị $$\sqrt{\pi}\approx1.772$$ thu được khi dùng quy tắc hiệu chỉnh để ước lượng không chệch $$\sigma$$ trong mô hình chuẩn.

## Ví dụ hai tham số {#two-parameter-examples}

Các ví dụ dưới đây viết $$m=\bar X_n$$ và $$v=V_n$$ cho gọn. Mỗi hệ ghép kỳ vọng với $$m$$ và phương sai với $$v$$.

### Nhị thức âm {#negative-binomial-moments}

Dùng quy ước $$X$$ đếm số lần thất bại trước khi đạt $$k$$ lần thành công và cho phép tham số hình dạng $$k>0$$ là số thực trong mô hình phân phối. Với xác suất thành công $$0<p<1$$, $$\mu=k(1-p)/p$$ và $$\sigma^2=k(1-p)/p^2$$. Chia hai phương trình moment trước, rồi thế nghiệm vào phương trình kỳ vọng.

$$
\begin{aligned}
\frac{v}{m}
&=\frac{\widehat k(1-\widehat p)/\widehat p^{\,2}}
        {\widehat k(1-\widehat p)/\widehat p}
=\frac{1}{\widehat p},\\
\widehat p&=\frac{m}{v},\qquad
\widehat k=\frac{m\widehat p}{1-\widehat p}
=\frac{m^2}{v-m}.
\end{aligned}
$$

Nghiệm trong mô hình tồn tại khi $$v>m>0$$. Nếu mô hình yêu cầu $$k$$ nguyên để diễn giải là số lần thành công, cần kiểm tra ràng buộc nguyên. Làm tròn nói chung làm thay đổi moment khớp được. Nếu biết $$k$$, phương trình kỳ vọng cho $$\widehat p=k/(m+k)$$. Nếu biết $$p$$, ta có $$\widehat k=mp/(1-p)$$, một bộ ước lượng không chệch với phương sai $$k/[n(1-p)]$$. [Phân phối nhị thức âm]({{ '/vi/writing/statistics/negative-binomial-distribution/' | relative_url }})

#### Ví dụ nhị thức âm với phương sai mẫu lớn hơn trung bình {#negative-binomial-worked-example}

Quan sát ba số đếm $$(0,0,6)$$. Hai số đếm bằng $$0$$ cho biết trong hai lần quan sát đó, mục tiêu số lần thành công đạt được mà chưa gặp thất bại. Ta tính

$$
m=\frac{0+0+6}{3}=2,\qquad
Q_n=\frac{0^2+0^2+6^2}{3}=12,\qquad
v=12-2^2=8.
$$

Vì $$v>m>0$$, hệ có nghiệm với $$k$$ thực dương. Tỷ số giữa phương sai và kỳ vọng là $$1/p$$. Sau khi tìm $$p$$, dùng phương trình kỳ vọng để tìm $$k$$.

$$
\frac1{\widehat p}=\frac{8}{2}=4
\quad\Longrightarrow\quad
\widehat p=\frac14,\qquad
\widehat k\frac{3/4}{1/4}=2
\quad\Longrightarrow\quad
\widehat k=\frac23.
$$

Kiểm tra phương sai bằng $$(2/3)(3/4)/(1/4)^2=8$$. Nghiệm $$k=2/3$$ hợp lệ trong họ nhị thức âm với tham số hình dạng thực. Với mô hình chỉ cho phép số lần thành công nguyên, nghiệm chính xác của hai phương trình không thỏa ràng buộc đó. Ngoài ra, mẫu $$(1,2,3)$$ cho $$m=2$$ và $$v=2/3$$, nên phép chia sẽ cho $$\widehat p=3$$. Trường hợp này không có nghiệm vì phương sai tổng thể $$\mu/p$$ luôn lớn hơn kỳ vọng khi $$0<p<1$$.

### Đều liên tục {#uniform-moments}

Cho $$X$$ đều trên $$[a,a+h]$$ với $$h>0$$. Vì $$X=a+hU$$ với $$U\sim\operatorname{Uniform}(0,1)$$, kỳ vọng bằng $$a+h/2$$ và phương sai bằng $$h^2/12$$. Ghép phương sai để tìm độ dài trước, rồi thay vào phương trình kỳ vọng.

$$
\widehat h=\sqrt{12v},\qquad
\widehat a=m-\frac{\widehat h}{2}=m-\sqrt{3v},
\qquad
\widehat a+\widehat h=m+\sqrt{3v}.
$$

Nếu biết $$a$$, ghép kỳ vọng cho $$\widehat h=2(m-a)$$, không chệch và có phương sai $$h^2/(3n)$$. Nếu biết $$h$$, $$\widehat a=m-h/2$$ không chệch và có phương sai $$h^2/(12n)$$. [Phân phối đều liên tục]({{ '/vi/writing/statistics/uniform-distribution/#continuous-uniform-distribution' | relative_url }})

#### Ví dụ tìm hai đầu mút của khoảng đều {#uniform-worked-example}

Cho mẫu $$(1,2,3)$$ từ phân phối đều trên một khoảng chưa biết. Tâm mẫu là $$m=2$$, còn phương sai moment là $$v=[(1-2)^2+(2-2)^2+(3-2)^2]/3=2/3$$. Ta khớp độ dài khoảng từ phương sai rồi khớp vị trí từ trung bình.

$$
\frac{\widehat h^2}{12}=\frac23
\quad\Longrightarrow\quad \widehat h=2\sqrt2,\qquad
\widehat a+\frac{2\sqrt2}{2}=2
\quad\Longrightarrow\quad \widehat a=2-\sqrt2.
$$

Khoảng đã khớp là $$[2-\sqrt2,2+\sqrt2]$$. Trung điểm là $$2$$ và bình phương độ dài chia cho $$12$$ bằng $$8/12=2/3$$.

Để thấy giới hạn của việc ghép moment, xét mẫu khác $$(0,0.02,0.04,0.06,1)$$. Ta có $$m=0.224$$ và $$Q_n=0.20112$$, nên $$v=0.150944$$. Đầu mút trên bằng $$m+\sqrt{3v}\approx0.897$$, thấp hơn quan sát $$1$$. Khoảng này vẫn khớp hai moment mẫu. Điều kiện mọi quan sát thuộc khoảng là một ràng buộc bổ sung.

### Tính nhất quán trong các mô hình hai tham số

Với phân phối nhị thức âm và phân phối đều liên tục tại các giá trị tham số bên trong miền đang xét, $$m,v$$ hội tụ a.s. về kỳ vọng và phương sai tổng thể. Các công thức nghiệm trên liên tục tại những giá trị tổng thể đó, nên cho các bộ ước lượng nhất quán mạnh.

## Lấy mẫu không hoàn lại trong mô hình siêu bội {#hypergeometric-moment-estimation}

Trong tổng thể $$N$$ phần tử có $$r$$ phần tử được đánh dấu. Lấy ngẫu nhiên $$n\le N$$ phần tử không hoàn lại. Gọi $$X_i$$ là biến chỉ báo phần tử thứ $$i$$ lấy được có đánh dấu và $$Y=\sum_{i=1}^n X_i$$. Các $$X_i$$ phụ thuộc, nhưng mỗi vị trí lấy mẫu có cùng xác suất $$\mathbb E[X_i]=r/N$$. Vì vậy tính tuyến tính của kỳ vọng vẫn cho $$\mathbb E[Y/n]=r/N$$. Ghép moment này với tỷ lệ quan sát $$Y/n$$ cho các quy tắc sau.

- Nếu đại lượng cần ước lượng là $$p=r/N$$, ta có $$\widehat p=Y/n$$.
- Nếu biết $$N$$ và cần ước lượng $$r$$, công thức đại số là $$\widehat r=NY/n$$.
- Nếu biết $$r>0$$ và cần ước lượng $$N$$, công thức đại số là $$\widehat N=rn/Y$$ khi $$Y>0$$.

Hai công thức cuối cần kiểm tra miền tham số nguyên. Với $$Y=y$$ và $$r$$ đã biết, một kích thước tổng thể khả dĩ phải thỏa $$N-r\ge n-y$$ để có đủ phần tử không đánh dấu trong mẫu. Nếu $$Y=0$$ và $$r>0$$, phương trình $$r/N=0$$ không có nghiệm hữu hạn. Nếu đồng thời chưa biết $$N$$ và $$r$$, phương trình bậc nhất chỉ xác định tỷ lệ $$r/N$$. Vì $$X_i^j=X_i$$, thêm các moment thô bậc cao của từng $$X_i$$ vẫn cho cùng phương trình.

Để thấy ảnh hưởng của việc lấy không hoàn lại, giả sử $$N>1$$ và đặt $$p=r/N$$. Với hai vị trí khác nhau,

$$
\begin{aligned}
\operatorname{Cov}(X_i,X_j)
&=\frac{r(r-1)}{N(N-1)}-p^2
=-\frac{p(1-p)}{N-1},\\
\operatorname{Var}(Y/n)
&=\frac1{n^2}\left[np(1-p)-n(n-1)\frac{p(1-p)}{N-1}\right]\\
&=\frac{p(1-p)}n\frac{N-n}{N-1}.
\end{aligned}
$$

Hệ số $$(N-n)/(N-1)$$ phản ánh hiệp phương sai âm giữa các lần lấy. Nếu lấy hết tổng thể, phương sai bằng $$0$$ và tỷ lệ mẫu đúng bằng tỷ lệ tổng thể. [Phân phối siêu bội]({{ '/vi/writing/statistics/hypergeometric-distribution/' | relative_url }})

### Ví dụ lấy mẫu có sáu phần tử được đánh dấu {#hypergeometric-worked-example}

Lấy $$25$$ phần tử không hoàn lại và quan sát $$y=6$$ phần tử có đánh dấu. Trong cả ba bài toán sau, moment mẫu là $$y/n=6/25=0.24$$. Đại lượng chưa biết quyết định cách giải phương trình.

$$
\begin{aligned}
p\ \text{chưa biết}\qquad &\widehat p=\frac6{25},\\
N=250\qquad &\frac{\widehat r}{250}=\frac6{25}
                  \quad\Longrightarrow\quad \widehat r=60,\\
r=60\qquad &\frac{60}{\widehat N}=\frac6{25}
                  \quad\Longrightarrow\quad \widehat N=250.
\end{aligned}
$$

Với nghiệm $$N=250,r=60$$, tổng thể có $$190$$ phần tử không đánh dấu, đủ để quan sát $$25-6=19$$ phần tử không đánh dấu trong mẫu. Kỳ vọng của số phần tử được đánh dấu trong mẫu là $$25(60/250)=6$$, đúng bằng giá trị quan sát. Nếu biết $$N=103$$ thay vì $$250$$, phương trình cho $$\widehat r=103(6/25)=24.72$$. Vì $$r$$ phải nguyên, trường hợp này không có nghiệm khớp chính xác, dù có thể báo cáo $$24.72$$ như nghiệm đại số.

## Moment tích trong mô hình hai biến {#product-moments}

Với các cặp IID $$(X_i,Y_i)$$ và hai moment bậc hai hữu hạn, có thể ước lượng cùng lúc $$\mu_X,\mu_Y$$ và $$\delta=\operatorname{Cov}(X,Y)$$ bằng ba hàm $$X,Y,XY$$. Vì $$\mathbb E[XY]=\delta+\mu_X\mu_Y$$, nghiệm là

$$
\widehat\mu_X=\bar X_n,\qquad
\widehat\mu_Y=\bar Y_n,\qquad
\widehat\delta=\frac1n\sum_{i=1}^n X_iY_i-\bar X_n\bar Y_n
=\frac1n\sum_{i=1}^n(X_i-\bar X_n)(Y_i-\bar Y_n).
$$

Nhân $$\widehat\delta$$ với $$n/(n-1)$$ cho hiệp phương sai mẫu không chệch khi $$n\ge2$$. Tương tự phương sai, mẫu số $$n$$ xuất hiện khi ghép trực tiếp các moment thực nghiệm. [Ước lượng hiệp phương sai]({{ '/vi/writing/statistics/estimation/#estimating-covariance' | relative_url }})

### Ví dụ ghép moment tích từ ba cặp quan sát {#product-moments-worked-example}

Xét ba cặp $$(1,2),(2,3),(3,7)$$. Từ hai tọa độ, tính hai trung bình mẫu. Từ các tích cùng cặp, tính moment tích mẫu.

$$
\bar x=\frac{1+2+3}{3}=2,\qquad
\bar y=\frac{2+3+7}{3}=4,\qquad
\frac{1\cdot2+2\cdot3+3\cdot7}{3}=\frac{29}{3}.
$$

Ghép $$\mathbb E[XY]=\delta+\mu_X\mu_Y$$ với $$29/3$$ và thế $$\widehat\mu_X=2,\widehat\mu_Y=4$$. Ta được $$\widehat\delta=29/3-2\cdot4=5/3$$. Nếu dùng hiệp phương sai mẫu không chệch, nhân thêm $$3/2$$ cho $$5/2$$.

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
