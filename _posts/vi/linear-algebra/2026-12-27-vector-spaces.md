---
title: "Không gian vector"
slug: vector-spaces
topics: [linear-algebra]
order: 10
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

<figure class="article-figure">
  <img src="{{ '/assets/vector-displacement-translation-scaling.png' | relative_url }}" alt="Hình a: robot đi từ O sang phải 4 mét rồi lên 2 mét, mũi tên chéo biểu diễn tổng độ dời. Hình b: hai độ dời cùng xuất phát từ O, lần lượt kết thúc tại tọa độ (2, 1) và (4, 2) mét.">
  <figcaption>Hai cách đi từ O tới vị trí (4, 2) mét. Hình (a) cộng hai độ dời liên tiếp. Hình (b) nhân đôi độ dài của một độ dời theo cùng hướng.</figcaption>
</figure>

Xét một chất điểm di chuyển từ vị trí O đến vị trí $$P_1$$ rồi từ vị trí $$P_1$$ đến vị trí $$P_2$$, như vậy trong toàn bộ quá trình di chuyển chất điểm đã di chuyển từ $$O$$ đến $$P_2$$. Các nhà nghiên cứu mô tả việc di chuyển có hướng như vậy là một phép tịnh tiến theo một đại lượng vừa có phương hướng vừa có độ lớn (độ dời) mà chúng ta sẽ gọi là vector (như trong ví dụ này, chất điểm di chuyển từ vị trí $$O$$ đến vị trí $$P_2$$, như vậy vector này có hướng từ $$O$$ đến $$P_2$$ và độ lớn đúng bằng độ dài của đoạn $OP_2$).

Bên cạnh đó chúng ta cũng có thể thay đổi độ dời mà vẫn giữ nguyên hướng di chuyển thông qua việc thay đổi độ dời theo tỷ lệ $\lambda \in \mathbb R_+$ nào đó. Hai phép tịnh tiến và phép co được xây dựng để mô tả hai dạng vận động tuyến tính, và mọi dạng chuyển động tuyến tính về bản chất chỉ là sự kết hợp liên tiếp của hai kiểu vận động này. Việc nghiên cứu cấu trúc và tính chất của tập hợp các vector cùng với các thao tác tuyến tính nêu trên cũng như các ánh xạ bảo toàn tính tuyến tính là lý do cho sự ra đời của đại số tuyến tính, một lĩnh vực được sử dụng rất nhiều trong các ngành khoa học tự nhiên, nhất là trong lĩnh vực Khoa học Dữ liệu.

Trong bài viết này, $K$ chỉ một trường (một thể giao hoán). Để đơn giản, sinh viên có thể hình dung $K$ là $\mathbb R$ hoặc $\mathbb C$.

## 2. Tiên đề của không gian vector {#vector-space-axioms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian vector trên một trường)</p>

Cho $$K$$ là một trường, có phần tử không $$0_K$$ và đơn vị $$1_K$$. Một **không gian vector trên** $$K$$ là một tập $$E$$ được trang bị phép cộng $$+\colon E\times E\to E$$ và phép nhân vô hướng (scalar multiplication) $$K\times E\to E$$, $$(\lambda,x)\mapsto\lambda x$$. Các phép toán phải thỏa hai nhóm điều kiện sau.

**Nhóm I. Tiên đề của phép cộng vector**

Bốn tiên đề này biến $$(E,+)$$ thành một nhóm giao hoán (abelian group).

**(A1) Tính kết hợp (associativity)**

$$
(x+y)+z=x+(y+z)\qquad(\forall x,y,z\in E).
$$

Khi cộng ba vector theo cùng thứ tự, ta có thể chọn cộng cặp bên trái hoặc cặp bên phải trước.

**(A2) Tính giao hoán (commutativity)**

$$
x+y=y+x\qquad(\forall x,y\in E).
$$

Đổi chỗ hai vector cho cùng một tổng.

**(A3) Tồn tại phần tử trung hòa cộng (additive identity)**

$$
\exists\,0_E\in E,\quad
\forall x\in E,\qquad x+0_E=0_E+x=x.
$$

Cộng vector không vào bên trái hay bên phải đều giữ nguyên vector ban đầu.

**(A4) Tồn tại vector đối (additive inverse)**

$$
\forall x\in E,\ \exists y\in E,\qquad x+y=y+x=0_E.
$$

Vector $$y$$ có tác dụng triệt tiêu $$x$$ trong phép cộng. Ta gọi $$y$$ là vector đối của $$x$$ và ký hiệu $$-x$$.

**Nhóm II. Tiên đề của phép nhân vô hướng**

Trong nhóm này, $$\lambda,\mu$$ là các vô hướng bất kỳ trong $$K$$ và $$x,y$$ là các vector bất kỳ trong $$E$$.

**(S1) Phân phối đối với phép cộng vector (distributivity over vector addition)**

$$
\lambda(x+y)=\lambda x+\lambda y.
$$

Nhân tổng hai vector với cùng một vô hướng cho kết quả như nhân từng vector rồi cộng.

**(S2) Phân phối đối với phép cộng vô hướng (distributivity over scalar addition)**

$$
(\lambda+\mu)x=\lambda x+\mu x.
$$

Cộng hai vô hướng rồi nhân với cùng một vector cho kết quả như nhân riêng với từng vô hướng rồi cộng các vector thu được.

**(S3) Tương thích với phép nhân trong trường (compatibility with field multiplication)**

$$
\lambda(\mu x)=(\lambda\mu)x.
$$

Nhân vector với $$\mu$$ rồi với $$\lambda$$ tương đương với một lần nhân với tích $$\lambda\mu$$ trong trường.

**(S4) Tác dụng của đơn vị vô hướng (scalar identity)**

$$
1_Kx=x.
$$

Nhân với phần tử đơn vị của trường giữ nguyên vector.

Phần tử của $$K$$ gọi là **vô hướng** (scalar), còn phần tử của $$E$$ gọi là **vector**. Ký hiệu $$0_E$$ chỉ vector không. Không gian vector chỉ gồm vector không gọi là không gian không (zero space).

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Vector không, vector đối và phép nhân với vô hướng khác không)</p>

Với mọi $$x\in E$$ và $$\lambda\in K$$,

