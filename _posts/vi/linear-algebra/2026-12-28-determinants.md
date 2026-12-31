---
title: "Định thức"
slug: determinants
topics: [linear-algebra]
order: 70
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Trong không gian $$\mathbb R^2$$ thông thường diện tích được mô tả là tích của hai chiều không gian rộng với dài. Chẳng hạn hình chữ nhật có diện tích là $$a \times b$$ nếu $a$ là chiều dài và $b$ là chiều rộng. Giả sử định nghĩa cách tính diện tích này dưới dạng một ánh xạ có dạng

$$
  \mathbb R \times \mathbb R \mapsto \mathbb R, (a, b) \mapsto a \times b
$$

Như vậy nếu $a = a_1 + a_2$ thì ta có

$$
  f(a, b) = f(a_1 + a_2, b) = f(a_1, b) + f(a_2, b)
$$

Chúng ta có thể khai triển tương tự nếu $b = b_1 + b_2$. Lúc này $f$ tuyến tính với từng vị trí, ta có thể gọi ánh xạ này là một **ánh xạ đa tuyến tính**. Thế thì giả sử chúng ta muốn tính diện tích của hình bình hành thay vì chữ nhật thì sao? Ánh xạ đa tuyến tính được xây dựng để mô tả cách tính một cách kỹ thuật diện tích/thể tích hoặc lượng (volume) của các hình tạo bởi các vector trong không gian nhiều chiều hơn.

## 2. Ánh xạ đa tuyến tính {#multilinear-maps}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ánh xạ đa tuyến tính)</p>

Cho $$E_1,\ldots,E_r,F$$ là các không gian vector trên $$K$$. Ánh xạ $$L:E_1\times\cdots\times E_r\to F$$ là **đa tuyến tính** (multilinear) nếu với mỗi $$j$$, khi cố định mọi đối số khác, ánh xạ theo đối số thứ $$j$$ là tuyến tính. Cụ thể, với $$u,v\in E_j$$ và $$a,b\in K$$,

$$
L(\ldots,au+bv,\ldots)
=aL(\ldots,u,\ldots)+bL(\ldots,v,\ldots).
$$

Khi $$F=K$$ ta gọi $$L$$ là một **dạng đa tuyến tính** (multilinear form).

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Xác định ánh xạ đa tuyến tính trên các cơ sở)</p>

Với mỗi $$j$$, cho $$(e_{ji})_{i=1}^{d_j}$$ là cơ sở của $$E_j$$ và viết $$x_j=\sum_i x_{ij}e_{ji}$$. Khi đó

$$
L(x_1,\ldots,x_r)
=\sum_{i_1=1}^{d_1}\cdots\sum_{i_r=1}^{d_r}
     \left(\prod_{j=1}^r x_{i_j j}\right)
     L(e_{1i_1},\ldots,e_{ri_r}).
$$

Ngược lại, mỗi cách gán giá trị trong $$F$$ cho các bộ vector cơ sở xác định duy nhất một ánh xạ đa tuyến tính.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giả sử $$L$$ đa tuyến tính. Với $$0\le k\le r$$, ta chứng minh bằng quy nạp rằng sau khi khai triển $$k$$ đối số đầu tiên, ta có

$$
L(x_1,\ldots,x_r)
=\sum_{i_1=1}^{d_1}\cdots\sum_{i_k=1}^{d_k}
\left(\prod_{j=1}^k x_{i_j j}\right)
L(e_{1i_1},\ldots,e_{ki_k},x_{k+1},\ldots,x_r).
$$

Khi $$k=0$$, vế phải chỉ có một số hạng là $$L(x_1,\ldots,x_r)$$ với hệ số $$1_K$$. Giả sử công thức đúng tại $$k<r$$. Trong mỗi số hạng, giữ cố định tất cả các đối số ngoài vị trí $$k+1$$. Tính tuyến tính tại vị trí này cho

$$
\begin{aligned}
&L(e_{1i_1},\ldots,e_{ki_k},x_{k+1},x_{k+2},\ldots,x_r)\\
&\quad=\sum_{i_{k+1}=1}^{d_{k+1}}x_{i_{k+1},k+1}
L(e_{1i_1},\ldots,e_{ki_k},e_{k+1,i_{k+1}},x_{k+2},\ldots,x_r).
\end{aligned}
$$

Thay đẳng thức này vào tổng ở bước $$k$$ thêm một tổng theo $$i_{k+1}$$. Hệ số của mỗi số hạng trở thành $$\bigl(\prod_{j=1}^k x_{i_j j}\bigr)x_{i_{k+1},k+1}=\prod_{j=1}^{k+1}x_{i_j j}$$. Do đó công thức đúng tại $$k+1$$. Lấy $$k=r$$ cho công thức trong mệnh đề.

Ngược lại, đặt $$\mathcal I=\{1,\ldots,d_1\}\times\cdots\times\{1,\ldots,d_r\}$$ và cho trước $$y_{\mathbf i}\in F$$ với mỗi bộ chỉ số $$\mathbf i=(i_1,\ldots,i_r)\in\mathcal I$$. Định nghĩa

$$
L_0(x_1,\ldots,x_r)
=\sum_{\mathbf i\in\mathcal I}
\left(\prod_{j=1}^r x_{i_j j}\right)y_{\mathbf i}.
$$

Các tọa độ $$x_{ij}$$ là duy nhất theo cơ sở của $$E_j$$, nên tổng trên xác định duy nhất một giá trị trong $$F$$ cho mỗi bộ đầu vào. Cố định vị trí $$\ell$$ và giữ nguyên các đối số còn lại. Với $$u=\sum_i u_i e_{\ell i}$$, $$v=\sum_i v_i e_{\ell i}$$ và $$a,b\in K$$, tọa độ thứ $$i$$ của $$au+bv$$ là $$au_i+bv_i$$. Đặt $$w_{\mathbf i}=\bigl(\prod_{j\ne\ell}x_{i_j j}\bigr)y_{\mathbf i}$$. Các vector $$w_{\mathbf i}$$ không phụ thuộc vào đối số ở vị trí $$\ell$$, do đó

$$
\begin{aligned}
L_0(\ldots,au+bv,\ldots)
&=\sum_{\mathbf i\in\mathcal I}(au_{i_\ell}+bv_{i_\ell})w_{\mathbf i}\\
&=a\sum_{\mathbf i\in\mathcal I}u_{i_\ell}w_{\mathbf i}
  +b\sum_{\mathbf i\in\mathcal I}v_{i_\ell}w_{\mathbf i}\\
&=aL_0(\ldots,u,\ldots)+bL_0(\ldots,v,\ldots).
\end{aligned}
$$

Vì $$\ell$$ tùy ý, $$L_0$$ đa tuyến tính. Với $$\mathbf p=(p_1,\ldots,p_r)\in\mathcal I$$, tọa độ thứ $$i_j$$ của $$e_{jp_j}$$ là $$\delta_{i_jp_j}$$, bằng $$1_K$$ khi $$i_j=p_j$$ và bằng $$0_K$$ trong trường hợp còn lại. Bởi vậy

$$
L_0(e_{1p_1},\ldots,e_{rp_r})
=\sum_{\mathbf i\in\mathcal I}
\left(\prod_{j=1}^r\delta_{i_jp_j}\right)y_{\mathbf i}
=y_{\mathbf p}.
$$

Vậy $$L_0$$ nhận đúng các giá trị đã gán. Nếu $$M$$ là một ánh xạ đa tuyến tính khác cũng nhận các giá trị đó thì công thức khai triển đã chứng minh cho $$M(x_1,\ldots,x_r)=L_0(x_1,\ldots,x_r)$$ với mọi bộ đầu vào. Do đó $$M=L_0$$.

Nếu có $$d_j=0$$, thì $$E_j=\{0\}$$. Mọi bộ đầu vào chứa vector không ở vị trí $$j$$, nên tính tuyến tính theo vị trí đó buộc giá trị bằng $$0_F$$. Tập $$\mathcal I$$ rỗng, và tổng rỗng trong công thức cũng cho ánh xạ không.

</details>

Các ánh xạ đa tuyến tính lập thành một không gian vector với các phép toán theo từng giá trị. Với $$F=K$$ và các $$E_j$$ hữu hạn chiều, mỗi bộ chỉ số $$(i_1,\ldots,i_r)$$ cho một dạng tọa độ $$x_{i_1 1}\cdots x_{i_r r}$$. Các dạng này sinh từ công thức trên và độc lập vì có thể thay lần lượt từng bộ vector cơ sở. Vậy số chiều của không gian các dạng là $$d_1\cdots d_r$$.

## 3. Dạng luân phiên và dấu của hoán vị {#alternating-forms}

Với $$\sigma\in S_r$$, dấu $$\operatorname{sgn}(\sigma)$$ được xác định từ tính chẵn lẻ của số nghịch thế. Khi $$\sigma$$ là tích của $$k$$ chuyển vị, dấu là $$(-1)^k$$. Ta dùng cả tính nhân của dấu và việc mỗi chuyển vị có dấu $$-1$$. Xem cách chứng minh trong mục [Chuyển vị, dấu và nhóm luân phiên]({{ '/vi/writing/algebra/permutation-groups/' | relative_url }}#sign-and-alternating-groups).

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Dạng đối xứng, phản đối xứng và luân phiên)</p>

Cho $$L:E^r\to K$$ là một dạng $$r$$-tuyến tính. Dạng $$L$$ là **đối xứng** (symmetric) nếu $$L(x_{\sigma(1)},\ldots,x_{\sigma(r)})=L(x_1,\ldots,x_r)$$ với mọi hoán vị $$\sigma$$, và là **phản đối xứng** (asymmetric) nếu

