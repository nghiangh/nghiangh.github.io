---
title: "Không gian vector hữu hạn chiều"
slug: finite-dimensional-vector-spaces
topics: [linear-algebra]
order: 20
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Một vector trong mặt phẳng có thể được mô tả bằng hai tọa độ. Ta có thể đổi hai hướng dùng để đo tọa độ, nhưng vẫn cần đúng hai số để xác định mỗi vector. Bài này giải thích vì sao số ấy chỉ phụ thuộc vào không gian. Ta bắt đầu từ họ sinh và cơ sở, rồi dùng số chiều để nghiên cứu không gian con, tổng trực tiếp, siêu phẳng và sự thay đổi số chiều khi hạn chế trường vô hướng.

## 2. Họ sinh, cơ sở và tọa độ {#bases-and-coordinates}

Cho một tập hữu hạn $$S_0\subseteq E$$ sao cho

$$
\operatorname{span}_K(S_0)=E,\qquad \lvert S_0\rvert=m.
$$

Nếu $$S_0$$ phụ thuộc tuyến tính, ta có

$$
\sum_{w\in S_0}a_w w=0_E,\qquad a_w\in K,
$$

trong đó có ít nhất một hệ số khác không. Chọn $$v_k\in S_0$$ sao cho $$a_{v_k}\ne0_K$$. Giải theo $$v_k$$ rồi đặt

$$
v_k=-\sum_{w\in S_0\setminus\{v_k\}}\frac{a_w}{a_{v_k}}\,w,
\qquad
S_{1}=S_0\setminus\{v_k\}.
$$

Vì $$S_{1}\subseteq S_0$$ nên $$\operatorname{span}_K(S_{1})\subseteq\operatorname{span}_K(S_0)$$. Mặt khác, công thức trên cho $$v_k\in\operatorname{span}_K(S_0)$$. Vậy mọi vector của $$S_0$$ đều thuộc $$\operatorname{span}_K(S_1)$$, nên ta lại có $$\operatorname{span}_K(S_0)\subseteq\operatorname{span}_K(S_1)$$, do đó

$$
\operatorname{span}_K(S_1)=\operatorname{span}_K(S_0)=E,
\qquad
\lvert S_1\rvert=\lvert S_0\rvert-1.
$$

Giả sử sau $$k$$ lần loại, $$\lvert S_k\rvert=m-k$$ và $$S_k$$ là họ các vector độc lập tuyến tính, lúc này

$$
    \operatorname{span}_K(S_0) = \operatorname{span}_K(S_k) = E
$$

Họ sinh độc lập tuyến tính $S_k$ do đó được gọi là một cơ sở của không gian vector $$E$$. Chúng ta tổng kết quá trình khảo sát trên bằng định nghĩa sau:

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Họ sinh và cơ sở)</p>

Cho không gian vector $$E$$ trên trường $$K$$ và họ $$(v_i)_{i\in I}$$ trong $$E$$. Họ này là **họ sinh** (spanning family) của $$E$$ nếu mọi vector trong $$E$$ là một tổ hợp tuyến tính hữu hạn của các $$v_i$$. Tức là

$$
\operatorname{span}_K\{v_i:i\in I\}=E.
$$

Một **cơ sở** (basis) của $$E$$ là một họ vừa sinh $$E$$ vừa độc lập tuyến tính trên $$K$$. Họ rỗng là cơ sở của không gian $$\{0_E\}$$, vì nó độc lập tuyến tính và tổng rỗng biểu diễn được $$0_E$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cơ sở và biểu diễn duy nhất)</p>

Họ $$\mathcal B=(e_i)_{i\in I}$$ là cơ sở của $$E$$ khi và chỉ khi mỗi $$x\in E$$ có duy nhất một biểu diễn

$$
x=\sum_{i\in I}x_i e_i,\qquad
\bigl\lvert\{i\in I:x_i\ne0_K\}\bigr\rvert<\infty.
$$

Các $$x_i$$ là **tọa độ** (coordinates) của $$x$$ trong cơ sở $$\mathcal B$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

*Tồn tại.*

Giả sử $$\mathcal B=(e_i)_{i\in I}$$ là một cơ sở. Lấy $$x\in E$$ bất kỳ. Vì $$\mathcal B$$ sinh $$E$$, có một tập hữu hạn $$J\subseteq I$$ và các hệ số $$a_i\in K$$ với $$i\in J$$ sao cho $$x=\sum_{i\in J}a_i e_i$$. Đặt thêm $$a_i=0_K$$ cho mọi $$i\in I\setminus J$$. Ta được một họ hệ số $$(a_i)_{i\in I}$$ có giá hữu hạn, biểu diễn $$x$$ dưới dạng $$x=\sum_{i\in I}a_i e_i$$.

*Duy nhất.*

Giả sử cùng vector $$x$$ có hai biểu diễn với hai họ hệ số có giá hữu hạn.

$$
x=\sum_{i\in I}a_i e_i=\sum_{i\in I}b_i e_i.
$$

Đặt $$J=\{i\in I:a_i\ne0_K\}\cup\{i\in I:b_i\ne0_K\}$$. Tập $$J$$ hữu hạn và cả hai hệ số đều bằng không ngoài $$J$$. Do đó ta có thể viết hai tổng trên cùng tập chỉ số rồi lấy hiệu.

$$
\begin{aligned}
0_E&=x-x\\
   &=\sum_{i\in J}a_i e_i-\sum_{i\in J}b_i e_i\\
   &=\sum_{i\in J}(a_i-b_i)e_i.
\end{aligned}
$$

