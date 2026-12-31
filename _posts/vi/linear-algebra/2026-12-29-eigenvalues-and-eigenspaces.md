---
title: "Không gian con riêng"
slug: eigenvalues-and-eigenspaces
topics: [linear-algebra]
order: 80
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Cho một đồng cấu trên không gian vector $E$, các nhà nghiên cứu thường quan tâm đến các vector $x \in E$ mà khi đưa qua hàm số $f$ chúng ta thu được một đồng dạng của $x$, tức là

$$
     \exists \lambda \in K, \quad f(x) = \lambda x
$$

Không gian các vector có dạng này cũng lập thành một không gian con tương ứng với vô hướng $\lambda$, được gọi là không gian con riêng tương ứng với trị riêng $\lambda$. Việc nghiên cứu không gian con riêng mang lại nhiều ứng dụng thú vị, chẳng hạn như kỹ thuật phân tích thành phần chính và giảm chiều dữ liệu bằng PCA, hoặc thu gọn ma trận về dạng chéo giúp cho việc tính toán trong ma trận đỡ tốn chi phí tính toán hơn. Sinh viên cần nắm rõ các nội dung về [Định thức]({{ '/vi/writing/linear-algebra/determinants/' | relative_url }}#endomorphism-determinant) và [Đa thức]({{ '/vi/writing/algebra/polynomials/' | relative_url }}#factorization-theorem) trước khi tiến hành khảo sát về không gian con riêng và các tính chất liên quan.

## 2. Trị riêng, vector riêng và không gian riêng {#eigenvalues-and-eigenspaces}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Trị riêng và không gian riêng)</p>

Cho $$E\ne\{0_E\}$$ là một không gian vector trên trường $$K$$ và $$T:E\to E$$ tuyến tính. Một vô hướng $$\lambda\in K$$ là **trị riêng** (eigenvalue) nếu tồn tại $$x\in E\setminus\{0_E\}$$ sao cho $$T(x)=\lambda x$$. Mỗi $$x$$ như vậy là một **vector riêng** (eigenvector) ứng với $$\lambda$$. Với mọi $$\lambda\in K$$, đặt

$$
E_\lambda(T)=\ker(T-\lambda\operatorname{id}_E)
=\{x\in E:T(x)=\lambda x\}.
$$

Khi $$E_\lambda(T)\ne\{0_E\}$$, đây là **không gian riêng** (eigenspace) ứng với trị riêng $$\lambda$$. Không gian riêng luôn chứa vector không $0_E$. Các vector riêng của $$\lambda$$ là các phần tử khác không của không gian này.

</div>

Nếu $$x\ne0_E$$ và $$T(x)=\lambda x=\mu x$$ thì $$(\lambda-\mu)x=0_E$$, suy ra $$\lambda=\mu$$. Mỗi vector riêng vì vậy xác định duy nhất trị riêng của nó. Với $$x\in E_\lambda(T)$$, ta có $$T(x)=\lambda x\in E_\lambda(T)$$. Do đó không gian riêng là một không gian con bất biến (invariant subspace) và $$T\vert_{E_\lambda(T)}=\lambda\operatorname{id}_{E_\lambda(T)}$$. Riêng $$\lambda=0$$ cho $$E_0(T)=\ker T$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Phổ và tập trị riêng trong hữu hạn chiều)</p>

**Phổ** (spectrum) của $$T$$ trên $$K$$, ký hiệu $$\operatorname{Sp}_K(T)$$, là tập các $$\lambda\in K$$ sao cho $$T-\lambda\operatorname{id}_E$$ không khả nghịch. Mọi trị riêng đều thuộc phổ. Nếu $$\dim_K(E)<\infty$$, phổ bằng tập các trị riêng.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$U_\lambda=T-\lambda\operatorname{id}_E$$. Nếu $$\ker U_\lambda\ne\{0_E\}$$ thì $$U_\lambda$$ không đơn ánh, nên $$\lambda\in\operatorname{Sp}_K(T)$$. Giả sử $$n=\dim_K(E)<\infty$$. Công thức hạng cho

$$
\dim_K(\ker U_\lambda)+\dim_K(\operatorname{im}U_\lambda)=n
\quad(n=\dim_K(E)).
$$

Do $$\operatorname{im}U_\lambda\subseteq E$$, điều kiện $$\dim_K(\ker U_\lambda)=0$$ tương đương với $$\operatorname{im}U_\lambda=E$$. Do đó $$U_\lambda$$ khả nghịch khi và chỉ khi $$\ker U_\lambda=\{0_E\}$$. Suy ra

$$
\lambda\in\operatorname{Sp}_K(T)
\iff \ker U_\lambda\ne\{0_E\}
\iff \lambda\text{ là trị riêng của }T.
$$

</details>

**Ví dụ 1 (Phổ trong vô hạn chiều).** Trên $$K[X]$$, xét $$T(f)=Xf$$. Nếu $$Xf=0$$ thì $$f=0$$, vì tích hai đa thức khác không vẫn khác không. Mặt khác, mọi đa thức trong ảnh của $$T$$ đều có hệ số tự do bằng không, nên $$1$$ không thuộc ảnh. Do đó $$0$$ thuộc phổ, còn $$E_0(T)=\{0\}$$ nên $$0$$ không phải trị riêng.

## 3. Đa thức đặc trưng {#characteristic-polynomial}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đa thức đặc trưng)</p>

Cho $$E$$ có số chiều hữu hạn $$n\ge1$$. Với $$A=[T]_{\mathcal B}$$ trong một cơ sở có thứ tự $$\mathcal B$$, đặt

$$
\chi_T(X)=\chi_A(X)=\det(A-XI_n)\in K[X].
$$

Quy ước này cho hệ số cao nhất $$(-1)^n$$. Nếu dùng đa thức monic $$\det(XI_n-A)$$, ta được $$(-1)^n\chi_A(X)$$. Hai quy ước có cùng nghiệm và cùng bội của mỗi nghiệm.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất biến qua đổi cơ sở và tiêu chuẩn trị riêng)</p>

Đa thức $$\chi_T$$ không phụ thuộc vào cơ sở. Với mỗi $$\lambda\in K$$,

$$
\chi_T(\lambda)=\det(T-\lambda\operatorname{id}_E),\qquad
\chi_T(\lambda)=0_K\ \Longleftrightarrow\ E_\lambda(T)\ne\{0_E\}.
$$

Do đó các trị riêng của $$T$$ trên $$K$$ là các nghiệm của $$\chi_T$$ trong $$K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cho $$A,B$$ là hai ma trận của $$T$$ với $$B=P^{-1}AP$$. Trong $$M_n(K(X))$$, dùng $$P^{-1}I_n P=I_n$$ và tính nhân của định thức.

$$
\begin{aligned}
B-XI_n&=P^{-1}(A-XI_n)P,\\
\det(B-XI_n)&=\det(P^{-1})\det(A-XI_n)\det P
=\det(A-XI_n).
\end{aligned}
$$

Vì hai vế của đẳng thức định thức thuộc $$K[X]$$, $$\chi_T$$ độc lập với cơ sở. Với $$\lambda\in K$$, phép thế $$X\mapsto\lambda$$ bảo toàn tổng và tích trong công thức Leibniz, nên $$\chi_T(\lambda)=\det(A-\lambda I_n)$$. Ma trận $$A-\lambda I_n$$ biểu diễn $$T-\lambda\operatorname{id}_E$$. Tiêu chuẩn khả nghịch và công thức hạng cho

