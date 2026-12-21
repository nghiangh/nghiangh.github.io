---
title: "Lý thuyết ước lượng - Phương pháp Bayes"
slug: bayesian-estimation
topics: [statistics]
order: 85
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Trong [phương pháp MLE]({{ '/vi/writing/statistics/maximum-likelihood/' | relative_url }}), hàm likelihood cho biết mức độ phù hợp của từng giá trị tham số với mẫu đã quan sát. Phương pháp Bayes kết hợp hàm likelihood với một phân phối tiên nghiệm và thu được phân phối hậu nghiệm. Từ phân phối này, ta có thể chọn một giá trị ước lượng theo hàm mất mát, tính xác suất tham số nằm trong một miền, hoặc dự đoán quan sát tiếp theo.

## Mô hình Bayes và phân phối hậu nghiệm {#prior-likelihood-and-posterior}

Ký hiệu $$\theta$$ là một giá trị trong không gian tham số $$\mathcal T$$, $$\Theta$$ là biến ngẫu nhiên mô hình hóa tham số, và $$\boldsymbol X$$ là dữ liệu. Chọn phân phối tiên nghiệm $$\Pi$$ cho $$\Theta$$. Với mỗi $$\theta$$, mô hình lấy mẫu $$f(\boldsymbol x\mid\theta)$$ cho xác suất khối hoặc mật độ của dữ liệu khi biết tham số. Khi giữ dữ liệu $$\boldsymbol x$$ cố định, đặt $$L_{\boldsymbol x}(\theta)=f(\boldsymbol x\mid\theta)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cập nhật Bayes)</p>

Với một mẫu $$\boldsymbol x$$ có xác suất khối hoặc mật độ biên $$0<m(\boldsymbol x)<\infty$$, phân phối hậu nghiệm trên mỗi tập đo được $$C\subseteq\mathcal T$$ là

$$
m(\boldsymbol x)=\int_{\mathcal T}L_{\boldsymbol x}(\theta)\,\Pi(d\theta),
\qquad
\Pi(C\mid\boldsymbol x)
=\frac{\int_C L_{\boldsymbol x}(\theta)\,\Pi(d\theta)}{m(\boldsymbol x)}.
$$

Nếu tiên nghiệm có hàm khối xác suất hoặc mật độ $$\pi(\theta)$$ theo độ đo đếm hoặc Lebesgue tương ứng, hậu nghiệm có dạng

$$
\pi(\theta\mid\boldsymbol x)=
\frac{L_{\boldsymbol x}(\theta)\pi(\theta)}{m(\boldsymbol x)}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phân phối đồng thời của tham số và dữ liệu được xây dựng bằng cách lấy mẫu tham số theo $$\Pi$$, rồi lấy mẫu dữ liệu theo mô hình có điều kiện $$f(\cdot\mid\theta)$$. Với một tập dữ liệu đo được $$D$$, tích phân biểu thức $$L_{\boldsymbol x}(\theta)\Pi(d\theta)$$ trên $$C$$ rồi tích phân theo $$\boldsymbol x\in D$$, ta thu được xác suất đồng thời $$\mathbb P(\Theta\in C,\boldsymbol X\in D)$$. Khi $$C=\mathcal T$$, tích phân trong cho mật độ biên $$m(\boldsymbol x)$$. Chia cho mật độ biên cho xác suất có điều kiện cần tìm. Nếu $$\Pi$$ có mật độ hoặc hàm khối, thay $$\Pi(d\theta)$$ bằng $$\pi(\theta)$$ nhân độ đo tương ứng.

</details>

Với tham số rời rạc, tích phân theo tiên nghiệm là tổng $$\sum_\theta L_{\boldsymbol x}(\theta)\pi(\theta)$$. Với tiên nghiệm liên tục có mật độ, đó là tích phân theo $$d\theta$$. Khi đã nhận ra họ của hậu nghiệm, ta có thể nhận diện các tham số từ phần phụ thuộc vào $$\theta$$ của tích $$L_{\boldsymbol x}(\theta)\pi(\theta)$$, rồi dùng hằng số chuẩn hóa của họ đó.

