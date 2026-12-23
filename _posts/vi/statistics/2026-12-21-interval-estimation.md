---
title: "Lý thuyết ước lượng - Ước lượng khoảng"
slug: interval-estimation
topics: [statistics]
order: 90
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Một mẫu có thể cho trung bình bằng $$52$$. Nếu lấy một mẫu khác từ cùng tổng thể, trung bình mẫu có thể thay đổi. Ước lượng khoảng dùng sự biến động này để đặt hai cận, hoặc một cận, cho tham số cần biết. Mức tin cậy cho biết quy trình đặt cận bao phủ tham số thường xuyên đến đâu khi lấy mẫu lặp lại.

## Từ ước lượng điểm đến khoảng tin cậy {#confidence-sets}

Tiếp nối bài [tổng quan về lý thuyết ước lượng]({{ '/vi/writing/statistics/estimation/' | relative_url }}), xét dữ liệu $$\boldsymbol X$$ có phân phối $$P_\theta$$, với $$\theta\in\Theta$$ chưa biết. Ta muốn ước lượng đại lượng $$\tau(\theta)$$, chẳng hạn kỳ vọng hoặc phương sai của tổng thể. Một bộ ước lượng điểm trả về một giá trị. Một bộ ước lượng tập trả về một tập các giá trị ứng viên.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ bao phủ và mức tin cậy)</p>

Cho $$C(\boldsymbol X)$$ là một tập được xác định từ dữ liệu và các đại lượng đã biết. **Độ bao phủ** tại $$\theta$$ là xác suất

$$
c(\theta)=\mathbb P_\theta\bigl\{\tau(\theta)\in C(\boldsymbol X)\bigr\}.
$$

Với $$0<\alpha<1$$, ta gọi $$C(\boldsymbol X)$$ là một **tập tin cậy mức $$1-\alpha$$** nếu $$\inf_{\theta\in\Theta}c(\theta)\ge 1-\alpha$$. Khi tập thu được là một khoảng trên đường thẳng thực, ta có một **khoảng tin cậy**.

</div>

Độ bao phủ có thể thay đổi theo tham số. Mức danh nghĩa $$95\%$$ yêu cầu xác suất bao phủ ít nhất $$95\%$$ tại mọi giá trị tham số trong mô hình. Có những quy trình đạt đúng $$95\%$$ tại mọi giá trị. Một quy trình có thể cho độ bao phủ vượt mức danh nghĩa, chẳng hạn khi phân phối rời rạc khiến ta không thể chọn các ngưỡng có xác suất đuôi đúng như mong muốn.

Khi lấy nhiều mẫu độc lập ở cùng một $$\theta$$ và luôn dùng cùng một công thức, tỷ lệ khoảng chứa $$\tau(\theta)$$ tiến về $$c(\theta)$$ theo luật số lớn. Sau khi quan sát $$\boldsymbol x$$, ta báo cáo khoảng cụ thể $$C(\boldsymbol x)$$. Lúc đó tham số và hai đầu mút đều cố định. Mức $$95\%$$ mô tả quy trình đã tạo ra khoảng. Muốn gán xác suất cho tham số sau khi quan sát dữ liệu, ta cần một mô hình hậu nghiệm như trong [phương pháp Bayes]({{ '/vi/writing/statistics/bayesian-estimation/' | relative_url }}).

Độ bao phủ cần được đọc cùng với độ dài. Lấy cả đường thẳng làm khoảng thì độ bao phủ bằng $$1$$, nhưng kết quả không giúp thu hẹp các giá trị ứng viên. Trong cùng một họ khoảng, tăng mức tin cậy thường làm khoảng rộng hơn. Nếu giữ mức tin cậy cố định, ta có thể so sánh độ dài hoặc kỳ vọng của độ dài khi hai đầu mút thay đổi theo mẫu.

## Khoảng hai phía và cận một phía {#two-sided-intervals-and-one-sided-bounds}

Khoảng hai phía $$[L(\boldsymbol X),U(\boldsymbol X)]$$ cho biết cả cận dưới lẫn cận trên của $$\tau(\theta)$$. Khi câu hỏi chỉ quan tâm một phía, ta có thể dùng cận tin cậy dưới $$L(\boldsymbol X)$$ hoặc cận tin cậy trên $$U(\boldsymbol X)$$. Chẳng hạn, để mô tả tuổi thọ trung bình tối thiểu mà dữ liệu hỗ trợ, cận dưới phù hợp với câu hỏi hơn một khoảng hai phía.