$$
\begin{aligned}
\chi_T(\lambda)&=\det(A-\lambda I_n)=\det(T-\lambda\operatorname{id}_E),\\
\chi_T(\lambda)=0_K
&\iff \ker(T-\lambda\operatorname{id}_E)\ne\{0_E\}.
\end{aligned}
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Hệ số của đa thức đặc trưng)</p>

Ký hiệu $$A[I,I]$$ là ma trận con lấy hàng và cột theo cùng tập chỉ số $$I\subseteq\{1,\ldots,n\}$$, và quy ước $$\det A[\varnothing,\varnothing]=1_K$$. Khi đó

$$
\chi_A(X)=\sum_{k=0}^n(-X)^{n-k}
\sum_{\substack{I\subseteq\{1,\ldots,n\}\\ \lvert I\rvert=k}}
\det A[I,I].
$$

Đa thức có bậc $$n$$, hệ số của $$X^{n-1}$$ là $$(-1)^{n-1}\operatorname{tr}A$$, hệ số tự do là $$\det A$$. Nếu $$K$$ đóng đại số thì $$\chi_T$$ có ít nhất một nghiệm trong $$K$$, nên $$T$$ có ít nhất một trị riêng.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Khai triển theo các cột $$A_j-Xe_j$$, chọn $$A_j$$ tại các vị trí thuộc $$I$$ và tách $$-X$$ ra khỏi từng cột còn lại.

$$
\det(A-XI_n)=\sum_{I\subseteq\{1,\ldots,n\}}
(-X)^{n-\lvert I\rvert}\det M_I,\qquad
(M_I)_j=\begin{cases}A_j&j\in I,\\e_j&j\notin I.\end{cases}
$$

Trong tổng Leibniz của $$M_I$$, tích bằng không nếu tồn tại $$j\notin I$$ sao cho $$\sigma(j)\ne j$$. Các hoán vị cố định mọi $$j\notin I$$ tương ứng song ánh với các hoán vị của $$I$$. Dấu không đổi khi mở rộng một hoán vị của $$I$$ bằng các điểm bất động. Vì thế

$$
\det M_I=\sum_{\substack{\sigma\in S_n\\\sigma(j)=j\ (j\notin I)}}
      \operatorname{sgn}(\sigma)\prod_{j\in I}a_{\sigma(j),j}
     =\det A[I,I].
$$

Gom các số hạng theo $$k=\lvert I\rvert$$ cho công thức trong mệnh đề. Với $$[X^j]$$ ký hiệu phép lấy hệ số của $$X^j$$, các trường hợp $$k=0,1,n$$ cho

$$
[X^n]\chi_T=(-1)^n,\qquad
[X^{n-1}]\chi_T=(-1)^{n-1}\sum_{i=1}^n a_{ii},\qquad
[X^0]\chi_T=\det A.
$$

Vì $$[X^n]\chi_T\ne0_K$$ và $$n\ge1$$, nếu $$K$$ đóng đại số thì tồn tại $$\lambda\in K$$ sao cho $$\chi_T(\lambda)=0_K$$. Tiêu chuẩn trị riêng cho $$E_\lambda(T)\ne\{0_E\}$$.

</details>

## 4. Không gian con bất biến và nhân tử của đa thức đặc trưng {#invariant-subspaces}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian con bất biến và ánh xạ trên thương)</p>

Không gian con $$F\subseteq E$$ là **bất biến đối với $$T$$** nếu $$T(F)\subseteq F$$. Khi đó $$T\vert_F:F\to F$$ là một tự đồng cấu, và $$T$$ cảm sinh tự đồng cấu

$$
\overline T:E/F\to E/F,\qquad
\overline T(x+F)=T(x)+F.
$$

Thật vậy, nếu $$x+F=y+F$$ thì $$x-y\in F$$, nên $$T(x)-T(y)=T(x-y)\in F$$. Vì thế công thức cho cùng một lớp ảnh khi đổi đại diện. Phép cộng và nhân vô hướng trên các lớp cho tính tuyến tính của $$\overline T$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hạn chế, không gian thương và ánh xạ đối ngẫu)</p>

Nếu $$F$$ bất biến đối với $$T$$ thì $$\chi_T=\chi_{T\vert_F}\chi_{\overline T}$$. Nếu $$E=F\oplus G$$ và cả hai không gian con bất biến, thì $$\chi_T=\chi_{T\vert_F}\chi_{T\vert_G}$$. Ánh xạ đối ngẫu $$T^*:E^*\to E^*$$ thỏa $$\chi_{T^*}=\chi_T$$. Quy ước đa thức đặc trưng trên không gian không là $$1_K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$d=\dim_K(F)$$. Chọn cơ sở $$(e_1,\ldots,e_d)$$ của $$F$$ và bổ sung thành $$\mathcal B=(e_1,\ldots,e_n)$$. Các lớp $$e_{d+1}+F,\ldots,e_n+F$$ sinh $$E/F$$ vì $$e_i+F=0_{E/F}$$ với $$i\le d$$. Tính độc lập của $$\mathcal B$$ cho

$$
\sum_{j=d+1}^n b_j(e_j+F)=0_{E/F}
\iff \sum_{j=d+1}^n b_j e_j\in F
\iff b_{d+1}=\cdots=b_n=0_K.
$$

Vậy các lớp đó lập thành cơ sở của $$E/F$$. Với $$j\le d$$, $$T(e_j)\in F$$ nên cột $$j$$ của $$[T]_{\mathcal B}$$ có các phần tử hàng $$d+1,\ldots,n$$ bằng không. Với $$j>d$$, các phần tử ở những hàng ấy là tọa độ của $$\overline T(e_j+F)$$. Do đó $$B$$ và $$D$$ dưới đây lần lượt là ma trận của $$T\vert_F$$ và $$\overline T$$. Áp dụng định thức tam giác khối trên $$K(X)$$.

$$
\begin{aligned}
[T]_{\mathcal B}&=\begin{pmatrix}B&C\\0&D\end{pmatrix},\\
\chi_T(X)&=\det(B-XI_d)\det(D-XI_{n-d})\\
         &=\chi_{T\vert_F}(X)\chi_{\overline T}(X).
\end{aligned}
$$

Nếu $$E=F\oplus G$$ với $$G$$ bất biến, chọn $$e_{d+1},\ldots,e_n$$ là cơ sở của $$G$$. Khi đó $$C=0$$ và $$D$$ là ma trận của $$T\vert_G$$, nên $$\chi_T=\chi_{T\vert_F}\chi_{T\vert_G}$$.

Với $$A=[T]_{\mathcal B}$$, ta có $$[T^*]_{\mathcal B^*}=A^\top$$ trong cơ sở đối ngẫu. Tính bất biến qua chuyển vị cho

$$
\chi_{T^*}(X)=\det(A^\top-XI_n)
=\det((A-XI_n)^\top)=\chi_T(X).
$$

</details>

Việc chuyển xuống không gian thương dùng đúng phép dựng trong bài [Không gian thương]({{ '/vi/writing/linear-algebra/quotient-vector-spaces/' | relative_url }}#universal-property). Công thức ma trận của $$T^*$$ dựa trên [Ánh xạ đối ngẫu và ma trận chuyển vị]({{ '/vi/writing/linear-algebra/duality/' | relative_url }}#dual-maps).

## 5. Tam giác hóa và flag bất biến {#triangularization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tam giác hóa và flag đầy đủ)</p>

Tự đồng cấu $$T$$ **tam giác hóa được** (triangularizable) trên $$K$$ nếu tồn tại một cơ sở trong đó ma trận của nó là tam giác trên. Đảo thứ tự cơ sở biến một ma trận tam giác dưới thành ma trận tam giác trên. Một **flag đầy đủ** (complete flag) của $$E$$ là dãy

$$
\{0_E\}=F_0\subsetneq F_1\subsetneq\cdots\subsetneq F_n=E,
\qquad \dim_K(F_j)=j.
$$

Flag bất biến đối với $$T$$ nếu $$T(F_j)\subseteq F_j$$ với mọi $$j$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Ma trận tam giác và flag bất biến)</p>