$$
L(x_{\sigma(1)},\ldots,x_{\sigma(r)})
=\operatorname{sgn}(\sigma)L(x_1,\ldots,x_r).
$$

Dạng $$L$$ là **luân phiên** (alternating) nếu $$L(x_1,\ldots,x_r)=0$$ mỗi khi tồn tại $$i<j$$ sao cho $$x_i=x_j$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đổi chỗ, cộng tổ hợp tuyến tính và phụ thuộc tuyến tính)</p>

Ký hiệu $$\operatorname{char}K$$ chỉ [đặc số]({{ '/vi/writing/algebra/prime-numbers-and-ideals/' | relative_url }}#field-characteristic) của trường $$K$$.

Dạng đa tuyến tính luân phiên là phản đối xứng. Chiều ngược lại đúng nếu $$\operatorname{char}K\ne 2$$. Thay $$x_j$$ bằng $$x_j+\sum_{i\ne j}c_i x_i$$ giữ nguyên giá trị của dạng luân phiên. Nếu họ $$(x_1,\ldots,x_r)$$ phụ thuộc tuyến tính thì dạng luân phiên triệt tiêu trên họ đó.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cố định hai vị trí $$p<q$$ và mọi đối số ở ngoài hai vị trí đó. Ký hiệu $$B(u,v)$$ là giá trị của $$L$$ khi điền $$u$$ vào vị trí $$p$$ và $$v$$ vào vị trí $$q$$. Giả sử $$L$$ luân phiên. Khi ấy $$B(w,w)=0_K$$ với mọi $$w$$. Khai triển theo từng đối số cho

$$
\begin{aligned}
0_K
 &=B(u+v,u+v)\\
 &=B(u,u)+B(u,v)+B(v,u)+B(v,v)\\
 &=B(u,v)+B(v,u).
\end{aligned}
$$

Suy ra $$B(v,u)=-B(u,v)$$. Do hai vị trí được chọn tùy ý, đổi chỗ bất kỳ hai đối số nào cũng nhân giá trị với $$-1_K$$. Nếu $$\sigma=\tau_1\circ\cdots\circ\tau_m$$ là tích của $$m$$ chuyển vị, áp dụng đẳng thức đổi chỗ $$m$$ lần cho

$$
L(x_{\sigma(1)},\ldots,x_{\sigma(r)})
=(-1_K)^mL(x_1,\ldots,x_r)
=\operatorname{sgn}(\sigma)L(x_1,\ldots,x_r).
$$

Ngược lại, giả sử $$L$$ phản đối xứng và $$x_p=x_q$$. Đặt $$\tau=(p\,q)$$. Đổi chỗ hai đối số bằng nhau giữ nguyên bộ đầu vào, trong khi $$\operatorname{sgn}(\tau)=-1$$. Vì thế

$$
L(x_1,\ldots,x_r)=L(x_{\tau(1)},\ldots,x_{\tau(r)})
=-L(x_1,\ldots,x_r).
$$

Suy ra $$(2\cdot1_K)L(x_1,\ldots,x_r)=0_K$$. Nếu $$\operatorname{char}K\ne2$$ thì $$2\cdot1_K$$ khả nghịch, nên $$L(x_1,\ldots,x_r)=0_K$$. Đây là điều kiện luân phiên.

Với $$L$$ luân phiên, tính tuyến tính ở vị trí $$j$$ cho

$$
\begin{aligned}
L\left(\ldots,x_j+\sum_{i\ne j}c_i x_i,\ldots\right)
&=L(x_1,\ldots,x_r)\\
&\quad+\sum_{i\ne j}c_i L(x_1,\ldots,x_{j-1},x_i,x_{j+1},\ldots,x_r).
\end{aligned}
$$

Trong mỗi số hạng bổ sung, cùng vector $$x_i$$ nằm ở vị trí $$i$$ và vị trí $$j$$. Mọi số hạng đó đều bằng không. Nếu họ $$(x_1,\ldots,x_r)$$ phụ thuộc tuyến tính, chọn $$a_1,\ldots,a_r$$ thỏa $$\sum_i a_i x_i=0_E$$ và có $$a_j\ne0_K$$. Giải hệ thức theo $$x_j=-\sum_{i\ne j}(a_i/a_j)x_i$$ rồi khai triển ở vị trí $$j$$, ta được

$$
L(x_1,\ldots,x_r)
=-\sum_{i\ne j}\frac{a_i}{a_j}
 L(x_1,\ldots,x_{j-1},x_i,x_{j+1},\ldots,x_r)=0_K.
$$

Đẳng thức cuối dùng lại tính luân phiên trên từng bộ đối số có hai vị trí chứa $$x_i$$.

</details>

Trong đặc số $$2$$, dạng $$B(x,y)=xy$$ trên $$K\times K$$ thỏa điều kiện phản đối xứng vì $$-1_K=1_K$$. Ta có $$B(1_K,1_K)=1_K$$, nên điều kiện luân phiên mạnh hơn trong trường hợp này.

## 4. Định thức của các vector trong một cơ sở {#determinant-of-vectors}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tồn tại và duy nhất của dạng luân phiên chuẩn hóa)</p>

Cho $$E$$ có số chiều $$n\ge 1$$ và $$\mathcal B=(e_1,\ldots,e_n)$$ là một cơ sở có thứ tự. Có duy nhất một dạng $$n$$-tuyến tính luân phiên $$D_{\mathcal B}$$ thỏa $$D_{\mathcal B}(e_1,\ldots,e_n)=1_K$$. Gọi giá trị $$D_{\mathcal B}(x_1,\ldots,x_n)$$ là **định thức của họ vector trong cơ sở** $$\mathcal B$$. Ta có công thức Leibniz.
$$
D_{\mathcal B}(x_1,\ldots,x_n)
=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)
  \prod_{j=1}^n a_{\sigma(j),j},
\qquad x_j=\sum_{i=1}^n a_{ij}e_i.
$$

Mọi dạng $$n$$-tuyến tính luân phiên $$L$$ trên $$E$$ bằng $$L(e_1,\ldots,e_n)D_{\mathcal B}$$. Không gian các dạng này có số chiều $$1$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cho $$L$$ là một dạng $$n$$-tuyến tính luân phiên và viết $$x_j=\sum_i a_{ij}e_i$$. Áp dụng mệnh đề khai triển theo cơ sở cho

$$
L(x_1,\ldots,x_n)
=\sum_{i_1,\ldots,i_n=1}^n
   \left(\prod_{j=1}^n a_{i_j,j}\right)L(e_{i_1},\ldots,e_{i_n}).
$$

Nếu có $$i_p=i_q$$ với $$p\ne q$$, thì hai đối số của $$L(e_{i_1},\ldots,e_{i_n})$$ bằng nhau, nên số hạng tương ứng bằng không. Khi các chỉ số đôi một phân biệt, ánh xạ $$j\mapsto i_j$$ là song ánh từ $$\{1,\ldots,n\}$$ lên chính nó. Viết $$i_j=\sigma(j)$$, tính phản đối xứng cho

$$
L(e_{\sigma(1)},\ldots,e_{\sigma(n)})
=\operatorname{sgn}(\sigma)L(e_1,\ldots,e_n).
$$

Vì vậy mọi dạng $$L$$ đều bằng $$L(e_1,\ldots,e_n)$$ nhân với biểu thức Leibniz. Đặc biệt, nếu $$L(e_1,\ldots,e_n)=1_K$$, biểu thức đó xác định giá trị của $$L$$ trên mọi bộ đầu vào.

Đặt $$D_{\mathcal B}$$ bằng tổng Leibniz. Nếu giữ cố định mọi đối số ngoài $$x_q$$, số hạng ứng với $$\sigma$$ là $$a_{\sigma(q),q}$$ nhân với một hệ số cố định. Tọa độ $$a_{\sigma(q),q}$$ tuyến tính theo $$x_q$$, nên toàn bộ tổng tuyến tính theo $$x_q$$. Lập luận đúng với mọi $$q$$, nên $$D_{\mathcal B}$$ đa tuyến tính.

Giả sử $$x_p=x_q$$ với $$p\ne q$$ và đặt $$\tau=(p\,q)$$. Hai cột tọa độ $$p,q$$ bằng nhau. Ánh xạ $$\sigma\mapsto\sigma\circ\tau$$ là một đối hợp trên $$S_n$$ và không có điểm bất động, vì $$\sigma\circ\tau=\sigma$$ sẽ kéo theo $$\tau=\operatorname{id}$$. Do đó nó chia tổng Leibniz thành các cặp. Trong mỗi cặp,

$$
\begin{aligned}
\prod_{j=1}^n a_{\sigma(\tau(j)),j}
&=a_{\sigma(q),p}\,a_{\sigma(p),q}
  \prod_{j\ne p,q}a_{\sigma(j),j}\\
&=a_{\sigma(q),q}\,a_{\sigma(p),p}
  \prod_{j\ne p,q}a_{\sigma(j),j}
 =\prod_{j=1}^n a_{\sigma(j),j}.
\end{aligned}
$$

Mặt khác, $$\operatorname{sgn}(\sigma\circ\tau)=-\operatorname{sgn}(\sigma)$$, nên hai số hạng có tổng bằng $$0_K$$. Lập luận này vẫn đúng trong đặc số $$2$$, vì mỗi hệ số cộng với phần tử đối của nó bằng $$0_K$$. Vậy $$D_{\mathcal B}$$ luân phiên.