- $0_Kx=0_E$
- $\lambda 0_E=0_E$
- $(-1_K)x=-x$
- $\lambda x=0_E\ \Longleftrightarrow\ \lambda=0_K\ \lor\ x=0_E$

Nếu $$\lambda\ne0_K$$, ánh xạ $$h_\lambda\colon E\to E$$, $$x\mapsto\lambda x$$ là một tự đẳng cấu của nhóm cộng, với nghịch đảo $$h_{\lambda^{-1}}$$. Nếu $$x\ne0_E$$, ánh xạ $$K\to E$$, $$\lambda\mapsto\lambda x$$ là một đồng cấu nhóm cộng đơn ánh.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tính phân phối theo vô hướng cho $$0_Kx=(0_K+0_K)x=0_Kx+0_Kx$$. Giản ước một số hạng trong nhóm cộng $$E$$ cho $$0_Kx=0_E$$. Tương tự, $$\lambda0_E=\lambda(0_E+0_E)=\lambda0_E+\lambda0_E$$ nên $$\lambda0_E=0_E$$. Ta cũng có

$$
x+(-1_K)x=(1_K+(-1_K))x=0_Kx=0_E .
$$

Do vector đối là duy nhất, $$(-1_K)x=-x$$. Nếu $$\lambda\ne0_K$$ và $$\lambda x=0_E$$ thì nhân hai vế với $$\lambda^{-1}$$ cho $$x=\lambda^{-1}0_E=0_E$$. Hai trường hợp $$\lambda=0_K$$ hoặc $$x=0_E$$ đã được chứng minh ở trên.

Phân phối theo phép cộng vector cho tính cộng của $$h_\lambda$$. Khi $$\lambda\ne0_K$$, hai hợp thành $$h_\lambda\circ h_{\lambda^{-1}}$$ và $$h_{\lambda^{-1}}\circ h_\lambda$$ đều bằng ánh xạ đồng nhất. Cuối cùng, phân phối theo vô hướng cho tính cộng của $$\lambda\mapsto\lambda x$$. Nếu $$\lambda x=\mu x$$ thì $$(\lambda-\mu)x=0_E$$. Với $$x\ne0_E$$, điều này buộc $$\lambda=\mu$$.

</details>

**Ví dụ 1 (Bộ tọa độ, hàm số và đa thức)**

Trong $$K^n$$, hai phép toán được tính theo từng tọa độ. Chẳng hạn, trên $$\mathbb R^2$$ ta có $$2(1,3)+(-1,4)=(1,10)$$. Bản thân $$K$$ là một không gian vector trên $$K$$ với phép cộng và phép nhân của trường.

Với một tập $$S$$, ký hiệu $$K^S$$ chỉ tập các hàm $$S\to K$$. Các phép toán được định nghĩa theo từng điểm.

$$
(f+g)(s)=f(s)+g(s),\qquad (\lambda f)(s)=\lambda f(s)\quad(s\in S).
$$

Mỗi tiên đề đúng tại từng $$s$$ vì đúng trong $$K$$. Vector không là hàm hằng $$0_K$$. Tương tự, $$K[T]$$ là không gian vector khi cộng và nhân vô hướng theo từng hệ số. Một đa thức có hữu hạn hệ số khác không, và hai phép toán này bảo toàn tính chất đó.

**Nhận xét 1 (Hạn chế trường vô hướng)**

Nếu $$K\subseteq L$$ là hai trường và $$E$$ là không gian vector trên $$L$$, ta giữ nguyên phép cộng và chỉ dùng các vô hướng trong $$K$$. Các tiên đề vẫn đúng với mọi vô hướng được phép, nên thu được một không gian vector trên $$K$$. Thao tác này gọi là **hạn chế vô hướng** (restriction of scalars). Chẳng hạn, khi xem $$\mathbb C$$ là không gian vector trên $$\mathbb R$$, mỗi $$z$$ viết duy nhất được dưới dạng $$a+bi$$ với $$a,b\in\mathbb R$$.

## 3. Không gian con và tổ hợp tuyến tính {#subspaces}

### 3.1. Tiêu chuẩn không gian con {#subspace-criterion}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian vector con)</p>

Cho $$E$$ là một không gian vector trên $$K$$. Một tập con $$F\subseteq E$$ là **không gian vector con** (vector subspace) nếu $$F$$ là nhóm con của $$(E,+)$$ và

$$
\forall\lambda\in K,\ \forall x\in F,\qquad \lambda x\in F .
$$

Hai phép toán của $$F$$ lấy từ $$E$$. Vì vậy mỗi tiên đề của không gian vector trên $$F$$ được thừa hưởng từ $$E$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tiêu chuẩn nhận biết không gian con)</p>

Một tập con khác rỗng $$F\subseteq E$$ là không gian con khi và chỉ khi nó đóng đối với các tổ hợp tuyến tính (linear combinations) của hai vector.

$$
\forall x,y\in F,\ \forall\lambda,\mu\in K,\qquad
\lambda x+\mu y\in F.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$F$$ là không gian con thì phép cộng và phép nhân vô hướng đều giữ các phần tử trong $$F$$. Ngược lại, lấy một $$x\in F$$. Điều kiện với hai hệ số bằng $$0_K$$ cho $$0_E\in F$$. Với $$x,y\in F$$ bất kỳ, chọn hệ số $$1_K,1_K$$ cho $$x+y\in F$$ và chọn $$-1_K,0_K$$ cho $$-x\in F$$. Vì vậy $$F$$ là nhóm con cộng. Lấy hệ số thứ hai bằng $$0_K$$ cho tính đóng dưới phép nhân vô hướng.

</details>

**Ví dụ 2 (Một mặt phẳng xác định bởi phương trình tuyến tính)**

Trong $$\mathbb R^3$$, xét $$F=\{(a,b,c):a+2b-c=0\}$$. Ta có $$(0,0,0)\in F$$. Nếu hai vector thỏa phương trình, tổ hợp tuyến tính với hệ số $$\lambda,\mu$$ có vế trái bằng $$\lambda\cdot0+\mu\cdot0=0$$. Do đó $$F$$ là không gian con. Ta cũng có thể mô tả cùng tập này bằng

$$
(a,b,c)=a(1,0,1)+b(0,1,2),\qquad a,b\in\mathbb R .
$$