Nếu $$X_1,\ldots,X_n$$ IID **khi biết** $$\Theta=\theta$$, thì $$L_{\boldsymbol x}(\theta)=\prod_{i=1}^n f(x_i\mid\theta)$$. Muốn cập nhật theo hai lô dữ liệu độc lập có điều kiện, nhân tiên nghiệm với likelihood của lô đầu, rồi dùng hậu nghiệm thu được làm tiên nghiệm cho lô sau. Kết quả bằng cập nhật một lần bằng tích của hai likelihood. Sau khi lấy trung bình theo tham số chung $$\Theta$$, các quan sát có thể phụ thuộc.

Một tiên nghiệm đều trên miền hữu hạn cho trọng số bằng nhau trong tham số hóa đang dùng. Đổi biến phi tuyến thường làm mật độ không còn đều. Chẳng hạn, nếu $$P$$ đều trên $$(0,1)$$ thì $$Q=P^2$$ có hàm phân phối $$\mathbb P(Q\le q)=\sqrt q$$ và có mật độ $$1/(2\sqrt q)$$ với $$0<q<1$$.

## Ước lượng điểm theo hàm mất mát {#bayes-estimators-and-loss}

Để ước lượng một hàm thực $$g(\theta)$$, đặt $$Z=g(\Theta)$$. Với dữ liệu $$\boldsymbol x$$ và hàm mất mát $$\mathcal L(z,a)$$, chọn giá trị báo cáo $$a$$ làm nhỏ nhất kỳ vọng hậu nghiệm $$\mathbb E[\mathcal L(Z,a)\mid\boldsymbol X=\boldsymbol x]$$. Đây là rủi ro hậu nghiệm của quyết định $$a$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kỳ vọng hậu nghiệm dưới sai số bình phương)</p>

Nếu $$\mathbb E[Z^2]<\infty$$ và có thể báo cáo mọi giá trị thực, bộ ước lượng Bayes với hàm mất mát $$(Z-a)^2$$ là

$$
\delta_{\mathrm B}(\boldsymbol X)=\mathbb E[Z\mid\boldsymbol X].
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cố định mẫu $$\boldsymbol x$$ và viết $$\bar z=\mathbb E[Z\mid\boldsymbol x]$$. Khai triển bình phương của $$(Z-\bar z)+(\bar z-a)$$.

$$
\begin{aligned}
\mathbb E[(Z-a)^2\mid\boldsymbol x]
&=\mathbb E[(Z-\bar z)^2\mid\boldsymbol x]
  +2(\bar z-a)\mathbb E[Z-\bar z\mid\boldsymbol x]
  +(\bar z-a)^2\\
&=\operatorname{Var}(Z\mid\boldsymbol x)+(a-\bar z)^2.
\end{aligned}
$$

Số hạng chéo bằng $$0$$ theo định nghĩa của $$\bar z$$. Phương sai hậu nghiệm độc lập với lựa chọn $$a$$, còn bình phương cuối nhỏ nhất tại $$a=\bar z$$. Lấy kỳ vọng theo dữ liệu cho thấy quy tắc này cũng tối thiểu hóa $$\mathbb E[(Z-\delta(\boldsymbol X))^2]$$, tức rủi ro Bayes tích hợp theo tiên nghiệm và mô hình lấy mẫu.

</details>

Nếu giá trị báo cáo bị giới hạn, công thức phân rã cho thấy cần chọn giá trị được phép gần kỳ vọng hậu nghiệm nhất, miễn là khoảng cách nhỏ nhất đạt được. Nếu dùng mất mát tuyệt đối, nghiệm là một **trung vị hậu nghiệm**. Thật vậy, đặt $$F$$ là hàm phân phối hậu nghiệm của $$Z$$. Đạo hàm trái và phải của $$a\mapsto\mathbb E[\lvert Z-a\rvert\mid\boldsymbol x]$$ lần lượt là $$2F(a^-)-1$$ và $$2F(a)-1$$. Hàm lồi này đạt cực tiểu khi đạo hàm trái không dương và đạo hàm phải không âm, tức $$F(a^-)\le1/2\le F(a)$$.

Với tham số rời rạc và mất mát $$\mathbf1_{\{a\ne\Theta\}}$$, rủi ro hậu nghiệm là $$1-\Pi(\{a\}\mid\boldsymbol x)$$, nên chọn giá trị có xác suất hậu nghiệm lớn nhất. Với mật độ liên tục, thuật ngữ **MAP** chỉ điểm làm mật độ hậu nghiệm lớn nhất nếu đạt được. MAP và kỳ vọng hậu nghiệm là hai cách tóm tắt khác nhau của cùng phân phối. Nếu tiên nghiệm có mật độ hằng trên miền tham số và hậu nghiệm đạt đỉnh, MAP trùng với MLE trên miền đó.

