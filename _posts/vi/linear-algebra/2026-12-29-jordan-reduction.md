---
title: "Thu gọn Jordan"
slug: jordan-reduction
topics: [linear-algebra]
order: 90
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Trên mỗi không gian riêng suy rộng $$G_\lambda(T)$$, ta đã viết $$T\vert_{G_\lambda(T)}=\lambda\operatorname{id}+N_\lambda$$, với $$N_\lambda$$ lũy linh. Thu gọn Jordan đi thêm một bước bằng cách chọn cơ sở trong từng $$G_\lambda(T)$$ sao cho $$N_\lambda$$ gửi mỗi vector cơ sở về vector đứng ngay trước nó trong một chuỗi, hoặc về vector không ở đầu chuỗi. [Không gian con riêng, mục Không gian riêng suy rộng và phân rã phổ]({{ '/vi/writing/linear-algebra/eigenvalues-and-eigenspaces/' | relative_url }}#generalized-eigenspaces)

Độ dài của các chuỗi cho kích thước các khối Jordan. Ta sẽ chứng minh cách dựng chuỗi từ các hạt nhân của lũy thừa, rồi dùng chính các số chiều đó để xác định dạng Jordan và kiểm tra hai ma trận có đồng dạng hay không. Trong bài, $$E$$ là không gian vector hữu hạn chiều khác không trên trường $$K$$.

## 2. Khối Jordan và chuỗi lũy linh {#jordan-blocks-and-chains}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Khối Jordan và chỉ số lũy linh)</p>

Với $$s\ge1$$ và $$\lambda\in K$$, **khối Jordan** cấp $$s$$ có đường chéo bằng $$\lambda$$, đường ngay phía trên đường chéo bằng $$1_K$$ và các phần tử còn lại bằng $$0_K$$.

$$
(J_s(\lambda))_{ij}=
\begin{cases}
\lambda,&i=j,\\
1_K,&j=i+1,\\
0_K,&j\notin\{i,i+1\}.
\end{cases}
\qquad J_s(\lambda)=\lambda I_s+J_s(0).
$$

Nếu $$N$$ lũy linh, **chỉ số lũy linh** của $$N$$ là số nguyên dương nhỏ nhất $$r$$ sao cho $$N^r=0$$. Với $$v\ne0_E$$ thỏa $$N^s(v)=0_E$$ và $$N^{s-1}(v)\ne0_E$$, **chuỗi Jordan** sinh bởi $$v$$ được lấy theo thứ tự $$(N^{s-1}(v),\ldots,N(v),v)$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Một chuỗi cho một khối Jordan)</p>

Nếu $$N^s(v)=0_E$$ và $$N^{s-1}(v)\ne0_E$$, chuỗi sinh bởi $$v$$ độc lập tuyến tính. Không gian sinh bởi chuỗi bất biến đối với $$N$$ và ma trận của hạn chế trong cơ sở chuỗi là $$J_s(0)$$. Nếu $$n=\dim_K(E)$$ thì chỉ số lũy linh thỏa $$r\le n$$. Điều kiện $$r=n$$ tương đương với việc tồn tại một cơ sở của $$E$$ gồm đúng một chuỗi Jordan của $$N$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt

$$
v_j=N^{s-j}(v)\quad(1\le j\le s),\qquad
N(v_1)=0_E,\qquad N(v_j)=v_{j-1}\quad(2\le j\le s).
$$

Xét hệ thức $$\sum_{j=1}^s a_jv_j=0_E$$. Nếu có hệ số khác không, đặt $$j_0=\max\{j:a_j\ne0_K\}$$. Vì $$N^{j_0-1}(v_j)=0_E$$ khi $$j<j_0$$ và $$N^{j_0-1}(v_{j_0})=v_1$$,

$$
0_E=N^{j_0-1}\left(\sum_{j=1}^{j_0}a_jv_j\right)=a_{j_0}v_1.
$$

Điều này mâu thuẫn với $$v_1\ne0_E$$ và $$a_{j_0}\ne0_K$$. Vậy chuỗi độc lập. Công thức cho $$N(v_j)$$ xác định từng cột của ma trận hạn chế. Cột đầu bằng không và cột $$j\ge2$$ có $$1_K$$ ở hàng $$j-1$$, nên ma trận là $$J_s(0)$$.