Tại bộ $$(e_1,\ldots,e_n)$$, ta có $$a_{ij}=\delta_{ij}$$. Số hạng của $$\sigma$$ chứa tích $$\prod_j\delta_{\sigma(j),j}$$, bằng $$1_K$$ nếu $$\sigma=\operatorname{id}$$ và bằng $$0_K$$ nếu có vị trí bị chuyển. Do đó $$D_{\mathcal B}(e_1,\ldots,e_n)=1_K$$. Kết hợp với công thức khai triển ban đầu, $$D_{\mathcal B}$$ là dạng chuẩn hóa duy nhất và mọi dạng luân phiên $$n$$-tuyến tính là bội vô hướng của nó. Vì $$D_{\mathcal B}\ne0$$, không gian các dạng có cơ sở $$(D_{\mathcal B})$$ và số chiều $$1$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Công thức đổi cơ sở và tiêu chuẩn cơ sở)</p>

Với hai cơ sở có thứ tự $$\mathcal B$$ và $$\mathcal C=(f_1,\ldots,f_n)$$, ta có
$$
D_{\mathcal B}(x_1,\ldots,x_n)
=D_{\mathcal B}(f_1,\ldots,f_n)\,D_{\mathcal C}(x_1,\ldots,x_n).
$$

Một họ $$n$$ vector là cơ sở của $$E$$ khi và chỉ khi định thức của nó khác không.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Viết $$x_j=\sum_{i=1}^n b_{ij}f_i$$ theo cơ sở $$\mathcal C$$. Khi khai triển $$D_{\mathcal B}$$ trên các đối số này, các số hạng lặp vector cơ sở đều bằng không. Dùng tính phản đối xứng cho những số hạng còn lại, ta được

$$
\begin{aligned}
D_{\mathcal B}(x_1,\ldots,x_n)
&=\sum_{\sigma\in S_n}\left(\prod_{j=1}^n b_{\sigma(j),j}\right)
   D_{\mathcal B}(f_{\sigma(1)},\ldots,f_{\sigma(n)})\\
&=D_{\mathcal B}(f_1,\ldots,f_n)
   \sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)
   \prod_{j=1}^n b_{\sigma(j),j}\\
&=D_{\mathcal B}(f_1,\ldots,f_n)D_{\mathcal C}(x_1,\ldots,x_n).
\end{aligned}
$$

Để kiểm tra hệ số đổi cơ sở khác không, thay $$x_j=e_j$$ với mọi $$j$$. Vì $$D_{\mathcal B}(e_1,\ldots,e_n)=1_K$$, ta có

$$
1_K=D_{\mathcal B}(f_1,\ldots,f_n)D_{\mathcal C}(e_1,\ldots,e_n).
$$

Suy ra $$D_{\mathcal B}(f_1,\ldots,f_n)\ne0_K$$ và $$D_{\mathcal C}(e_1,\ldots,e_n)=D_{\mathcal B}(f_1,\ldots,f_n)^{-1}$$. Bây giờ nếu $$(x_1,\ldots,x_n)$$ là một cơ sở, lấy chính họ này làm $$\mathcal C$$ để suy ra định thức của nó trong $$\mathcal B$$ khác không. Nếu $$D_{\mathcal B}(x_1,\ldots,x_n)\ne0_K$$, mệnh đề về dạng luân phiên buộc họ đó độc lập tuyến tính. Vì họ có đúng $$n=\dim_K(E)$$ phần tử, nó là một cơ sở.

</details>

## 5. Định thức của tự đồng cấu {#endomorphism-determinant}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Định thức của tự đồng cấu)</p>

Cho $$E$$ hữu hạn chiều và $$T:E\to E$$ tuyến tính. **Định thức** $$\det(T)$$ là vô hướng duy nhất thỏa
$$
D(T(x_1),\ldots,T(x_n))=\det(T)D(x_1,\ldots,x_n).
$$

với mọi dạng $$n$$-tuyến tính luân phiên $$D$$ trên $$E$$, trong đó $$n=\dim_K(E)\ge1$$. Nếu $$E=\{0\}$$, đặt $$\det(T)=1_K$$.

</div>

Để thấy vô hướng này được xác định duy nhất, cố định một dạng luân phiên $$D\ne0$$. Ánh xạ $$(x_1,\ldots,x_n)\mapsto D(T(x_1),\ldots,T(x_n))$$ đa tuyến tính vì $$T(ax+by)=aT(x)+bT(y)$$ và $$D$$ tuyến tính ở từng vị trí. Nếu $$x_i=x_j$$ thì $$T(x_i)=T(x_j)$$, nên dạng mới cũng luân phiên. Không gian các dạng luân phiên $$n$$-tuyến tính có số chiều $$1$$, vì thế dạng mới bằng $$cD$$ với đúng một $$c\in K$$. Với mọi dạng khác $$D'=\lambda D$$, ta có

$$
\begin{aligned}
D'(T(x_1),\ldots,T(x_n))
&=\lambda D(T(x_1),\ldots,T(x_n))\\
&=\lambda c D(x_1,\ldots,x_n)\\
&=cD'(x_1,\ldots,x_n).
\end{aligned}
$$

Vì vậy hệ số $$c$$ dùng được cho mọi $$D'$$ và chính là $$\det(T)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính nhân và khả nghịch)</p>

Cho $$S,T\in\operatorname{End}_K(E)$$. Ta có

$$
\det(\operatorname{id}_E)=1_K,\qquad
\det(S\circ T)=\det(S)\det(T).
$$

Ánh xạ $$T$$ khả nghịch khi và chỉ khi $$\det(T)\ne0_K$$. Nếu $$T$$ khả nghịch, $$\det(T^{-1})=\det(T)^{-1}$$. Với cơ sở $$\mathcal B=(e_1,\ldots,e_n)$$,

$$
\det(T)=D_{\mathcal B}(T(e_1),\ldots,T(e_n)).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giả sử $$n\ge1$$ và đặt $$D=D_{\mathcal B}$$. Thay $$x_j=e_j$$ vào đẳng thức đặc trưng của $$\det(T)$$, ta được

$$
D(T(e_1),\ldots,T(e_n))=\det(T)D(e_1,\ldots,e_n)=\det(T).
$$

Khi $$T=\operatorname{id}_E$$, vế trái bằng $$1_K$$. Với hai tự đồng cấu $$S,T$$, áp dụng đẳng thức đặc trưng của $$S$$ tại bộ $$(T(e_1),\ldots,T(e_n))$$, rồi dùng công thức vừa thu được cho $$T$$.

$$
\begin{aligned}
\det(S\circ T)
&=D(S(T(e_1)),\ldots,S(T(e_n)))\\
&=\det(S)D(T(e_1),\ldots,T(e_n))\\
&=\det(S)\det(T).
\end{aligned}
$$

Theo tiêu chuẩn cơ sở, $$\det(T)\ne0_K$$ đúng khi $$(T(e_1),\ldots,T(e_n))$$ là cơ sở của $$E$$. Nếu họ này là cơ sở, định nghĩa tuyến tính $$U:E\to E$$ bằng $$U(T(e_j))=e_j$$ với mọi $$j$$. Hợp thành $$U\circ T$$ giữ nguyên từng $$e_j$$, còn $$T\circ U$$ giữ nguyên từng $$T(e_j)$$. Mỗi hợp thành là ánh xạ đồng nhất vì nó giữ nguyên mọi vector của một cơ sở. Vậy $$U=T^{-1}$$. Theo chiều ngược lại, nếu $$T$$ khả nghịch, áp dụng tính nhân cho $$T^{-1}\circ T$$ cho

$$
1_K=\det(T^{-1}\circ T)=\det(T^{-1})\det(T).
$$

Tích này bằng $$1_K$$ nên $$\det(T)\ne0_K$$ và $$\det(T^{-1})=\det(T)^{-1}$$. Khi $$E=\{0_E\}$$, tự đồng cấu duy nhất là ánh xạ đồng nhất. Các đẳng thức khi đó theo quy ước định thức bằng $$1_K$$.

</details>

Với $$n\ge1$$, định thức là đồng cấu nhóm toàn ánh từ $$\operatorname{GL}_K(E)$$ lên $$K^\times$$. Thật vậy, tự đồng cấu gửi $$e_1$$ thành $$a e_1$$ và giữ nguyên các vector cơ sở còn lại có định thức $$a$$ với mọi $$a\ne0_K$$. Hạt nhân $$\operatorname{SL}_K(E)=\{T\in\operatorname{GL}_K(E):\det(T)=1_K\}$$ gọi là **nhóm tuyến tính đặc biệt** (special linear group).

Với mỗi $$\sigma\in S_n$$, tự đồng cấu hoán vị cơ sở $$P_\sigma(e_j)=e_{\sigma(j)}$$ thỏa $$\det(P_\sigma)=\operatorname{sgn}(\sigma)$$ trong $$K$$. Trên $$\mathbb R$$, giá trị dương ứng với hoán vị chẵn, còn giá trị âm ứng với hoán vị lẻ. Trên một trường bất kỳ, dấu ở đây là hệ số $$1_K$$ hoặc $$-1_K$$, và hai hệ số trùng nhau trong đặc số $$2$$.

## 6. Định thức {#matrix-determinant}

### 6.1. Định thức của ma trận vuông và phép biến đổi sơ cấp

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Định thức của ma trận vuông)</p>

Cho $$A=(a_{ij})\in M_n(K)$$ với các cột $$A_1,\ldots,A_n$$. Định thức $$\det A$$ là $$D_{\mathcal B}(A_1,\ldots,A_n)$$, trong đó $$\mathcal B$$ là cơ sở chính tắc của $$K^n$$. Theo công thức Leibniz,

$$
\det A=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)
 a_{\sigma(1),1}\cdots a_{\sigma(n),n}.
