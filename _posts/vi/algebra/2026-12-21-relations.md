---
title: "Quan hệ"
slug: relations
topics: [algebra]
order: 20
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Các hàm số thật chất là một dạng quan hệ. Quan hệ mô hình hóa những quy luật nằm ẩn dưới những đối tượng, thứ khiến cho những đối tượng đó "thường hay xuất hiện chung với nhau" theo một nghĩa đang xét cụ thể nào đấy. Chẳng hạn như khi nói về khái niệm so sánh ai bé hơn ai, thì con số $5$ sẽ luôn đi chung thành cặp với các con số $6, 7, 8, 9$. Các nhà toán học mô tả cách diễn đạt này bằng các cặp, chẳng hạn như $(5, 6), (5, 7), (5, 8), (5, 9)$. Theo ngôn ngữ của tập hợp, các cặp này chính là các phần tử của tích Decartes $\mathbb N \times \mathbb N$, do đó một cách tự nhiên các dạng quan hệ sẽ được mô tả thông qua tích Decartes của các tập hợp đang xét.

## 2. Quan hệ hai ngôi và họ tập hợp {#binary-relations-and-families}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Quan hệ hai ngôi và đồ thị)</p>

Một quan hệ hai ngôi (binary relation) $$R$$ trên tập $$E$$ được xác định bởi một tập con $$G_R\subseteq E\times E$$, gọi là đồ thị (graph) của $$R$$. Với $$x,y\in E$$, ta viết

$$
x\,R\,y\quad\Longleftrightarrow\quad (x,y)\in G_R.
$$

Với $$A\subseteq E$$, quan hệ hạn chế trên $$A$$ có đồ thị $$G_R\cap(A\times A)$$. Quan hệ đảo $$R^{\mathrm{op}}$$ có đồ thị thu được bằng cách đổi chỗ hai tọa độ, tức $$x\,R^{\mathrm{op}}\,y\Leftrightarrow y\,R\,x$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phản xạ, đối xứng, phản đối xứng và bắc cầu)</p>

Một quan hệ trên $$E$$ có tính chất tương ứng khi thỏa điều kiện sau.

- **Phản xạ** (reflexive) nếu $$\forall x\in E,\ x\,R\,x$$.
- **Đối xứng** (symmetric) nếu $$\forall x,y\in E,\ x\,R\,y\Rightarrow y\,R\,x$$.
- **Phản đối xứng** (antisymmetric) nếu $$\forall x,y\in E,\ (x\,R\,y\land y\,R\,x)\Rightarrow x=y$$.
- **Bắc cầu** (transitive) nếu $$\forall x,y,z\in E,\ (x\,R\,y\land y\,R\,z)\Rightarrow x\,R\,z$$.
</div>

**Nhận xét 1 (Đọc tính chất trên đồ thị)**

Đặt $$\Delta_E=\{(x,x)\mid x\in E\}$$. Phản xạ tương đương $$\Delta_E\subseteq G_R$$. Đối xứng tương đương $$G_R=G_{R^{\mathrm{op}}}$$. Phản đối xứng tương đương $$G_R\cap G_{R^{\mathrm{op}}}\subseteq\Delta_E$$. Quan hệ bằng nhau có đồ thị $$\Delta_E$$ nên vừa đối xứng vừa phản đối xứng.

**Ví dụ 1 (Một quan hệ phản xạ và đối xứng có thể thiếu tính bắc cầu)**

Trên $$\mathbb Z$$, đặt $$x\,R\,y\Leftrightarrow\lvert x-y\rvert\le 1$$. Ta có $$\lvert x-x\rvert=0$$ và $$\lvert x-y\rvert=\lvert y-x\rvert$$, nên $$R$$ phản xạ và đối xứng. Tuy nhiên, $$0\,R\,1$$ và $$1\,R\,2$$ trong khi $$\lvert 0-2\rvert=2$$, nên $$0\,R\,2$$ sai.

### Họ có chỉ số, tích và hợp rời {#indexed-families}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Họ có chỉ số (indexed family) và họ con)</p>

Họ $$(a_i)_{i\in I}$$ gán cho mỗi $$i\in I$$ đúng một phần tử $$a_i$$. Nó có thể được biểu diễn bằng đồ thị $$\{(i,a_i)\mid i\in I\}$$ hoặc bằng ánh xạ $$i\mapsto a_i$$ vào một tập chứa các giá trị đó. Với $$J\subseteq I$$, họ con (subfamily) $$(a_i)_{i\in J}$$ thu được bằng cách hạn chế miền chỉ số xuống $$J$$.
</div>

**Nhận xét 2 (Chỉ số lưu lại vị trí và số lần xuất hiện)**

Hai họ $$(a,a,b)$$ và $$(a,b,b)$$ trên cùng tập chỉ số $$\{1,2,3\}$$ có cùng tập giá trị $$\{a,b\}$$ nhưng khác nhau tại chỉ số $$2$$ nếu $$a\ne b$$. Khi xét các khối của một phân hoạch, ta dùng một tập các khối, nên mỗi khối chỉ xuất hiện một lần.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tích và hợp rời của một họ tập hợp)</p>