Vì $$N^{r-1}\ne0$$, chọn $$v$$ sao cho $$N^{r-1}(v)\ne0_E$$. Chuỗi của $$v$$ có $$r$$ vector độc lập, nên $$r\le n$$. Nếu $$r=n$$, chuỗi này là một cơ sở. Ngược lại, nếu có một chuỗi cơ sở dài $$n$$, lũy thừa $$N^n$$ triệt tiêu mọi vector cơ sở trong khi $$N^{n-1}(v)\ne0_E$$ tại vector sinh. Vậy $$r=n$$.

</details>

## 3. Dựng cơ sở Jordan cho ánh xạ lũy linh {#nilpotent-jordan-basis}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân rã thành các chuỗi và cách chọn vector sinh)</p>

Cho $$N$$ lũy linh có chỉ số $$r$$. Đặt $$L_j=\ker N^j$$ với $$0\le j\le r+1$$, nên $$L_0=\{0_E\}$$ và $$L_r=L_{r+1}=E$$. Với mỗi $$1\le j\le r$$, chọn một không gian con bù $$W_j$$ sao cho

$$
L_j=\bigl(L_{j-1}+N(L_{j+1})\bigr)\oplus W_j.
$$

Nếu $$(v_{j,a})_{a=1}^{c_j}$$ là cơ sở của $$W_j$$, với $$c_j=\dim_K(W_j)$$, thì ghép các chuỗi $$(N^{j-1}(v_{j,a}),\ldots,v_{j,a})$$ cho một cơ sở của $$E$$. Trong cơ sở đó, ma trận của $$N$$ là ma trận đường chéo khối gồm $$c_j$$ bản sao của $$J_j(0)$$ với mỗi $$j$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Từ $$N(L_{j+1})\subseteq L_j$$ và $$N(L_j)\subseteq L_{j-1}$$, có ánh xạ cảm sinh

$$
\eta_j:L_{j+1}/L_j\longrightarrow L_j/L_{j-1},\qquad
x+L_j\longmapsto N(x)+L_{j-1}.
$$

Với $$x\in L_{j+1}$$, ta có $$N(x)\in L_{j-1}\iff N^j(x)=0_E\iff x\in L_j$$, nên $$\eta_j$$ đơn ánh. Ảnh của nó là $$(L_{j-1}+N(L_{j+1}))/L_{j-1}$$. Bởi cách chọn $$W_j$$, các lớp $$v_{j,a}+L_{j-1}$$ cho một cơ sở của không gian con bù của ảnh đó trong $$L_j/L_{j-1}$$.

Chứng minh bằng quy nạp giảm theo $$j$$ rằng họ sau là một cơ sở của $$L_j/L_{j-1}$$.

$$
\mathcal C_j=
\left(N^{\ell-j}(v_{\ell,a})+L_{j-1}\right)_{\substack{j\le\ell\le r\\1\le a\le c_\ell}} .
$$

Với $$j=r$$, thương $$L_{r+1}/L_r$$ bằng không, nên các lớp của cơ sở $$W_r$$ lập thành cơ sở của $$L_r/L_{r-1}$$. Nếu $$\mathcal C_{j+1}$$ là một cơ sở, tính đơn ánh cho $$\eta_j(\mathcal C_{j+1})$$ là cơ sở của ảnh. Các phần tử của ảnh này có dạng $$N^{\ell-j}(v_{\ell,a})+L_{j-1}$$ với $$\ell\ge j+1$$. Bổ sung các lớp $$v_{j,a}+L_{j-1}$$ cho đúng $$\mathcal C_j$$. Điều này hoàn tất quy nạp.

Với mỗi $$j$$, một cơ sở của $$L_{j-1}$$ ghép với các đại diện của $$\mathcal C_j$$ là cơ sở của $$L_j$$. Tính sinh theo tính sinh của các lớp, còn một hệ thức giữa các đại diện và cơ sở cũ trở thành hệ thức trong thương, buộc các hệ số của đại diện bằng không trước. Do đó toàn bộ các đại diện qua mọi mức tạo thành một cơ sở của $$L_r=E$$. Với $$v_{\ell,a}$$ cố định, các đại diện nhận được khi $$j=1,\ldots,\ell$$ là $$N^{\ell-1}(v_{\ell,a}),\ldots,v_{\ell,a}$$. Đây là các chuỗi cần tìm, và mỗi chuỗi cho ma trận hạn chế $$J_\ell(0)$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đọc kích thước các khối từ hạt nhân)</p>

Giả sử các khối của $$N$$ có kích thước $$s_1,\ldots,s_k$$. Đặt $$d_j=\dim_K(\ker N^j)$$ với $$j\ge0$$. Khi đó