### Rủi ro khi giữ tham số cố định {#conditional-risk-and-bayes-risk}

Khi đánh giá một bộ ước lượng của $$\theta$$ qua nhiều mẫu lấy từ cùng một giá trị tham số, ta dùng $$\operatorname{Bias}_\theta(\delta)=\mathbb E_\theta[\delta(\boldsymbol X)]-\theta$$ và $$\operatorname{MSE}_\theta(\delta)=\mathbb E_\theta[(\delta(\boldsymbol X)-\theta)^2]$$. Rủi ro Bayes với mất mát bình phương là trung bình của MSE này theo tiên nghiệm $$\Pi$$. Tối ưu theo trung bình tiên nghiệm chưa bảo đảm MSE nhỏ hơn tại từng $$\theta$$. Phương sai hậu nghiệm cũng là một đại lượng khác, vì nó đo độ phân tán của tham số sau khi đã cố định mẫu.

Khi dữ liệu đến tuần tự, đặt $$\mathcal F_n=\sigma(X_1,\ldots,X_n)$$ và $$\delta_n=\mathbb E[\Theta\mid\mathcal F_n]$$ với $$\Theta$$ khả tích. Dưới mô hình đồng thời của tiên nghiệm và dữ liệu, tính chất tháp cho

$$
\mathbb E[\delta_{n+1}\mid\mathcal F_n]
=\mathbb E\!\left[\mathbb E[\Theta\mid\mathcal F_{n+1}]
                    \mid\mathcal F_n\right]
=\mathbb E[\Theta\mid\mathcal F_n]=\delta_n.
$$

Vì thế, dãy kỳ vọng hậu nghiệm là một martingale. Trung bình theo các kết quả có thể của quan sát mới, ước lượng ở bước tiếp theo bằng ước lượng hiện tại. [Kỳ vọng có điều kiện]({{ '/vi/writing/probability/conditional-expectation/#basic-properties' | relative_url }})

### Tiên nghiệm liên hợp và dự đoán {#conjugate-priors-and-prediction}

Một họ tiên nghiệm **liên hợp** với mô hình lấy mẫu nếu hậu nghiệm thuộc lại họ đó sau mỗi cập nhật. Điều này cho phép cập nhật bằng các tham số của họ, chẳng hạn cộng số lần thành công vào một tham số Beta. Khi quan sát mới $$X_*$$ độc lập với dữ liệu cũ sau khi biết $$\Theta$$, phân phối dự đoán hậu nghiệm lấy trung bình mô hình của $$X_*$$ theo hậu nghiệm.

$$
f(x_*\mid\boldsymbol x)
=\int_{\mathcal T} f(x_*\mid\theta)\,\Pi(d\theta\mid\boldsymbol x).
$$

## Mô hình Beta–Bernoulli {#beta-bernoulli}

Cho $$X_1,\ldots,X_n\mid P=p$$ IID theo $$\operatorname{Bernoulli}(p)$$ và chọn $$P\sim\operatorname{Beta}(\alpha,\beta)$$ với $$\alpha,\beta>0$$. Nếu quan sát $$s=\sum_i x_i$$ lần thành công, hàm likelihood là $$p^s(1-p)^{n-s}$$. Nhân với mật độ Beta tiên nghiệm rồi gom số mũ.

$$
\begin{aligned}
L_{\boldsymbol x}(p)\pi(p)
&=\frac{p^{s+\alpha-1}(1-p)^{n-s+\beta-1}}{B(\alpha,\beta)},\\
P\mid\boldsymbol X=\boldsymbol x
&\sim\operatorname{Beta}(\alpha+s,\beta+n-s),\\
\widehat p_{\mathrm B}&=\frac{\alpha+s}{\alpha+\beta+n}.
\end{aligned}
$$

Một lần thành công cộng $$1$$ vào tham số thứ nhất, một lần thất bại cộng $$1$$ vào tham số thứ hai. Mật độ hậu nghiệm thu được bằng cách chuẩn hóa hạt nhân Beta với hằng số $$B(\alpha+s,\beta+n-s)$$. Nếu quan sát tổng số thành công thay cho dãy có thứ tự, hàm likelihood có thêm hệ số $$\binom ns$$. Hệ số này rút gọn khi chuẩn hóa, nên hậu nghiệm giống nhau.