$$

Ta quy ước định thức của ma trận vuông cấp $$0$$ bằng $$1_K$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tích, đồng dạng và chuyển vị)</p>

Với $$A,B\in M_n(K)$$ và $$P\in\operatorname{GL}_n(K)$$,

$$
\det(AB)=\det A\det B,\qquad
\det(P^{-1}AP)=\det A,\qquad
\det(A^\top)=\det A.
$$

Ma trận $$A$$ khả nghịch đúng khi $$\det A\ne0_K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$T_A(x)=Ax$$ và $$T_B(x)=Bx$$ trên $$K^n$$. Với mỗi vector của cơ sở chính tắc, $$T_A(e_j)=A_j$$, tức cột thứ $$j$$ của $$A$$. Từ công thức tính định thức tự đồng cấu theo ảnh của cơ sở, $$\det(T_A)=\det A$$ và tương tự $$\det(T_B)=\det B$$. Với mọi $$x\in K^n$$,

$$
(T_A\circ T_B)(x)=A(Bx)=(AB)x=T_{AB}(x).
$$

Do đó $$\det(AB)=\det(T_{AB})=\det(T_A)\det(T_B)=\det A\det B$$. Ma trận $$A$$ khả nghịch đúng khi $$T_A$$ khả nghịch. Thật vậy, một nghịch đảo ma trận cho một nghịch đảo tuyến tính, còn ma trận của nghịch đảo tuyến tính trong cơ sở chính tắc thỏa cả hai đẳng thức tích với $$A$$. Áp dụng tiêu chuẩn của tự đồng cấu cho $$A$$ khả nghịch khi và chỉ khi $$\det A\ne0_K$$.

Với $$P$$ khả nghịch, tính nhân áp dụng cho $$P^{-1}P=I_n$$ cho $$\det(P^{-1})\det P=1_K$$. Do đó

$$
\begin{aligned}
\det(P^{-1}AP)
&=\det(P^{-1})\det A\det P\\
&=\det A\bigl(\det(P^{-1})\det P\bigr)
=\det A.
\end{aligned}
$$

Để xét chuyển vị, dùng công thức Leibniz và hệ thức $$1=\operatorname{sgn}(\sigma\sigma^{-1})=\operatorname{sgn}(\sigma)\operatorname{sgn}(\sigma^{-1})$$. Vì dấu nhận giá trị $$\pm1$$, $$\operatorname{sgn}(\sigma^{-1})=\operatorname{sgn}(\sigma)$$. Trong từng tích, đặt $$i=\sigma(j)$$, nên $$j=\sigma^{-1}(i)$$ và $$i$$ chạy qua đúng tập chỉ số cũ. Trong tổng, đổi biến $$\pi=\sigma^{-1}$$, một song ánh trên $$S_n$$. Hai phép đổi chỉ số cho

$$
\begin{aligned}
\det(A^\top)
 &=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)
     \prod_{j=1}^n a_{j,\sigma(j)}\\
 &=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma^{-1})
     \prod_{i=1}^n a_{\sigma^{-1}(i),i}\\
 &=\sum_{\pi\in S_n}\operatorname{sgn}(\pi)
     \prod_{i=1}^n a_{\pi(i),i}
 =\det A.
\end{aligned}
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Phép biến đổi sơ cấp và định thức tam giác)</p>

Các phép biến đổi sơ cấp theo hàng tác động lên định thức như sau.
$$
\begin{aligned}
R_i\leftrightarrow R_j \ (i\ne j)&:\quad \det\mapsto-\det,\\
R_i\leftarrow aR_i&:\quad \det\mapsto a\det,\\
R_i\leftarrow R_i+cR_j \ (i\ne j)&:\quad \det\mapsto\det.
\end{aligned}
$$

Các quy tắc tương ứng cũng đúng theo cột. Nếu $$A$$ tam giác trên hoặc dưới, $$\det A=\prod_{j=1}^n a_{jj}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$D=D_{\mathcal B}$$ với $$\mathcal B$$ là cơ sở chính tắc và viết $$\det A=D(A_1,\ldots,A_n)$$. Đổi cột $$p$$ và $$q$$ ứng với một chuyển vị của các đối số. Tính phản đối xứng nhân giá trị với $$\operatorname{sgn}((p\,q))=-1_K$$. Nhân cột $$p$$ với $$a$$ cho

$$
D(A_1,\ldots,aA_p,\ldots,A_n)=aD(A_1,\ldots,A_p,\ldots,A_n).
$$

Với $$p\ne q$$, tuyến tính theo cột $$p$$ còn cho

$$
\begin{aligned}
&D(A_1,\ldots,A_{p-1},A_p+cA_q,A_{p+1},\ldots,A_n)\\
&\quad=D(A_1,\ldots,A_n)
+cD(A_1,\ldots,A_{p-1},A_q,A_{p+1},\ldots,A_n)\\
&\quad=D(A_1,\ldots,A_n).
\end{aligned}
$$

Dạng luân phiên triệt tiêu số hạng thứ hai vì $$A_q$$ xuất hiện ở cả vị trí $$p$$ và $$q$$. Nếu $$B$$ thu được từ $$A$$ bằng một phép biến đổi hàng, $$B^\top$$ thu được từ $$A^\top$$ bằng phép biến đổi cột tương ứng, với cùng hệ số. Áp dụng kết quả theo cột rồi dùng $$\det(B^\top)=\det B$$ và $$\det(A^\top)=\det A$$ cho đúng hệ số biến đổi theo hàng.

Nếu $$A$$ tam giác trên, $$a_{\sigma(j),j}=0_K$$ khi $$\sigma(j)>j$$. Do đó một số hạng Leibniz khác không chỉ có thể ứng với $$\sigma(j)\le j$$ tại mọi $$j$$. Nhưng hoán vị bảo toàn tổng các chỉ số, nên

$$
\sum_{j=1}^n(j-\sigma(j))=\sum_{j=1}^n j-\sum_{j=1}^n \sigma(j)=0.
$$

Mỗi hiệu ở vế trái là một số nguyên không âm, nên mọi hiệu bằng $$0$$. Vậy mọi hoán vị ngoài hoán vị đồng nhất đều cho số hạng bằng không. Số hạng đồng nhất có dấu $$1_K$$ và cho $$\prod_j a_{jj}$$, kể cả khi tích đó bằng không. Nếu $$A$$ tam giác dưới, $$A^\top$$ tam giác trên và có cùng đường chéo, nên $$\det A=\det(A^\top)=\prod_j a_{jj}$$.

</details>

**Ví dụ 1 (Tính định thức bằng khử hàng).** Các phép $$R_2\leftarrow R_2-2R_1$$, $$R_3\leftarrow R_3-R_1$$ và $$R_3\leftarrow R_3+R_2$$ đều giữ nguyên định thức. Vì vậy

$$
\det\begin{pmatrix}1&2&1\\2&5&3\\1&1&2\end{pmatrix}
=\det\begin{pmatrix}1&2&1\\0&1&1\\0&0&2\end{pmatrix}=2.
$$

Nếu làm việc trên $$\mathbb R$$, ma trận này khả nghịch. Nếu các hệ số được hiểu trên một trường đặc số $$2$$, kết quả bằng $$0_K$$.

Trên $$\mathbb R$$ có thể đọc dấu của $$\det A$$ ngay trong quá trình khử. Nếu khử bằng phép cộng bội của hàng khác và $$q$$ lần đổi hàng, thu được ma trận tam giác $$U=(u_{ij})$$ thì $$\det A=(-1)^q\prod_i u_{ii}$$. Khi mọi $$u_{ii}$$ khác không, dấu cuối cùng là tích giữa dấu của hoán vị hàng và dấu của các phần tử chéo. Nếu có phần tử chéo bằng không thì định thức bằng không.

### 6.2. Định hướng và thể tích {#geometric-meaning}

Xét $$\mathbb R^n$$ với cơ sở trực chuẩn chính tắc $$\mathcal E=(e_1,\ldots,e_n)$$. Họ vector có thứ tự $$(x_1,\ldots,x_n)$$ sinh ra hình hộp song song (parallelotope)

$$
P(x_1,\ldots,x_n)
=\left\{\sum_{i=1}^n t_i x_i:\ 0\le t_i\le1\text{ với mọi }i\right\}.
$$

Trong mặt phẳng, đây là hình bình hành. Trong không gian ba chiều, đây là hình hộp có các mặt là hình bình hành. Khi họ cạnh độc lập, dấu của $$D_{\mathcal E}(x_1,\ldots,x_n)$$ so sánh định hướng của họ cạnh với định hướng của cơ sở $$\mathcal E$$. Đổi chỗ hai cạnh giữ nguyên hình hộp nhưng đảo định hướng, nên thể tích có hướng đổi dấu.

Để thấy vì sao thể tích có hướng tuyến tính theo từng cạnh, giữ cố định các cạnh còn lại làm đáy. Nếu chúng độc lập, chúng sinh một siêu phẳng. Sau khi chọn chiều dương của pháp tuyến tương ứng với thứ tự các cạnh, chiều cao có dấu của cạnh đang xét là thành phần của cạnh đó theo pháp tuyến. Đó là một hàm tuyến tính của cạnh. Nhân với thể tích cố định của đáy cho tính tuyến tính ở vị trí này. Cộng vào cạnh một tổ hợp của các cạnh đáy cũng giữ nguyên thể tích, vì tổ hợp đó có thành phần pháp tuyến bằng không. Nếu các cạnh đáy phụ thuộc, mọi hình hộp thu được có thể tích $$n$$ chiều bằng không. Tính luân phiên phản ánh trường hợp hai cạnh trùng nhau, còn điều kiện chuẩn hóa xác định thể tích của hình lập phương đơn vị bằng $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thể tích có hướng và hệ số thay đổi thể tích)</p>