Nếu thay vế phải của phương trình bằng $$1$$, tập nghiệm loại vector không và vì vậy không phải là không gian con. Trường vô hướng cũng quan trọng. Tập $$\mathbb R\subseteq\mathbb C$$ là không gian con trên $$\mathbb R$$, còn phép nhân $$i\cdot1=i$$ cho thấy tập này không đóng dưới vô hướng phức.

### 3.2. Tổ hợp tuyến tính và không gian con sinh {#linear-combinations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tổ hợp tuyến tính của một họ vector)</p>

Cho họ vector $$(v_i)_{i\in I}$$ trong không gian vector $$E$$ trên trường $$K$$. Một vector $$x\in E$$ là **tổ hợp tuyến tính** (linear combination) của họ này nếu tồn tại một họ hệ số $$(\lambda_i)_{i\in I}$$ trong $$K$$ sao cho

$$
\operatorname{supp}(\lambda)=\{i\in I:\lambda_i\ne0_K\},
\qquad
\lvert\operatorname{supp}(\lambda)\rvert<\infty,
\qquad
x=\sum_{i\in\operatorname{supp}(\lambda)}\lambda_i v_i.
$$

Ta gọi $$\operatorname{supp}(\lambda)$$ là **giá của họ hệ số** (support). Ký hiệu $$\sum_{i\in I}\lambda_i v_i$$ cũng chỉ tổng hữu hạn này. Nếu mọi hệ số bằng không, giá là tập rỗng và tổng bằng $$0_E$$. Với họ hữu hạn $$v_1,\ldots,v_n$$, có thể viết đơn giản $$x=\lambda_1v_1+\cdots+\lambda_nv_n$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Giao và không gian con sinh bởi một tập)</p>

Giao của một họ không gian con của $$E$$ là không gian con. Ta quy ước giao rỗng bằng $$E$$. Với $$A\subseteq E$$, **không gian con sinh bởi** $$A$$ (linear span), ký hiệu $$\operatorname{span}_K(A)$$, là giao của mọi không gian con chứa $$A$$. Ta có

$$
\operatorname{span}_K(A)
=\left\{\sum_{j=1}^{m}\lambda_jx_j:
  m\ge0,\ \lambda_j\in K,\ x_j\in A\right\},
$$

trong đó tổng rỗng bằng $$0_E$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mọi không gian con trong họ đều chứa $$0_E$$. Nếu $$x,y$$ thuộc giao thì mỗi không gian con đều chứa mọi tổ hợp $$\lambda x+\mu y$$, nên giao cũng chứa chúng. Vì $$E$$ chứa $$A$$, họ các không gian con dùng để định nghĩa $$\operatorname{span}_K(A)$$ luôn có phần tử.

Tập các tổng hữu hạn ở vế phải chứa $$A$$ và chứa $$0_E$$. Cộng hai tổng hay nhân một tổng với một vô hướng vẫn cho tổng hữu hạn cùng dạng, nên tập này là không gian con. Mọi không gian con chứa $$A$$ đều chứa các tổng ấy theo tính đóng. Vậy tập các tổng chính là không gian con nhỏ nhất chứa $$A$$.

</details>

### 3.3. Phụ thuộc và độc lập tuyến tính {#linear-dependence}

Một vector $v$ được gọi là phụ thuộc tuyến tính vào các vector $$(v_i)_{i \in I}$$ nếu $v$ là tổ hợp tuyến tính của $(v_i)_{i \in I}$

$$
  v = \sum_{i \in I} \lambda_i v_i
$$

Trong đó $\lambda_i \in K$. Lúc này ta có:

$$
  \sum_{i \in I} \lambda_i - v = 0
$$

Đặt $v_0 = v$ và $\lambda_0 = -1$, đẳng thức trên trở thành

$$
  \sum_{i \in \{0\} \cup I} \lambda_i v_i = 0
$$

Từ đây chúng ta có cách định nghĩa sau:

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phụ thuộc và độc lập tuyến tính)</p>

Họ $$(v_i)_{i\in I}$$ **phụ thuộc tuyến tính** (linearly dependent) trên $$K$$ nếu tồn tại một họ hệ số có giá hữu hạn, với ít nhất một hệ số khác không, sao cho

$$
\sum_{i\in I}\lambda_i v_i=0_E.
$$

Đẳng thức như vậy gọi là một **quan hệ phụ thuộc tuyến tính** (linear dependence relation). Họ $$(v_i)_{i\in I}$$ **độc lập tuyến tính** (linearly independent) trên $$K$$ nếu với mọi họ hệ số có giá hữu hạn,

$$
\sum_{i\in I}\lambda_i v_i=0_E
\quad\Longrightarrow\quad
\forall i\in I,\ \lambda_i=0_K.
$$

Họ rỗng độc lập tuyến tính.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Họ chứa vector không hoặc hai vector trùng nhau)</p>

Cho họ vector $$(v_i)_{i\in I}$$ trong không gian vector $$E$$ trên trường $$K$$. Họ **phụ thuộc tuyến tính** nếu thỏa ít nhất một trong hai điều kiện sau.

1. Tồn tại $$j\in I$$ sao cho $$v_j=0_E$$.
2. Tồn tại hai chỉ số $$i,j\in I$$ với $$i\ne j$$ và $$v_i=v_j$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$v_j=0_E$$, lấy $$\lambda_j=1_K$$ và đặt các hệ số còn lại bằng $$0_K$$. Khi đó $$\sum_{k\in I}\lambda_k v_k=v_j=0_E$$ và $$\lambda_j\ne0_K$$. Họ phụ thuộc tuyến tính.

Nếu $$v_i=v_j$$ với $$i\ne j$$, lấy $$\lambda_i=1_K$$, $$\lambda_j=-1_K$$ và đặt các hệ số còn lại bằng $$0_K$$. Khi đó $$\sum_{k\in I}\lambda_k v_k=v_i-v_j=0_E$$ và $$\lambda_i\ne0_K$$. Họ cũng phụ thuộc tuyến tính.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tiêu chuẩn phụ thuộc và tính duy nhất của hệ số)</p>

**(1)** Họ $$(v_i)_{i\in I}$$ phụ thuộc tuyến tính khi và chỉ khi có ít nhất một chỉ số $$j$$ sao cho