### Ví dụ sáu phép thử {#beta-bernoulli-example}

Dùng tiên nghiệm $$\operatorname{Beta}(2,3)$$ và quan sát mẫu $$(1,0,1,1,0,1)$$. Trong sáu phép thử có bốn thành công và hai thất bại, nên likelihood tỷ lệ với $$p^4(1-p)^2$$. Hạt nhân tiên nghiệm là $$p(1-p)^2$$. Nhân hai hạt nhân cho $$p^5(1-p)^4$$, tức hậu nghiệm $$\operatorname{Beta}(6,5)$$. Cụ thể,

$$
\begin{aligned}
m(\boldsymbol x)&=\frac{B(6,5)}{B(2,3)}=\frac1{105},\\
\mathbb E[P\mid\boldsymbol x]&=\frac6{11},\qquad
\operatorname{Var}(P\mid\boldsymbol x)=\frac{6\cdot5}{11^2\cdot12}=\frac5{242},\\
\widehat p_{\mathrm{MAP}}&=\frac{6-1}{6+5-2}=\frac59,\qquad
\widehat p_{\mathrm{MLE}}=\frac46=\frac23.
\end{aligned}
$$

Xác suất biên $$1/105$$ ứng với đúng dãy quan sát. Xác suất biên của biến cố “bốn thành công trong sáu lần” là $$\binom64/105=1/7$$. Xác suất dự đoán thành công ở lần kế tiếp bằng $$\mathbb E[P\mid\boldsymbol x]=6/11$$, vì xác suất thành công có điều kiện khi biết $$P$$ là $$P$$. Hai phân vị $$0.025$$ và $$0.975$$ của $$\operatorname{Beta}(6,5)$$ cho khoảng khả tín $$95\%$$ xấp xỉ $$[0.2624,0.8129]$$. Hai đuôi ngoài khoảng có xác suất hậu nghiệm bằng nhau.

### Độ chệch, MSE và trọng số tiên nghiệm {#beta-bernoulli-risk}

Đặt $$c=\alpha+\beta$$ và $$S=\sum_i X_i$$. Bộ ước lượng là trung bình có trọng số giữa kỳ vọng tiên nghiệm và tỷ lệ thành công trong mẫu.

$$
\delta_{\mathrm B}
=\frac{\alpha+S}{c+n}
=\frac{c}{c+n}\frac{\alpha}{c}
 +\frac{n}{c+n}\frac Sn.
$$

Giữ $$p$$ cố định, $$S\sim\operatorname{Binomial}(n,p)$$ nên $$\mathbb E_p[S]=np$$ và $$\operatorname{Var}_p(S)=np(1-p)$$. Thay vào quy tắc tuyến tính theo $$S$$ và dùng phân rã MSE.

$$
\begin{aligned}
\operatorname{Bias}_p(\delta_{\mathrm B})
&=\frac{\alpha+np}{c+n}-p=\frac{\alpha-cp}{c+n},\\
\operatorname{Var}_p(\delta_{\mathrm B})
&=\frac{np(1-p)}{(c+n)^2},\\
\operatorname{MSE}_p(\delta_{\mathrm B})
&=\frac{np(1-p)+(\alpha-cp)^2}{(c+n)^2}.
\end{aligned}
$$

Với tiên nghiệm cố định và mỗi $$p$$ cố định, độ chệch và MSE đều tiến về $$0$$. Với một kích thước mẫu $$n$$ đã định, lựa chọn $$\alpha=\beta=\sqrt n/2$$ cho một trường hợp đặc biệt. Tử số của MSE trở thành $$n[p(1-p)+(1/2-p)^2]=n/4$$, nên MSE bằng $$n/[4(n+\sqrt n)^2]$$ với mọi $$p$$. Quy tắc này cũng là minimax dưới mất mát bình phương. MSE lớn nhất của bất kỳ quy tắc nào cũng ít nhất bằng rủi ro Bayes theo tiên nghiệm đã chọn. Quy tắc có MSE hằng và đạt rủi ro Bayes nhỏ nhất, nên đạt cận này. Tiên nghiệm trong ví dụ minimax được chọn theo $$n$$ trước khi quan sát dữ liệu.

## Bernoulli với hai giá trị tham số {#two-point-bernoulli}