Cho họ $$(E_i)_{i\in I}$$. Tích chứa các họ chọn đúng một phần tử từ mỗi tập thành phần. Hợp rời (disjoint union) gắn chỉ số vào từng phần tử trước khi lấy hợp để phân biệt các bản sao.

$$
\begin{aligned}
\prod_{i\in I}E_i
  &= \{(x_i)_{i\in I}\mid \forall i\in I,\ x_i\in E_i\},\\
\bigsqcup_{i\in I}E_i
  &= \bigcup_{i\in I}\bigl(\{i\}\times E_i\bigr).
\end{aligned}
$$
</div>

**Ví dụ 2 (Phần tử chung trong một hợp rời)**

Lấy $$E_1=\{a,b\}$$ và $$E_2=\{b,c\}$$. Trong hợp thông thường, $$b$$ chỉ xuất hiện một lần. Trong hợp rời, hai phần tử $$(1,b)$$ và $$(2,b)$$ khác nhau. Trong tích $$E_1\times E_2$$, bộ $$(b,b)$$ dùng $$b$$ ở cả hai tọa độ.

**Nhận xét 3 (Điều kiện để tích có phần tử)**

Với $$I\ne\varnothing$$, nếu có một thừa số rỗng thì tích rỗng. Nếu mọi $$E_i$$ đều khác rỗng, một phần tử của tích chính là một hàm chọn. Với hữu hạn thừa số, ta chọn lần lượt. Với họ tổng quát, kết luận rằng tích khác rỗng dùng tiên đề chọn.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Họ rời nhau phủ một tập và phân hoạch)</p>

Họ $$(B_i)_{i\in I}$$ các tập con của $$E$$ là một **họ phủ rời nhau** (disjoint cover) của $$E$$ nếu $$\bigcup_{i\in I}B_i=E$$ và $$B_i\cap B_j=\varnothing$$ với mọi $$i\ne j$$. Một **phân hoạch** (partition) là một tập $$\mathcal B\subseteq\mathcal P(E)$$ các khối khác rỗng, đôi một rời nhau và có hợp bằng $$E$$.
</div>

**Ví dụ 3 (Khối rỗng trong họ có chỉ số)**

Họ $$(\{1\},\varnothing,\{2,3\})$$ rời nhau và phủ $$\{1,2,3\}$$. Bỏ khối rỗng và lấy tập các khối còn lại cho phân hoạch $$\{\{1\},\{2,3\}\}$$. Khi phân hoạch được lập từ một quan hệ tương đương (equivalence relation), mỗi phần tử thuộc đúng một khối.

## 3. Quan hệ tương đương và phân hoạch {#equivalence-relations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Quan hệ tương đương và lớp tương đương)</p>

Quan hệ hai ngôi $$\sim$$ trên $$E$$ là quan hệ tương đương nếu nó phản xạ, đối xứng và bắc cầu. Với $$x\in E$$, lớp tương đương (equivalence class) của $$x$$ là tập các phần tử tương đương với $$x$$. Mỗi phần tử trong lớp đều có thể làm đại diện (representative) cho lớp ấy.

$$
[x]_{\sim}=\{y\in E\mid y\sim x\}.
$$
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Khi nào hai lớp tương đương bằng nhau)</p>

Với mọi $$x,y\in E$$, ta có

$$
x\sim y
\quad\Leftrightarrow\quad [x]_{\sim}=[y]_{\sim}
\quad\Leftrightarrow\quad [x]_{\sim}\cap[y]_{\sim}\ne\varnothing.
$$
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giả sử $$x\sim y$$. Nếu $$z\in[x]_{\sim}$$ thì $$z\sim x$$, nên $$z\sim y$$ theo tính bắc cầu. Điều này cho $$[x]_{\sim}\subseteq[y]_{\sim}$$. Từ $$y\sim x$$ theo tính đối xứng, cùng lập luận cho bao hàm ngược.

Nếu hai lớp bằng nhau thì giao khác rỗng vì $$x\in[x]_{\sim}$$ theo tính phản xạ. Cuối cùng, nếu $$z$$ thuộc giao thì $$z\sim x$$ và $$z\sim y$$. Đối xứng cho $$x\sim z$$ và bắc cầu cho $$x\sim y$$.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập thương)</p>

Tập thương (quotient set) của $$E$$ theo $$\sim$$ là tập tất cả các lớp tương đương. Cần phân biệt $$x\in E$$, $$[x]_{\sim}\subseteq E$$ và $$[x]_{\sim}\in E/{\sim}$$.

$$
E/{\sim}=\{[x]_{\sim}\mid x\in E\}\subseteq\mathcal P(E).
$$
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các lớp tương đương lập thành một phân hoạch)</p>