Cho $$P=P(x_1,\ldots,x_n)$$ và $$T:\mathbb R^n\to\mathbb R^n$$ tuyến tính. Ký hiệu $$\operatorname{vol}_n$$ là thể tích Euclid $$n$$ chiều. Khi đó

$$
\begin{aligned}
\operatorname{vol}_n(P(x_1,\ldots,x_n))
&=\bigl\lvert D_{\mathcal E}(x_1,\ldots,x_n)\bigr\rvert,\\
D_{\mathcal E}(T(x_1),\ldots,T(x_n))
&=\det(T)D_{\mathcal E}(x_1,\ldots,x_n),\\
\operatorname{vol}_n(T(P))
&=\lvert\det(T)\rvert\,\operatorname{vol}_n(P).
\end{aligned}
$$

Khi $$\operatorname{vol}_n(P)>0$$, các đẳng thức trên cho hai tỉ số.

$$
\det(T)=\frac{D_{\mathcal E}(T(x_1),\ldots,T(x_n))}
                   {D_{\mathcal E}(x_1,\ldots,x_n)},\qquad
\lvert\det(T)\rvert
=\frac{\operatorname{vol}_n(T(P))}{\operatorname{vol}_n(P)}.
$$

Nếu $$\det(T)>0$$, định hướng được bảo toàn. Nếu $$\det(T)<0$$, định hướng bị đảo. Nếu $$\det(T)=0$$, ảnh nằm trong một không gian con có số chiều nhỏ hơn $$n$$ và có thể tích $$n$$ chiều bằng không.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu họ $$(x_1,\ldots,x_n)$$ phụ thuộc tuyến tính, hình hộp nằm trong một không gian con có số chiều nhỏ hơn $$n$$, nên thể tích $$n$$ chiều bằng không. Định thức cũng triệt tiêu theo tính luân phiên. Giả sử từ đây họ cạnh độc lập. Đặt $$W_0=\{0\}$$ và với mỗi $$1\le i\le n$$, lấy

$$
W_{i-1}=\operatorname{span}\{x_1,\ldots,x_{i-1}\},\qquad
u_i=x_i-\operatorname{proj}_{W_{i-1}}(x_i).
$$

Khi xem hình hộp sinh bởi $$x_1,\ldots,x_i$$ trong không gian con $$i$$ chiều của nó, đáy sinh bởi $$x_1,\ldots,x_{i-1}$$. Các thiết diện song song với đáy là những bản tịnh tiến của đáy, cách nhau theo phương vuông góc trên đoạn dài $$\lVert u_i\rVert$$. Vì vậy thể tích $$i$$ chiều bằng thể tích đáy nhân với chiều cao $$\lVert u_i\rVert$$. Áp dụng lần lượt công thức đáy nhân chiều cao, bắt đầu từ độ dài $$\lVert u_1\rVert=\lVert x_1\rVert$$, ta được

$$
\operatorname{vol}_n(P(x_1,\ldots,x_n))
=\prod_{i=1}^n\lVert u_i\rVert.
$$

Mỗi phép thay $$x_i$$ bằng $$u_i$$ chỉ trừ một tổ hợp tuyến tính của các cạnh đứng trước. Các cạnh đã thay $$(u_1,\ldots,u_{i-1})$$ vẫn sinh $$W_{i-1}$$, vì $$x_j-u_j$$ thuộc không gian sinh bởi các cạnh trước vị trí $$j$$. Do đó phép thay này giữ nguyên định thức. Các vector $$q_i=u_i/\lVert u_i\rVert$$ tạo thành một cơ sở trực chuẩn. Ma trận $$Q$$ có các cột $$q_i$$ thỏa $$Q^\top Q=I_n$$, nên $$1=\det(Q^\top Q)=(\det Q)^2$$. Dùng tính đa tuyến tính để đưa độ dài các cạnh ra ngoài, ta có

$$
D_{\mathcal E}(x_1,\ldots,x_n)
=D_{\mathcal E}(u_1,\ldots,u_n)
=\left(\prod_{i=1}^n\lVert u_i\rVert\right)\det Q.
$$

Vì $$\lvert\det Q\rvert=1$$, lấy giá trị tuyệt đối cho đẳng thức thể tích đầu tiên.

Do $$T$$ tuyến tính, nó gửi $$\sum_i t_i x_i$$ thành $$\sum_i t_i T(x_i)$$ với cùng các hệ số $$t_i$$. Khi các hệ số chạy trong đoạn $$[0,1]$$, điều này cho đẳng thức tập hợp

$$
T(P(x_1,\ldots,x_n))=P(T(x_1),\ldots,T(x_n)).
$$

Đẳng thức về thể tích có hướng chính là công thức định nghĩa $$\det(T)$$ áp dụng cho dạng chuẩn hóa $$D_{\mathcal E}$$. Lấy giá trị tuyệt đối và dùng công thức thể tích cho họ cạnh ban đầu và họ cạnh ảnh cho hệ số $$\lvert\det(T)\rvert$$. Nếu $$\det(T)=0$$, $$T$$ suy biến, nên ảnh của hình hộp nằm trong không gian con thực sự $$\operatorname{im}T$$.

</details>

Trong mặt phẳng, lấy $$x_1=(1,0)$$, $$x_2=(1,2)$$ và $$T(a,b)=(-2a+b,3b)$$. Khi đó $$T(x_1)=(-2,0)$$ và $$T(x_2)=(0,6)$$. Ma trận chính tắc của $$T$$ có hai phần tử chéo là $$-2$$ và $$3$$, với phần tử dưới đường chéo bằng không, nên $$\det(T)=-6$$. Tính ở hai họ cạnh cho

$$
D_{\mathcal E}(x_1,x_2)
=\det\begin{pmatrix}1&1\\0&2\end{pmatrix}=2,\qquad
D_{\mathcal E}(T(x_1),T(x_2))
=\det\begin{pmatrix}-2&0\\0&6\end{pmatrix}=-12.
$$

Diện tích tăng từ $$2$$ lên $$12$$, tức gấp $$6$$ lần. Mũi tên cong trong hình đi từ cạnh thứ nhất đến cạnh thứ hai, cho thấy cặp cạnh ban đầu ngược chiều kim đồng hồ còn cặp cạnh ảnh cùng chiều kim đồng hồ.

<figure class="article-figure">
  <img src="{{ '/assets/determinant-volume-scaling.png' | relative_url }}" alt="Hai hệ trục cùng tỉ lệ. Bên trái, hai cạnh từ gốc đến (1, 0) và (1, 2) tạo hình bình hành có diện tích 2, định hướng ngược chiều kim đồng hồ. Bên phải, hai cạnh ảnh đến (−2, 0) và (0, 6) tạo hình chữ nhật có diện tích 12, định hướng cùng chiều kim đồng hồ." width="2064" height="1284" loading="lazy">
  <figcaption>Phép biến đổi nhân diện tích với 6 và đảo định hướng. Diện tích có hướng từ 2 thành −12.</figcaption>
</figure>

## 7. Định thức con, khai triển Laplace và ma trận phụ hợp {#minors-and-laplace}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Định thức con, phần bù đại số và ma trận phụ hợp)</p>

Với hai tập chỉ số $$I,J$$ có cùng lực lượng, ký hiệu $$A[I,J]$$ là ma trận con lấy các hàng trong $$I$$ và các cột trong $$J$$ theo thứ tự tăng dần. Giá trị $$\det A[I,J]$$ là một **định thức con** (minor) cấp $$\lvert I\rvert$$. Nếu $$I=J$$, ta gọi đó là định thức con chính (principal minor).

Với ma trận vuông $$A\in M_n(K)$$, phần bù được lấy trong $$\{1,\ldots,n\}$$. **Phần bù đại số** (cofactor) tại $$(i,j)$$ và **ma trận phụ hợp** (adjugate) là
$$
C_{ij}=(-1)^{i+j}\det A[\{i\}^c,\{j\}^c],
\qquad
\operatorname{adj}(A)=(C_{ji})_{i,j=1}^n.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Khai triển Laplace theo một nhóm cột)</p>

Cố định một tập cột $$J$$ có $$p$$ phần tử và đặt $$s(J)=\sum_{j\in J}j$$. Khi đó
$$
\det A
=\sum_{\substack{I\subseteq\{1,\ldots,n\}\\ \lvert I\rvert=p}}
(-1)^{s(I)+s(J)}\det A[I,J]\,\det A[I^c,J^c].
$$

Lấy $$p=1$$ và $$J=\{j\}$$ cho khai triển theo cột $$j$$. Lấy chuyển vị cho công thức theo hàng $$i$$. Cụ thể,

$$
\det A=\sum_{i=1}^n a_{ij}C_{ij}\quad(j\text{ fixed}),\qquad
\det A=\sum_{j=1}^n a_{ij}C_{ij}\quad(i\text{ fixed}).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mỗi số hạng Leibniz ứng với một hoán vị $$\sigma$$ và chọn hàng $$\sigma(j)$$ trong cột $$j$$. Vì $$\sigma$$ là song ánh, tập hàng $$I=\sigma(J)$$ có đúng $$p$$ phần tử. Các tập hoán vị ứng với những $$I$$ khác nhau tạo thành một phân hoạch của $$S_n$$, nên