$$
\begin{aligned}
d_j&=\sum_{i=1}^k\min(j,s_i),\\
d_j-d_{j-1}&=\#\{i:s_i\ge j\}\qquad(j\ge1),\\
\#\{i:s_i=j\}&=2d_j-d_{j-1}-d_{j+1}\qquad(j\ge1).
\end{aligned}
$$

Số khối bằng $$d_1$$, độ dài khối lớn nhất là chỉ số lũy linh $$r$$, và đa tập kích thước khối xác định duy nhất bởi dãy $$(d_j)$$. Hai tự đồng cấu lũy linh trên cùng một không gian hữu hạn chiều đồng dạng khi và chỉ khi có cùng dãy $$(d_j)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trong một chuỗi $$(v_1,\ldots,v_s)$$, lũy thừa $$N^j$$ triệt tiêu $$v_i$$ nếu $$i\le j$$ và gửi $$v_i$$ đến $$v_{i-j}$$ nếu $$i>j$$. Các ảnh khác không này là các vector cơ sở phân biệt. Do đó khối cấp $$s$$ đóng góp đúng $$\min(j,s)$$ chiều vào $$\ker N^j$$. Cộng theo các khối cho công thức $$d_j$$.

Hiệu $$\min(j,s)-\min(j-1,s)$$ bằng $$1$$ nếu $$s\ge j$$ và bằng $$0$$ nếu $$s<j$$. Vì thế $$d_j-d_{j-1}$$ đếm các khối có độ dài ít nhất $$j$$. Trừ tiếp số khối có độ dài ít nhất $$j+1$$ cho công thức số khối cấp đúng $$j$$. Các công thức cũng cho $$d_1=k$$ và $$r=\max_i s_i$$.

Nếu $$N'=PNP^{-1}$$ thì $$(N')^j=PN^jP^{-1}$$ và $$\ker(N')^j=P(\ker N^j)$$, nên các số chiều trùng nhau. Ngược lại, hai dãy số chiều trùng nhau cho cùng số khối ở từng kích thước. Sắp các khối theo cùng thứ tự trong hai cơ sở Jordan cho hai ma trận bằng nhau, nên hai tự đồng cấu đồng dạng.

</details>

## 4. Ví dụ dựng cơ sở từ các hạt nhân {#nilpotent-example}

**Ví dụ 1 (Một khối cấp ba và một khối cấp một).** Trong cơ sở chính tắc, xét

$$
N=\begin{pmatrix}
0&1&1&1\\
0&0&1&1\\
0&0&0&0\\
0&0&0&0
\end{pmatrix}.
$$

Với $$x=(a,b,c,d)^\top$$, ta có $$Nx=(b+c+d,c+d,0,0)^\top$$ và $$N^2x=(c+d,0,0,0)^\top$$. Vì vậy $$N^3=0$$ và $$N^2\ne0$$. Giải hai hệ thuần nhất cho

$$
L_1=\operatorname{span}\{e_1,e_4-e_3\},\qquad
L_2=\operatorname{span}\{e_1,e_2,e_4-e_3\},\qquad L_3=K^4.
$$

Các số chiều là $$d_0=0,d_1=2,d_2=3,d_3=4$$. Hiệu liên tiếp là $$2,1,1$$, nên có hai khối, trong đó đúng một khối có độ dài ít nhất $$2$$ và ít nhất $$3$$. Do đó kích thước là $$3$$ và $$1$$.

Ở mức $$3$$, có thể chọn $$W_3=Ke_3$$ vì $$N(E)\subseteq L_2$$ và $$e_3\notin L_2$$. Ở mức $$2$$, $$L_1+N(L_3)=L_2$$, nên $$W_2=\{0\}$$. Ở mức $$1$$, $$N(L_2)=Ke_1$$, nên lấy $$W_1=K(e_4-e_3)$$. Cơ sở Jordan thu được là

$$
\mathcal J=(N^2e_3,Ne_3,e_3,e_4-e_3)=(e_1,e_1+e_2,e_3,e_4-e_3).
$$

Kiểm tra trên từng cột, $$N(e_1)=0$$, $$N(e_1+e_2)=e_1$$, $$N(e_3)=e_1+e_2$$ và $$N(e_4-e_3)=0$$. Vì vậy $$[N]_{\mathcal J}=\operatorname{diag}(J_3(0),J_1(0))$$.

## 5. Định lý thu gọn Jordan {#jordan-normal-form}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tồn tại và duy nhất của dạng Jordan)</p>

Một tự đồng cấu $$T$$ có cơ sở Jordan trên $$K$$ khi và chỉ khi $$\chi_T$$ tách hoàn toàn trên $$K$$. Khi đó, đặt

$$
m_\lambda=m_{\mathrm a}(\lambda),\qquad
G_\lambda=\ker\bigl((T-\lambda\operatorname{id}_E)^{m_\lambda}\bigr),\qquad
N_\lambda=(T-\lambda\operatorname{id}_E)\vert_{G_\lambda}.
$$

Nếu các chuỗi Jordan của $$N_\lambda$$ có độ dài $$s_{\lambda,1},\ldots,s_{\lambda,k_\lambda}$$, ghép cơ sở chuỗi cho mọi $$\lambda$$ thu được

$$
[T]_{\mathcal J}=\operatorname{diag}
   \bigl(J_{s_{\lambda,i}}(\lambda)\bigr)_{\lambda,\ 1\le i\le k_\lambda}.
$$

Mỗi đa tập kích thước $$\{s_{\lambda,i}:1\le i\le k_\lambda\}$$ là duy nhất. Vì vậy dạng Jordan chỉ phụ thuộc vào $$T$$ đến thứ tự các khối.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu có cơ sở Jordan, định thức tam giác khối cho $$\chi_T(X)=\prod_{\lambda,i}(\lambda-X)^{s_{\lambda,i}}$$. Do đó $$\chi_T$$ tách trên $$K$$.

Ngược lại, nếu $$\chi_T$$ tách, phân rã phổ cho $$E=\bigoplus_\lambda G_\lambda$$, trong đó mỗi thành phần bất biến và $$N_\lambda^{m_\lambda}=0$$. Áp dụng định lý dựng chuỗi cho $$N_\lambda$$ trên từng $$G_\lambda$$. Trên một chuỗi $$(v_1,\ldots,v_s)$$, dùng $$T\vert_{G_\lambda}=\lambda\operatorname{id}_{G_\lambda}+N_\lambda$$ để được

$$
T(v_1)=\lambda v_1,\qquad
T(v_j)=\lambda v_j+v_{j-1}\quad(2\le j\le s).
$$

Vì vậy ma trận trên chuỗi là $$J_s(\lambda)$$. Tính trực tiếp của phân rã cho họ ghép là cơ sở của $$E$$. Với $$\lambda$$ cố định, $$G_\lambda$$ và $$N_\lambda$$ được xác định bởi $$T$$. Số khối ở từng kích thước của $$N_\lambda$$ được suy ra từ các số $$\dim_K(\ker N_\lambda^j)$$, nên không đổi khi chọn cơ sở chuỗi khác.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tiêu chuẩn đồng dạng theo số chiều hạt nhân)</p>