Giả sử chỉ có hai khả năng $$p=1/2$$ và $$p=1$$. Đặt $$\mathbb P(P=1)=w$$ với $$0<w<1$$. Với mẫu có $$s$$ thành công trong $$n$$ lần thử, likelihood tại $$p=1/2$$ luôn bằng $$2^{-n}$$ khi quan sát một dãy có thứ tự. Likelihood tại $$p=1$$ bằng $$1$$ nếu $$s=n$$ và bằng $$0$$ nếu $$s<n$$. Áp dụng Bayes cho hai khối xác suất.

$$
q_{\boldsymbol x}=\mathbb P(P=1\mid\boldsymbol x)
=\frac{w\mathbf 1_{\{s=n\}}}
       {w\mathbf 1_{\{s=n\}}+(1-w)2^{-n}},
\qquad
\mathbb E[P\mid\boldsymbol x]=\frac{1+q_{\boldsymbol x}}2.
$$

**Ví dụ.** Chọn $$w=1/3$$ và quan sát ba lần thành công liên tiếp. Hai trọng số chưa chuẩn hóa ứng với $$p=1$$ và $$p=1/2$$ lần lượt là $$1/3$$ và $$(2/3)2^{-3}=1/12$$. Do đó $$q_{\boldsymbol x}=4/5$$ và kỳ vọng hậu nghiệm là $$9/10$$. Nếu được báo cáo bất kỳ số thực nào, $$9/10$$ tối ưu dưới mất mát bình phương. Nếu chỉ được chọn giữa $$1/2$$ và $$1$$, rủi ro hậu nghiệm tương ứng là $$(4/5)(1/2)^2=1/5$$ và $$(1/5)(1/2)^2=1/20$$, nên chọn $$1$$. Chỉ một lần thất bại đã đưa xác suất hậu nghiệm của $$p=1$$ về $$0$$. [So sánh với MLE Bernoulli]({{ '/vi/writing/statistics/maximum-likelihood/#bernoulli-mle' | relative_url }})

## Mô hình Beta–hình học {#beta-geometric}

Cho $$X_i$$ là số lần thử đến thành công đầu tiên trong chuỗi thứ $$i$$. Biết $$P=p$$, mỗi quan sát có xác suất $$p(1-p)^{x_i-1}$$. Đặt $$d=\sum_i(x_i-1)$$. Dữ liệu gồm đúng $$n$$ thành công kết thúc các chuỗi và $$d$$ thất bại trước đó. Với tiên nghiệm $$\operatorname{Beta}(\alpha,\beta)$$,

$$
\begin{aligned}
\pi(p\mid\boldsymbol x)
&\propto p^{\alpha-1}(1-p)^{\beta-1}p^n(1-p)^d,\\
P\mid\boldsymbol x &\sim\operatorname{Beta}(\alpha+n,\beta+d),\qquad
\widehat p_{\mathrm B}=\frac{\alpha+n}{\alpha+\beta+n+d}.
\end{aligned}
$$

**Ví dụ.** Với tiên nghiệm $$\operatorname{Beta}(2,2)$$ và số lượt thử $$(1,2,4,3)$$, ta có $$n=4$$, $$d=0+1+3+2=6$$. Likelihood là $$p^4(1-p)^6$$ và nhân với tiên nghiệm cho hạt nhân $$p^5(1-p)^7$$. Vậy hậu nghiệm là $$\operatorname{Beta}(6,8)$$ và $$\widehat p_{\mathrm B}=6/14=3/7$$, còn MLE là $$4/10=2/5$$.

Nếu đại lượng cần báo cáo là kỳ vọng số lượt thử $$1/P$$, phải lấy kỳ vọng hậu nghiệm của chính đại lượng đó. Với $$P\mid\boldsymbol x\sim\operatorname{Beta}(a',b')$$ và $$a'>1$$, tích phân mật độ nhân với $$1/p$$ cho $$\mathbb E[1/P\mid\boldsymbol x]=B(a'-1,b')/B(a',b')=(a'+b'-1)/(a'-1)$$. Trong mẫu này, $$a'=6,b'=8$$ nên giá trị là $$13/5$$. Lấy nghịch đảo của $$\widehat p_{\mathrm B}$$ sẽ cho $$7/3$$. [Phân phối hình học]({{ '/vi/writing/statistics/geometric-distribution/' | relative_url }})

## Mô hình chuẩn–chuẩn khi biết phương sai lấy mẫu {#normal-normal}