$$
v_j\in\operatorname{span}_K\bigl(\{v_i:i\in I,\ i\ne j\}\bigr).
$$

**(2)** Họ độc lập tuyến tính khi và chỉ khi mọi họ con hữu hạn đều độc lập tuyến tính.

**(3)** Họ độc lập tuyến tính khi và chỉ khi mỗi vector trong không gian con do họ sinh ra có duy nhất một họ hệ số có giá hữu hạn.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**(1)** Từ một quan hệ phụ thuộc, chọn một chỉ số $$j$$ có $$\lambda_j\ne0_K$$. Chuyển các hạng tử khác sang vế phải rồi chia cho $$\lambda_j$$ trong trường $$K$$.

$$
v_j=-\sum_{i\ne j}\frac{\lambda_i}{\lambda_j}v_i.
$$

Ngược lại, nếu $$v_j=\sum_{i\ne j}\mu_i v_i$$ với chỉ hữu hạn hệ số khác không, chuyển tất cả sang cùng một vế. Hệ số của $$v_j$$ bằng $$1_K$$, nên ta có một quan hệ phụ thuộc.

**(2)** Một quan hệ phụ thuộc chỉ dùng các vector có chỉ số nằm trong giá hữu hạn của họ hệ số. Ngược lại, một quan hệ phụ thuộc trên họ con hữu hạn cho quan hệ trên cả họ bằng cách đặt các hệ số còn lại bằng không.

**(3)** Nếu hai họ hệ số cho cùng một vector, lấy hiệu hai biểu diễn để được

$$
\sum_{i\in I}(\lambda_i-\mu_i)v_i=0_E.
$$

Họ hiệu có giá hữu hạn vì giá của nó nằm trong hợp hai giá ban đầu. Nếu họ vector độc lập, đẳng thức buộc mọi $$\lambda_i=\mu_i$$. Ngược lại, nếu mỗi vector có duy nhất một họ hệ số, điều này áp dụng cho $$0_E$$. Họ hệ số bằng không đã biểu diễn $$0_E$$, nên mọi quan hệ bằng không đều phải có tất cả hệ số bằng không.

</details>

**Ví dụ 3 (Tìm hệ số và kiểm tra phụ thuộc tuyến tính)**

Trở lại mặt phẳng ở Ví dụ 2, đặt $$v_1=(1,0,1)$$ và $$v_2=(0,1,2)$$. Muốn viết $$x=(2,-1,0)$$ dưới dạng $$\lambda v_1+\mu v_2$$, so từng tọa độ.

$$
\lambda v_1+\mu v_2=(\lambda,\mu,\lambda+2\mu)=(2,-1,0).
$$

Hai tọa độ đầu cho $$\lambda=2$$ và $$\mu=-1$$. Tọa độ cuối xác nhận $$2+2(-1)=0$$. Cũng bằng cách nhìn hai tọa độ đầu, nếu $$\lambda v_1+\mu v_2=0_E$$ thì $$\lambda=\mu=0_K$$. Vậy họ $$(v_1,v_2)$$ độc lập tuyến tính.

Thêm $$v_3=(1,1,3)$$. Ta thấy $$v_3=v_1+v_2$$, nên $$v_1+v_2-v_3=0_E$$ là một quan hệ phụ thuộc với hệ số $$(1,1,-1)$$. Khi dùng cả ba vector, $$x$$ có hai cách biểu diễn $$2v_1-v_2=3v_1-v_3$$. Điều này minh họa vì sao thêm một vector đã thuộc không gian con sinh bởi các vector cũ làm mất tính duy nhất của họ hệ số.

## 4. Không gian con bù và phép chiếu {#complements-and-projections}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tổng hai không gian con và không gian con bù)</p>

Với hai không gian con $$F,G\subseteq E$$, tổng của chúng là

$$
F+G=\{u+v:u\in F,\ v\in G\}.
$$

Đây là không gian con nhỏ nhất chứa cả $$F$$ và $$G$$. Ta gọi $$G$$ là một **không gian con bù** (complement) của $$F$$ trong $$E$$ nếu $$F+G=E$$ và $$F\cap G=\{0_E\}$$. Khi đó viết $$E=F\oplus G$$ và gọi đây là một **tổng trực tiếp trong** (internal direct sum).

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Phân tích duy nhất thành hai thành phần)</p>

Hai không gian con $$F,G$$ bù nhau trong $$E$$ khi và chỉ khi mỗi $$x\in E$$ có duy nhất một cặp $$(u,v)\in F\times G$$ sao cho $$x=u+v$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trước hết, $$F+G$$ là không gian con vì

$$
\lambda(u_1+v_1)+\mu(u_2+v_2)
=(\lambda u_1+\mu u_2)+(\lambda v_1+\mu v_2)\in F+G
$$

với $$u_1,u_2\in F$$ và $$v_1,v_2\in G$$. Tổng chứa $$F,G$$ bằng cách lấy thành phần còn lại bằng $$0_E$$. Mọi không gian con chứa cả hai phải chứa mọi tổng $$u+v$$, nên $$F+G$$ là không gian con nhỏ nhất có tính chất đó.

Điều kiện $$F+G=E$$ bảo đảm tồn tại phân tích của mỗi $$x$$. Nếu $$u+v=u'+v'$$ thì $$u-u'=v'-v\in F\cap G$$. Khi giao chỉ gồm vector không, hai thành phần tương ứng bằng nhau. Ngược lại, nếu mọi phân tích đều duy nhất và $$z\in F\cap G$$, từ $$z+(-z)=0_E+0_E$$ suy ra $$z=0_E$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ánh xạ tuyến tính, hạt nhân và ảnh)</p>

Cho $$E,H$$ là hai không gian vector trên cùng trường $$K$$. Ánh xạ $$T\colon E\to H$$ là **tuyến tính** (linear) nếu $$T(\lambda x+\mu y)=\lambda T(x)+\mu T(y)$$ với mọi $$x,y\in E$$ và $$\lambda,\mu\in K$$. Hạt nhân (kernel) và ảnh (image) của $$T$$ là

$$
\ker T=\{x\in E:T(x)=0_H\},\qquad
\operatorname{im}T=\{T(x): x\in E\}.
$$