Tự đồng cấu $$T$$ tam giác hóa được khi và chỉ khi $$E$$ có một flag đầy đủ bất biến đối với $$T$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giả sử $$[T]_{\mathcal B}$$ tam giác trên với $$\mathcal B=(e_1,\ldots,e_n)$$. Đặt $$F_0=\{0_E\}$$ và $$F_j=\operatorname{span}\{e_1,\ldots,e_j\}$$. Vì hệ số ở hàng $$k>i$$ của cột $$i$$ bằng không, $$T(e_i)\in F_i$$. Do đó

$$
T(e_i)\in F_i\subseteq F_j\quad(1\le i\le j)
\ \Longrightarrow\ T(F_j)\subseteq F_j .
$$

Tính độc lập của $$\mathcal B$$ cho $$\dim_K(F_j)=j$$, nên dãy $$(F_j)$$ là một flag đầy đủ bất biến.

Ngược lại, với một flag đầy đủ bất biến, chọn $$e_j\in F_j\setminus F_{j-1}$$ lần lượt. Nếu $$(e_1,\ldots,e_{j-1})$$ là cơ sở của $$F_{j-1}$$ thì thêm $$e_j$$ cho $$j$$ vector độc lập trong $$F_j$$. Vì $$\dim_K(F_j)=j$$, ta được $$F_j=\operatorname{span}\{e_1,\ldots,e_j\}$$. Quy nạp cho $$\mathcal B=(e_1,\ldots,e_n)$$ là cơ sở của $$E$$ và

$$
T(e_j)\in F_j\quad\Longrightarrow\quad
([T]_{\mathcal B})_{ij}=0_K\quad(i>j).
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tiêu chuẩn tam giác hóa)</p>

Tự đồng cấu $$T$$ tam giác hóa được trên $$K$$ khi và chỉ khi $$\chi_T$$ **tách hoàn toàn trên $$K$$** (splits over $$K$$), tức là tích của $$n$$ nhân tử bậc nhất với hệ số trong $$K$$, cho phép lặp. Một ma trận $$A$$ thỏa điều kiện này khi và chỉ khi $$A$$ đồng dạng trên $$K$$ với một ma trận tam giác.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$A=[T]_{\mathcal B}$$ tam giác trên, $$A-XI_n$$ có đường chéo $$a_{jj}-X$$. Do đó

$$
\chi_T(X)=\prod_{j=1}^n(a_{jj}-X),\qquad
\operatorname{tr}T=\sum_{j=1}^n a_{jj},\qquad
\det T=\prod_{j=1}^n a_{jj}.
$$

Đặc biệt, $$\chi_T$$ tách trên $$K$$. Chiều ngược lại chứng minh bằng quy nạp theo $$n$$. Với $$n=1$$, mọi ma trận đều tam giác. Giả sử $$n>1$$ và $$\chi_T$$ tách. Vì $$\chi_{T^*}=\chi_T$$, tồn tại $$\lambda\in K$$ và $$\varphi\in E^*\setminus\{0\}$$ thỏa $$T^*(\varphi)=\lambda\varphi$$. Đặt $$H=\ker\varphi$$. Do $$\operatorname{im}\varphi=K$$, công thức hạng cho $$\dim_K(H)=n-1$$. Ta có

$$
\varphi(T(x))=T^*(\varphi)(x)=\lambda\varphi(x)=0_K
\quad(x\in H)
\quad\Longrightarrow\quad T(H)\subseteq H.
$$

Vì $$\chi_{T\vert_H}$$ chia $$\chi_T$$ và $$\chi_T$$ tách, mỗi nhân tử bất khả quy của $$\chi_{T\vert_H}$$ có bậc một. Giả thiết quy nạp cho một flag $$\{0_E\}=F_0\subsetneq\cdots\subsetneq F_{n-1}=H$$ bất biến đối với $$T\vert_H$$. Các $$F_j$$ cũng bất biến đối với $$T$$. Đặt $$F_n=E$$ để được flag đầy đủ bất biến, rồi áp dụng mệnh đề trước. Với ma trận, đổi cơ sở tương ứng với phép đồng dạng $$P^{-1}AP$$.

</details>

**Nhận xét 1 (Dựng cơ sở tam giác bằng không gian thương).** Có thể chọn một vector riêng $$v$$, đặt $$L=Kv$$ và xét $$\overline T$$ trên $$E/L$$. Theo công thức nhân tử, $$\chi_{\overline T}$$ cũng tách. Nếu quy nạp cho một cơ sở tam giác $$(q_2,\ldots,q_n)$$ của $$E/L$$, chọn $$e_j+L=q_j$$. Họ $$(v,e_2,\ldots,e_n)$$ là cơ sở của $$E$$. Vì $$\overline T(q_j)\in\operatorname{span}\{q_2,\ldots,q_j\}$$, lấy đại diện cho ta $$T(e_j)\in\operatorname{span}\{v,e_2,\ldots,e_j\}$$. Đây là điều kiện tam giác trên trong cơ sở vừa dựng.

**Ví dụ 2 (Trị riêng phụ thuộc vào trường đang xét).** Ma trận $$R=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$$ biểu diễn phép quay góc $$\pi/2$$ trên $$\mathbb R^2$$. Ta có $$\chi_R(X)=X^2+1$$. Trên $$\mathbb R$$, đa thức không có nghiệm nên $$R$$ không có trị riêng thực và không tam giác hóa được. Trên $$\mathbb C$$, các nghiệm là $$\mathrm i$$ và $$-\mathrm i$$. Nhân trực tiếp cho $$R(1,-\mathrm i)^\top=\mathrm i(1,-\mathrm i)^\top$$ và $$R(1,\mathrm i)^\top=-\mathrm i(1,\mathrm i)^\top$$. Hai vector này độc lập vì định thức của ma trận hai cột bằng $$2\mathrm i\ne0$$, nên chúng còn cho một cơ sở chéo hóa trên $$\mathbb C$$.

## 6. Tổng trực tiếp các không gian riêng và bội của trị riêng {#multiplicities}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính độc lập của các không gian riêng)</p>

Cho $$\lambda_1,\ldots,\lambda_r$$ là các trị riêng đôi một phân biệt. Nếu $$x_i\in E_{\lambda_i}(T)$$ và $$x_1+\cdots+x_r=0_E$$ thì mọi $$x_i=0_E$$. Vì thế tổng các không gian riêng là tổng trực tiếp. Đặc biệt, chọn một vector riêng từ mỗi trị riêng phân biệt cho một họ độc lập tuyến tính.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Quy nạp theo $$r$$. Với $$r=1$$, giả thiết cho ngay $$x_1=0_E$$. Với $$r>1$$ và $$x_i\in E_{\lambda_i}(T)$$ thỏa $$\sum_i x_i=0_E$$, tính

$$
0_E=(T-\lambda_r\operatorname{id}_E)
          \left(\sum_{i=1}^r x_i\right)
=\sum_{i=1}^{r-1}(\lambda_i-\lambda_r)x_i.
$$