Cho $$X_i\mid M=\mu$$ IID theo $$\mathcal N(\mu,\sigma^2)$$ với $$\sigma^2>0$$ đã biết, và tiên nghiệm $$M\sim\mathcal N(\mu_0,\tau_0^2)$$. Đặt $$J_0=1/\tau_0^2$$ và $$J_x=n/\sigma^2$$, lần lượt là độ chính xác tiên nghiệm và độ chính xác của trung bình mẫu. Tách $$\sum_i(x_i-\mu)^2=\sum_i(x_i-\bar x)^2+n(\bar x-\mu)^2$$. Số hạng đầu độc lập với $$\mu$$, nên khi nhân tiên nghiệm với likelihood, phần phụ thuộc vào $$\mu$$ là

$$
\begin{aligned}
\pi(\mu\mid\boldsymbol x)
&\propto\exp\!\left[-\frac12\bigl(J_0(\mu-\mu_0)^2+J_x(\mu-\bar x)^2\bigr)\right],\\
J_0(\mu-\mu_0)^2+J_x(\mu-\bar x)^2
&=(J_0+J_x)\mu^2-2(J_0\mu_0+J_x\bar x)\mu+C\\
&=(J_0+J_x)(\mu-\mu_n)^2+C',
\qquad
\mu_n=\frac{J_0\mu_0+J_x\bar x}{J_0+J_x}.
\end{aligned}
$$

Trong đó $$C,C'$$ chỉ phụ thuộc vào dữ liệu và các tham số đã biết. Sau khi hoàn thành bình phương, ta nhận ra

$$
M\mid\boldsymbol x\sim\mathcal N(\mu_n,v_n),
\qquad v_n=\frac1{J_0+J_x}.
$$

Độ chính xác hậu nghiệm bằng tổng hai độ chính xác. Kỳ vọng hậu nghiệm cân trung bình tiên nghiệm và trung bình mẫu theo các độ chính xác tương ứng. Trong mô hình này, phương sai hậu nghiệm chỉ phụ thuộc vào $$n,\sigma^2,\tau_0^2$$.

**Ví dụ.** Chọn tiên nghiệm $$\mathcal N(3,1)$$, biết $$\sigma^2=4$$ và quan sát $$(2,4,4,6)$$. Trung bình mẫu là $$4$$ và $$J_0=J_x=1$$. Vì vậy

$$
\mu_n=\frac{1\cdot3+1\cdot4}{2}=\frac72,\qquad
v_n=\frac12,\qquad
M\mid\boldsymbol x\sim\mathcal N\!\left(\frac72,\frac12\right).
$$

Ước lượng Bayes là $$3.5$$. MLE là $$4$$, còn MAP cũng bằng $$3.5$$ do hậu nghiệm chuẩn có mode tại kỳ vọng. Khoảng khả tín $$95\%$$ là $$3.5\pm \Phi^{-1}(0.975)\sqrt{1/2}$$, xấp xỉ $$[2.114,4.886]$$. Để dự đoán $$X_*$$, viết $$X_*=M+\varepsilon_*$$ với sai số chuẩn $$\varepsilon_*\sim\mathcal N(0,4)$$ độc lập với $$M$$ và dữ liệu. Do đó $$X_*\mid\boldsymbol x\sim\mathcal N(3.5,4.5)$$. Phương sai $$4.5$$ gồm $$4$$ từ biến thiên của quan sát mới và $$0.5$$ từ độ bất định về kỳ vọng.

Đặt $$w_0=J_0/(J_0+J_x)$$ và $$w_x=J_x/(J_0+J_x)$$. Giữ giá trị thật $$\mu$$ cố định, $$\bar X_n$$ có kỳ vọng $$\mu$$ và phương sai $$\sigma^2/n$$. Ta thu được

$$
\begin{aligned}
\operatorname{Bias}_\mu(\delta_{\mathrm B})&=w_0(\mu_0-\mu),\\
\operatorname{MSE}_\mu(\delta_{\mathrm B})&=w_x^2\frac{\sigma^2}{n}
                                          +w_0^2(\mu_0-\mu)^2.
\end{aligned}
$$

Khi $$n\to\infty$$, $$w_0\to0$$ và $$w_x\to1$$, nên ước lượng nhất quán theo trung bình bình phương tại mỗi $$\mu$$ cố định. [Ước lượng chuẩn bằng MLE]({{ '/vi/writing/statistics/maximum-likelihood/#normal-mle' | relative_url }})

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