Tính tuyến tính bảo đảm cả hai tập đều chứa vector không và đóng đối với tổ hợp tuyến tính. Một ánh xạ tuyến tính $$E\to E$$ gọi là tự đồng cấu (endomorphism). Một ánh xạ tuyến tính song ánh gọi là đẳng cấu (isomorphism).

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phép chiếu của một tổng trực tiếp)</p>

Cho $$E=F\oplus G$$. Với phân tích duy nhất $$x=u+v$$, $$u\in F$$ và $$v\in G$$, đặt $$p(x)=u$$ và $$q(x)=v$$. Ta gọi $$p$$ là **phép chiếu lên** $$F$$ **theo phương** $$G$$ (projection onto $$F$$ along $$G$$), và tương tự cho $$q$$. Hai ánh xạ tuyến tính này thỏa

$$
\begin{aligned}
p+q&=\operatorname{id}_E,&
p^2&=p,&q^2&=q,&p\circ q&=q\circ p=0,\\
\operatorname{im}p&=F=\ker q,&
\operatorname{im}q&=G=\ker p .
\end{aligned}
$$

Ở đây $$p^2=p\circ p$$ và $$0$$ ở hàng đầu là ánh xạ không.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Viết $$x=u_x+v_x$$ và $$y=u_y+v_y$$ theo tổng trực tiếp. Khi đó $$\lambda x+\mu y$$ có thành phần trong $$F$$ là $$\lambda u_x+\mu u_y$$ và thành phần trong $$G$$ là $$\lambda v_x+\mu v_y$$. Tính duy nhất của phân tích cho tính tuyến tính của $$p,q$$.

Với $$u\in F$$, phân tích là $$u+0_E$$, nên $$p(u)=u$$ và $$q(u)=0_E$$. Với $$v\in G$$, ta có $$p(v)=0_E$$ và $$q(v)=v$$. Áp dụng các công thức này cho $$p(x),q(x)$$ cho các đẳng thức về hợp thành và ảnh. Cuối cùng, $$p(x)=0_E$$ đúng khi thành phần $$F$$ bằng không, tức $$x\in G$$. Tương tự $$\ker q=F$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đặc trưng phép chiếu bằng tính lũy đẳng)</p>

Một tự đồng cấu $$p\colon E\to E$$ là một **toán tử chiếu** (projection operator) nếu $$p^2=p$$, gọi là điều kiện lũy đẳng (idempotence). Khi đó

$$
E=\operatorname{im}p\oplus\ker p,\qquad
\operatorname{im}(\operatorname{id}_E-p)=\ker p,
$$

và $$p$$ là phép chiếu lên $$\operatorname{im}p$$ theo phương $$\ker p$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với mọi $$x\in E$$, viết $$x=p(x)+(x-p(x))$$. Thành phần thứ nhất ở trong ảnh. Thành phần thứ hai ở trong hạt nhân vì $$p(x-p(x))=p(x)-p^2(x)=0_E$$. Nếu $$z\in\operatorname{im}p\cap\ker p$$, viết $$z=p(y)$$ thì $$p(z)=p^2(y)=p(y)=z$$, còn $$z\in\ker p$$ cho $$p(z)=0_E$$. Vậy giao chỉ gồm vector không và phân tích là duy nhất.

Lập luận cũng cho thấy $$\operatorname{id}_E-p$$ nhận giá trị trong $$\ker p$$. Với $$z\in\ker p$$, ta có $$(\operatorname{id}_E-p)(z)=z$$, nên ảnh của ánh xạ này đúng bằng $$\ker p$$.

</details>

**Ví dụ 4 (Chiếu lên một đường thẳng theo phương của đường khác)**

Trong $$\mathbb R^2$$, đặt $$F=\{(a,0):a\in\mathbb R\}$$ và $$G=\{(b,b):b\in\mathbb R\}$$. Mỗi $$(x,y)$$ tách duy nhất thành

$$
(x,y)=(x-y,0)+(y,y).
$$

Vậy phép chiếu lên $$F$$ theo phương $$G$$ là $$p(x,y)=(x-y,0)$$. Ta kiểm tra $$p(p(x,y))=p(x-y,0)=(x-y,0)$$ và $$p(x,y)=0$$ đúng khi $$x=y$$.

Hình dưới lấy $$z=(4,2)$$. Hai mũi tên xuất phát từ $$O$$ dọc theo $$F$$ và $$G$$ lần lượt biểu diễn $$p(z)=(2,0)$$ và $$q(z)=(2,2)$$. Cộng hai thành phần cho lại $$z=p(z)+q(z)$$.

<figure class="article-figure">
  <img src="{{ '/assets/vector-direct-sum-projection.png' | relative_url }}" alt="Mặt phẳng tọa độ với F là trục hoành và G là đường chéo x₂ = x₁. Từ z = (4, 2), mũi tên nét đứt song song với G tới p(z) = (2, 0), còn mũi tên nét đứt song song với F tới q(z) = (2, 2).">
  <figcaption>Để chiếu lên F, đi từ đầu mút của z theo đường song song với G. Để chiếu lên G, đi theo đường song song với F.</figcaption>
</figure>

Nếu chọn trục tung làm không gian con bù của $$F$$ thì phép chiếu tương ứng là $$(x,y)\mapsto(x,0)$$. Cùng một không gian đích có thể có những phép chiếu khác nhau, vì thành phần mà phép chiếu loại bỏ phụ thuộc vào không gian con bù.

**Ví dụ 5 (Tách một hàm thành phần chẵn và phần lẻ)**

Trên $$E=\mathbb R^{\mathbb R}$$, xét $$J(f)(t)=f(-t)$$. Ánh xạ $$J$$ tuyến tính và $$J^2=\operatorname{id}_E$$. Đặt

$$
p=\frac{\operatorname{id}_E+J}{2},\qquad
q=\frac{\operatorname{id}_E-J}{2}.
$$

Khai triển cho $$p^2=(\operatorname{id}_E+2J+J^2)/4=p$$, và tương tự $$q^2=q$$. Cụ thể, $$p(f)(t)=(f(t)+f(-t))/2$$ là hàm chẵn, còn $$q(f)(t)=(f(t)-f(-t))/2$$ là hàm lẻ. Nếu $$f$$ đã chẵn thì $$p(f)=f$$. Nếu $$f$$ đã lẻ thì $$q(f)=f$$. Do đó hai ảnh đúng bằng các không gian con hàm chẵn và hàm lẻ, và $$f=p(f)+q(f)$$ là phân tích duy nhất.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Không gian con bù của hạt nhân)</p>