Cho hai ma trận $$A,B\in M_n(K)$$ có đa thức đặc trưng tách trên $$K$$. Chúng đồng dạng khi và chỉ khi chúng có cùng tập trị riêng và

$$
\dim_K(\ker((A-\lambda I_n)^j))=
\dim_K(\ker((B-\lambda I_n)^j))
$$

với mọi trị riêng $$\lambda$$ và $$1\le j\le n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$B=P^{-1}AP$$ thì $$(B-\lambda I_n)^j=P^{-1}(A-\lambda I_n)^jP$$, nên $$\ker((B-\lambda I_n)^j)=P^{-1}(\ker((A-\lambda I_n)^j))$$. Vì vậy các số chiều trùng nhau, và trường hợp $$j=1$$ nhận ra các trị riêng.

Ngược lại, trên thành phần $$G_\mu(A)$$ với $$\mu\ne\lambda$$, hạn chế của $$A-\lambda I_n$$ bằng $$(\mu-\lambda)I+N_\mu$$. Ánh xạ này khả nghịch vì $$\mu-\lambda\ne0_K$$ và $$N_\mu$$ lũy linh. Cụ thể, với $$N_\mu^r=0$$ và $$c=\mu-\lambda$$, nghịch đảo là $$c^{-1}\sum_{q=0}^{r-1}(-c^{-1}N_\mu)^q$$. Vì vậy

$$
\ker((A-\lambda I_n)^j)=\ker(N_\lambda^j)\subseteq G_\lambda(A),
$$

và công thức tương tự đúng với $$B$$. Các số chiều đã cho xác định số khối ở mỗi kích thước ứng với mỗi $$\lambda$$. Vì kích thước tối đa là $$n$$, số chiều ở $$j=n+1$$ bằng số chiều ở $$j=n$$. Hai ma trận vì vậy có cùng dạng Jordan sau khi sắp xếp khối, nên đồng dạng.