Các lớp trong $$E/{\sim}$$ đều khác rỗng, hai lớp khác nhau rời nhau, và hợp của tất cả các lớp bằng $$E$$.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mỗi lớp $$[x]_{\sim}$$ chứa $$x$$. Nếu hai lớp có phần tử chung, mệnh đề trước cho biết chúng bằng nhau. Cuối cùng, vì mỗi $$x\in E$$ thuộc lớp của chính nó, $$E\subseteq\bigcup_{C\in E/{\sim}}C$$. Bao hàm ngược đúng vì mỗi lớp là tập con của $$E$$.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tương ứng giữa quan hệ tương đương và phân hoạch)</p>

Mỗi quan hệ tương đương xác định một phân hoạch bằng các lớp của nó. Ngược lại, với mỗi phân hoạch $$\mathcal B$$ của $$E$$, công thức

$$
x\sim_{\mathcal B}y
\quad\Longleftrightarrow\quad
\exists B\in\mathcal B,\quad x\in B\land y\in B
$$

xác định quan hệ tương đương duy nhất có các lớp là những khối trong $$\mathcal B$$.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mỗi $$x\in E$$ thuộc một khối, nên $$x\sim_{\mathcal B}x$$. Điều kiện cùng khối không đổi khi hoán đổi $$x$$ và $$y$$, nên quan hệ đối xứng. Nếu $$x,y$$ cùng thuộc $$B$$ và $$y,z$$ cùng thuộc $$D$$ thì $$y\in B\cap D$$. Hai khối có phần tử chung phải trùng nhau, do đó $$x,z$$ cùng khối. Quan hệ vì thế bắc cầu.

Nếu $$x\in B$$, lớp của $$x$$ theo $$\sim_{\mathcal B}$$ bằng $$B$$ vì không có khối nào khác chứa $$x$$. Mỗi khối khác rỗng nên xuất hiện dưới dạng một lớp. Để thấy tính duy nhất, mọi quan hệ tương đương có các lớp là $$\mathcal B$$ đều phải cho $$x\sim y$$ đúng khi $$x$$ và $$y$$ cùng nằm trong một khối.
</details>

**Nhận xét 4 (Hai phân hoạch ở hai đầu)**

Với $$E\ne\varnothing$$, quan hệ bằng nhau cho phân hoạch thành các khối $$\{x\}$$. Quan hệ trong đó mọi cặp đều tương đương cho phân hoạch chỉ có một khối $$E$$. Nếu $$E=\varnothing$$, tập thương và phân hoạch tương ứng đều là tập rỗng.

**Ví dụ 4 (Các lớp đồng dư modulo 3)**

Với $$m,n\in\mathbb Z$$, đặt $$m\sim n$$ nếu $$m-n=3k$$ với một $$k\in\mathbb Z$$. Hiệu của một số với chính nó bằng $$0$$ nên quan hệ phản xạ. Đổi chỗ $$m,n$$ đổi $$k$$ thành $$-k$$ nên quan hệ đối xứng. Nếu $$m-n=3k$$ và $$n-p=3\ell$$ thì $$m-p=3(k+\ell)$$, cho tính bắc cầu.

$$
\begin{aligned}
[0]_{\sim}&=\{3k\mid k\in\mathbb Z\},\\
[1]_{\sim}&=\{3k+1\mid k\in\mathbb Z\},\\
[2]_{\sim}&=\{3k+2\mid k\in\mathbb Z\}.
\end{aligned}
$$

Mỗi số nguyên có một số dư duy nhất trong $$\{0,1,2\}$$ khi chia cho $$3$$. Do đó ba lớp trên là ba phần tử của tập thương $$\mathbb Z/{\sim}$$. Chẳng hạn $$[-2]_{\sim}=[1]_{\sim}=[4]_{\sim}$$.

## 4. Phép chiếu chính tắc và ánh xạ trên tập thương {#quotient-maps}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phép chiếu chính tắc)</p>

Phép chiếu chính tắc (canonical projection) gửi mỗi phần tử đến lớp tương đương chứa nó.

$$
\pi\colon E\longrightarrow E/{\sim},\qquad \pi(x)=[x]_{\sim}.
$$

Phép chiếu là toàn ánh vì mọi lớp có ít nhất một đại diện. Hai phần tử có cùng ảnh đúng khi chúng tương đương. Với mỗi lớp $$C$$, ảnh ngược $$\pi^{-1}(\{C\})$$ bằng chính $$C$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Điều kiện để một ánh xạ đi qua tập thương)</p>

Cho $$f\colon E\to F$$. Tồn tại duy nhất $$\bar f\colon E/{\sim}\to F$$ sao cho $$f=\bar f\circ\pi$$ khi và chỉ khi $$f$$ nhận cùng một giá trị trên mỗi lớp tương đương. Khi đó

$$
\bar f([x]_{\sim})=f(x).
$$
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$f=\bar f\circ\pi$$ và $$x\sim y$$ thì $$\pi(x)=\pi(y)$$, nên $$f(x)=\bar f(\pi(x))=\bar f(\pi(y))=f(y)$$.