Vì $$(\lambda_i-\lambda_r)x_i\in E_{\lambda_i}(T)$$ với $$i<r$$, giả thiết quy nạp cho $$(\lambda_i-\lambda_r)x_i=0_E$$. Các hiệu $$\lambda_i-\lambda_r$$ khác không, nên $$x_i=0_E$$ với $$i<r$$. Từ $$x_r=-\sum_{i<r}x_i$$ suy ra $$x_r=0_E$$. Với vector riêng $$v_i\ne 0_E$$ ứng với $$\lambda_i$$, áp dụng mệnh đề vừa chứng minh vào hệ thức $$\sum_i c_i v_i=0_E$$. Ta có $$c_i v_i=0_E\Rightarrow c_i=0_K$$ với mọi $$i$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Bội đại số và bội hình học)</p>

Với một trị riêng $$\lambda$$, **bội đại số** (algebraic multiplicity) $$m_{\mathrm a}(\lambda)$$ là số nguyên $$m\ge1$$ sao cho

$$
\chi_T(X)=(X-\lambda)^m q(X),\qquad q(\lambda)\ne0_K.
$$

**Bội hình học** (geometric multiplicity) là $$m_{\mathrm g}(\lambda)=\dim_K(E_\lambda(T))$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Giới hạn và cách tính số chiều của không gian riêng)</p>

Cho $$A=[T]_{\mathcal B}$$ và $$n=\dim_K(E)$$. Với mọi trị riêng $$\lambda$$,

$$
1\le m_{\mathrm g}(\lambda)\le m_{\mathrm a}(\lambda),\qquad
m_{\mathrm g}(\lambda)=n-\operatorname{rank}(A-\lambda I_n).
$$

Tọa độ của các vector trong $$E_\lambda(T)$$ là các nghiệm của hệ thuần nhất $$(A-\lambda I_n)z=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$F=E_\lambda(T)$$ và $$d=\dim_K(F)$$. Ta có $$d\ge1$$ vì $$\lambda$$ là trị riêng. Hạn chế của $$T$$ trên $$F$$ và công thức phân tích theo không gian thương cho

$$
T\vert_F=\lambda\operatorname{id}_F,\qquad
\chi_{T\vert_F}(X)=(\lambda-X)^d,\qquad
\chi_T(X)=(\lambda-X)^d\chi_{\overline T}(X).
$$

Vậy $$(X-\lambda)^d\mid\chi_T(X)$$, nên $$1\le d\le m_{\mathrm a}(\lambda)$$.

Ánh xạ tọa độ $$x\mapsto[x]_{\mathcal B}$$ là một đẳng cấu. Với $$A=[T]_{\mathcal B}$$, ta có

$$
\begin{aligned}
x\in F
&\iff (T-\lambda\operatorname{id}_E)(x)=0_E\\
&\iff (A-\lambda I_n)[x]_{\mathcal B}=0.
\end{aligned}
$$

Do đó ánh xạ tọa độ hạn chế thành một đẳng cấu $$F\to\ker(A-\lambda I_n)$$. Công thức hạng cho $$m_{\mathrm g}(\lambda)=n-\operatorname{rank}(A-\lambda I_n)$$.

</details>

**Ví dụ 3 (Cùng đa thức đặc trưng, khác bội hình học).** Với $$c\in K$$, đặt

$$
A_c=\begin{pmatrix}2&c&0\\0&2&0\\0&0&3\end{pmatrix},\qquad
\chi_{A_c}(X)=(2-X)^2(3-X).
$$

Trị riêng $$2$$ có bội đại số $$2$$ với mọi $$c$$. Với $$z=(x,y,w)^\top$$, hệ $$(A_c-2I_3)z=0$$ cho $$cy=0$$ và $$w=0$$. Nếu $$c=0$$ thì cả $$x,y$$ tự do, nên $$E_2(A_0)=\operatorname{span}\{e_1,e_2\}$$. Nếu $$c\ne0$$ thì $$y=0$$, nên $$E_2(A_c)=Ke_1$$. Còn hệ $$(A_c-3I_3)z=0$$ cho $$-y=0$$, $$-x+cy=0$$ và $$w$$ tự do, nên $$E_3(A_c)=Ke_3$$ với mọi $$c$$. Mọi $$A_c$$ đều tam giác, còn khi $$c\ne0$$, tổng hai không gian riêng chỉ có số chiều $$2$$.

## 7. Chéo hóa bằng một cơ sở vector riêng {#diagonalization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ánh xạ chéo hóa được)</p>

Tự đồng cấu $$T$$ **chéo hóa được** (diagonalizable) trên $$K$$ nếu tồn tại một cơ sở của $$E$$ trong đó ma trận của $$T$$ là đường chéo. Với ma trận $$A$$, điều này nghĩa là tồn tại $$P\in\operatorname{GL}_n(K)$$ và ma trận đường chéo $$D$$ sao cho $$P^{-1}AP=D$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tiêu chuẩn chéo hóa)</p>

Gọi $$\Lambda$$ là tập trị riêng của $$T$$ trong $$K$$. Các điều kiện sau tương đương.

1. $$T$$ chéo hóa được trên $$K$$.
2. $$E$$ có một cơ sở gồm các vector riêng của $$T$$.
3. $$E=\displaystyle\bigoplus_{\lambda\in\Lambda}E_\lambda(T)$$.
4. $$\chi_T$$ tách hoàn toàn trên $$K$$ và $$m_{\mathrm g}(\lambda)=m_{\mathrm a}(\lambda)$$ với mọi $$\lambda\in\Lambda$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trong cơ sở $$\mathcal B=(v_1,\ldots,v_n)$$, cột $$j$$ của $$[T]_{\mathcal B}$$ là $$[T(v_j)]_{\mathcal B}$$. Do đó

$$
[T]_{\mathcal B}=\operatorname{diag}(\lambda_1,\ldots,\lambda_n)
\iff T(v_j)=\lambda_j v_j\quad(1\le j\le n).
$$

Vì vậy (1) và (2) tương đương. Nếu có cơ sở vector riêng, mỗi vector của cơ sở nằm trong một $$E_\lambda(T)$$, nên $$\sum_\lambda E_\lambda(T)=E$$. Tổng này trực tiếp theo định lý về tính độc lập, cho (3). Nếu có (3), ghép một cơ sở của mỗi $$E_\lambda(T)$$. Tính trực tiếp và tính sinh của từng cơ sở cho họ ghép là cơ sở của $$E$$, nên có (2).

Từ (3), $$T\vert_{E_\lambda(T)}=\lambda\operatorname{id}$$ và công thức tổng trực tiếp cho

$$
\chi_T(X)=\prod_{\lambda\in\Lambda}
              (\lambda-X)^{\dim_K(E_\lambda(T))}.
$$

Các $$\lambda$$ đôi một phân biệt, nên $$m_{\mathrm a}(\lambda)=\dim_K(E_\lambda(T))$$ và $$\chi_T$$ tách, tức (4). Ngược lại, từ (4) và tính độc lập của các không gian riêng,

$$
\dim_K\left(\bigoplus_{\lambda\in\Lambda}E_\lambda(T)\right)
=\sum_{\lambda\in\Lambda}m_{\mathrm g}(\lambda)
=\sum_{\lambda\in\Lambda}m_{\mathrm a}(\lambda)
=\deg\chi_T=\dim_K(E).
$$

Tổng trực tiếp là không gian con của $$E$$ có cùng số chiều, nên bằng $$E$$. Đây là (3).

</details>