$$
\det A=\sum_{\substack{I\subseteq\{1,\ldots,n\}\\ \lvert I\rvert=p}} S_I,\qquad
S_I=\sum_{\substack{\sigma\in S_n\\\sigma(J)=I}}
  \operatorname{sgn}(\sigma)\prod_{j=1}^n a_{\sigma(j),j}.
$$

Cố định $$I$$. Đặt $$\alpha$$ là hoán vị liệt kê trước các phần tử của $$I$$ theo thứ tự tăng, sau đó các phần tử của $$I^c$$ theo thứ tự tăng. Tương tự, $$\beta$$ liệt kê $$J$$ rồi $$J^c$$. Nếu $$I=\{i_1<\cdots<i_p\}$$, trong danh sách mới, $$i_k$$ đứng trước đúng $$i_k-k$$ phần tử nhỏ hơn nó thuộc $$I^c$$. Đó là toàn bộ nghịch thế có $$i_k$$ ở vị trí đầu của cặp, vì thứ tự trong mỗi nhóm được giữ nguyên. Do đó

$$
\operatorname{sgn}(\alpha)=(-1)^{s(I)-p(p+1)/2},\qquad
\operatorname{sgn}(\beta)=(-1)^{s(J)-p(p+1)/2}.
$$

Với mỗi $$\sigma$$ thỏa $$\sigma(J)=I$$, chuyển sang các vị trí trong hai danh sách mới bằng công thức

$$
\tau=\alpha^{-1}\circ\sigma\circ\beta,\qquad
\operatorname{sgn}(\sigma)
 =\operatorname{sgn}(\alpha)\operatorname{sgn}(\beta)\operatorname{sgn}(\tau).
$$

Vì $$\beta(\{1,\ldots,p\})=J$$ và $$\alpha(\{1,\ldots,p\})=I$$, $$\tau$$ gửi $$\{1,\ldots,p\}$$ lên chính nó. Do đó nó xác định một cặp $$(u,v)\in S_p\times S_{n-p}$$ với $$\tau(k)=u(k)$$ khi $$1\le k\le p$$ và $$\tau(p+k)=p+v(k)$$ khi $$1\le k\le n-p$$. Ngược lại, mỗi cặp như vậy xác định duy nhất $$\tau$$, rồi $$\sigma=\alpha\circ\tau\circ\beta^{-1}$$. Không có nghịch thế giữa hai khối, vì mọi ảnh của khối đầu đều nhỏ hơn mọi ảnh của khối sau. Vậy $$\operatorname{sgn}(\tau)=\operatorname{sgn}(u)\operatorname{sgn}(v)$$.

Trong tích hệ số, đặt $$j=\beta(k)$$ rồi dùng $$\sigma(\beta(k))=\alpha(\tau(k))$$. Khi đó

$$
\begin{aligned}
\prod_{j=1}^n a_{\sigma(j),j}
 &=\prod_{k=1}^n a_{\sigma(\beta(k)),\beta(k)}\\
 &=\prod_{k=1}^p a_{\alpha(u(k)),\beta(k)}
   \prod_{k=1}^{n-p}a_{\alpha(p+v(k)),\beta(p+k)}.
\end{aligned}
$$

Thừa số đầu là tích chọn phần tử trong ma trận $$A[I,J]$$ theo hoán vị $$u$$, còn thừa số sau thuộc ma trận $$A[I^c,J^c]$$ theo $$v$$. Vì hai hoán vị chạy độc lập, tổng theo $$u,v$$ của các tích có dấu tách thành tích của hai tổng Leibniz. Suy ra

$$
S_I=\operatorname{sgn}(\alpha)\operatorname{sgn}(\beta)
       \det A[I,J]\,\det A[I^c,J^c].
$$

Tích hai dấu là $$(-1)^{s(I)+s(J)-p(p+1)}=(-1)^{s(I)+s(J)}$$, vì $$p(p+1)$$ chẵn. Thay vào tổng theo $$I$$ cho công thức Laplace. Nếu $$p=0$$ hoặc $$p=n$$ thì tổng chỉ có một số hạng, bằng $$\det A$$ theo quy ước định thức cấp $$0$$ bằng $$1_K$$.

Khi $$J=\{j\}$$, mỗi tập hàng có dạng $$I=\{i\}$$. Định thức con thứ nhất là $$a_{ij}$$ và $$(-1)^{s(I)+s(J)}\det A[I^c,J^c]=C_{ij}$$. Ta được khai triển theo cột $$j$$. Áp dụng kết quả cho cột $$i$$ của $$A^\top$$. Phần bù đại số ở vị trí $$(j,i)$$ của $$A^\top$$ là $$C_{ij}$$ của $$A$$, vì hai ma trận con tương ứng là chuyển vị của nhau. Kết hợp với $$\det(A^\top)=\det A$$ cho khai triển theo hàng $$i$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ma trận phụ hợp và công thức nghịch đảo)</p>

Với mọi ma trận vuông $$A$$,

$$
A\operatorname{adj}(A)=\operatorname{adj}(A)A=(\det A)I_n.
$$

Nếu $$\det A\ne0_K$$, thì $$A^{-1}=(\det A)^{-1}\operatorname{adj}(A)$$. Nếu các hệ số thuộc một vành con $$R\subseteq K$$ cùng đơn vị, ma trận $$A$$ khả nghịch trong $$M_n(R)$$ khi và chỉ khi $$\det A$$ khả nghịch trong $$R$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Theo định nghĩa, phần tử ở vị trí $$(i,j)$$ của $$\operatorname{adj}(A)$$ là $$C_{ji}$$. Tính từng phần tử của hai tích cho

$$
\begin{aligned}
(A\operatorname{adj}(A))_{ij}&=\sum_{k=1}^n a_{ik}C_{jk},\\
(\operatorname{adj}(A)A)_{ij}&=\sum_{k=1}^n C_{ki}a_{kj}.
\end{aligned}
$$

Nếu $$i=j$$, tổng thứ nhất là khai triển $$\det A$$ theo hàng $$i$$, còn tổng thứ hai là khai triển $$\det A$$ theo cột $$i$$.

Nếu $$i\ne j$$, gọi $$H$$ là ma trận thu được khi thay hàng $$j$$ của $$A$$ bằng hàng $$i$$. Phần bù đại số của $$H$$ tại $$(j,k)$$ bằng $$C_{jk}$$ của $$A$$, vì khi xóa hàng $$j$$ và cột $$k$$, sự thay đổi ở hàng $$j$$ biến mất. Khai triển $$\det H$$ theo hàng $$j$$ cho $$\det H=\sum_k a_{ik}C_{jk}$$. Hai hàng $$i,j$$ của $$H$$ giống nhau, nên $$\det H=0_K$$. Vì thế mọi phần tử ngoài đường chéo của $$A\operatorname{adj}(A)$$ đều bằng không.

Vẫn với $$i\ne j$$, gọi $$G$$ là ma trận thu được khi thay cột $$i$$ của $$A$$ bằng cột $$j$$. Phần bù đại số tại $$(k,i)$$ không đổi vì ma trận con dùng để tính nó xóa chính cột $$i$$. Khai triển theo cột $$i$$ cho $$\det G=\sum_k C_{ki}a_{kj}$$. Hai cột $$i,j$$ của $$G$$ giống nhau nên $$\det G=0_K$$. Điều này chứng minh rằng cả hai tích đều bằng $$(\det A)I_n$$.

Khi $$d=\det A\ne0_K$$, đặt $$B=d^{-1}\operatorname{adj}(A)$$. Hai đẳng thức tích cho $$AB=d^{-1}dI_n=I_n$$ và $$BA=I_n$$, nên $$B=A^{-1}$$. Nếu $$A$$ có hệ số trong $$R$$ thì các định thức con thuộc $$R$$, vì chúng là tổng các tích có dấu của những hệ số đó. Khi $$d$$ khả nghịch trong $$R$$, công thức trên cho $$B\in M_n(R)$$. Ngược lại, nếu $$B$$ là nghịch đảo trong $$M_n(R)$$ thì $$\det B\in R$$ và

$$
(\det A)(\det B)=\det(AB)=\det I_n=1_R.
$$

Do đó $$d$$ khả nghịch trong $$R$$ với nghịch đảo $$\det B$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Định thức của ma trận tam giác khối)</p>

Nếu $$B,D$$ là các khối vuông thì

$$
\det\begin{pmatrix}B&C\\0&D\end{pmatrix}=\det B\,\det D.
$$

Công thức cũng đúng cho dạng tam giác khối dưới. Với nhiều khối chéo vuông, định thức bằng tích các định thức của các khối chéo.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$A=\begin{pmatrix}B&C\\0&D\end{pmatrix}$$, với $$B$$ cấp $$p$$ và $$A$$ cấp $$n$$. Khai triển Laplace theo tập cột $$J=\{1,\ldots,p\}$$. Nếu tập hàng $$I$$ có $$p$$ phần tử và $$I\ne J$$ thì tồn tại $$i\in I\setminus J$$, vì $$I,J$$ có cùng lực lượng. Hàng $$i$$ thuộc khối dưới và mọi phần tử của hàng đó trên các cột $$J$$ đều bằng không. Vì vậy $$A[I,J]$$ có một hàng không, nên $$\det A[I,J]=0_K$$. Trong tổng chỉ còn số hạng $$I=J$$, với

$$
(-1)^{s(J)+s(J)}=1_K,\qquad A[J,J]=B,\qquad A[J^c,J^c]=D.
$$

Do đó $$\det A=\det B\det D$$. Nếu $$A$$ tam giác khối dưới, $$A^\top$$ tam giác khối trên với hai khối chéo $$B^\top,D^\top$$. Ta có $$\det A=\det(A^\top)=\det(B^\top)\det(D^\top)=\det B\det D$$.