Ngược lại, giả sử $$f$$ không đổi trên từng lớp. Định nghĩa $$\bar f(C)$$ là giá trị chung của $$f$$ trên lớp $$C$$. Giá trị này tồn tại vì $$C\ne\varnothing$$ và duy nhất vì mọi đại diện của $$C$$ cho cùng một giá trị. Do đó công thức xác định được một ánh xạ, và $$(\bar f\circ\pi)(x)=\bar f([x]_{\sim})=f(x)$$.

Nếu $$g\colon E/{\sim}\to F$$ cũng thỏa $$g\circ\pi=f$$, xét một lớp $$C$$ bất kỳ và lấy $$x\in C$$. Ta có $$g(C)=f(x)=\bar f(C)$$. Vậy $$g=\bar f$$.
</details>

**Ví dụ 5 (Kiểm tra công thức có phụ thuộc đại diện hay không)**

Trên tập thương modulo $$3$$, công thức gửi $$[n]_{\sim}$$ đến số dư của $$n$$ khi chia cho $$3$$ xác định được một ánh xạ, vì hai số nguyên cùng lớp có cùng số dư. Công thức $$[n]_{\sim}\mapsto n^2$$ không xác định được ánh xạ vào $$\mathbb Z$$. Cùng một lớp $$[1]_{\sim}=[4]_{\sim}$$ sẽ cho hai kết quả $$1$$ và $$16$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân tích chính tắc (canonical factorization) của một ánh xạ)</p>

Cho $$f\colon E\to F$$. Đặt $$x\sim_f y$$ nếu $$f(x)=f(y)$$. Đây là một quan hệ tương đương, và các lớp của nó chính là các thớ $$f^{-1}(\{u\})$$ với $$u\in f(E)$$. Gọi $$\pi_f\colon E\to E/{\sim_f}$$ là phép chiếu và $$j\colon f(E)\hookrightarrow F$$ là phép nhúng. Có duy nhất một song ánh $$\widetilde f\colon E/{\sim_f}\to f(E)$$ thỏa

$$
E \xrightarrow{\ \pi_f\ } E/{\sim_f}
  \xrightarrow{\ \widetilde f\ } f(E)
  \xrightarrow{\ j\ } F,
\qquad
f=j\circ\widetilde f\circ\pi_f.
$$
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tính phản xạ, đối xứng và bắc cầu của $$\sim_f$$ theo các tính chất tương ứng của đẳng thức trên $$F$$. Lớp của $$x$$ gồm đúng các phần tử có giá trị bằng $$f(x)$$, tức thớ trên $$f(x)$$. Thu hẹp đích của $$f$$ xuống $$f(E)$$ rồi dùng định lý trước cho ánh xạ duy nhất $$\widetilde f([x]_{\sim_f})=f(x)$$.

Ánh xạ này toàn ánh vì mỗi $$u\in f(E)$$ có dạng $$f(x)$$. Nếu $$\widetilde f([x]_{\sim_f})=\widetilde f([y]_{\sim_f})$$ thì $$f(x)=f(y)$$, tức $$x\sim_f y$$ và hai lớp bằng nhau. Vậy $$\widetilde f$$ đơn ánh và do đó song ánh. Cuối cùng $$j(\widetilde f(\pi_f(x)))=j(f(x))=f(x)$$.
</details>

**Ví dụ 6 (Tập thương theo khoảng cách đến gốc)**

Xét $$f\colon\mathbb R\to\mathbb R$$, $$f(x)=\lvert x\rvert$$. Lớp của $$0$$ là $$\{0\}$$. Lớp của mỗi $$x\ne0$$ là $$\{x,-x\}$$. Ánh xạ $$\widetilde f$$ ghép mỗi lớp với đúng một số trong $$[0,\infty)$$. Ví dụ $$\{-2,2\}$$ tương ứng với $$2$$. Qua phép nhúng $$[0,\infty)\hookrightarrow\mathbb R$$, ta thu lại ánh xạ $$f$$ ban đầu.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Quan hệ tương đương hạn chế trên tập con)</p>

Cho $$A\subseteq E$$ và gọi $$\sim_A$$ là quan hệ $$\sim$$ hạn chế trên $$A$$. Khi đó $$\sim_A$$ là quan hệ tương đương và, với $$a\in A$$,

$$
[a]_{\sim_A}=A\cap[a]_{\sim}.
$$