</details>

Từ các khối ứng với $$\lambda$$, ta đọc được $$\sum_i s_{\lambda,i}=m_{\mathrm a}(\lambda)$$, còn $$k_\lambda=m_{\mathrm g}(\lambda)$$ vì mỗi khối cho một vector riêng độc lập. Mọi khối có cấp $$1$$ đúng khi cơ sở Jordan là một cơ sở vector riêng, tức $$T$$ chéo hóa được.

## 6. Ví dụ thu gọn với hai trị riêng {#worked-jordan-reduction}

**Ví dụ 2 (Tính dạng Jordan và ma trận đổi cơ sở).** Trên $$\mathbb Q$$, xét

$$
A=\begin{pmatrix}
2&1&1&1\\
0&2&0&1\\
0&0&2&0\\
0&0&0&-1
\end{pmatrix},\qquad \chi_A(X)=(2-X)^3(-1-X).
$$

Đặt $$U=A-2I_4$$. Với $$x=(a,b,c,d)^\top$$,

$$
Ux=(b+c+d,d,0,-3d)^\top,\qquad
U^2x=d(-2,-3,0,9)^\top.
$$

Hệ $$Ux=0$$ có điều kiện $$d=0,\ b+c=0$$ nên $$\dim_{\mathbb Q}(\ker U)=2$$. Hệ $$U^2x=0$$ chỉ yêu cầu $$d=0$$, nên $$\ker U^2=\operatorname{span}\{e_1,e_2,e_3\}$$ có số chiều $$3$$. Vì đây đã là bội đại số của $$2$$, $$G_2(A)=\ker U^2$$. Hai hiệu đầu là $$2,1$$ và các hiệu sau bằng không, nên tại $$2$$ có một khối cấp hai và một khối cấp một.

Chọn $$v=e_2$$ thì $$Uv=e_1$$ và $$U^2v=0$$. Hai vector $$(e_1,e_2)$$ lập một chuỗi cấp hai. Thêm $$e_3-e_2\in\ker U$$ cho khối cấp một. Với trị riêng $$-1$$, giải $$(A+I_4)x=0$$. Hệ cho $$3c=0$$, $$3b+d=0$$, $$3a+b+c+d=0$$. Lấy $$d=9$$ được $$w=(-2,-3,0,9)^\top$$. Đặt

$$
P=(e_1\ \ e_2\ \ e_3-e_2\ \ w)
=\begin{pmatrix}
1&0&0&-2\\
0&1&-1&-3\\
0&0&1&0\\
0&0&0&9
\end{pmatrix}.
$$

Ta có $$\det P=9\ne0$$. Các đẳng thức $$A e_1=2e_1$$, $$A e_2=2e_2+e_1$$, $$A(e_3-e_2)=2(e_3-e_2)$$ và $$Aw=-w$$ cho

$$
AP=PJ,\qquad P^{-1}AP=J
=\operatorname{diag}\bigl(J_2(2),J_1(2),J_1(-1)\bigr).
$$

Trong ví dụ này, các số chiều đã xác định kích thước khối trước khi ta chọn vector sinh. Việc chọn chuỗi và kiểm tra $$AP=PJ$$ xác định một ma trận đổi cơ sở cụ thể.

## 7. Lũy thừa của khối Jordan {#powers-of-jordan-blocks}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Công thức lũy thừa và đa thức triệt tiêu của một khối)</p>

Với $$J=J_s(\lambda)$$ và $$U=J_s(0)$$, ta có

$$
J^m=\sum_{q=0}^{\min(m,s-1)}
\binom{m}{q}\lambda^{m-q}U^q\quad(m\ge0).
$$

Một đa thức $$p$$ thỏa $$p(J)=0$$ khi và chỉ khi $$(X-\lambda)^s\mid p(X)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Do $$\lambda I_s$$ và $$U$$ giao hoán, khai triển nhị thức cho tổng đến $$q=m$$. Các hạng $$q\ge s$$ triệt tiêu vì $$U^s=0$$, cho công thức đầu. Với đa thức $$p$$, chia cho $$(X-\lambda)^s$$ để viết phần dư dưới dạng $$\sum_{q=0}^{s-1}a_q(X-\lambda)^q$$. Tại $$J$$, phần chia hết triệt tiêu, nên $$p(J)=\sum_q a_q U^q$$. Áp dụng vào $$e_s$$ cho

$$
p(J)e_s=\sum_{q=0}^{s-1}a_q e_{s-q}.
$$