**Nhận xét 2 (Trị riêng đơn).** Nếu $$m_{\mathrm a}(\lambda)=1$$ thì $$1\le m_{\mathrm g}(\lambda)\le1$$, nên không gian riêng tương ứng có số chiều $$1$$. Nếu $$T$$ có $$n$$ trị riêng phân biệt, đa thức bậc $$n$$ đã có đủ $$n$$ nghiệm đơn trong $$K$$. Chọn một vector riêng ứng với mỗi nghiệm. Tính độc lập của các không gian riêng cho một cơ sở vector riêng, do đó $$T$$ chéo hóa được.

## 8. Tính không gian riêng, chéo hóa và lũy thừa {#computation-and-powers}

Cho $$A\in M_n(K)$$, tính $$\chi_A(X)$$ rồi tìm các nghiệm trong $$K$$. Với mỗi nghiệm $$\lambda$$, khử hàng trên $$A-\lambda I_n$$ để tìm một cơ sở của hạt nhân. Khi số vector cơ sở thu được từ các không gian riêng cộng lại bằng $$n$$, ghép chúng thành các cột của $$P=(v_1\ \cdots\ v_n)$$ và đặt $$D=\operatorname{diag}(\lambda_1,\ldots,\lambda_n)$$ theo đúng thứ tự cột. Các đẳng thức $$Av_j=\lambda_j v_j$$ cho

$$
AP=PD,\qquad P^{-1}AP=D,\qquad
A^m=P D^m P^{-1}\quad(m\ge 0).
$$

Công thức lũy thừa theo sau từ $$A=PDP^{-1}$$. Với $$m=0$$, cả hai vế bằng $$I_n$$. Trong bước quy nạp, $$A^{m+1}=(PD^mP^{-1})(PDP^{-1})=PD^{m+1}P^{-1}$$. Để tính $$D^m$$, chỉ cần lấy lũy thừa từng hệ số đường chéo.

**Ví dụ 4 (Tính số hạng của một dãy truy hồi bằng chéo hóa).** Cho $$u_0,u_1\in\mathbb R$$ và $$u_{m+2}=5u_{m+1}-6u_m$$ với mọi $$m\ge0$$. Đặt $$z_m=(u_m,u_{m+1})^\top$$. Khi đó

$$
\begin{aligned}
z_{m+1}&=A z_m,\qquad A=\begin{pmatrix}0&1\\-6&5\end{pmatrix},\\
\chi_A(X)&=(-X)(5-X)+6=(X-2)(X-3).
\end{aligned}
$$

Phương trình hàng đầu của $$(A-\lambda I_2)(x,y)^\top=0$$ là $$y=\lambda x$$. Thay vào hàng thứ hai cho $$(-6+5\lambda-\lambda^2)x=0$$, tự động đúng khi $$\lambda=2$$ hoặc $$\lambda=3$$. Ta chọn $$v_2=(1,2)^\top$$ và $$v_3=(1,3)^\top$$. Ghép hai cột theo thứ tự này được

$$
P=\begin{pmatrix}1&1\\2&3\end{pmatrix},\qquad
D=\begin{pmatrix}2&0\\0&3\end{pmatrix},\qquad
P^{-1}=\begin{pmatrix}3&-1\\-2&1\end{pmatrix}.
$$

Vì $$z_m=A^m z_0=PD^m P^{-1}z_0$$, trước hết tính tọa độ của $$z_0$$ theo cơ sở vector riêng,

$$
P^{-1}z_0=\begin{pmatrix}3u_0-u_1\\u_1-2u_0\end{pmatrix}.
$$

Nhân từng tọa độ lần lượt với $$2^m$$ và $$3^m$$, rồi lấy tọa độ thứ nhất sau khi nhân với $$P$$. Kết quả là

$$
u_m=(3u_0-u_1)2^m+(u_1-2u_0)3^m.
$$

## 9. Không gian riêng suy rộng và phân rã phổ {#generalized-eigenspaces}

Trong Ví dụ 3, khi $$c\ne0$$, ma trận $$A_c$$ có một trị riêng bội hai nhưng chỉ có một hướng riêng ứng với nó. Để thu lại chiều còn thiếu, ta tìm các vector bị triệt tiêu bởi **một lũy thừa** của $$T-\lambda\operatorname{id}_E$$. Phép thế một ánh xạ vào đa thức cho phép tách các hạt nhân này theo từng trị riêng.

### 9.1. Đa thức của một tự đồng cấu và bổ đề hạt nhân {#operator-polynomials-and-kernel-lemma}

Với $$p(X)=\sum_{j=0}^d a_jX^j$$, định nghĩa

$$
p(T)=\sum_{j=0}^d a_j T^j,\qquad T^0=\operatorname{id}_E.
$$

Phép nhân các tự đồng cấu là phép hợp thành. Vì $$T^i\circ T^j=T^{i+j}$$, khai triển tích của hai tổng cho $$(pq)(T)=p(T)\circ q(T)$$. Do đó mọi đa thức của cùng $$T$$ giao hoán với nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cayley–Hamilton)</p>

Một tự đồng cấu hữu hạn chiều thỏa đa thức đặc trưng của chính nó, tức $$\chi_T(T)=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$n=\dim_K(E)$$, $$A=[T]_{\mathcal B}$$ và $$p(X)=\det(XI_n-A)=(-1)^n\chi_T(X)$$. Đồng nhất thức ma trận phụ hợp trên $$K(X)$$ cho

$$
B(X)=\operatorname{adj}(XI_n-A)=\sum_{j=0}^{n-1}B_jX^j,\qquad
B(X)(XI_n-A)=p(X)I_n .
$$

Hai vế thuộc $$M_n(K[X])$$. Định nghĩa ánh xạ tuyến tính

$$
\mathcal E_A\left(\sum_j C_j X^j\right)=\sum_j C_j A^j.
$$

Với tích ở vế trái, giữ hệ số ở bên trái khi khai triển rồi áp dụng $$\mathcal E_A$$.

$$
\begin{aligned}
\mathcal E_A\bigl(B(X)(XI_n-A)\bigr)
&=\mathcal E_A\left(\sum_{j=0}^{n-1}
        (B_jX^{j+1}-B_j A X^j)\right)\\
&=\sum_{j=0}^{n-1}(B_jA^{j+1}-B_j A A^j)=0 .
\end{aligned}
$$

Mặt khác, $$\mathcal E_A(p(X)I_n)=p(A)$$. Suy ra $$p(A)=0$$, tức $$\chi_T(A)=0$$. Vì $$[\chi_T(T)]_{\mathcal B}=\chi_T(A)$$, ta được $$\chi_T(T)=0$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bổ đề hạt nhân)</p>

Cho $$p_1,\ldots,p_s\in K[X]$$ đôi một nguyên tố cùng nhau và $$P=\prod_i p_i$$. Khi đó

$$
\ker P(T)=\bigoplus_{i=1}^s\ker p_i(T).
$$

Các thành phần là không gian con bất biến đối với $$T$$. Nếu $$P(T)=0$$, công thức phân rã toàn bộ $$E$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$Q_i=P/p_i$$. Do $$\gcd(p_i,Q_i)=1$$, chọn $$a_i,b_i\in K[X]$$ sao cho $$a_i p_i+b_i Q_i=1$$. Đặt $$e_i=b_iQ_i$$. Khi đó

$$
e_i\equiv 1\pmod{p_i},\qquad e_i\equiv 0\pmod{p_j}\quad(j\ne i),
\qquad p_i e_i=b_iP .
$$