Ánh xạ $$\iota_A\colon A/{\sim_A}\to E/{\sim}$$ cho bởi $$[a]_{\sim_A}\mapsto[a]_{\sim}$$ là đơn ánh. Ảnh của nó gồm chính xác các lớp của $$E$$ có giao khác rỗng với $$A$$.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Ba tính chất của quan hệ tương đương vẫn đúng khi các biến chỉ chạy trong $$A$$. Công thức cho lớp hạn chế theo định nghĩa, vì $$b\in[a]_{\sim_A}$$ đúng khi $$b\in A$$ và $$b\sim a$$. Hai đại diện $$a,a'\in A$$ thuộc cùng lớp hạn chế thì $$a\sim a'$$, nên cho cùng lớp trong $$E$$. Ngược lại, $$[a]_{\sim}=[a']_{\sim}$$ kéo theo đẳng thức của hai giao với $$A$$, chứng minh tính đơn ánh. Nếu lớp $$C$$ trong $$E/{\sim}$$ có $$a\in C\cap A$$ thì $$\iota_A([a]_{\sim_A})=C$$. Mọi lớp thuộc ảnh đều gặp $$A$$ vì chứa đại diện $$a\in A$$.
</details>

## 5. Quan hệ thứ tự {#order-relations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Thứ tự bộ phận, thứ tự toàn phần và thứ tự nghiêm ngặt (strict order))</p>

Quan hệ $$\preceq$$ là một **thứ tự bộ phận** (partial order) trên $$E$$ nếu nó phản xạ, phản đối xứng và bắc cầu. Cặp $$(E,\preceq)$$ khi đó là một tập có thứ tự. Nếu mọi cặp phần tử đều so sánh được, tức $$x\preceq y$$ hoặc $$y\preceq x$$, thứ tự đó là **toàn phần**. Phần nghiêm ngặt của thứ tự được viết

$$
x\prec y\quad\Longleftrightarrow\quad x\preceq y\land x\ne y.
$$

Quan hệ $$\prec$$ phi phản xạ và bắc cầu. Thật vậy, nếu $$x\prec y\prec z$$ thì $$x\preceq z$$. Nếu $$x=z$$ thì $$y\preceq x$$, kết hợp với $$x\preceq y$$ cho $$x=y$$, mâu thuẫn với $$x\prec y$$. Vì thế $$x\prec z$$.
</div>

**Nhận xét 5 (Quy ước về thuật ngữ thứ tự bộ phận)**

Ở đây, thứ tự toàn phần (total order) là trường hợp riêng của thứ tự bộ phận. Giáo trình dùng tên *ordre partiel* cho trường hợp có ít nhất một cặp không so sánh được. Các phát biểu dưới đây dùng quy ước bao gồm thứ tự toàn phần.

**Ví dụ 7 (Ba cách sắp thứ tự)**

Trên $$\mathbb R$$, thứ tự thông thường $$\le$$ là toàn phần. Trên $$\mathcal P(\{1,2\})$$, bao hàm $$\subseteq$$ là một thứ tự bộ phận, nhưng $$\{1\}$$ và $$\{2\}$$ không so sánh được. Trên $$\mathbb N_{>0}$$, đặt $$a\mid b$$ nếu $$b=ak$$ với một $$k\in\mathbb N_{>0}$$. Ta có $$a\mid a$$ vì $$a=a\cdot1$$. Nếu $$b=ak$$ và $$a=b\ell$$ thì $$k\ell=1$$, nên $$k=\ell=1$$ và $$a=b$$. Nếu $$b=ak$$ và $$c=b\ell$$ thì $$c=a(k\ell)$$. Vậy phép chia hết là một thứ tự bộ phận. Hai phần tử $$2$$ và $$3$$ không so sánh được trong thứ tự này.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Thứ tự cảm sinh và thứ tự đảo)</p>

Nếu $$A\subseteq E$$ thì hạn chế của $$\preceq$$ trên $$A$$ là một thứ tự, gọi là thứ tự cảm sinh (induced order). Nếu thứ tự trên $$E$$ là toàn phần thì thứ tự cảm sinh cũng toàn phần. Quan hệ đảo $$\preceq^{\mathrm{op}}$$ xác định bởi $$x\preceq^{\mathrm{op}}y\Leftrightarrow y\preceq x$$ cũng là một thứ tự trên $$E$$.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với thứ tự cảm sinh, các tính chất được giữ nguyên khi chỉ xét các phần tử của $$A$$. Với thứ tự đảo (reverse order), phản xạ giữ nguyên và $$x\preceq^{\mathrm{op}}y\preceq^{\mathrm{op}}x$$ cho $$y\preceq x\preceq y$$ nên $$x=y$$. Nếu $$x\preceq^{\mathrm{op}}y\preceq^{\mathrm{op}}z$$ thì $$z\preceq y\preceq x$$, do đó $$z\preceq x$$ và $$x\preceq^{\mathrm{op}}z$$.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Thứ tự theo độ mịn của quan hệ tương đương)</p>

Với hai quan hệ tương đương $$R,S$$ trên $$E$$, đặt $$R\preceq S$$ nếu $$x\,R\,y\Rightarrow x\,S\,y$$ với mọi $$x,y\in E$$. Khi đó $$R$$ được gọi là **mịn hơn hoặc bằng** (refines) $$S$$. Đây là một thứ tự bộ phận. Điều kiện $$R\preceq S$$ tương đương với việc mỗi lớp theo $$R$$ nằm trong một lớp theo $$S$$.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Theo định nghĩa, $$R\preceq S$$ đúng khi $$G_R\subseteq G_S$$. Do đó phản xạ, phản đối xứng và bắc cầu theo các tính chất của bao hàm. Nếu $$R\preceq S$$ thì mọi phần tử của $$[x]_R$$ cũng thuộc $$[x]_S$$. Ngược lại, nếu $$[x]_R$$ nằm trong một lớp theo $$S$$, lớp ấy chứa $$x$$ và vì vậy là $$[x]_S$$. Cho $$x\,R\,y$$, ta có $$y\in[x]_R\subseteq[x]_S$$, tức $$x\,S\,y$$.
</details>