Cho $$T\colon E\to H$$ tuyến tính và giả sử $$E=\ker T\oplus S$$. Khi đó hạn chế (restriction) của $$T$$ vào $$S$$ cho đẳng cấu $$T\colon S\to\operatorname{im}T$$. Đặc biệt, hai không gian con bù của cùng một không gian con $$N\subseteq E$$ đẳng cấu với nhau.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$s\in S$$ và $$T(s)=0_H$$ thì $$s\in S\cap\ker T=\{0_E\}$$. Vì vậy ánh xạ hạn chế đơn ánh. Mặt khác, mỗi $$y\in\operatorname{im}T$$ có dạng $$y=T(x)$$. Viết $$x=n+s$$ với $$n\in\ker T$$ và $$s\in S$$. Khi đó $$y=T(n)+T(s)=T(s)$$, nên ánh xạ hạn chế toàn ánh lên ảnh.

Nếu $$S_1,S_2$$ đều bù cho $$N$$, lấy $$T$$ là phép chiếu lên $$S_1$$ theo phương $$N$$. Khi đó $$\ker T=N$$ và $$\operatorname{im}T=S_1$$. Hạn chế $$T$$ vào $$S_2$$ cho đẳng cấu $$S_2\to S_1$$.

</details>

**Nhận xét 2 (Hạt nhân và ảnh của tự đồng cấu)**

Công thức $$E=\operatorname{im}p\oplus\ker p$$ ở trên dùng điều kiện $$p^2=p$$. Chẳng hạn, với $$T(x,y)=(y,0)$$ trên $$\mathbb R^2$$, cả $$\ker T$$ và $$\operatorname{im}T$$ đều bằng trục hoành. Một không gian con bù của $$\ker T$$ là trục tung, và hạn chế của $$T$$ gửi trục tung đẳng cấu lên trục hoành.

## 5. Tích và tổng trực tiếp ngoài {#products-and-external-sums}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian vector tích)</p>

Cho tập chỉ số $$I$$ và một họ không gian vector $$(V_i,+_i,\cdot_i)_{i\in I}$$ trên cùng trường $$K$$. **Không gian vector tích** (product of vector spaces) là bộ $$(V,+_V,\cdot_V)$$ được xác định như sau.

**(1) Tập các vector.** Mỗi phần tử của $$V$$ là một họ có đúng một tọa độ $$x_i\in V_i$$ tại mỗi chỉ số $$i\in I$$.

$$
V=\prod_{i\in I}V_i
=\bigl\{(x_i)_{i\in I}:\ \forall i\in I,\ x_i\in V_i\bigr\}.
$$

Hai họ $$x=(x_i)_{i\in I}$$ và $$y=(y_i)_{i\in I}$$ bằng nhau khi và chỉ khi $$x_i=y_i$$ với mọi $$i\in I$$.

**(2) Hai phép toán.** Phép cộng $$+_V\colon V\times V\to V$$ và phép nhân vô hướng $$\cdot_V\colon K\times V\to V$$ được định nghĩa theo từng tọa độ. Với $$x,y\in V$$ và $$\lambda\in K$$,

$$
x+_V y=(x_i+_i y_i)_{i\in I},\qquad
\lambda\cdot_V x=(\lambda\cdot_i x_i)_{i\in I}.
$$

Mỗi tọa độ ở vế phải thuộc đúng $$V_i$$, nên cả hai phép toán nhận giá trị trong $$V$$. Vector không và vector đối được cho bởi

$$
0_V=(0_{V_i})_{i\in I},\qquad -x=(-x_i)_{i\in I}.
$$

Hai vế của mỗi tiên đề không gian vector có cùng tọa độ thứ $$i$$ vì tiên đề tương ứng đúng trong $$V_i$$. Do đó các tiên đề đúng trong $$V$$. Nếu $$I=\varnothing$$, tích chỉ gồm họ rỗng và là không gian không.

**(3) Phép chiếu tọa độ.** Với mỗi $$i\in I$$, **phép chiếu tọa độ** (coordinate projection) là ánh xạ

$$
\pi_i\colon V\to V_i,\qquad (x_j)_{j\in I}\mapsto x_i.
$$

Hai công thức ở (2) cho thấy $$\pi_i(x+_V y)=\pi_i(x)+_i\pi_i(y)$$ và $$\pi_i(\lambda\cdot_V x)=\lambda\cdot_i\pi_i(x)$$. Vì vậy $$\pi_i$$ là ánh xạ tuyến tính.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tổng trực tiếp ngoài và giá hữu hạn)</p>

**Giá** (support) của họ $$x=(x_i)_{i\in I}$$ là tập $$\operatorname{supp}(x)=\{i\in I:x_i\ne0_{V_i}\}$$. **Tổng trực tiếp ngoài** (external direct sum) là không gian con của tích gồm các họ có giá hữu hạn.

$$
\bigoplus_{i\in I}V_i
=\left\{x\in\prod_{i\in I}V_i:\#\operatorname{supp}(x)<\infty\right\}.
$$

Thật vậy, giá của $$\lambda x+\mu y$$ nằm trong hợp $$\operatorname{supp}(x)\cup\operatorname{supp}(y)$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phép nhúng chính tắc vào tổng trực tiếp ngoài)</p>

Cố định $$i\in I$$. **Phép nhúng chính tắc** (canonical inclusion) của $$V_i$$ vào tổng trực tiếp ngoài là ánh xạ

$$
\iota_i\colon V_i\longrightarrow\bigoplus_{j\in I}V_j,\qquad
v\longmapsto (y_j)_{j\in I},
\qquad
y_j=
\begin{cases}
v,&j=i,\\
0_{V_j},&j\ne i.
\end{cases}
$$

Vì $$\operatorname{supp}(\iota_i(v))\subseteq\{i\}$$, họ $$\iota_i(v)$$ luôn thuộc tổng trực tiếp ngoài. Chẳng hạn, trong $$V_1\oplus V_2\oplus V_3$$, với $$v\in V_2$$, ta có $$\iota_2(v)=(0_{V_1},v,0_{V_3})$$.