Suy ra mỗi $$p_i$$ chia $$\sum_j e_j-1$$. Do các $$p_i$$ đôi một nguyên tố cùng nhau, tồn tại $$h\in K[X]$$ sao cho $$\sum_i e_i-1=hP$$. Thế $$T$$ vào các đẳng thức phối hợp.

$$
\begin{aligned}
P(T)(x)&=0_E \ \Longrightarrow\
x=\sum_i e_i(T)(x),\\
p_i(T)(e_i(T)(x))&=(b_iP)(T)(x)=0_E.
\end{aligned}
$$

Do đó $$\ker P(T)\subseteq\sum_i\ker p_i(T)$$. Chiều ngược lại theo $$P(T)=Q_i(T)\circ p_i(T)$$ với mọi $$i$$. Để chứng minh tính trực tiếp, lấy $$x_i\in\ker p_i(T)$$. Các đồng dư trên cho $$e_j(T)(x_j)=x_j$$ và $$e_j(T)(x_i)=0_E$$ nếu $$i\ne j$$. Vì thế

$$
\sum_i x_i=0_E\quad\Longrightarrow\quad
x_j=e_j(T)\left(\sum_i x_i\right)=0_E\quad(1\le j\le s).
$$

Từ $$p_i(T)\circ T=T\circ p_i(T)$$, mỗi $$\ker p_i(T)$$ bất biến. Các công thức của $$e_i(T)$$ trên từng thành phần cho thấy hạn chế của chúng lên $$\ker P(T)$$ là các phép chiếu.

</details>

### 9.2. Không gian riêng suy rộng và số chiều {#generalized-eigenspace-dimension}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian riêng suy rộng và ánh xạ lũy linh)</p>

Với trị riêng $$\lambda$$ có bội đại số $$m=m_{\mathrm a}(\lambda)$$, **không gian riêng suy rộng** (generalized eigenspace) là

$$
G_\lambda(T)=\ker\bigl((T-\lambda\operatorname{id}_E)^m\bigr).
$$

Nó chứa $$E_\lambda(T)$$. Một tự đồng cấu $$N$$ gọi là **lũy linh** (nilpotent) nếu $$N^k=0$$ với một số nguyên $$k\ge1$$. Trên $$G_\lambda(T)$$, ánh xạ $$T-\lambda\operatorname{id}_E$$ lũy linh theo định nghĩa của hạt nhân trên.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Số chiều và tổng trực tiếp của các không gian riêng suy rộng)</p>

Với mỗi trị riêng $$\lambda\in K$$, ta có $$\dim_K(G_\lambda(T))=m_{\mathrm a}(\lambda)$$. Nếu $$\chi_T$$ tách hoàn toàn trên $$K$$ với tập trị riêng $$\Lambda$$, thì

$$
E=\bigoplus_{\lambda\in\Lambda}G_\lambda(T),\qquad
\dim_K(G_\lambda(T))=m_{\mathrm a}(\lambda).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cố định $$\lambda$$, đặt $$m=m_{\mathrm a}(\lambda)$$ và $$U=T-\lambda\operatorname{id}_E$$. Viết $$\chi_T=(X-\lambda)^m q$$ với $$q(\lambda)\ne0_K$$. Hai nhân tử nguyên tố cùng nhau. Cayley–Hamilton và bổ đề hạt nhân cho

$$
E=G\oplus H,\qquad G=\ker U^m,\qquad H=\ker q(T).
$$

Để xét hạn chế lên $$H$$, ta có

$$
\begin{aligned}
x\in H\cap\ker U
&\Longrightarrow T^j(x)=\lambda^j x \quad(j\ge0)\\
&\Longrightarrow 0_E=q(T)(x)=q(\lambda)x\\
&\Longrightarrow x=0_E.
\end{aligned}
$$

Do $$H$$ bất biến đối với $$T$$, $$U\vert_H$$ là một tự đồng cấu đơn ánh, nên khả nghịch. Suy ra $$\chi_{T\vert_H}(\lambda)=\det(U\vert_H)\ne0_K$$. Nếu $$H=\{0_E\}$$, giá trị này bằng $$1_K$$ theo quy ước. Với $$k\ge m$$, $$U^k\vert_G=0$$ và $$U^k\vert_H$$ khả nghịch. Do đó $$\ker U^k=G$$.

Đặt $$N=U\vert_G$$ và $$d=\dim_K(G)$$. Vì $$N^m=0$$, chọn cơ sở của $$G$$ bằng cách bổ sung lần lượt cơ sở qua dãy hạt nhân $$\ker N^0\subseteq\cdots\subseteq \ker N^m=G$$. Ta có

$$
N(\ker N^j)\subseteq\ker N^{j-1}\quad(1\le j\le m).
$$

Vì vậy ảnh của mỗi vector mới ở mức $$j$$ thuộc không gian sinh bởi các vector của những mức trước. Ma trận của $$N$$ tam giác trên nghiêm ngặt. Ma trận của $$T\vert_G=\lambda\operatorname{id}_G+N$$ có mọi phần tử đường chéo bằng $$\lambda$$, nên

$$
\chi_{T\vert_G}(X)=(\lambda-X)^d,\qquad
\chi_T(X)=(\lambda-X)^d\,\chi_{T\vert_H}(X).
$$

Vì $$\chi_{T\vert_H}(\lambda)\ne0_K$$, bội của nghiệm $$\lambda$$ ở vế phải là $$d$$. So sánh với bội $$m$$ của $$\chi_T$$ cho $$d=m$$.

Nếu $$\chi_T$$ tách, các đa thức $$(X-\lambda)^{m_{\mathrm a}(\lambda)}$$ đôi một nguyên tố cùng nhau và tích của chúng bằng $$(-1)^n\chi_T$$. Áp dụng Cayley–Hamilton và bổ đề hạt nhân cho toàn bộ tích, thu được $$E=\bigoplus_{\lambda\in\Lambda}G_\lambda(T)$$.

</details>

### 9.3. Phần chéo hóa được và phần lũy linh {#diagonalizable-and-nilpotent-parts}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân rã thành hai phần giao hoán)</p>

Nếu $$\chi_T$$ tách trên $$K$$, tồn tại duy nhất một cặp tự đồng cấu gồm $$D$$ chéo hóa được và $$N$$ lũy linh sao cho

$$
T=D+N,\qquad D\circ N=N\circ D.
$$

Trên $$G_\lambda(T)$$, hai phần lần lượt là $$D=\lambda\operatorname{id}$$ và $$N=T-\lambda\operatorname{id}$$ khi hạn chế vào thành phần đó.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Viết $$G_\lambda=G_\lambda(T)$$ và gọi $$\pi_\lambda$$ là phép chiếu lên $$G_\lambda$$ theo phân rã trực tiếp của $$E$$. Đặt

$$
\begin{aligned}
D&=\sum_{\lambda\in\Lambda}\lambda\pi_\lambda,\qquad N=T-D,\\
D\vert_{G_\lambda}&=\lambda\operatorname{id}_{G_\lambda},\\
N\vert_{G_\lambda}&=T\vert_{G_\lambda}-\lambda\operatorname{id}_{G_\lambda}.
\end{aligned}
$$

Ghép cơ sở của các $$G_\lambda$$ cho một cơ sở vector riêng của $$D$$. Với $$M=\max_\lambda m_{\mathrm a}(\lambda)$$, ta có $$N^M\vert_{G_\lambda}=0$$ với mọi $$\lambda$$, nên $$N^M=0$$. Vì $$N(G_\lambda)\subseteq G_\lambda$$ và $$D\vert_{G_\lambda}=\lambda\operatorname{id}_{G_\lambda}$$,