Nếu $$p(J)=0$$, tính độc lập của cơ sở chính tắc buộc mọi $$a_q=0_K$$. Ngược lại, nếu phần dư bằng không, $$p(J)=0$$ do $$U^s=0$$.

</details>

**Nhận xét 1 (Thừa số tuyến tính theo số mũ).** Với khối $$J_2(\lambda)$$ và $$m\ge1$$, ta có $$J_2(\lambda)^m=\lambda^m I_2+m\lambda^{m-1}J_2(0)$$. Khi $$\lambda\ne0_K$$, hệ số ngoài đường chéo chứa thừa số $$m$$. Đây là cơ chế đại số đã xuất hiện trong nghiệm truy hồi $$(a+bm)\lambda^m$$ khi nghiệm đặc trưng có bội hai. Nếu $$A=PJP^{-1}$$, tính lũy thừa từng khối của $$J$$ rồi lấy $$A^m=PJ^mP^{-1}$$.

## 8. Không gian con cyclic và đa thức tối tiểu {#cyclic-subspaces}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian con cyclic và ideal triệt tiêu)</p>

Với $$v\in E$$, **không gian con cyclic** do $$v$$ sinh đối với $$T$$ là

$$
K[T]v=\{f(T)(v):f\in K[X]\}
=\operatorname{span}\{v,T(v),T^2(v),\ldots\}.
$$

Đây là không gian con bất biến nhỏ nhất chứa $$v$$. Với một không gian con bất biến $$F$$, đặt

$$
\operatorname{Ann}_T(F)=\{f\in K[X]: f(T)(x)=0_E\text{ với mọi }x\in F\}.
$$

Tương tự $$\operatorname{Ann}_T(v)=\{f\in K[X]:f(T)(v)=0_E\}$$. Các tập này là ideal vì phép thế $$X\mapsto T$$ bảo toàn cộng và nhân. Định lý Cayley–Hamilton cho một phần tử khác không trong mỗi ideal. Vì $$K[X]$$ là vành ideal chính, $$\operatorname{Ann}_T(v)$$ có đa thức sinh monic duy nhất $$q_{T,v}$$. Với $$F=E$$, đa thức sinh monic của $$\operatorname{Ann}_T(E)$$ là **đa thức tối tiểu** (minimal polynomial) $$\mu_T$$.

</div>

Nếu $$f(T)(v)=0_E$$, thì $$f(T)(g(T)(v))=g(T)(f(T)(v))=0_E$$ với mọi $$g$$. Chiều ngược lại theo $$v\in K[T]v$$, nên $$\operatorname{Ann}_T(v)=\operatorname{Ann}_T(K[T]v)$$. Do đó $$q_{T,v}$$ là đa thức tối tiểu của $$T\vert_{K[T]v}$$. Hai phép dựng cần ở đây là phép thế đa thức vào tự đồng cấu và đa thức sinh monic của ideal. [Cayley–Hamilton và phép thế đa thức]({{ '/vi/writing/linear-algebra/eigenvalues-and-eigenspaces/' | relative_url }}#operator-polynomials-and-kernel-lemma) · [Phép chia Euclid và ideal chính]({{ '/vi/writing/algebra/polynomials/' | relative_url }}#euclidean-division)

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cơ sở cyclic và tiêu chuẩn tồn tại vector sinh)</p>

Với $$v\ne0_E$$ và $$d=\deg q_{T,v}$$, họ $$(v,T(v),\ldots,T^{d-1}(v))$$ là cơ sở của $$K[T]v$$. Đa thức đặc trưng của hạn chế bằng $$(-1)^d q_{T,v}$$ theo quy ước $$\chi_T(X)=\det([T]-XI)$$. Toàn bộ $$E$$ có một vector sinh cyclic khi và chỉ khi $$\deg\mu_T=\dim_K(E)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Xét ánh xạ $$f\mapsto f(T)(v)$$ từ $$K[X]$$ lên $$K[T]v$$. Hạt nhân của nó là $$(q_{T,v})$$, nên ánh xạ cảm sinh là đẳng cấu tuyến tính

$$
K[X]/(q_{T,v})\longrightarrow K[T]v,\qquad
f+(q_{T,v})\longmapsto f(T)(v).
$$