## 6. Phần tử cực trị, cận và phần tử nhỏ nhất {#extrema-and-bounds}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phần tử nhỏ nhất, lớn nhất, tối tiểu và tối đại)</p>

Cho $$A\subseteq E$$ trong một tập có thứ tự $$(E,\preceq)$$. Mỗi phần tử dưới đây phải thuộc chính $$A$$.

- $$m$$ là **phần tử nhỏ nhất** (least element) nếu $$\forall x\in A,\ m\preceq x$$.
- $$M$$ là **phần tử lớn nhất** (greatest element) nếu $$\forall x\in A,\ x\preceq M$$.
- $$a$$ là **phần tử tối tiểu** (minimal element) nếu $$\forall x\in A,\ x\preceq a\Rightarrow x=a$$.
- $$a$$ là **phần tử tối đại** (maximal element) nếu $$\forall x\in A,\ a\preceq x\Rightarrow x=a$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (So sánh phần tử nhỏ nhất với phần tử tối tiểu)</p>

Phần tử nhỏ nhất duy nhất nếu tồn tại và luôn là phần tử tối tiểu. Trong một thứ tự toàn phần, phần tử tối tiểu cũng là phần tử nhỏ nhất. Các kết quả đối ngẫu đúng cho phần tử lớn nhất và tối đại.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$m,m'$$ đều nhỏ nhất thì $$m\preceq m'$$ và $$m'\preceq m$$, nên $$m=m'$$. Nếu $$x\preceq m$$ và $$m$$ nhỏ nhất, ta còn có $$m\preceq x$$, nên $$x=m$$. Vì vậy $$m$$ tối tiểu. Nếu $$a$$ tối tiểu trong một thứ tự toàn phần, mỗi $$x\in A$$ thỏa $$a\preceq x$$ hoặc $$x\preceq a$$. Ở trường hợp sau, tính tối tiểu cho $$x=a$$. Do đó mọi $$x$$ đều thỏa $$a\preceq x$$. Đảo thứ tự cho các kết quả còn lại.
</details>

**Ví dụ 8 (Nhiều phần tử tối đại và tối tiểu)**

Xét $$A=\{2,3,6,10,15\}$$ với thứ tự chia hết. Hai phần tử tối tiểu là $$2,3$$ vì không số nào khác trong $$A$$ chia hết vào chúng. Các phần tử tối đại là $$6,10,15$$ vì mỗi số đó không chia được số nào khác trong $$A$$. Không có phần tử nhỏ nhất, vì không phần tử nào trong $$A$$ chia cả $$2$$ lẫn $$3$$. Không có phần tử lớn nhất, vì không phần tử nào trong $$A$$ là bội chung của $$6,10,15$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Chặn trên, chặn dưới, cận trên đúng và cận dưới đúng)</p>

Với $$A\subseteq E$$, tập các chặn trên (upper bound) và tập các chặn dưới (lower bound) trong $$E$$ lần lượt là

$$
\begin{aligned}
U_E(A)&=\{u\in E\mid \forall a\in A,\ a\preceq u\},\\
L_E(A)&=\{\ell\in E\mid \forall a\in A,\ \ell\preceq a\}.
\end{aligned}
$$

Nếu $$U_E(A)\ne\varnothing$$, ta nói $$A$$ bị chặn trên. Nếu $$L_E(A)\ne\varnothing$$, ta nói $$A$$ bị chặn dưới. **Cận trên đúng** (supremum) $$\sup_E A$$ là phần tử nhỏ nhất của $$U_E(A)$$ nếu phần tử đó tồn tại. **Cận dưới đúng** (infimum) $$\inf_E A$$ là phần tử lớn nhất của $$L_E(A)$$ nếu phần tử đó tồn tại.
</div>

**Nhận xét 6 (Cận phụ thuộc vào tập nền)**

Nếu $$A$$ có phần tử lớn nhất thì phần tử ấy chính là $$\sup_E A$$, vì nó là một chặn trên và mọi chặn trên đều lớn hơn hoặc bằng nó. Ngược lại, nếu $$\sup_E A\in A$$ thì nó là phần tử lớn nhất. Cận có thể nằm ngoài $$A$$ và thay đổi khi đổi tập nền. Chẳng hạn, với $$A=(-1,0)$$ trong $$\mathbb R$$, cận trên đúng là $$0$$. Nếu xét cùng $$A$$ trong $$F=A\cup\{1\}$$ với thứ tự cảm sinh, chặn trên duy nhất trong $$F$$ là $$1$$, nên $$\sup_F A=1$$.

Một tập bị chặn trên vẫn có thể không có cận trên đúng. Trên $$E=\{a,b,u,v\}$$, giả sử các so sánh nghiêm ngặt duy nhất là $$a\prec u$$, $$a\prec v$$, $$b\prec u$$ và $$b\prec v$$. Tập $$\{a,b\}$$ có hai chặn trên $$u,v$$. Hai phần tử này không so sánh được, nên tập các chặn trên không có phần tử nhỏ nhất.