$$
(D\circ N)\vert_{G_\lambda}=\lambda N\vert_{G_\lambda}
=(N\circ D)\vert_{G_\lambda}\quad(\lambda\in\Lambda).
$$

Suy ra $$D\circ N=N\circ D$$. Bổ đề hạt nhân cho $$\pi_\lambda$$ là đa thức của $$T$$, nên $$D,N$$ cũng là các đa thức của $$T$$.

Xét một phân rã khác $$T=D'+N'$$ thỏa các điều kiện của định lý. Từ $$D'\circ N'=N'\circ D'$$, ta có $$D'\circ T=T\circ D'$$ và $$N'\circ T=T\circ N'$$. Do đó $$D',N'$$ bảo toàn mỗi $$G_\lambda$$. Với mỗi trị riêng $$\mu$$ của $$D'$$, đa thức

$$
r_\mu(X)=\prod_{\nu\ne\mu}\frac{X-\nu}{\mu-\nu}
$$

lấy giá trị $$1_K$$ tại $$\mu$$ và $$0_K$$ tại các trị riêng $$\nu\ne\mu$$. Trong cơ sở vector riêng của $$D'$$, $$r_\mu(D')$$ là phép chiếu lên $$E_\mu(D')$$. Vì $$r_\mu(D')$$ bảo toàn $$G_\lambda$$, hạn chế phân rã của $$D'$$ xuống $$G_\lambda$$ cho

$$
G_\lambda=\bigoplus_{\mu\in\operatorname{Sp}_K(D')}\bigl(G_\lambda\cap E_\mu(D')\bigr).
$$

Đặt $$W=G_\lambda\cap E_\mu(D')$$. Không gian $$W$$ bất biến đối với $$N'$$, vì $$N'$$ giao hoán với cả $$T$$ và $$D'$$. Nếu $$\mu\ne\lambda$$, đặt $$c=\mu-\lambda$$ và $$U=(T-\lambda\operatorname{id}_E)\vert_W=c\operatorname{id}_W+N'\vert_W$$. Lấy $$k$$ sao cho $$(N')^k=0$$. Ta có

$$
\begin{aligned}
x\in W\cap\ker U
&\Longrightarrow N'(x)=-c x\\
&\Longrightarrow 0_E=(N')^k(x)=(-c)^k x\\
&\Longrightarrow x=0_E.
\end{aligned}
$$

Vậy $$U$$ đơn ánh. Do $$W\subseteq G_\lambda$$, $$U^{m_{\mathrm a}(\lambda)}=0$$, suy ra $$W=\{0_E\}$$. Trong phân rã của $$G_\lambda$$ chỉ có thể còn thành phần $$\mu=\lambda$$. Do đó $$D'\vert_{G_\lambda}=\lambda\operatorname{id}_{G_\lambda}=D\vert_{G_\lambda}$$ với mọi $$\lambda$$. Suy ra $$D'=D$$ và $$N'=T-D'=N$$.

</details>

**Ví dụ 5 (Chiều được bổ sung bởi vector riêng suy rộng).** Xét lại $$A_c$$ ở Ví dụ 3 với $$c\ne0$$. Khi bình phương $$A_c-2I_3$$, khối trên bên trái triệt tiêu và phần tử đường chéo cuối vẫn bằng $$1_K$$. Vì vậy $$e_2$$ thuộc $$G_2(A_c)$$ dù $$(A_c-2I_3)e_2=ce_1\ne0$$. Trị riêng $$3$$ có bội đại số $$1$$ nên $$G_3(A_c)=E_3(A_c)$$. Phân rã cho

$$
\begin{aligned}
G_2(A_c)&=\operatorname{span}\{e_1,e_2\},\qquad
G_3(A_c)=Ke_3,\\
D&=\operatorname{diag}(2,2,3),\qquad
N=\begin{pmatrix}0&c&0\\0&0&0\\0&0&0\end{pmatrix}.
\end{aligned}
$$

Ở đây $$N^2=0$$ và $$DN=ND$$, vì $$D$$ nhân cả $$e_1$$ và $$e_2$$ với $$2$$.

## 10. Truy hồi tuyến tính hệ số hằng và nghiệm lặp {#linear-recurrences}

Ví dụ 4 dùng một cơ sở vector riêng để giải truy hồi có hai nghiệm đặc trưng đơn. Khi có nghiệm lặp, ta thay các không gian riêng của phép dịch bằng các **không gian riêng suy rộng** vừa dựng.

### 10.1. Phép dịch trên không gian nghiệm {#shift-on-recurrences}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Không gian nghiệm và đa thức của phép dịch)</p>

Cho $$c_0,\ldots,c_{r-1}\in K$$ với $$c_0\ne0_K$$ và $$r\ge1$$. Gọi $$V$$ là tập các dãy $$u=(u_n)_{n\ge0}$$ thỏa

$$
u_{n+r}=c_{r-1}u_{n+r-1}+\cdots+c_1u_{n+1}+c_0u_n
\quad(n\ge0).
$$

Khi đó $$V$$ là một không gian vector số chiều $$r$$ và phép dịch $$S(u)_n=u_{n+1}$$ là một tự đồng cấu của $$V$$. Đa thức đặc trưng của truy hồi là đa thức monic $$p$$, liên hệ với $$\chi_S$$ theo quy ước của bài này như sau.

$$
p(X)=X^r-c_{r-1}X^{r-1}-\cdots-c_1X-c_0,\qquad
\chi_S(X)=(-1)^r p(X).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Viết phương trình truy hồi với mọi số hạng ở vế trái. Mỗi phương trình là tuyến tính thuần nhất theo các tọa độ của $$u$$, nên tập nghiệm $$V$$ là một không gian con của $$K^{\mathbb N}$$. Xét

$$
\Phi:V\longrightarrow K^r,\qquad \Phi(u)=(u_0,\ldots,u_{r-1}).
$$

Nếu $$\Phi(u)=0$$, áp dụng truy hồi lần lượt từ $$n=0$$ cho $$u_r=u_{r+1}=\cdots=0_K$$, nên $$u=0$$. Với mỗi bộ $$a\in K^r$$, lấy $$u_j=a_j$$ với $$0\le j<r$$ rồi xác định các $$u_{n+r}$$ theo truy hồi, thu được $$\Phi(u)=a$$. Vậy $$\Phi$$ là đẳng cấu và $$\dim_K(V)=r$$. Phương trình truy hồi của $$S(u)$$ tại $$n$$ là phương trình của $$u$$ tại $$n+1$$, nên $$S(V)\subseteq V$$.

Theo định nghĩa của $$p$$ và $$S$$,

$$
(p(S)(u))_n=u_{n+r}-\sum_{j=0}^{r-1}c_j u_{n+j}=0_K
\qquad(u\in V,\ n\ge0).
$$

Do đó $$p(S)=0$$. Giả sử $$b(X)=\sum_{j=0}^{r-1}b_j X^j$$ thỏa $$b(S)=0$$. Khi đó

$$
(b(S)(u))_0=\sum_{j=0}^{r-1}b_j u_j=0_K
\quad(u\in V).
$$

Vì $$\Phi$$ toàn ánh, thay lần lượt từng vector cơ sở chính tắc của $$K^r$$ vào bộ $$(u_0,\ldots,u_{r-1})$$ cho $$b_j=0_K$$ với mọi $$j$$. Do $$p$$ và $$(-1)^r\chi_S$$ đều monic bậc $$r$$ và triệt tiêu tại $$S$$, hiệu của chúng có bậc nhỏ hơn $$r$$ và triệt tiêu tại $$S$$. Suy ra $$p=(-1)^r\chi_S$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Dạng nghiệm khi đa thức đặc trưng tách)</p>