Theo phép chia Euclid, các lớp của $$1,X,\ldots,X^{d-1}$$ là cơ sở của thương. Ảnh của chúng cho cơ sở cyclic đã nêu. Cayley–Hamilton cho $$q_{T,v}\mid\chi_{T\vert_{K[T]v}}$$. Hai đa thức cùng bậc $$d$$ và đa thức đặc trưng có hệ số đầu $$(-1)^d$$, nên $$\chi_{T\vert_{K[T]v}}=(-1)^d q_{T,v}$$.

Nếu $$K[T]v=E$$ thì $$q_{T,v}=\mu_T$$, nên $$\deg\mu_T=\dim_K(E)$$. Để chứng minh chiều ngược lại, viết $$\mu_T=\prod_{i=1}^h p_i^{a_i}$$ với các $$p_i$$ là những đa thức monic bất khả quy đôi một phân biệt. Bổ đề hạt nhân cho

$$
E=\bigoplus_{i=1}^h E_i,\qquad E_i=\ker(p_i(T)^{a_i}).
$$

Trên $$E_i$$, ánh xạ $$p_i(T)^{a_i-1}$$ không thể bằng không. Nếu bằng không, đa thức $$\mu_T/p_i$$ sẽ triệt tiêu trên $$E_i$$, và cũng triệt tiêu trên mỗi $$E_j$$ với $$j\ne i$$ vì chứa nhân tử $$p_j^{a_j}$$. Điều này mâu thuẫn với tính tối tiểu của $$\mu_T$$. Chọn $$v_i\in E_i$$ sao cho $$p_i(T)^{a_i-1}(v_i)\ne0_E$$. Vì $$q_{T,v_i}\mid p_i^{a_i}$$ và $$q_{T,v_i}\nmid p_i^{a_i-1}$$, suy ra $$q_{T,v_i}=p_i^{a_i}$$.

Đặt $$v=\sum_i v_i$$. Mỗi $$f(T)(v_i)$$ thuộc $$E_i$$. Tính trực tiếp cho

$$
f(T)(v)=0_E
\iff f(T)(v_i)=0_E\text{ với mọi }i
\iff \mu_T\mid f.
$$

Vậy $$q_{T,v}=\mu_T$$. Nếu $$\deg\mu_T=\dim_K(E)$$, cơ sở cyclic vừa dựng có đủ $$\dim_K(E)$$ vector, nên $$K[T]v=E$$.

</details>

## 9. Nhân tử bất biến và phân rã cyclic {#invariant-factors}

Giả sử $$\chi_T$$ tách. Với mỗi $$\lambda$$, sắp các kích thước khối theo thứ tự $$s_{\lambda,1}\ge\cdots\ge s_{\lambda,k_\lambda}\ge1$$. Định lý về đa thức triệt tiêu của một khối cho

$$
\mu_T(X)=\prod_\lambda (X-\lambda)^{s_{\lambda,1}},
\qquad
\det(XI_n-[T]_{\mathcal B})=
\prod_\lambda (X-\lambda)^{\sum_i s_{\lambda,i}},
$$

vì một đa thức triệt tiêu trên tổng trực tiếp khi và chỉ khi nó triệt tiêu trên từng khối. Số mũ ở $$\mu_T$$ lấy kích thước lớn nhất tại mỗi trị riêng, còn số mũ trong đa thức đặc trưng monic lấy tổng các kích thước tại trị riêng đó.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nhân tử bất biến và các thành phần cyclic)</p>

Đặt $$k=\max_\lambda k_\lambda$$ và quy ước $$s_{\lambda,j}=0$$ nếu $$j>k_\lambda$$. **Nhân tử bất biến** (invariant factors) của $$T$$ là các đa thức monic

$$
q_j(X)=\prod_\lambda(X-\lambda)^{s_{\lambda,j}}
\quad(1\le j\le k),\qquad
q_{j+1}\mid q_j,\qquad q_1=\mu_T.
$$

Tồn tại một tổng trực tiếp bất biến $$E=F_1\oplus\cdots\oplus F_k$$ trong đó mỗi $$F_j$$ là một không gian con cyclic có đa thức tối tiểu $$q_j$$. Nếu một phân rã khác thành các không gian con cyclic khác không có các đa thức tối tiểu monic sắp theo thứ tự mỗi đa thức sau chia đa thức trước, danh sách đó cũng là $$q_1,\ldots,q_k$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Gọi $$B_{\lambda,j}$$ là không gian con sinh bởi chuỗi Jordan thứ $$j$$ tại $$\lambda$$, và đặt $$B_{\lambda,j}=\{0\}$$ nếu $$j>k_\lambda$$. Nhóm các thành phần theo vị trí $$j$$ trong các danh sách đã sắp thứ tự.