**Ví dụ 9 (Cận trong thứ tự bao hàm và thứ tự chia hết)**

Trong $$\mathcal P(\Omega)$$ với thứ tự bao hàm, cho một họ khác rỗng $$\mathcal A\subseteq\mathcal P(\Omega)$$. Khi đó

$$
\sup_{\mathcal P(\Omega)}\mathcal A=\bigcup_{A\in\mathcal A}A,
\qquad
\inf_{\mathcal P(\Omega)}\mathcal A=\bigcap_{A\in\mathcal A}A.
$$

Hợp chứa mọi tập trong họ, và bất kỳ tập nào chứa mọi tập trong họ cũng chứa hợp. Giao nằm trong mọi tập trong họ, và bất kỳ tập nào nằm trong mọi tập trong họ cũng nằm trong giao.

Trong $$\mathbb N_{>0}$$ theo thứ tự chia hết, cận dưới của một tập hữu hạn khác rỗng là các ước chung, còn cận trên là các bội chung. Vì mọi ước chung chia ước chung lớn nhất và bội chung nhỏ nhất chia mọi bội chung, ta có $$\inf\{12,18\}=6$$ và $$\sup\{12,18\}=36$$ cho thứ tự này.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đặc trưng cận trên đúng trong thứ tự toàn phần)</p>

Cho $$A\subseteq E$$ với $$E$$ có thứ tự toàn phần. Phần tử $$s\in E$$ bằng $$\sup_E A$$ khi và chỉ khi

$$
\begin{aligned}
&\forall a\in A,\quad a\preceq s,\\
&\forall c\in E,\quad c\prec s\Rightarrow\exists a\in A,\ c\prec a.
\end{aligned}
$$

Điều kiện thứ hai nói rằng mọi phần tử nhỏ hơn $$s$$ đều không chặn trên được $$A$$. Đảo thứ tự cho đặc trưng của cận dưới đúng.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$s=\sup_E A$$ thì $$s$$ là chặn trên. Với $$c\prec s$$, nếu mọi $$a\in A$$ đều thỏa $$a\preceq c$$ thì $$c$$ cũng là chặn trên, mâu thuẫn với tính nhỏ nhất của $$s$$. Vậy có $$a\in A$$ không thỏa $$a\preceq c$$. Tính toàn phần cho $$c\prec a$$.

Ngược lại, giả sử hai điều kiện đúng. Với một chặn trên $$u$$, trường hợp $$u\prec s$$ sẽ cho $$a\in A$$ với $$u\prec a$$, trái với $$a\preceq u$$. Vì thứ tự toàn phần, ta phải có $$s\preceq u$$. Vậy $$s$$ là chặn trên nhỏ nhất.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Thứ tự toàn phần có phần tử nhỏ nhất trong mọi tập con khác rỗng) (well-order)</p>

Một thứ tự toàn phần trên $$E$$ có tính chất này nếu mọi tập con khác rỗng của $$E$$ đều có phần tử nhỏ nhất đối với thứ tự cảm sinh.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính toàn phần và cận suy ra từ sự tồn tại của phần tử nhỏ nhất)</p>

Giả sử mọi tập con khác rỗng của $$E$$ đều có phần tử nhỏ nhất. Khi đó thứ tự trên $$E$$ là toàn phần. Mỗi tập con khác rỗng có cận dưới đúng, và nếu tập con ấy bị chặn trên thì nó cũng có cận trên đúng.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Theo giả thiết, $$\{x,y\}$$ có phần tử nhỏ nhất, nên $$x$$ và $$y$$ so sánh được. Nếu $$A$$ khác rỗng, phần tử nhỏ nhất của $$A$$ là cận dưới đúng. Nếu $$A$$ bị chặn trên thì $$U_E(A)$$ khác rỗng và do đó có phần tử nhỏ nhất. Phần tử này chính là $$\sup_E A$$.
</details>

**Ví dụ 10 (Phần tử nhỏ nhất trong thứ tự toàn phần trên các tập số)**

Trong thứ tự thông thường trên các số tự nhiên, mọi tập con khác rỗng đều có phần tử nhỏ nhất. Tập $$\mathbb Z$$ cũng có thứ tự toàn phần. Chính $$\mathbb Z$$ là một tập con khác rỗng không có phần tử nhỏ nhất vì với mỗi $$n$$ ta có $$n-1<n$$. Tương tự, tập $$\{x\in\mathbb Q\mid x>0\}$$ là một tập con của cả $$\mathbb Q$$ và $$\mathbb R$$ không có phần tử nhỏ nhất, vì $$0<x/2<x$$ với mỗi $$x$$ trong tập.

## 7. Thứ tự trên tích {#orders-on-products}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Thứ tự tích) (product order)</p>