Hai cận có thể được ghép bằng bất đẳng thức hợp. Nếu $$L$$ là cận dưới mức $$1-\alpha_L$$ và $$U$$ là cận trên mức $$1-\alpha_U$$, thì

$$
\begin{aligned}
\mathbb P_\theta\bigl\{L>\tau(\theta)\ \text{hoặc}\ U<\tau(\theta)\bigr\}
&\le \mathbb P_\theta\bigl\{L>\tau(\theta)\bigr\}
  +\mathbb P_\theta\bigl\{U<\tau(\theta)\bigr\}\\
&\le \alpha_L+\alpha_U.
\end{aligned}
$$

Vì vậy, với $$\alpha_L+\alpha_U<1$$, khoảng ghép có độ bao phủ ít nhất $$1-\alpha_L-\alpha_U$$. Để bảo đảm mức $$95\%$$ bằng hai cận chia đều sai số, ta chọn mỗi cận ở mức $$97.5\%$$. Cùng lập luận đó, nếu cần một vùng tin cậy đồng thời cho nhiều tham số, ta có thể lấy tích các khoảng riêng và chặn xác suất bỏ sót ít nhất một tham số bằng tổng các xác suất bỏ sót. Cách ghép này áp dụng cả khi các cận phụ thuộc nhau.

## Dựng khoảng bằng đại lượng trụ {#pivotal-quantities}

**Đại lượng trụ** (*pivotal quantity*) là một hàm $$V(\boldsymbol X,\theta)$$ của dữ liệu và tham số, có phân phối đã biết và giống nhau với mọi $$\theta$$ trong mô hình. Các bước dựng tập tin cậy là chọn một miền $$B$$ có xác suất $$1-\alpha$$ theo phân phối đó, rồi tìm những giá trị ứng viên làm cho đại lượng trụ nằm trong $$B$$.

$$
C(\boldsymbol X)=\{\vartheta\in\Theta:V(\boldsymbol X,\vartheta)\in B\}.
$$

Với tham số thật $$\theta$$, biến cố $$\theta\in C(\boldsymbol X)$$ chính là biến cố $$V(\boldsymbol X,\theta)\in B$$. Hai biến cố có cùng xác suất, nên phép giải bất đẳng thức giữ nguyên độ bao phủ. Khi $$V$$ liên tục với phân vị $$q_p$$, ta thường lấy $$B=[q_{\alpha/2},q_{1-\alpha/2}]$$ để chừa xác suất $$\alpha/2$$ ở mỗi đuôi của phân phối trụ. Hai đuôi bằng nhau về xác suất vẫn có thể cho hai cận cách ước lượng điểm những khoảng khác nhau.

Một cách tìm đại lượng trụ xuất phát từ mô hình vị trí và thang đo $$X_i=\mu+\sigma Z_i$$, với $$\sigma>0$$ và phân phối của $$Z_i$$ đã biết. Sau khi chuẩn hóa, ta có $$\bar Z=(\bar X-\mu)/\sigma$$ và $$S_Z=S_X/\sigma$$, trong đó $$S_X$$ và $$S_Z$$ là độ lệch chuẩn mẫu tương ứng. Phân phối của các đại lượng này không phụ thuộc vào $$\mu$$ và $$\sigma$$. Chọn đại lượng nào còn tùy tham số cần ước lượng và khả năng tính các phân vị.

## Ví dụ 1. Trung bình tổng thể chuẩn khi biết phương sai {#normal-mean-known-variance}

Giả sử $$X_1,\ldots,X_n$$ độc lập và cùng có phân phối chuẩn $$\mathcal N(\mu,\sigma^2)$$, với $$\sigma$$ đã biết. Vì $$\bar X\sim\mathcal N(\mu,\sigma^2/n)$$, đại lượng $$Z=(\bar X-\mu)/(\sigma/\sqrt n)$$ có phân phối chuẩn tắc. Gọi $$z_p$$ là phân vị bậc $$p$$ của phân phối này. Ta có