$$
F_j=\bigoplus_\lambda B_{\lambda,j},\qquad
E=\bigoplus_{j=1}^k F_j.
$$

Trên $$F_j$$, một đa thức triệt tiêu tại $$T$$ đúng khi nó chia hết cho $$(X-\lambda)^{s_{\lambda,j}}$$ với mọi $$\lambda$$. Các lũy thừa này đôi một nguyên tố cùng nhau, nên đa thức tối tiểu của $$T\vert_{F_j}$$ là $$q_j$$. Ta có

$$
\deg q_j=\sum_\lambda s_{\lambda,j}=\dim_K(F_j) .
$$

Tiêu chuẩn vector sinh cho $$F_j$$ cyclic. Điều kiện $$q_{j+1}\mid q_j$$ theo $$s_{\lambda,j+1}\le s_{\lambda,j}$$ tại từng $$\lambda$$.

Ngược lại, giả sử $$E=\bigoplus_{j=1}^t H_j$$ là một phân rã cyclic với các đa thức tối tiểu monic $$h_j$$ thỏa $$h_{j+1}\mid h_j$$. Mỗi $$h_j$$ chia $$\mu_T$$, nên viết $$h_j=\prod_\lambda(X-\lambda)^{a_{\lambda,j}}$$. Đẳng cấu cyclic cho $$H_j\simeq K[X]/(h_j)$$, trong đó $$T\vert_{H_j}$$ tương ứng với phép nhân bởi lớp của $$X$$. Theo định lý phần dư Trung Hoa, mỗi nhân tử có $$a_{\lambda,j}>0$$ cho một thành phần $$K[X]/((X-\lambda)^{a_{\lambda,j}})$$. Trên thành phần đó, trong cơ sở các lớp của $$(X-\lambda)^{a_{\lambda,j}-1},\ldots,1$$, phép nhân bởi $$X-\lambda$$ dịch mỗi vector sang vector đứng ngay trước nó và triệt tiêu vector đầu. Vì vậy phép nhân bởi $$X$$ cho đúng khối $$J_{a_{\lambda,j}}(\lambda)$$.

Theo tính duy nhất của dạng Jordan, với mỗi $$\lambda$$, các số dương $$a_{\lambda,j}$$ chính là các kích thước $$s_{\lambda,i}$$. Điều kiện chia hết buộc $$a_{\lambda,1}\ge\cdots\ge a_{\lambda,t}$$, nên hai dãy trùng nhau sau khi thêm các số $$0$$ vào cuối. Mỗi $$H_j\ne\{0\}$$ cho ít nhất một số mũ dương, vì vậy $$t=\max_\lambda k_\lambda=k$$ và $$h_j=q_j$$.

</details>

**Ví dụ 3 (Từ các khối Jordan đến nhân tử bất biến).** Với ma trận ở Ví dụ 2, các kích thước tại $$2$$ là $$2,1$$, còn tại $$-1$$ chỉ có kích thước $$1$$. Chèn $$0$$ vào cuối danh sách thứ hai rồi ghép theo vị trí cho

$$
q_1(X)=(X-2)^2(X+1),\qquad q_2(X)=X-2.
$$

Không gian $$F_1=\operatorname{span}\{e_1,e_2,w\}$$ có một vector sinh là $$e_2+w$$. Thật vậy, $$e_2$$ có đa thức triệt tiêu monic $$(X-2)^2$$ và $$w$$ có đa thức triệt tiêu monic $$X+1$$. Vì hai vector nằm trong các thành phần bất biến độc lập, một đa thức triệt tiêu $$e_2+w$$ đúng khi triệt tiêu cả hai. Do đó đa thức triệt tiêu monic của $$e_2+w$$ là $$q_1$$, có bậc $$3=\dim_{\mathbb Q}(F_1)$$. Thành phần còn lại $$F_2=K(e_3-e_2)$$ có đa thức tối tiểu $$q_2$$. Tích $$q_1q_2$$ là đa thức đặc trưng monic của $$A$$.

**Nhận xét 2 (So sánh hai cách ghi cùng một dạng).** Từ các khối Jordan, ghép các số mũ theo vị trí để thu được các nhân tử bất biến. Ngược lại, phân tích từng $$q_j$$ thành các lũy thừa $$(X-\lambda)^{s_{\lambda,j}}$$ để phục hồi chính xác các khối. Vì vậy, với đa thức đặc trưng tách trên $$K$$, hai ma trận đồng dạng đúng khi có cùng danh sách nhân tử bất biến.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