Cho họ các tập có thứ tự $$(E_i,\preceq_i)_{i\in I}$$. Hai phần tử của tích $$E=\prod_{i\in I}E_i$$ được so sánh theo **tất cả** tọa độ.

$$
x\preceq_{\mathrm{prod}}y
\quad\Longleftrightarrow\quad
\forall i\in I,\ x_i\preceq_i y_i.
$$
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Thứ tự tích là thứ tự bộ phận)</p>

Quan hệ $$\preceq_{\mathrm{prod}}$$ phản xạ, phản đối xứng và bắc cầu.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tính phản xạ theo $$x_i\preceq_i x_i$$ ở mọi tọa độ. Nếu $$x\preceq_{\mathrm{prod}}y$$ và $$y\preceq_{\mathrm{prod}}x$$ thì tính phản đối xứng ở từng tọa độ cho $$x_i=y_i$$ với mọi $$i$$, nên $$x=y$$. Nếu $$x\preceq_{\mathrm{prod}}y\preceq_{\mathrm{prod}}z$$ thì $$x_i\preceq_i y_i\preceq_i z_i$$ tại mọi $$i$$, nên $$x\preceq_{\mathrm{prod}}z$$.
</details>

**Nhận xét 7 (Thứ tự theo từng điểm của các ánh xạ)**

Nếu mọi thừa số là cùng một tập có thứ tự $$(F,\preceq_F)$$ thì tích là tập các ánh xạ $$I\to F$$. Thứ tự tích trở thành thứ tự theo từng điểm, $$f\preceq g$$ khi $$f(i)\preceq_F g(i)$$ với mọi $$i\in I$$. Trên $$\mathbb R$$, hai hàm $$f(t)=t$$ và $$g(t)=-t$$ không so sánh được theo thứ tự này, vì kết quả so sánh đổi chiều giữa $$t=-1$$ và $$t=1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Thứ tự từ điển) (lexicographic order)</p>

Giả sử tập chỉ số $$I$$ có thứ tự toàn phần và mọi tập con khác rỗng của $$I$$ đều có phần tử nhỏ nhất. Giả sử từng $$E_i$$ cũng có thứ tự toàn phần. Nếu $$x=y$$ thì $$x\preceq_{\mathrm{lex}}y$$. Nếu $$x\ne y$$, lấy chỉ số $$i_0$$ nhỏ nhất tại đó hai tọa độ khác nhau. Khi ấy

$$
i_0=\min\{i\in I\mid x_i\ne y_i\},
\qquad
x\prec_{\mathrm{lex}}y\quad\Longleftrightarrow\quad x_{i_0}\prec_{i_0} y_{i_0}.
$$
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thứ tự từ điển là thứ tự toàn phần)</p>

Với các giả thiết trên, $$\preceq_{\mathrm{lex}}$$ là một thứ tự toàn phần trên $$\prod_{i\in I}E_i$$.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phản xạ theo trường hợp $$x=y$$. Nếu $$x\ne y$$ thì tập chỉ số tại đó hai tọa độ khác nhau là tập con khác rỗng của $$I$$, nên có phần tử nhỏ nhất $$i_0$$. Ở tọa độ đó, đúng một trong hai chiều nghiêm ngặt xảy ra vì $$E_{i_0}$$ có thứ tự toàn phần. Điều này cho tính toàn phần và phản đối xứng.

Để chứng minh tính bắc cầu, chỉ cần xét $$x\prec_{\mathrm{lex}}y\prec_{\mathrm{lex}}z$$. Gọi $$i$$ là vị trí đầu tiên mà $$x,y$$ khác nhau và $$j$$ là vị trí đầu tiên mà $$y,z$$ khác nhau. Tại mọi vị trí trước $$\min\{i,j\}$$, cả ba tọa độ trùng nhau.

- Nếu $$i<j$$ theo thứ tự của $$I$$, thì $$x_i\prec_i y_i=z_i$$.
- Nếu $$j<i$$, thì $$x_j=y_j\prec_j z_j$$.
- Nếu $$i=j$$, thì $$x_i\prec_i y_i\prec_i z_i$$.

Trong cả ba trường hợp, $$x$$ đứng trước $$z$$ ở tọa độ khác nhau đầu tiên, nên $$x\prec_{\mathrm{lex}}z$$.
</details>

**Ví dụ 11 (Cùng hai bộ, hai tiêu chí so sánh)**

Xét $$x=(1,9)$$ và $$y=(2,0)$$ trong $$\mathbb N^2$$. Theo thứ tự tích, $$x\preceq_{\mathrm{prod}}y$$ sai vì $$9>0$$ và $$y\preceq_{\mathrm{prod}}x$$ sai vì $$2>1$$. Theo thứ tự từ điển với tọa độ thứ nhất đứng trước, $$x\prec_{\mathrm{lex}}y$$ vì $$1<2$$ ở tọa độ khác nhau đầu tiên.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992, bản in lại). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương I, § I.4 *Familles*, § I.5 *Relations d’équivalence. Ensemble quotient* và § I.6 *Relations d’ordre*, tr. 22–39. ISBN 978-2-04-016450-8.