Ở tọa độ $$i$$, ánh xạ $$\iota_i$$ giữ nguyên vector đầu vào. Ở mọi tọa độ khác, nó cho vector không của không gian tương ứng. Vì các phép toán trên tổng trực tiếp được thực hiện theo từng tọa độ, $$\iota_i$$ tuyến tính. Gọi $$\pi_j$$ là phép chiếu tọa độ thứ $$j$$ hạn chế trên tổng trực tiếp. Khi đó

$$
\pi_i\circ\iota_i=\operatorname{id}_{V_i},\qquad
\pi_j\circ\iota_i=0_{V_i\to V_j}\quad(j\ne i),
$$

trong đó $$0_{V_i\to V_j}$$ là ánh xạ không. Đẳng thức đầu cho thấy có thể lấy lại $$v$$ bằng cách chiếu $$\iota_i(v)$$ lên tọa độ $$i$$, nên $$\iota_i$$ đơn ánh.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ánh xạ tuyến tính vào tích và ra khỏi tổng trực tiếp ngoài)</p>

Với một không gian vector $$A$$ và một họ ánh xạ tuyến tính $$f_i\colon A\to V_i$$, có duy nhất $$f\colon A\to\prod_{i\in I}V_i$$ tuyến tính sao cho $$\pi_i\circ f=f_i$$ với mọi $$i$$. Với một không gian vector $$B$$ và một họ ánh xạ tuyến tính $$g_i\colon V_i\to B$$, có duy nhất $$g\colon\bigoplus_{i\in I}V_i\to B$$ tuyến tính sao cho $$g\circ\iota_i=g_i$$ với mọi $$i$$. Hai công thức tương ứng là

$$
f(a)=\bigl(f_i(a)\bigr)_{i\in I},\qquad
g(x)=\sum_{i\in\operatorname{supp}(x)}g_i(x_i).
$$

Đây là các **tính chất phổ dụng** (universal properties) của tích và tổng trực tiếp ngoài.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với tích, điều kiện $$\pi_i\circ f=f_i$$ xác định từng tọa độ của $$f(a)$$, nên xác định duy nhất $$f(a)$$. Công thức đã cho tạo đúng họ tọa độ cần tìm. Tính tuyến tính kiểm tra theo từng tọa độ vì mỗi $$f_i$$ tuyến tính.

Với tổng trực tiếp ngoài, mỗi $$x$$ viết được dưới dạng tổng hữu hạn $$x=\sum_{i\in\operatorname{supp}(x)}\iota_i(x_i)$$. Vì vậy mọi ánh xạ tuyến tính mở rộng các $$g_i$$ đều phải thỏa công thức đã nêu. Ngược lại, công thức này cho một tổng hữu hạn. Khi kiểm tra $$g(\lambda x+\mu y)$$, ta có thể lấy tổng trên hợp giá của $$x,y$$ và điền các thành phần bằng không. Tính tuyến tính của từng $$g_i$$ cho $$g(\lambda x+\mu y)=\lambda g(x)+\mu g(y)$$. Với $$x=\iota_i(v)$$, công thức rút còn $$g_i(v)$$.

</details>

**Ví dụ 6 (Dãy tùy ý và dãy có giá hữu hạn)**

Nếu $$I$$ hữu hạn thì mọi họ đều có giá hữu hạn, nên tích và tổng trực tiếp ngoài là cùng một không gian vector. Nếu lấy $$V_i=K$$ với $$i\in\mathbb N$$, dãy $$(1_K,1_K,\ldots)$$ thuộc tích $$K^{\mathbb N}$$. Giá của nó là toàn bộ $$\mathbb N$$, nên nó nằm ngoài tổng trực tiếp ngoài $$K^{(\mathbb N)}$$.

Phép lấy hệ số $$\sum_n a_nT^n\mapsto(a_n)_{n\in\mathbb N}$$ cho đẳng cấu không gian vector $$K[T]\cong K^{(\mathbb N)}$$. Tính đơn ánh theo từ việc các hệ số xác định duy nhất đa thức. Tính toàn ánh theo từ việc mỗi dãy có giá hữu hạn dựng được một tổng hữu hạn các đơn thức. Hai phép toán đều được thực hiện theo từng hệ số.

Ký hiệu $$K^{(I)}$$ chỉ không gian các họ hệ số trong $$K$$ có giá hữu hạn. Với họ vector $$(v_i)_{i\in I}$$, áp dụng tính chất phổ dụng của tổng trực tiếp ngoài cho các ánh xạ $$K\to E$$, $$\lambda\mapsto\lambda v_i$$, ta được ánh xạ tuyến tính

$$
A_v\colon K^{(I)}\to E,\qquad
(\lambda_i)_{i\in I}\mapsto\sum_{i\in I}\lambda_i v_i.
$$

Ảnh của $$A_v$$ là không gian con sinh bởi họ $$(v_i)$$. Hạt nhân gồm các họ hệ số cho tổng bằng $$0_E$$, nên $$A_v$$ đơn ánh đúng khi $$(v_i)$$ độc lập tuyến tính. Ánh xạ toàn ánh lên $$E$$ đúng khi họ sinh ra $$E$$.

## 6. Tổng trong và tổng trực tiếp trong {#internal-sums}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tổng của một họ không gian con)</p>

Cho $$(E_i)_{i\in I}$$ là một họ không gian con của cùng một không gian $$E$$. **Tổng trong** (internal sum) của họ là tập các tổng hữu hạn của những vector lấy từ từng $$E_i$$. Nó cũng là không gian con sinh bởi hợp của họ.

$$
\sum_{i\in I}E_i
=\left\{\sum_{i\in J}x_i:
      J\subseteq I,\ \lvert J\rvert<\infty,\ x_i\in E_i\right\}
=\operatorname{span}_K\left(\bigcup_{i\in I}E_i\right).
$$

Mỗi tổ hợp tuyến tính của các phần tử của hợp có thể gom theo chỉ số $$i$$ vì $$E_i$$ đóng đối với các tổ hợp tuyến tính. Do đó vế phải và tập các tổng hữu hạn trùng nhau.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tiêu chuẩn tổng trực tiếp trong)</p>