Hai tổng đều hữu hạn, nên ta có thể sắp xếp lại các hạng tử theo chỉ số và dùng tính phân phối để viết $$a_i e_i-b_i e_i=(a_i-b_i)e_i$$. Họ hệ số hiệu $$(a_i-b_i)_{i\in I}$$ có giá nằm trong $$J$$. Vì $$\mathcal B$$ độc lập tuyến tính, quan hệ trên buộc $$a_i-b_i=0_K$$ với mọi $$i\in J$$. Ngoài $$J$$, ta đã có $$a_i=b_i=0_K$$. Vậy $$a_i=b_i$$ với mọi $$i\in I$$, tức hai họ hệ số trùng nhau.

Giả sử mỗi $$x\in E$$ có duy nhất một họ hệ số có giá hữu hạn. Sự tồn tại của biểu diễn với mọi $$x$$ cho biết $$\mathcal B$$ sinh $$E$$. Để chứng minh tính độc lập, lấy một họ hệ số có giá hữu hạn $$(c_i)_{i\in I}$$ thỏa $$\sum_{i\in I}c_i e_i=0_E$$. Họ này biểu diễn vector $$0_E$$. Họ hệ số bằng không cũng biểu diễn $$0_E$$, nên tính duy nhất cho $$c_i=0_K$$ với mọi $$i\in I$$. Do đó $$\mathcal B$$ độc lập tuyến tính và là một cơ sở.

</details>

**Ví dụ 1 (Cùng một vector trong hai cơ sở)**

Xét $$\mathcal B=((1,1),(1,-1))$$ trong $$\mathbb R^2$$. Để tìm tọa độ của $$(x,y)$$ theo $$\mathcal B$$, ta giải

$$
a(1,1)+b(1,-1)=(x,y)
\quad\Longleftrightarrow\quad
a+b=x,\qquad a-b=y.
$$

Cộng và trừ hai phương trình cho $$a=(x+y)/2$$ và $$b=(x-y)/2$$. Do biểu diễn tồn tại duy nhất với mọi $$(x,y)$$, $$\mathcal B$$ là cơ sở. Cụ thể, vector $$(5,1)$$ có tọa độ $$(5,1)$$ trong cơ sở chính tắc và $$(3,2)$$ trong $$\mathcal B$$, vì $$3(1,1)+2(1,-1)=(5,1)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cơ sở là tập sinh tối tiểu và tập độc lập tối đại)</p>

Với $$B\subseteq E$$, ba điều kiện sau tương đương.

1. $$B$$ là cơ sở của $$E$$.
2. $$B$$ sinh $$E$$ và mọi tập con thực sự của $$B$$ đều không sinh $$E$$.
3. $$B$$ độc lập tuyến tính và mọi tập chứa thực sự $$B$$ trong $$E$$ đều phụ thuộc tuyến tính.

Các từ **tối tiểu** (minimal) và **tối đại** (maximal) ở đây xét theo quan hệ bao hàm.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**1. Từ (1) suy ra (2).**

Giả sử $$B$$ là một cơ sở của $$E$$. Theo định nghĩa, $$\operatorname{span}_K B=E$$ và $$B$$ độc lập tuyến tính. Lấy một tập con thực sự $$A\subsetneq B$$ và chọn $$b_0\in B\setminus A$$.

Nếu $$b_0\in\operatorname{span}_K A$$, tồn tại một tập hữu hạn $$J\subseteq A$$ và các hệ số $$a_b\in K$$ sao cho $$b_0=\sum_{b\in J}a_b b$$. Chuyển vế cho ta

$$
1_K b_0+\sum_{b\in J}(-a_b)b=0_E.
$$

Vì $$b_0\notin J$$, hệ số của $$b_0$$ trong quan hệ này là $$1_K\ne 0_K$$. Vậy đây là một quan hệ tuyến tính không tầm thường giữa các vector của $$B$$, mâu thuẫn với tính độc lập tuyến tính của $$B$$. Do đó $$b_0\in E\setminus\operatorname{span}_K A$$, nên $$A$$ không sinh $$E$$. Điều này đúng với mọi $$A\subsetneq B$$.

**2. Từ (2) suy ra (3).**

Giả sử $$B$$ là một tập sinh tối tiểu của $$E$$. Trước hết, nếu $$B$$ phụ thuộc tuyến tính, tồn tại một tập hữu hạn $$J\subseteq B$$ và các hệ số $$a_b\in K$$ thỏa

$$
\sum_{b\in J}a_b b=0_E,\qquad
a_{b_0}\ne 0_K\quad\text{với một }b_0\in J.
$$

Tách số hạng chứa $$b_0$$ rồi nhân hai vế với $$a_{b_0}^{-1}$$, ta được

$$
a_{b_0}b_0=-\sum_{b\in J\setminus\{b_0\}}a_b b,
\qquad
b_0=\sum_{b\in J\setminus\{b_0\}}\bigl(-a_{b_0}^{-1}a_b\bigr)b.
$$

Đặt $$B'=B\setminus\{b_0\}$$. Đẳng thức trên cho $$b_0\in\operatorname{span}_K B'$$, còn mọi vector khác của $$B$$ thuộc $$B'$$. Vì thế $$B\subseteq\operatorname{span}_K B'$$. Vì $$\operatorname{span}_K B'$$ là một không gian con chứa $$B$$, nó chứa $$\operatorname{span}_K B=E$$. Vậy $$\operatorname{span}_K B'=E$$, trái với giả thiết rằng mọi tập con thực sự của $$B$$ đều không sinh $$E$$. Suy ra $$B$$ độc lập tuyến tính.