Với $$m\ge2$$ khối chéo, gọi $$B_1$$ là khối đầu và $$A_2$$ là ma trận con gồm $$m-1$$ khối còn lại. Công thức hai khối cho $$\det A=\det B_1\det A_2$$. Áp dụng quy nạp cho $$A_2$$ thu được $$\det A=\prod_{j=1}^m\det B_j$$, với trường hợp $$m=1$$ là đẳng thức trực tiếp.

</details>

### 7.1. Cách tìm ma trận nghịch đảo bằng định thức {#computing-an-inverse}

Theo tiêu chuẩn khả nghịch, trước tiên tính $$\Delta=\det A$$. Nếu $$\Delta=0_K$$, ma trận không có nghịch đảo. Nếu $$\Delta\ne0_K$$, với mỗi vị trí $$(i,j)$$, xóa hàng $$i$$ và cột $$j$$ của $$A$$, tính định thức của ma trận còn lại rồi nhân với $$(-1)^{i+j}$$. Kết quả là phần bù đại số $$C_{ij}$$. Chuyển vị ma trận các phần bù đại số, sau đó chia từng phần tử cho $$\Delta$$ để được

$$
C=(C_{ij})_{1\le i,j\le n},\qquad
A^{-1}=\frac{1}{\det A}C^\top,\qquad
(A^{-1})_{ij}=\frac{C_{ji}}{\det A}.
$$

Chỉ số bị đổi chỗ trong công thức trên. Chẳng hạn, để tìm $$(A^{-1})_{12}$$, cần xóa **hàng 2, cột 1** của $$A$$ để tính $$C_{21}$$.

Trong bài [Ánh xạ tuyến tính]({{ '/vi/writing/linear-algebra/linear-maps/' | relative_url }}#composition-and-isomorphisms), nghịch đảo của một đẳng cấu gửi mỗi vector đích về nghịch ảnh duy nhất của nó. Áp dụng cho $$x\mapsto Ax$$, nghịch ảnh của vector cơ sở thứ $$j$$ là cột thứ $$j$$ của $$A^{-1}$$. Thật vậy,

$$
Ax^{(j)}=e_j,\qquad
x^{(j)}=A^{-1}e_j
       =\frac{1}{\det A}\begin{pmatrix}C_{j1}\\ \vdots\\ C_{jn}\end{pmatrix}.
$$

Do đó nếu chỉ cần cột thứ $$j$$ của nghịch đảo, sau khi biết $$\det A$$ ta chỉ cần tính các phần bù đại số của **hàng $$j$$** trong $$A$$.

Với ma trận cấp hai, ma trận các phần bù đại số là $$C=\begin{pmatrix}d&-c\\-b&a\end{pmatrix}$$ khi $$A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$$. Công thức nghịch đảo trở thành

$$
\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}
=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix},
\qquad ad-bc\ne0_K.
$$

Áp dụng cho ma trận $$\begin{pmatrix}1&2\\3&5\end{pmatrix}$$ trong ví dụ tính nghịch đảo của bài [Ma trận]({{ '/vi/writing/linear-algebra/matrices/' | relative_url }}#elementary-operations), ta có định thức $$-1$$ và nhận lại $$\begin{pmatrix}-5&2\\3&-1\end{pmatrix}$$. Phương pháp Gauss–Jordan trong bài đó thực hiện cùng một dãy phép biến đổi hàng trên hai khối $$[\,A\ \ I_n\,]$$. Nếu $$L$$ là tích các ma trận sơ cấp ứng với dãy biến đổi, hai khối sau phép khử là $$[\,LA\ \ L\,]$$. Khi $$LA=I_n$$, nhân bên phải với $$A^{-1}$$ cho $$L=A^{-1}$$. Hai phương pháp vì vậy tìm cùng một ma trận.

**Ví dụ 2 (Tính nghịch đảo của ma trận cấp ba).** Trên $$\mathbb R$$, lấy lại ma trận trong Ví dụ 1.

$$
A=\begin{pmatrix}
1&2&1\\
2&5&3\\
1&1&2
\end{pmatrix}.
$$

Tính lần lượt chín phần bù đại số. Chẳng hạn, xóa hàng $$1$$ và cột $$2$$ cho ma trận con $$\begin{pmatrix}2&3\\1&2\end{pmatrix}$$ và hệ số dấu $$(-1)^{1+2}=-1$$. Các phép tính là

$$
\begin{aligned}
C_{11}&=5\cdot2-3\cdot1=7,
& C_{12}&=-(2\cdot2-3\cdot1)=-1,\\
C_{13}&=2\cdot1-5\cdot1=-3,
& C_{21}&=-(2\cdot2-1\cdot1)=-3,\\
C_{22}&=1\cdot2-1\cdot1=1,
& C_{23}&=-(1\cdot1-2\cdot1)=1,\\
C_{31}&=2\cdot3-1\cdot5=1,
& C_{32}&=-(1\cdot3-1\cdot2)=-1,\\
C_{33}&=1\cdot5-2\cdot2=1.
\end{aligned}
$$

Khai triển theo hàng đầu để tính mẫu số, rồi chuyển vị $$C$$ và chia cho mẫu số đó.

$$
\det A=1\cdot C_{11}+2\cdot C_{12}+1\cdot C_{13}
      =7-2-3=2,\qquad
A^{-1}=\frac12\begin{pmatrix}
7&-3&1\\
-1&1&-1\\
-3&1&1
\end{pmatrix}.
$$

Phần tử hàng $$1$$, cột $$2$$ là $$-3/2$$, lấy từ $$C_{21}=-3$$. Nhân trực tiếp kiểm tra kết quả.

$$
A A^{-1}
=\frac12
 \begin{pmatrix}1&2&1\\2&5&3\\1&1&2\end{pmatrix}
 \begin{pmatrix}7&-3&1\\-1&1&-1\\-3&1&1\end{pmatrix}
=\frac12\begin{pmatrix}2&0&0\\0&2&0\\0&0&2\end{pmatrix}
=I_3.
$$

## 8. Các định thức điển hình {#examples}

**Ví dụ 3 (Định thức cấp hai và quy tắc Sarrus).** Trong cấp hai, hoán vị đồng nhất đóng góp $$a_{11}a_{22}$$, còn chuyển vị $$(1\,2)$$ đóng góp $$-a_{21}a_{12}$$. Trong cấp ba, đồng nhất và hai chu trình độ dài ba là chẵn, còn ba chuyển vị là lẻ. Thay sáu hoán vị vào công thức Leibniz cho
$$
\begin{aligned}
\det A={}&a_{11}a_{22}a_{33}
+a_{21}a_{32}a_{13}
+a_{31}a_{12}a_{23}\\
&-a_{21}a_{12}a_{33}
-a_{31}a_{22}a_{13}
-a_{11}a_{32}a_{23}.
\end{aligned}
$$

Cụ thể, chu trình $$(1\,2\,3)$$ chọn hàng $$2,3,1$$ lần lượt trên ba cột và có dấu dương vì nó là tích của hai chuyển vị. Chuyển vị $$(1\,2)$$ chọn hàng $$2,1,3$$ và có dấu âm. Quy tắc Sarrus là cách ghi nhớ sáu số hạng ở cấp ba.

**Ví dụ 4 (Phân tích định thức theo các tổ hợp dấu).** Giả sử $$\operatorname{char}K\ne2$$ và xét
$$
A=\begin{pmatrix}
a&b&c&d\\
b&a&d&c\\
c&d&a&b\\
d&c&b&a
\end{pmatrix}.
$$

Đặt $$u_1=(1,1,1,1)^\top$$, $$u_2=(1,1,-1,-1)^\top$$, $$u_3=(1,-1,1,-1)^\top$$ và $$u_4=(1,-1,-1,1)^\top$$. Nhân lần lượt từng vector với $$A$$ cho $$Au_k=\lambda_k u_k$$, trong đó $$\lambda_k$$ là tích vô hướng của hàng đầu của $$A$$ với $$u_k$$. Chẳng hạn $$Au_2=(a+b-c-d,b+a-d-c,c+d-a-b,d+c-b-a)^\top=(a+b-c-d)u_2$$. Ma trận $$Q$$ có các cột $$u_k$$ thỏa $$Q^\top Q=4I_4$$, vì mỗi cột có tích vô hướng với chính nó bằng $$4$$, và hai cột khác nhau có đúng hai dấu trùng và hai dấu đối. Do $$4$$ khả nghịch, $$Q$$ khả nghịch. Lấy định thức của $$AQ=Q\operatorname{diag}(\lambda_1,\lambda_2,\lambda_3,\lambda_4)$$ cho
$$
\det A=(a+b+c+d)(a+b-c-d)(a-b+c-d)(a-b-c+d).
$$

**Ví dụ 5 (Định thức Vandermonde).** Với $$x_1,\ldots,x_n\in K$$,
$$
V_n=(x_j^{i-1})_{1\le i,j\le n},\qquad
\det V_n=\prod_{1\le i<j\le n}(x_j-x_i).
$$

Thực hiện $$R_i\leftarrow R_i-x_1R_{i-1}$$ theo thứ tự $$i=n,n-1,\ldots,2$$. Thứ tự giảm bảo đảm hàng $$R_{i-1}$$ còn nguyên lúc thực hiện phép trừ. Cột đầu chỉ còn phần tử $$1_K$$ ở hàng đầu. Khai triển theo cột đầu, phần tử của ma trận con tại hàng gốc $$i\ge2$$ và cột gốc $$j\ge2$$ là

$$
x_j^{i-1}-x_1x_j^{i-2}=(x_j-x_1)x_j^{i-2}.
$$

Đưa $$x_j-x_1$$ ra ngoài từng cột, ta được $$\det V_n=\bigl(\prod_{j=2}^n(x_j-x_1)\bigr)\det V_{n-1}(x_2,\ldots,x_n)$$. Từ $$\det V_1=1_K$$, lặp công thức cho tích đã nêu. Công thức cho thấy ma trận khả nghịch đúng khi các $$x_j$$ phân biệt.

**Ví dụ 6 (Định thức ma trận tuần hoàn).** Trên $$\mathbb C$$, xét **ma trận tuần hoàn** (circulant matrix) $$C=(a_{(j-i)\bmod n})_{0\le i,j<n}$$. Ta có
$$
\det C=\prod_{k=0}^{n-1}\left(\sum_{r=0}^{n-1}a_r\zeta^{kr}\right),
\qquad \zeta=\exp(2\pi\mathrm i/n).
$$

Với mỗi $$k$$, đặt $$v_k=(1,\zeta^k,\ldots,\zeta^{(n-1)k})^\top$$. Trong tích $$Cv_k$$, tọa độ $$i$$ là

$$
(Cv_k)_i
=\sum_{j=0}^{n-1}a_{(j-i)\bmod n}\zeta^{jk}
=\zeta^{ik}\sum_{r=0}^{n-1}a_r\zeta^{rk}.
$$

Đẳng thức thứ hai dùng $$r\equiv j-i\pmod n$$ và $$\zeta^n=1$$. Ma trận $$Q$$ có các cột $$v_k$$ là Vandermonde tại các điểm phân biệt $$1,\zeta,\ldots,\zeta^{n-1}$$, nên $$Q$$ khả nghịch. Đẳng thức $$CQ=Q\operatorname{diag}(\lambda_0,\ldots,\lambda_{n-1})$$ với $$\lambda_k=\sum_r a_r\zeta^{rk}$$ cho kết quả sau khi lấy định thức và chia cho $$\det Q$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đẳng thức Jacobi cho các định thức con bù nhau)</p>