Ánh xạ cộng chính tắc (canonical sum map)

$$
s\colon\bigoplus_{i\in I} E_i\longrightarrow E,\qquad
(x_i)_{i\in I}\longmapsto\sum_{i\in I}x_i
$$

có ảnh là $$\sum_{i\in I}E_i$$. Ba điều kiện sau tương đương.

1. Ánh xạ $$s$$ đơn ánh.
2. Mỗi vector trong $$\sum_i E_i$$ có duy nhất một họ thành phần $$(x_i)_{i\in I}$$ có giá hữu hạn.
3. Với mọi $$i\in I$$, $$E_i\cap\sum_{j\ne i}E_j=\{0_E\}$$.

Khi các điều kiện đó đúng, tổng trong được gọi là tổng trực tiếp trong và cũng viết $$\bigoplus_{i\in I}E_i$$. Nếu thêm $$\sum_i E_i=E$$ thì $$s$$ là đẳng cấu từ tổng trực tiếp ngoài lên $$E$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Ánh xạ $$s$$ chỉ cộng hữu hạn thành phần khác không của mỗi họ, nên xác định tốt và tuyến tính. Ảnh của nó đúng bằng tập các tổng hữu hạn. Vì vậy đơn ánh tương đương với tính duy nhất của họ thành phần của mỗi vector trong ảnh.

Giả sử $$s$$ đơn ánh. Nếu $$z\in E_i\cap\sum_{j\ne i}E_j$$, viết $$z=\sum_{j\ne i}x_j$$ với chỉ hữu hạn $$x_j\ne0_E$$. Họ có thành phần $$z$$ ở vị trí $$i$$ và $$-x_j$$ ở mọi vị trí khác có tổng bằng $$0_E$$. Từ tính đơn ánh, mọi thành phần bằng không, đặc biệt $$z=0_E$$.

Ngược lại, nếu mọi giao như trên chỉ chứa vector không và $$\sum_i x_i=0_E$$, thì với mỗi $$i$$, $$x_i=-\sum_{j\ne i}x_j\in E_i\cap\sum_{j\ne i}E_j$$. Do vậy mọi $$x_i=0_E$$, hạt nhân của $$s$$ tầm thường và $$s$$ đơn ánh.

</details>

**Ví dụ 7 (Ba đường thẳng có giao từng đôi bằng không)**

Trong $$\mathbb R^2$$, lấy

$$
E_1=\mathbb R(1,0),\qquad E_2=\mathbb R(0,1),\qquad E_3=\mathbb R(1,1).
$$

Hai đường bất kỳ trong ba đường có giao bằng $$\{0\}$$. Tuy nhiên $$E_3\subseteq E_1+E_2$$, và vector $$(1,1)$$ có cả hai phân tích

$$
(1,1)=(1,0)+(0,1)+(0,0)
     =(0,0)+(0,0)+(1,1).
$$

Vì vậy tổng của ba đường không trực tiếp. Khi có từ ba không gian con trở lên, điều kiện phải kiểm tra là giao của mỗi không gian con với **tổng của tất cả các không gian còn lại**.

**Nhận xét 3 (Tổng trực tiếp của các đường sinh bởi vector)**

Cho một họ vector khác không $$(v_i)_{i\in I}$$ trong $$E$$ và đặt $$E_i=Kv_i$$. Mỗi thành phần $$x_i\in E_i$$ viết được duy nhất dưới dạng $$x_i=\lambda_i v_i$$. Do đó tổng $$\sum_i Kv_i$$ là tổng trực tiếp đúng khi mọi quan hệ hữu hạn $$\sum_i\lambda_i v_i=0_E$$ đều buộc tất cả $$\lambda_i=0_K$$. Đây là điều kiện **độc lập tuyến tính** (linear independence) của họ $$(v_i)$$. Nếu tổng trực tiếp còn bằng cả $$E$$, họ $$(v_i)$$ là một **cơ sở** (basis) của $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các phép chiếu và ánh xạ bảo toàn từng thành phần)</p>

Nếu $$E=E_1\oplus\cdots\oplus E_n$$, phép lấy thành phần $$p_i(x)=x_i$$ là phép chiếu lên $$E_i$$ theo phương $$\sum_{j\ne i}E_j$$. Các phép chiếu thỏa

$$
\sum_{i=1}^n p_i=\operatorname{id}_E,\qquad p_i^2=p_i,\qquad p_i\circ p_j=0\quad(i\ne j).
$$

Cho mỗi $$i$$ một tự đồng cấu $$T_i\colon E_i\to E_i$$. Tồn tại duy nhất tự đồng cấu $$T\colon E\to E$$ có hạn chế vào $$E_i$$ bằng $$T_i$$. Ta viết $$T=\bigoplus_{i=1}^nT_i$$. Mọi tự đồng cấu $$T$$ thỏa $$T(E_i)\subseteq E_i$$ với mọi $$i$$ đều có dạng này.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Viết $$x=x_i+\sum_{j\ne i}x_j$$. Tiêu chuẩn tổng trực tiếp cho biết hai không gian con trong phép tách này bù nhau. Vì vậy $$p_i$$ là phép chiếu đã nêu. Tổng các $$p_i(x)$$ bằng $$x$$. Hai đẳng thức về hợp thành theo từ việc $$p_i$$ là đồng nhất trên $$E_i$$ và bằng không trên mỗi $$E_j$$ với $$j\ne i$$.

Tính tuyến tính buộc $$T(x)=\sum_{i=1}^{n}T_i(x_i)$$. Công thức đó lại định nghĩa một ánh xạ tuyến tính vì các phép lấy thành phần $$p_i$$ và các $$T_i$$ đều tuyến tính. Với $$x\in E_i$$, chỉ thành phần thứ $$i$$ có thể khác không, nên hạn chế đúng bằng $$T_i$$. Ngược lại, nếu $$T(E_i)\subseteq E_i$$ với mọi $$i$$, các hạn chế cho ngay họ tự đồng cấu $$T_i$$. Với một họ khác $$(U_i)$$, hợp thành tương ứng được tính theo từng thành phần, vì $$T_i(x_i)$$ vẫn nằm trong $$E_i$$.

</details>

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