Bây giờ lấy $$C$$ sao cho $$B\subsetneq C\subseteq E$$ và chọn $$x\in C\setminus B$$. Vì $$B$$ sinh $$E$$, viết $$x=\sum_{b\in F}c_b b$$ với một tập hữu hạn $$F\subseteq B$$ và các hệ số $$c_b\in K$$. Khi đó

$$
1_K x+\sum_{b\in F}(-c_b)b=0_E.
$$

Các vector trong quan hệ đều thuộc $$C$$. Hệ số của $$x$$ bằng $$1_K\ne 0_K$$ vì $$x\notin F$$, nên $$C$$ phụ thuộc tuyến tính. Điều này đúng với mọi tập $$C$$ chứa thực sự $$B$$ trong $$E$$.

**3. Từ (3) suy ra (1).**

Giả sử $$B$$ là một tập độc lập tuyến tính tối đại trong $$E$$. Lấy $$x\in E$$ bất kỳ. Nếu $$x\in B$$ thì $$x\in\operatorname{span}_K B$$. Nếu $$x\notin B$$ thì $$B\cup\{x\}$$ chứa thực sự $$B$$, nên phụ thuộc tuyến tính. Do đó tồn tại một tập hữu hạn $$J\subseteq B$$, một hệ số $$\lambda\in K$$ và các hệ số $$d_b\in K$$ sao cho

$$
\lambda x+\sum_{b\in J}d_b b=0_E,
$$

trong đó các hệ số $$\lambda$$ và $$d_b$$ không đồng thời bằng không. Nếu $$\lambda=0_K$$ thì ít nhất một $$d_b$$ khác không, và $$\sum_{b\in J}d_b b=0_E$$ là một quan hệ không tầm thường giữa các vector của $$B$$. Tính độc lập tuyến tính của $$B$$ loại trừ trường hợp này. Do đó $$\lambda\ne 0_K$$ và

$$
x=\sum_{b\in J}(-\lambda^{-1}d_b)b\in\operatorname{span}_K B.
$$

Vậy mọi $$x\in E$$ đều thuộc $$\operatorname{span}_K B$$. Do $$B$$ vừa sinh $$E$$ vừa độc lập tuyến tính, $$B$$ là một cơ sở của $$E$$.

</details>

## 3. Không gian hữu hạn chiều và số chiều {#finite-dimension}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian hữu hạn chiều)</p>

Không gian vector $$E$$ trên $$K$$ gọi là **hữu hạn chiều** (finite-dimensional) nếu nó có một họ sinh hữu hạn. Cụ thể, tồn tại $$m\in\mathbb N$$ và $$g_1,\ldots,g_m\in E$$ sao cho

$$
E=\operatorname{span}_K\{g_1,\ldots,g_m\}.
$$

Trường hợp $$m=0$$ cho không gian không. Số $$m$$ có thể phụ thuộc vào họ sinh đã chọn. Ta sẽ dùng tính độc lập tuyến tính để xác định một số gắn với chính $$E$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các cơ sở của một không gian hữu hạn chiều có cùng lực lượng)</p>

Mọi không gian vector hữu hạn chiều $$E$$ trên $$K$$ đều có cơ sở. Hai cơ sở bất kỳ $$B,B'$$ của $$E$$ đều hữu hạn và thỏa $$\lvert B\rvert=\lvert B'\rvert$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**1. Tồn tại một cơ sở hữu hạn.**

Chọn một tập sinh hữu hạn $$G\subseteq E$$. Trong các tập con của $$G$$ sinh $$E$$, chọn một tập $$B_0$$ có ít phần tử nhất. Mọi tập con thực sự của $$B_0$$ đều có ít phần tử hơn nên không sinh $$E$$. Theo định lý ở mục 2, $$B_0$$ là một cơ sở.

**2. So sánh độ dài của một họ độc lập với một họ sinh hữu hạn.**

Lấy một họ sinh $$g_1,\ldots,g_m$$ của $$E$$ và một họ độc lập tuyến tính $$u_1,\ldots,u_r$$. Ban đầu ta dùng họ sinh đã cho. Sau $$k$$ lần thay, giả sử ta có họ sinh gồm $$u_1,\ldots,u_k$$ và $$m-k$$ vector còn lại từ họ ban đầu, ký hiệu là $$w_1,\ldots,w_{m-k}$$. Nếu $$k<r$$, ta biểu diễn $$u_{k+1}$$ theo họ sinh hiện tại.

$$
u_{k+1}=\sum_{i=1}^k a_i u_i+\sum_{j=1}^{m-k}b_j w_j.
$$

Ít nhất một $$b_j\ne0_K$$, vì nếu mọi $$b_j$$ bằng không thì $$u_{k+1}$$ thuộc không gian sinh bởi $$u_1,\ldots,u_k$$, trái với tính độc lập tuyến tính. Với một chỉ số như vậy, giải theo $$w_j$$.

$$
w_j=b_j^{-1}\left(u_{k+1}-\sum_{i=1}^ka_i u_i-\sum_{\ell\ne j}b_\ell w_\ell\right).
$$

Thay $$w_j$$ bằng $$u_{k+1}$$. Công thức trên cho thấy không gian sinh bởi họ mới chứa cả $$w_j$$, nên chứa mọi vector của họ trước đó và bằng $$E$$. Ta có thể tiếp tục cho đến khi đã đưa hết $$r$$ vector vào. Thật vậy, nếu $$k=m<r$$ thì tổng theo $$j$$ rỗng, và công thức biểu diễn sẽ cho $$u_{m+1}\in\operatorname{span}_K\{u_1,\ldots,u_m\}$$, mâu thuẫn với tính độc lập. Do đó $$r\le m$$.