Cho $$A\in M_n(K)$$ và hai tập chỉ số $$I,J$$ cùng lực lượng $$p\ge1$$. Ký hiệu $$A^{-1}[I,J]$$ chỉ ma trận con của $$A^{-1}$$. Ta có
$$
\begin{aligned}
\det\bigl(A^{-1}[I,J]\bigr)
 &=(-1)^{s(I)+s(J)}\frac{\det A[J^c,I^c]}{\det A}
 &&(\det A\ne0_K),\\
\det\bigl(\operatorname{adj}(A)[I,J]\bigr)
 &=(-1)^{s(I)+s(J)}(\det A)^{p-1}\det A[J^c,I^c].
\end{aligned}
$$

Đẳng thức thứ hai đúng cả khi $$A$$ suy biến. Với $$p=1$$, nó là công thức phần bù đại số, và với $$p=n$$, nó cho $$\det(\operatorname{adj}(A))=(\det A)^{n-1}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trước hết giả sử $$A$$ khả nghịch và $$I=J=\{1,\ldots,p\}$$. Viết $$B=A^{-1}$$ rồi chia $$A,B$$ thành các khối theo kích thước $$p,n-p$$. Đặt

$$
N=\begin{pmatrix}B_{11}&B_{12}\\0&I_{n-p}\end{pmatrix}.
$$

Nhân khối và dùng $$BA=I_n$$ ở hai khối trên của tích, ta được

$$
\begin{aligned}
NA
&=\begin{pmatrix}
 B_{11}A_{11}+B_{12}A_{21}&B_{11}A_{12}+B_{12}A_{22}\\
 A_{21}&A_{22}
\end{pmatrix}\\
&=\begin{pmatrix}I_p&0\\A_{21}&A_{22}\end{pmatrix}.
\end{aligned}
$$

Ma trận $$N$$ tam giác khối trên nên $$\det N=\det B_{11}$$. Ma trận $$NA$$ tam giác khối dưới nên $$\det(NA)=\det A_{22}$$. Bởi tính nhân,

$$
\det B_{11}\det A=\det(NA)=\det A_{22}.
$$

Chia cho $$\det A$$ cho công thức khi $$I,J$$ là các chỉ số đầu. Với $$p=n$$, khối dưới có cấp $$0$$ và định thức của nó bằng $$1_K$$, nên phép tính cũng cho $$\det(A^{-1})=(\det A)^{-1}$$.

Với tập chỉ số $$S$$ có $$p$$ phần tử, gọi $$P_S$$ là ma trận hoán vị có các cột là các vector cơ sở theo thứ tự các chỉ số của $$S$$ rồi đến $$S^c$$, mỗi nhóm theo thứ tự tăng. Nhân bên phải với $$P_S$$ sắp lại cột theo thứ tự đó, còn nhân bên trái với $$P_S^\top$$ sắp lại hàng. Để áp dụng trường hợp khối đầu, đặt

$$
A'=P_J^\top A P_I,\qquad
(A')^{-1}=P_I^\top A^{-1}P_J.
$$

Đẳng thức thứ hai dùng $$P_S^{-1}=P_S^\top$$. Các hàng của $$A'$$ bắt đầu bằng $$J$$ và các cột bắt đầu bằng $$I$$, nên khối chéo dưới là $$A[J^c,I^c]$$. Trong $$(A')^{-1}$$, hàng bắt đầu bằng $$I$$ và cột bắt đầu bằng $$J$$, nên khối chéo đầu là $$A^{-1}[I,J]$$. Từ phép đếm nghịch thế trong chứng minh Laplace, $$\det P_S=(-1)^{s(S)-p(p+1)/2}$$. Vì vậy

$$
\det A'=\det(P_J^\top)\det A\det(P_I)=(-1)^{s(I)+s(J)}\det A.
$$

Áp dụng công thức cho khối đầu của $$A'$$ và dùng $$(-1)^{s(I)+s(J)}$$ là nghịch đảo của chính nó, ta thu được

$$
\det\bigl(A^{-1}[I,J]\bigr)=\frac{\det A[J^c,I^c]}{\det A'}
=(-1)^{s(I)+s(J)}\frac{\det A[J^c,I^c]}{\det A}.
$$

Khi $$A$$ khả nghịch, $$\operatorname{adj}(A)=(\det A)A^{-1}$$. Lấy ma trận con theo $$I,J$$ rồi đưa hệ số $$\det A$$ ra ngoài từng cột trong $$p$$ cột, ta được

$$
\begin{aligned}
\det\bigl(\operatorname{adj}(A)[I,J]\bigr)
&=(\det A)^p\det\bigl(A^{-1}[I,J]\bigr)\\
&=(-1)^{s(I)+s(J)}(\det A)^{p-1}\det A[J^c,I^c].
\end{aligned}
$$

Để chứng minh đẳng thức cuối cho cả ma trận suy biến, lấy biến hình thức $$t$$ và xét $$A+tI_n$$ trên trường phân thức $$K(t)$$. Trong công thức Leibniz, chỉ số hạng của hoán vị đồng nhất có thể góp bậc $$n$$, vì chỉ hệ số trên đường chéo chứa $$t$$. Tích $$\prod_i(a_{ii}+t)$$ có hệ số của $$t^n$$ bằng $$1_K$$. Vậy $$\det(A+tI_n)$$ là đa thức khác không trong $$K[t]$$ và ma trận khả nghịch trong $$M_n(K(t))$$. Áp dụng đẳng thức vừa chứng minh cho ma trận này. Hai vế thuộc $$K[t]$$, vì định thức con và phần bù đại số đều là đa thức theo hệ số ma trận và $$p-1\ge0$$. Đẳng thức trong $$K(t)$$ vì thế là đẳng thức trong $$K[t]$$. Thay $$t=0$$ cho kết quả với $$A$$ bất kỳ.

</details>

**Ví dụ 7 (Hai hằng số ở hai phía đường chéo).** Cho $$a\ne b$$ trong $$K$$. Xét ma trận $$A$$ có $$a_{ii}=x_i$$, $$a_{ij}=a$$ khi $$i>j$$ và $$a_{ij}=b$$ khi $$i<j$$. Khi đó
$$
\det A=\frac{b\prod_{i=1}^n(x_i-a)-a\prod_{i=1}^n(x_i-b)}{b-a}.
$$

Đặt $$U$$ là ma trận mọi phần tử bằng $$1_K$$ và $$F(t)=\det(A+tU)$$. Viết cột $$j$$ của $$A+tU$$ dưới dạng $$A_j+tu$$, với $$u=(1_K,\ldots,1_K)^\top$$. Khai triển đa tuyến tính theo các tập cột chọn $$tu$$. Số hạng chọn ít nhất hai cột như vậy triệt tiêu do tính luân phiên. Số hạng không thay cột nào là $$\det A$$, còn các số hạng thay đúng một cột đều tuyến tính theo $$t$$. Vậy $$F(t)=\alpha t+\beta$$ với $$\beta=\det A$$.

Tại $$t=-a$$, các hệ số dưới đường chéo bằng $$a-a=0_K$$, nên công thức ma trận tam giác cho $$F(-a)=\prod_i(x_i-a)$$. Tại $$t=-b$$, các hệ số trên đường chéo bằng không và $$F(-b)=\prod_i(x_i-b)$$. Vì $$a\ne b$$, ta có thể chia cho $$b-a$$. Khử $$\alpha$$ bằng đẳng thức

$$
bF(-a)-aF(-b)=b(\beta-a\alpha)-a(\beta-b\alpha)=(b-a)\beta.
$$

Thay hai tích vào vế trái rồi chia cho $$b-a$$ cho công thức cần tính.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