Giả sử $$p(X)=\prod_{\lambda\in\Lambda}(X-\lambda)^{m_\lambda}$$ tách trên $$K$$. Vì $$c_0\ne0_K$$ nên mọi $$\lambda\in\Lambda$$ khác không. Mỗi nghiệm có biểu diễn duy nhất

$$
u_n=\sum_{\lambda\in\Lambda}\sum_{j=0}^{m_\lambda-1}
     a_{\lambda,j}\binom{n}{j}\lambda^{\,n-j}.
$$

Ở đây hệ số nhị thức nguyên $$\binom{n}{j}$$ được xem trong $$K$$, với giá trị bằng $$0$$ khi $$n<j$$. Nếu $$K$$ có đặc số không, ta cũng có thể viết duy nhất

$$
u_n=\sum_{\lambda\in\Lambda}\lambda^n Q_\lambda(n),
\qquad \deg Q_\lambda<m_\lambda.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Gọi $$\widetilde S$$ là phép dịch trên $$K^{\mathbb N}$$, nên $$S=\widetilde S\vert_V$$ và $$V=\ker p(\widetilde S)$$. Với mỗi $$\lambda\in\Lambda$$, đặt $$b_{\lambda,j}(n)=\binom{n}{j}\lambda^{\,n-j}$$. Khi $$j=0$$, $$(\widetilde S-\lambda\operatorname{id})(b_{\lambda,0})=0$$. Với $$j\ge1$$, công thức Pascal cho

$$
\begin{aligned}
\bigl((\widetilde S-\lambda\operatorname{id})(b_{\lambda,j})\bigr)_n
&=\lambda^{n+1-j}
         \left(\binom{n+1}{j}-\binom{n}{j}\right)\\
&=\lambda^{n+1-j}\binom{n}{j-1}
=(b_{\lambda,j-1})_n.
\end{aligned}
$$

Lặp đẳng thức đến $$j=0$$. Nếu $$0\le j<m_\lambda$$ thì $$(X-\lambda)^{j+1}\mid p(X)$$. Vì thế

$$
(\widetilde S-\lambda\operatorname{id})^{j+1}(b_{\lambda,j})=0
\quad\Longrightarrow\quad p(\widetilde S)(b_{\lambda,j})=0.
$$

Suy ra $$b_{\lambda,j}\in V$$ và $$(S-\lambda\operatorname{id})^{m_\lambda}(b_{\lambda,j})=0$$. Do đó $$b_{\lambda,j}\in G_\lambda(S)$$.

Với $$0\le n,j<m_\lambda$$, ma trận $$B=(b_{\lambda,j}(n))_{n,j}$$ có $$B_{nj}=0_K$$ khi $$n<j$$ và $$B_{jj}=1_K$$. Do đó $$\det B=1_K$$. Nếu $$\sum_{j=0}^{m_\lambda-1}a_j b_{\lambda,j}=0$$ thì lấy $$m_\lambda$$ tọa độ đầu cho $$Ba=0$$, nên $$a=0$$. Họ dãy độc lập và có đúng $$m_\lambda=\dim_K(G_\lambda(S))$$ phần tử. Vậy nó là cơ sở của $$G_\lambda(S)$$. Dùng $$V=\bigoplus_{\lambda\in\Lambda}G_\lambda(S)$$ cho biểu diễn duy nhất trong định lý.

Nếu $$K$$ có đặc số không, đặt $$q_j(X)=X(X-1)\cdots(X-j+1)/j!$$ với $$q_0=1_K$$. Vì $$\deg q_j=j$$, họ $$\{\lambda^{-j}q_j:0\le j<m_\lambda\}$$ là cơ sở của không gian các đa thức bậc nhỏ hơn $$m_\lambda$$. Ta có

$$
\sum_{j=0}^{m_\lambda-1}a_{\lambda,j} b_{\lambda,j}(n)
=\lambda^n Q_\lambda(n),\qquad
Q_\lambda(X)=\sum_{j=0}^{m_\lambda-1}a_{\lambda,j}\lambda^{-j}q_j(X).
$$

Đổi giữa các hệ số $$a_{\lambda,j}$$ và $$Q_\lambda$$ là song ánh vì họ đa thức trên là một cơ sở.

</details>

**Ví dụ 6 (Một nghiệm đặc trưng bội hai).** Trên $$\mathbb R$$, xét $$u_{n+2}=4u_{n+1}-4u_n$$. Đa thức truy hồi là $$p(X)=X^2-4X+4=(X-2)^2$$, nên nghiệm có dạng $$u_n=(a+bn)2^n$$. Thay $$n=0$$ cho $$a=u_0$$, thay $$n=1$$ cho $$2(a+b)=u_1$$. Vì vậy

$$
u_n=\left(u_0+n\left(\frac{u_1}{2}-u_0\right)\right)2^n.
$$

Có thể kiểm tra trực tiếp vì $$u_{n+1}-2u_n=b\,2^{n+1}$$ và dãy $$b\,2^{n+1}$$ bị triệt tiêu khi áp dụng phép dịch trừ $$2$$ lần ánh xạ đồng nhất.

### 10.2. Cùng kết quả bằng hàm sinh {#recurrence-generating-functions}

Từ các số hạng đầu, ta cũng có thể dựng nghiệm bằng chuỗi lũy thừa hình thức. Đặt

$$
U(z)=\sum_{n\ge0}u_n z^n,\qquad
R(z)=1-c_{r-1}z-\cdots-c_0z^r.
$$

Hệ số của $$z^j$$ trong tích $$R(z)U(z)$$ là $$u_j-\sum_{\ell=1}^{\min(j,r)}c_{r-\ell}u_{j-\ell}$$. Với $$j\ge r$$, hệ số này bằng không theo truy hồi. Vì vậy

$$
R(z)U(z)=
\sum_{j=0}^{r-1}
\left(u_j-\sum_{\ell=1}^{j}c_{r-\ell}u_{j-\ell}\right)z^j.
$$

Vế phải chỉ phụ thuộc vào $$r$$ số hạng đầu. Khi $$p$$ tách và $$c_0\ne0_K$$, ta có $$R(z)=z^r p(z^{-1})=\prod_{\lambda\in\Lambda}(1-\lambda z)^{m_\lambda}$$. Chia đa thức ở vế phải cho $$R(z)$$ rồi phân tích thành phân thức đơn, ta thu được tổ hợp của các hạng $$(1-\lambda z)^{-k}$$ với $$1\le k\le m_\lambda$$. Nhân $$k$$ bản của chuỗi hình học $$(1-\lambda z)^{-1}=\sum_{n\ge0}\lambda^n z^n$$ cho

$$
\frac{1}{(1-\lambda z)^k}
=\sum_{n\ge0}\binom{n+k-1}{k-1}\lambda^n z^n .
$$

Vì $$\binom{n+k-1}{k-1}$$ đếm các bộ $$k$$ số nguyên không âm có tổng $$n$$, công thức hệ số dùng được trong $$K$$ thông qua phép đưa số nguyên vào trường. Trong đặc số không, đây là một đa thức theo $$n$$ bậc $$k-1$$, nên phép lấy hệ số khôi phục dạng $$\lambda^n Q_\lambda(n)$$.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