**3. So sánh hai cơ sở.**

Đặt $$n=\lvert B_0\rvert$$. Mỗi cơ sở $$B$$ độc lập tuyến tính nên không thể chứa $$n+1$$ vector phân biệt, vì dùng $$B_0$$ làm họ sinh trong bước 2 sẽ cho $$n+1\le n$$. Vậy mọi cơ sở đều hữu hạn.

Lấy hai cơ sở $$B,B'$$ với $$\lvert B\rvert=p$$ và $$\lvert B'\rvert=q$$. Dùng $$B$$ làm họ độc lập và $$B'$$ làm họ sinh trong bước 2, ta được $$p\le q$$. Đổi vai trò hai cơ sở, ta được $$q\le p$$. Vậy $$p=q$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Số chiều)</p>

**Số chiều** (dimension) của không gian vector hữu hạn chiều $$E$$ trên $$K$$ là lực lượng chung của các cơ sở của $$E$$. Với bất kỳ cơ sở $$B$$ nào,

$$
\dim_K E=\lvert B\rvert.
$$

Cơ sở của không gian không là tập rỗng, nên $$\dim_K\{0_E\}=0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bổ sung một họ độc lập bằng các vector trong tập sinh)</p>

Cho $$E$$ hữu hạn chiều, $$L\subseteq E$$ độc lập tuyến tính và $$S\subseteq E$$ sinh $$E$$. Tồn tại một cơ sở $$B$$ của $$E$$ sao cho $$L\subseteq B\subseteq L\cup S$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$n=\dim_K E$$. Theo chặn ở bước 2 của chứng minh trên, mọi tập độc lập tuyến tính trong $$E$$ có nhiều nhất $$n$$ phần tử. Do đó $$L$$ hữu hạn. Đặt $$L_0=L$$ và $$r=\lvert L_0\rvert$$.

Nếu $$L_k$$ đã sinh $$E$$, ta dừng. Nếu $$\operatorname{span}_K L_k\ne E$$ thì tồn tại $$s_{k+1}\in S\setminus\operatorname{span}_K L_k$$. Thật vậy, nếu $$\operatorname{span}_K L_k$$ chứa $$S$$ thì nó phải chứa cả $$\operatorname{span}_K S=E$$. Đặt $$L_{k+1}=L_k\cup\{s_{k+1}\}$$.

Giả sử một tổ hợp tuyến tính của các vector trong $$L_{k+1}$$ bằng không. Nếu hệ số của $$s_{k+1}$$ khác không, ta giải theo $$s_{k+1}$$ và thu được $$s_{k+1}\in\operatorname{span}_K L_k$$, mâu thuẫn với cách chọn. Vậy hệ số ấy bằng không. Tính độc lập của $$L_k$$ buộc các hệ số còn lại cũng bằng không. Do đó $$L_{k+1}$$ vẫn độc lập và có thêm đúng một phần tử.

Quá trình phải dừng sau nhiều nhất $$n-r$$ lần thêm, vì lần thêm kế tiếp sẽ tạo ra một tập độc lập có $$n+1$$ phần tử. Tập cuối $$B$$ độc lập và sinh $$E$$, nên là một cơ sở. Các phần tử được thêm đều thuộc $$S$$, do đó $$L\subseteq B\subseteq L\cup S$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Lấy một cơ sở từ tập sinh bất kỳ)</p>

Mọi tập sinh $$S$$ của một không gian hữu hạn chiều $$E$$ đều chứa một cơ sở của $$E$$. Cơ sở này là một tập sinh hữu hạn nằm trong $$S$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Áp dụng định lý bổ sung với $$L=\varnothing$$. Ta được một cơ sở $$B$$ thỏa $$B\subseteq S$$. Theo định lý về lực lượng của các cơ sở, $$B$$ có đúng $$\dim_K E$$ phần tử.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Bổ đề trao đổi và chặn số vector độc lập)</p>

Giả sử $$E$$ được sinh bởi $$g_1,\ldots,g_m$$. Nếu $$u_1,\ldots,u_r$$ độc lập tuyến tính trong $$E$$ thì $$r\le m$$. Hơn nữa, có thể thay $$r$$ vị trí trong họ sinh đã cho bằng $$u_1,\ldots,u_r$$ mà họ mới vẫn sinh $$E$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Bước 2 trong chứng minh định lý về lực lượng của các cơ sở cho đúng phép thay cần thiết. Ở lần thứ $$k+1$$, ta thay một vector còn lại từ họ ban đầu bằng $$u_{k+1}$$ mà vẫn giữ nguyên không gian sinh. Sau $$r$$ lần, họ sinh mới gồm $$u_1,\ldots,u_r$$ và $$m-r$$ vector chưa bị thay của họ ban đầu.

</details>

**Nhận xét 1 (Nhận biết cơ sở khi đã biết số chiều)**

Nếu $$\dim_K E=n$$ thì mỗi họ độc lập có nhiều nhất $$n$$ phần tử, và mỗi họ sinh hữu hạn có ít nhất $$n$$ phần tử, theo bổ đề trao đổi. Một họ độc lập có đúng $$n$$ phần tử là cơ sở vì có thể bổ sung nó thành cơ sở và cơ sở cuối cũng có $$n$$ phần tử. Một họ sinh có đúng $$n$$ phần tử cũng là cơ sở vì nó chứa một cơ sở có $$n$$ phần tử.