$$
\mathbb P_\mu\left\{
-z_{1-\alpha/2}\le
\frac{\bar X-\mu}{\sigma/\sqrt n}
\le z_{1-\alpha/2}
\right\}=1-\alpha.
$$

Giải theo $$\mu$$ cho khoảng hai phía

$$
\left[
\bar X-z_{1-\alpha/2}\frac{\sigma}{\sqrt n},\
\bar X+z_{1-\alpha/2}\frac{\sigma}{\sqrt n}
\right].
$$

Ví dụ, nếu $$n=25$$, $$\sigma=10$$ và trung bình quan sát là $$\bar x=52$$, sai số chuẩn bằng $$2$$. Cùng một mẫu cho các khoảng sau.

| Mức tin cậy | Khoảng cho trung bình tổng thể | Độ dài |
| --- | --- | ---: |
| $$90\%$$ | $$[48.71,\ 55.29]$$ | $$6.58$$ |
| $$95\%$$ | $$[48.08,\ 55.92]$$ | $$7.84$$ |
| $$99\%$$ | $$[46.85,\ 57.15]$$ | $$10.30$$ |

Mức tin cậy tăng làm hai đầu mút đi xa trung bình mẫu hơn. Ở cùng mức tin cậy và cùng $$\sigma$$, tăng cỡ mẫu từ $$25$$ lên $$100$$ giảm độ dài khoảng xuống một nửa. Nếu chỉ cần cận dưới mức $$95\%$$, dùng $$\bar X-z_{0.95}\sigma/\sqrt n$$, cho cận khoảng $$48.71$$. Khi $$\sigma$$ chưa biết và mẫu vẫn là mẫu chuẩn với $$n\ge 2$$, đại lượng $$(\bar X-\mu)/(S_X/\sqrt n)$$ có phân phối Student với $$n-1$$ bậc tự do. Khi đó ta dùng độ lệch chuẩn mẫu $$S_X$$ và phân vị Student tương ứng. [Phân phối Student]({{ '/vi/writing/statistics/student-t-distribution/' | relative_url }})

## Ví dụ 2. Tuổi thọ trung bình trong mô hình mũ {#exponential-scale}

Giả sử $$X_1,\ldots,X_n$$ là các tuổi thọ độc lập và cùng có phân phối mũ với kỳ vọng $$\tau>0$$. Mỗi $$2X_i/\tau$$ có phân phối chi bình phương với $$2$$ bậc tự do. Đặt $$Y=\sum_i X_i$$. Theo tính cộng của các biến chi bình phương độc lập,

$$
\frac{2Y}{\tau}\sim\chi^2_{2n}.
$$

Gọi $$q_p$$ là phân vị bậc $$p$$ của $$\chi^2_{2n}$$. Chọn hai phân vị $$q_{\alpha/2}$$ và $$q_{1-\alpha/2}$$, rồi giải bất đẳng thức theo $$\tau$$. Vì $$\tau$$ nằm ở mẫu số, phân vị lớn cho cận dưới và phân vị nhỏ cho cận trên.

$$
\left[
\frac{2Y}{q_{1-\alpha/2}},\
\frac{2Y}{q_{\alpha/2}}
\right].
$$

Ví dụ, giả sử tổng tuổi thọ quan sát của $$5$$ thiết bị là $$50$$ giờ, nên ước lượng điểm của tuổi thọ trung bình là $$10$$ giờ. Với $$10$$ bậc tự do, hai phân vị $$q_{0.025}$$ và $$q_{0.975}$$ xấp xỉ $$3.247$$ và $$20.483$$. Khoảng tin cậy $$95\%$$ là $$[4.88,\ 30.80]$$ giờ. Phân vị nhỏ $$3.247$$ nằm ở mẫu số đẩy cận trên ra xa ước lượng điểm. Cùng một cách chia xác suất ở hai đuôi cho khoảng đối xứng trong mô hình chuẩn ở trên và khoảng bất đối xứng trong mô hình mũ.

## Tài liệu tham khảo {#references}

- Siegrist, K. [*Introduction to Set Estimation*](https://www.randomservices.org/random/interval/Introduction.html). *Random Services*.
- Siegrist, K. [*Estimation in the Normal Model*](https://www.randomservices.org/random/interval/Normal.html). *Random Services*.