**Ví dụ 2 (Số chiều của không gian đa thức bậc bị chặn)**

Tập $$K[X]_{\le d}$$ gồm đa thức không và các đa thức có bậc không quá $$d$$. Họ $$(1,X,\ldots,X^d)$$ sinh không gian này vì mỗi đa thức là tổng các đơn thức có bậc trong khoảng ấy. Nó độc lập vì một đa thức bằng không có mọi hệ số bằng không. Do đó $$\dim_K K[X]_{\le d}=d+1$$. Trong khi đó, toàn bộ $$K[X]$$ có các họ độc lập $$(1,X,\ldots,X^d)$$ dài tùy ý, nên không thể có một họ sinh hữu hạn.

## 4. Số chiều của không gian con và tổng trực tiếp {#subspaces-and-direct-sums}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Số chiều của một không gian con)</p>

Cho $$F\subseteq E$$ là không gian con và $$\dim_K E=n<\infty$$. Khi đó $$F$$ hữu hạn chiều và

$$
\dim_K F\le\dim_K E,\qquad
\dim_K F=\dim_K E\quad\Longleftrightarrow\quad F=E.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mọi họ độc lập trong $$F$$ cũng độc lập trong $$E$$ vì hai phép toán của $$F$$ lấy từ $$E$$. Độ dài của các họ này vì vậy bị chặn bởi $$n$$. Chọn một họ độc lập trong $$F$$ có độ dài lớn nhất và gọi nó là $$B_F$$. Họ rỗng bảo đảm có ít nhất một độ dài để xét, kể cả khi $$F=\{0_E\}$$.

Nếu có $$x\in F$$ nằm ngoài không gian sinh bởi $$B_F$$, thêm $$x$$ vẫn cho một họ độc lập, trái với độ dài lớn nhất. Vậy $$B_F$$ sinh $$F$$ và là một cơ sở. Do đó $$\dim_K F\le n$$. Nếu $$\dim_K F=n$$, họ $$B_F$$ là một họ độc lập gồm $$n$$ vector trong $$E$$, nên là cơ sở của $$E$$. Khi đó $$F=\operatorname{span}_K B_F=E$$. Chiều ngược lại suy ra ngay từ $$F=E$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Định lý bổ sung cơ sở và không gian con bù)</p>

Nếu $$\dim_K E=n$$, mỗi họ độc lập $$u_1,\ldots,u_r$$ bổ sung được thành một cơ sở bằng đúng $$n-r$$ vector. Đặc biệt, với mỗi không gian con $$F\subseteq E$$, tồn tại $$G\subseteq E$$ sao cho

$$
E=F\oplus G,\qquad \dim_K G=n-\dim_K F.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Định lý bổ sung họ độc lập cho một cơ sở chứa $$u_1,\ldots,u_r$$. Cơ sở ấy có $$n$$ phần tử, nên đã thêm đúng $$n-r$$ vector. Áp dụng cho một cơ sở $$(u_1,\ldots,u_r)$$ của $$F$$ và gọi các vector thêm vào là $$w_1,\ldots,w_{n-r}$$.

Đặt $$G=\operatorname{span}_K\{w_1,\ldots,w_{n-r}\}$$. Họ hợp nhất là cơ sở nên $$F+G=E$$. Nếu $$x\in F\cap G$$, biểu diễn $$x$$ theo hai họ vector rồi lấy hiệu. Tính độc lập của cơ sở hợp nhất buộc mọi hệ số bằng không, nên $$x=0_E$$. Vậy $$E=F\oplus G$$, còn họ $$w_1,\ldots,w_{n-r}$$ là cơ sở của $$G$$.

</details>

**Ví dụ 3 (Bổ sung cơ sở của một mặt phẳng)**

Trong $$\mathbb R^3$$, lấy $$F=\{(a,b,c):a+2b-c=0\}$$. Hai vector $$u_1=(1,0,1)$$ và $$u_2=(0,1,2)$$ sinh $$F$$ vì mỗi phần tử của $$F$$ có dạng $$a u_1+b u_2$$. Chúng độc lập vì hai tọa độ đầu xác định lần lượt hai hệ số.

Vector $$w=(0,0,1)$$ nằm ngoài $$F$$, nên thêm $$w$$ cho một họ độc lập gồm ba vector trong $$\mathbb R^3$$. Đó là một cơ sở của $$\mathbb R^3$$. Đường thẳng $$G=\mathbb Rw$$ bù cho mặt phẳng $$F$$, và phân tích theo hai không gian con được tính trực tiếp.

$$
(a,b,c)=(a,b,a+2b)+(0,0,c-a-2b).
$$

Thành phần thứ nhất thuộc $$F$$ và thành phần thứ hai thuộc $$G$$. Ta đọc được $$\dim_{\mathbb R}F=2$$ và $$\dim_{\mathbb R}G=1$$ từ các cơ sở vừa dựng.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Số chiều của tích hữu hạn và tổng trực tiếp)</p>

Nếu $$E_1,\ldots,E_k$$ hữu hạn chiều trên cùng trường $$K$$ thì

$$
\dim_K(E_1\times\cdots\times E_k)=\sum_{i=1}^k\dim_K E_i.
$$

Nếu $$E=E_1\oplus\cdots\oplus E_k$$ là một tổng trực tiếp trong thì $$\dim_K E=\sum_i\dim_K E_i$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Chọn một cơ sở cho mỗi $$E_i$$. Với mỗi vector cơ sở $$v\in E_i$$, tạo một vector trong tích bằng cách đặt $$v$$ vào tọa độ thứ $$i$$ và vector không vào các tọa độ khác. Họ ghép sinh tích, vì mỗi tọa độ được biểu diễn trong cơ sở của thừa số tương ứng. Nếu một tổ hợp của họ ghép bằng không, xét từng tọa độ để thấy các hệ số trong cơ sở của mỗi $$E_i$$ đều bằng không. Vậy họ ghép là cơ sở và số phần tử là tổng các số chiều.

Với tổng trực tiếp trong, ghép các cơ sở của $$E_1,\ldots,E_k$$ thành một họ trong $$E$$. Họ này sinh $$E$$ vì mỗi vector là tổng các thành phần trong $$E_i$$, và mỗi thành phần được biểu diễn theo cơ sở tương ứng. Nếu một tổ hợp của họ ghép bằng $$0_E$$, gom các số hạng thuộc cùng $$E_i$$. Tính duy nhất của phân tích theo tổng trực tiếp buộc mỗi thành phần bằng $$0_E$$. Tính độc lập trong từng $$E_i$$ buộc mọi hệ số bằng không. Vậy họ ghép là một cơ sở của $$E$$.

</details>

## 5. Siêu phẳng {#hyperplanes}

Một cách nhận biết siêu phẳng là xét điều gì xảy ra khi thêm một vector bên ngoài nó. Nếu chỉ cần thêm một hướng để sinh toàn bộ không gian thì không có không gian con thực sự nào lớn hơn nó. Hai tính chất này dẫn đến các mô tả bằng tổng trực tiếp, số chiều và phương trình tuyến tính.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Siêu phẳng)</p>

Cho $$E$$ là không gian vector khác không trên $$K$$. Một không gian con $$H$$ của $$E$$ gọi là **siêu phẳng** (hyperplane) nếu $$H\subsetneq E$$ và với mọi không gian con $$W$$ của $$E$$,

$$
H\subseteq W\subseteq E
\quad\Longrightarrow\quad
W=H\ \text{hoặc}\ W=E.
$$

Theo quan hệ bao hàm, $$H$$ là một phần tử tối đại trong tập các không gian con thực sự của $$E$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Siêu phẳng và không gian con bù một chiều)</p>

Một không gian con thực sự $$H$$ của $$E$$ là siêu phẳng khi và chỉ khi $$H$$ có một không gian con bù một chiều. Khi đó, với mọi $$a\in E\setminus H$$,

$$
E=H\oplus Ka,\qquad Ka=\{\lambda a:\lambda\in K\}.
$$

Mọi không gian con bù của $$H$$ đều có dạng $$Ka$$ với một $$a\notin H$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giả sử $$H$$ là siêu phẳng. Lấy $$a\in E\setminus H$$. Nếu $$\lambda a\in H$$ và $$\lambda\ne0_K$$ thì $$a=\lambda^{-1}(\lambda a)\in H$$, mâu thuẫn với cách chọn $$a$$. Vậy $$H\cap Ka=\{0_E\}$$. Không gian con $$H+Ka$$ chứa $$H$$ và chứa $$a\notin H$$, nên chứa thực sự $$H$$. Do tính tối đại của $$H$$, ta có $$H+Ka=E$$. Suy ra $$E=H\oplus Ka$$.

Ngược lại, giả sử $$E=H\oplus Ka$$ với $$a\notin H$$. Cho một không gian con $$W$$ chứa thực sự $$H$$ và chọn $$b\in W\setminus H$$. Theo tổng trực tiếp, tồn tại $$h\in H$$ và $$\lambda\in K$$ sao cho $$b=h+\lambda a$$. Vì $$b\notin H$$, ta có $$\lambda\ne0_K$$. Cả $$b$$ và $$h$$ đều thuộc $$W$$, nên

$$
a=\lambda^{-1}(b-h)\in W.
$$

Do đó $$H+Ka\subseteq W$$, tức $$W=E$$. Vậy $$H$$ là siêu phẳng.

Nếu $$D$$ là một không gian con bù của siêu phẳng $$H$$, chọn $$a\in D\setminus\{0_E\}$$. Khi đó $$a\notin H$$ vì $$D\cap H=\{0_E\}$$. Với mỗi $$d\in D$$, viết $$d=h+\lambda a$$ theo phân tích $$E=H\oplus Ka$$. Vì $$d,\lambda a\in D$$, ta có $$h=d-\lambda a\in H\cap D=\{0_E\}$$. Vậy mọi $$d\in D$$ đều thuộc $$Ka$$. Chiều bao hàm ngược lại suy ra từ $$a\in D$$, nên $$D=Ka$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Siêu phẳng trong không gian hữu hạn chiều)</p>

Giả sử $$\dim_K E=n\ge1$$. Một không gian con $$H$$ của $$E$$ là siêu phẳng khi và chỉ khi

$$
\dim_K H=n-1.
$$

Trong không gian hữu hạn chiều, số $$\dim_K E-\dim_K H$$ gọi là **đối chiều** (codimension) của $$H$$ trong $$E$$. Vì vậy các siêu phẳng là các không gian con có đối chiều $$1$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$H$$ là siêu phẳng, chọn $$a\notin H$$. Theo định lý trên, $$E=H\oplus Ka$$. Vì $$a\ne0_E$$, họ gồm một vector $$a$$ là cơ sở của $$Ka$$. Công thức số chiều của tổng trực tiếp cho $$n=\dim_K H+1$$.

Nếu $$\dim_K H=n-1$$, chọn một cơ sở $$(h_1,\ldots,h_{n-1})$$ của $$H$$. Theo định lý bổ sung cơ sở, có thể thêm đúng một vector $$a$$ để được cơ sở $$(h_1,\ldots,h_{n-1},a)$$ của $$E$$. Vector $$a$$ nằm ngoài $$H$$, vì nếu $$a\in H$$ thì cơ sở vừa dựng phụ thuộc tuyến tính. Mỗi vector của $$E$$ là tổng một phần tử của $$H$$ và một bội của $$a$$. Tính độc lập của cơ sở cho $$H\cap Ka=\{0_E\}$$. Do đó $$E=H\oplus Ka$$, nên $$H$$ là siêu phẳng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Biểu diễn không gian con bằng giao các siêu phẳng)</p>

Cho $$E$$ hữu hạn chiều và $$F\subsetneq E$$ là một không gian con. Với mỗi $$x\in E\setminus F$$, tồn tại một siêu phẳng $$H$$ sao cho $$F\subseteq H$$ và $$x\notin H$$. Do đó $$F$$ nằm trong ít nhất một siêu phẳng. Nếu $$\mathcal H_F$$ là tập các siêu phẳng chứa $$F$$ thì

$$
F=\bigcap_{H\in\mathcal H_F}H.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$r=\dim_K F$$ và $$n=\dim_K E$$. Chọn cơ sở $$(f_1,\ldots,f_r)$$ của $$F$$ và lấy $$x\in E\setminus F$$. Trong một quan hệ

$$
\lambda x+\sum_{i=1}^r b_i f_i=0_E,
$$

nếu $$\lambda\ne0_K$$ thì $$x=-\lambda^{-1}\sum_i b_i f_i\in F$$, mâu thuẫn. Vậy $$\lambda=0_K$$, và tính độc lập của $$(f_i)$$ buộc mọi $$b_i=0_K$$. Họ $$(f_1,\ldots,f_r,x)$$ độc lập tuyến tính, nên có thể bổ sung thành một cơ sở $$(f_1,\ldots,f_r,v_{r+1},\ldots,v_{n-1},x)$$ của $$E$$.

Lấy $$H$$ là không gian sinh bởi $$n-1$$ vector đứng trước $$x$$ trong cơ sở đó. Các vector này độc lập, nên $$\dim_K H=n-1$$ và $$H$$ là một siêu phẳng. Ta có $$F\subseteq H$$ vì $$H$$ chứa các $$f_i$$. Tính độc lập của toàn bộ cơ sở cho $$x\notin H$$.

Mọi siêu phẳng trong $$\mathcal H_F$$ đều chứa $$F$$. Ngược lại, mỗi $$x\notin F$$ bị loại khỏi giao vì siêu phẳng vừa dựng thuộc $$\mathcal H_F$$ mà không chứa $$x$$. Vậy giao bằng $$F$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Siêu phẳng là hạt nhân của một ánh xạ tuyến tính vào trường)</p>

Cho $$E\ne\{0_E\}$$. Một không gian con $$H$$ của $$E$$ là siêu phẳng khi và chỉ khi tồn tại một ánh xạ tuyến tính khác không $$\varphi\colon E\to K$$ sao cho

$$
H=\ker\varphi=\{x\in E:\varphi(x)=0_K\}.
$$

Nếu $$\ker\varphi=H$$ và $$\psi\colon E\to K$$ tuyến tính thì $$H\subseteq\ker\psi$$ khi và chỉ khi $$\psi=c\varphi$$ với một $$c\in K$$ duy nhất. Đặc biệt, hai ánh xạ tuyến tính khác không có cùng hạt nhân khi và chỉ khi chúng là bội khác không của nhau.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cho $$\varphi\colon E\to K$$ tuyến tính khác không và đặt $$H=\ker\varphi$$. Chọn $$a\in E$$ sao cho $$\varphi(a)\ne0_K$$. Với mỗi $$x\in E$$, đặt

$$
\lambda=\frac{\varphi(x)}{\varphi(a)},\qquad h=x-\lambda a.
$$

Khi đó $$\varphi(h)=\varphi(x)-\lambda\varphi(a)=0_K$$, nên $$h\in H$$ và $$x=h+\lambda a$$. Nếu $$\mu a\in H\cap Ka$$ thì $$\mu\varphi(a)=0_K$$, nên $$\mu=0_K$$. Vậy $$E=H\oplus Ka$$ và $$H$$ là siêu phẳng.

Ngược lại, cho $$H$$ là siêu phẳng và lấy $$a\notin H$$. Mỗi $$x\in E$$ có phân tích duy nhất $$x=h+\lambda a$$ với $$h\in H$$ và $$\lambda\in K$$. Đặt $$\varphi(x)=\lambda$$. Nếu $$y=h'+\mu a$$ và $$s,t\in K$$ thì $$sx+ty=(sh+th')+(s\lambda+t\mu)a$$, với $$sh+th'\in H$$. Do tính duy nhất của phân tích,

$$
\varphi(sx+ty)=s\lambda+t\mu=s\varphi(x)+t\varphi(y).
$$

Vì $$\varphi(a)=1_K$$ và $$\varphi(x)=0_K$$ đúng khi $$x\in H$$, ánh xạ $$\varphi$$ tuyến tính khác không và có hạt nhân $$H$$.

Cuối cùng, cố định một $$\varphi$$ có hạt nhân $$H$$ và lấy $$a\notin H$$. Nếu $$H\subseteq\ker\psi$$ thì với $$x=h+\lambda a$$, ta có $$\psi(x)=\lambda\psi(a)$$ và $$\varphi(x)=\lambda\varphi(a)$$. Vì $$\varphi(a)\ne0_K$$,

$$
\psi(x)=\frac{\psi(a)}{\varphi(a)}\,\varphi(x)
\qquad\text{với mọi }x\in E.
$$

Do đó $$\psi=c\varphi$$ với $$c=\psi(a)/\varphi(a)$$. Giá trị tại $$a$$ xác định duy nhất $$c$$. Ngược lại, mọi bội $$c\varphi$$ đều triệt tiêu trên $$H$$. Nếu $$c\ne0_K$$ thì $$(c\varphi)(x)=0_K$$ tương đương với $$\varphi(x)=0_K$$, nên hai hạt nhân bằng nhau.

</details>

**Ví dụ 4 (Phương trình của một siêu phẳng trong tọa độ)**

Trên $$K^n$$ với $$n\ge1$$, một ánh xạ tuyến tính $$\varphi\colon K^n\to K$$ có dạng $$\varphi(x)=\sum_{i=1}^n c_i x_i$$, với $$c_i=\varphi(e_i)$$ và $$e_i$$ là vector thứ $$i$$ của cơ sở chính tắc. Vì thế mọi siêu phẳng của $$K^n$$ có phương trình

$$
c_1x_1+\cdots+c_n x_n=0_K,\qquad
(c_1,\ldots,c_n)\ne(0_K,\ldots,0_K).
$$

Hai bộ hệ số khác không xác định cùng một siêu phẳng đúng khi chúng sai khác bởi một thừa số khác không. Chẳng hạn, trong $$\mathbb R^3$$, đặt $$\varphi(x,y,z)=x+2y-z$$ và $$a=(0,0,-1)$$. Ta có $$\varphi(a)=1$$ và

$$
(x,y,z)=(x,y,x+2y)+(x+2y-z)(0,0,-1).
$$

Số hạng thứ nhất thuộc siêu phẳng $$x+2y-z=0$$. Số hạng thứ hai thuộc đường bù $$\mathbb R a$$. Đây là phân tích duy nhất theo tổng trực tiếp.

## 6. Số chiều khi hạn chế trường vô hướng {#restriction-of-scalars}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Công thức số chiều khi hạn chế vô hướng)</p>

Cho $$K\subseteq L$$ là hai trường và $$E$$ là không gian vector trên $$L$$. Ký hiệu $$E_K$$ chỉ không gian thu được khi giữ nguyên phép cộng của $$E$$ và chỉ dùng các vô hướng trong $$K$$. Nếu $$E$$ hữu hạn chiều trên $$L$$ và $$L$$ hữu hạn chiều trên $$K$$, thì

$$
\dim_K E_K=\dim_L E\cdot\dim_K L.
$$

Nếu $$E\ne\{0_E\}$$ và $$E_K$$ hữu hạn chiều thì cả $$E$$ trên $$L$$ lẫn $$L$$ trên $$K$$ đều hữu hạn chiều.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Lấy cơ sở $$(a_1,\ldots,a_m)$$ của $$L$$ trên $$K$$ và cơ sở $$(v_1,\ldots,v_n)$$ của $$E$$ trên $$L$$. Cho $$x=\sum_j\lambda_jv_j$$ với $$\lambda_j\in L$$. Khai triển mỗi hệ số $$\lambda_j=\sum_i c_{ij}a_i$$ với $$c_{ij}\in K$$ rồi thế vào, ta được

$$
x=\sum_{j=1}^n\sum_{i=1}^m c_{ij}(a_i v_j).
$$

Vì thế họ $$(a_i v_j)_{i,j}$$ sinh $$E_K$$. Nếu biểu thức trên bằng $$0_E$$, tính độc lập của các $$v_j$$ trên $$L$$ cho $$\sum_i c_{ij}a_i=0_L$$ với mọi $$j$$. Tính độc lập của các $$a_i$$ trên $$K$$ cho mọi $$c_{ij}=0_K$$. Do đó họ $$(a_i v_j)_{i,j}$$ là một cơ sở gồm $$mn$$ phần tử.

Ngược lại, nếu $$E_K$$ có một họ sinh hữu hạn trên $$K$$ thì họ ấy cũng sinh $$E$$ trên $$L$$ vì $$K\subseteq L$$. Chọn $$v\ne0_E$$. Tập $$Lv=\{av:a\in L\}$$ là không gian con của $$E_K$$ vì $$K\subseteq L$$, nên có cơ sở hữu hạn $$(a_1v,\ldots,a_mv)$$ với $$a_i\in L$$. Với mỗi $$a\in L$$, khai triển $$av=\sum_i c_i a_iv$$ với $$c_i\in K$$. Khi đó $$(a-\sum_i c_i a_i)v=0_E$$. Vì $$v\ne0_E$$, ta có $$a=\sum_i c_i a_i$$. Vậy $$a_1,\ldots,a_m$$ sinh $$L$$ trên $$K$$.

</details>

**Ví dụ 5 (Xem một không gian phức như không gian thực)**

Không gian $$\mathbb C^2$$ có cơ sở phức $$((1,0),(0,1))$$. Vì $$(1,i)$$ là cơ sở của $$\mathbb C$$ trên $$\mathbb R$$, một cơ sở thực của $$\mathbb C^2$$ là

$$
\bigl((1,0),(i,0),(0,1),(0,i)\bigr).
$$

Chẳng hạn, $$(3+2i,1-i)=3(1,0)+2(i,0)+(0,1)-(0,i)$$. Hai hệ số phức tương ứng với bốn hệ số thực, và $$\dim_{\mathbb R}(\mathbb C^2)=4$$.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
