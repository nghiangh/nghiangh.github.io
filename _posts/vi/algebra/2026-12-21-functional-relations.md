---
title: "Quan hệ hàm"
slug: functional-relations
topics: [algebra]
order: 30
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Các dạng quan hệ đã khảo sát, quan hệ tương đương và quan hệ thứ tự, vốn cho phép một phần tử $x$ có quan hệ với nhiều phần tử $y$ khác nhau. Tuy nhiên trong vật lý và các lĩnh vực khoa học thực nghiệm khác, chúng ta chỉ có thể nghiên cứu những hiện tượng mà kết quả đầu ra phải có sự nhất quán, và do đó chúng ta quan tâm đến một dạng quan hệ đặc biệt mà ở đó nếu $x$ có quan hệ với cả $y$ và $y'$ thì $y = y'$. Dạng quan hệ này được gọi là quan hệ hàm (functional relation), cũng là tiền đề để khái quát khái niệm "hàm số" trong các lĩnh vực toán cổ điển.

## 2. Tương ứng và ánh xạ {#correspondences-and-functions}

### Đồ thị, tương ứng và quan hệ hai ngôi {#graphs-and-relations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đồ thị và hai phép chiếu (projection))</p>

Trong ngữ cảnh này, một **đồ thị** (graph) là một tập các cặp có thứ tự. Với $$G\subseteq E\times F$$, chiếu theo tọa độ thứ nhất cho các phần tử xuất hiện ở vị trí đầu, còn chiếu theo tọa độ thứ hai cho các phần tử xuất hiện ở vị trí sau.

$$
\begin{aligned}
\operatorname{pr}_1(G)&=\{x\in E\mid \exists y\in F,\ (x,y)\in G\},\\
\operatorname{pr}_2(G)&=\{y\in F\mid \exists x\in E,\ (x,y)\in G\}.
\end{aligned}
$$

Mỗi cặp trong $$G$$ có cả hai tọa độ thuộc các tập chiếu tương ứng, nên $$G\subseteq\operatorname{pr}_1(G)\times\operatorname{pr}_2(G)$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tương ứng, miền xác định và tương ứng đảo)</p>

Một **tương ứng** (correspondence) $$R$$ từ $$E$$ đến $$F$$ là bộ ba $$(G_R,E,F)$$ với $$G_R\subseteq E\times F$$. Hai tập $$E,F$$ là tập nguồn và tập đích. Miền xác định (domain) thực sự của tương ứng là $$D_R=\operatorname{pr}_1(G_R)$$. Tương ứng đảo (inverse correspondence) $$R^{-1}$$ từ $$F$$ đến $$E$$ có đồ thị thu được bằng cách hoán đổi tọa độ trong từng cặp.

$$
G_{R^{-1}}=\{(y,x)\in F\times E\mid(x,y)\in G_R\}.
$$

Với $$A\subseteq E$$, ảnh của $$A$$ qua tương ứng gồm các $$y$$ liên hệ với ít nhất một $$x$$ trong $$A$$. Với $$B\subseteq F$$, ảnh ngược (preimage) của $$B$$ gồm các $$x$$ liên hệ với ít nhất một $$y$$ trong $$B$$.

$$
\begin{aligned}
R(A)&=\{y\in F\mid \exists x\in A,\ (x,y)\in G_R\},\\
R^{-1}(B)&=\{x\in E\mid \exists y\in B,\ (x,y)\in G_R\}.
\end{aligned}
$$
</div>

**Ví dụ 1 (Một tương ứng có nhiều giá trị tại một phần tử)**

Lấy $$E=\{1,2,3\}$$, $$F=\{a,b,c\}$$ và $$G_R=\{(1,a),(1,b),(2,b)\}$$. Ta có $$D_R=\{1,2\}$$ và $$\operatorname{pr}_2(G_R)=\{a,b\}$$. Cụ thể, $$R(\{1\})=\{a,b\}$$, $$R(\{3\})=\varnothing$$ và $$R^{-1}(\{b\})=\{1,2\}$$. Cùng đồ thị này có thể dùng để lập một tương ứng với tập đích $$\{a,b\}$$. Hai tương ứng khác nhau vì tập đích khác nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Quan hệ hai ngôi)</p>

Một quan hệ hai ngôi (binary relation) trên $$E$$ là một tương ứng từ $$E$$ đến chính $$E$$. Ta viết $$x\,R\,y$$ khi $$(x,y)\in G_R\subseteq E\times E$$.
</div>

**Ví dụ 2 (Quan hệ bằng nhau và quan hệ bao hàm)**

Quan hệ bằng nhau trên $$E$$ có đồ thị $$\Delta_2(E)$$. Quan hệ bao hàm trên $$\mathcal P(\Omega)$$ có đồ thị $$\{(A,B)\in\mathcal P(\Omega)\times\mathcal P(\Omega)\mid A\subseteq B\}$$. Với mỗi $$A\subseteq\Omega$$, cặp $$(A,A)$$ thuộc đồ thị vì $$A\subseteq A$$. Do đó miền xác định của quan hệ này là toàn bộ $$\mathcal P(\Omega)$$.

### Đồ thị hàm và ánh xạ {#functional-graphs-and-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đồ thị hàm và ánh xạ)</p>

Một đồ thị $$G\subseteq E\times F$$ là **đồ thị hàm** (functional graph) nếu với mỗi $$x\in E$$, có nhiều nhất một $$y\in F$$ sao cho $$(x,y)\in G$$. Một **ánh xạ** (function) từ $$E$$ vào $$F$$ là một tương ứng có đồ thị hàm và miền xác định bằng $$E$$. Do đó mỗi $$x$$ có đúng một ảnh $$y$$.

$$
\begin{gathered}
\forall x\in E,\ \forall y,z\in F,\quad
 \bigl((x,y)\in G\land(x,z)\in G\bigr)\Rightarrow y=z,\\
\forall x\in E,\ \exists!y\in F,\quad (x,y)\in G_f.
\end{gathered}
$$

Ta viết $$y=f(x)$$ khi $$(x,y)\in G_f$$. Khi $$A\subseteq E$$, ảnh của cả tập $$A$$ ký hiệu $$f(A)=\{f(x)\mid x\in A\}$$. Đặc biệt, $$f(\{x\})=\{f(x)\}$$ và $$\operatorname{Im}(f)=f(E)=\operatorname{pr}_2(G_f)$$.
</div>

**Nhận xét 1 (Ánh xạ trên một phần của tập nguồn)**

Một đồ thị hàm $$G\subseteq E\times F$$ xác định ánh xạ $$\operatorname{pr}_1(G)\to F$$, vì trên tập này mỗi đầu vào có một giá trị và đồ thị bảo đảm giá trị ấy duy nhất. Chẳng hạn, $$G=\{(1,a),(2,b)\}$$ là đồ thị hàm trong $$\{1,2,3\}\times\{a,b\}$$ và xác định ánh xạ từ $$\{1,2\}$$ vào $$\{a,b\}$$. Điều kiện mỗi đầu vào có đúng một đầu ra là điều kiện trên đồ thị. Một công thức hoặc thuật toán chỉ là một trong các cách mô tả đồ thị ấy.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Ánh xạ có nguồn hoặc đích rỗng)</p>

Với mọi tập $$F$$, có đúng một ánh xạ $$\varnothing\to F$$. Nếu $$E\ne\varnothing$$ thì không tồn tại ánh xạ $$E\to\varnothing$$.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tích $$\varnothing\times F$$ rỗng nên đồ thị duy nhất có thể dùng là $$\varnothing$$. Với nguồn rỗng, điều kiện mọi đầu vào có đúng một ảnh đúng vì không có đầu vào nào để kiểm tra. Nếu nguồn có phần tử $$x$$ và đích rỗng thì không có phần tử $$y$$ làm ảnh của $$x$$.
</details>

**Nhận xét 2 (Tập các ánh xạ)**

Với nguồn $$E$$ và đích $$F$$ cố định, mỗi ánh xạ $$E\to F$$ được xác định bởi đồ thị của nó. Tập các ánh xạ, ký hiệu $$F^E$$, do đó có thể đồng nhất với họ các tập con $$G\subseteq E\times F$$ thỏa điều kiện mỗi $$x\in E$$ có đúng một ảnh.

### Ánh xạ đồng nhất và phép hợp thành {#composition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ánh xạ đồng nhất và phép nhúng chính tắc)</p>

Ánh xạ đồng nhất (identity map) $$\operatorname{id}_E\colon E\to E$$ gửi $$x$$ đến chính $$x$$. Nếu $$L\subseteq E$$, phép nhúng chính tắc (canonical inclusion) $$j_{L,E}\colon L\to E$$ cũng gửi $$x$$ đến chính $$x$$, với đồ thị $$\Delta_2(L)$$ được xem là tập con của $$L\times E$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hợp thành của hai ánh xạ)</p>

Cho $$f\colon E\to F$$ và $$g\colon F\to H$$. Ánh xạ hợp thành (composition) $$g\circ f\colon E\to H$$ áp dụng $$f$$ trước, rồi áp dụng $$g$$ vào giá trị vừa nhận được.

$$
(g\circ f)(x)=g(f(x)),\qquad x\in E.
$$
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính kết hợp và vai trò của ánh xạ đồng nhất)</p>

Nếu $$f\colon E\to F$$, $$g\colon F\to H$$ và $$h\colon H\to K$$, thì

$$
h\circ(g\circ f)=(h\circ g)\circ f,
\qquad
f\circ\operatorname{id}_E=f=\operatorname{id}_F\circ f.
$$
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Hai vế trong đẳng thức kết hợp đều đi từ $$E$$ vào $$K$$ và đều gửi mỗi $$x\in E$$ đến $$h(g(f(x)))$$. Trong các đẳng thức còn lại, áp dụng ánh xạ đồng nhất ở đầu vào hoặc ở đầu ra giữ nguyên giá trị $$f(x)$$.
</details>

**Ví dụ 3 (Thứ tự hợp thành ảnh hưởng đến kết quả)**

Trên $$\mathbb R$$, đặt $$f(x)=x+1$$ và $$g(x)=2x$$. Khi đó $$(g\circ f)(x)=2x+2$$, còn $$(f\circ g)(x)=2x+1$$. Hai ánh xạ đều có nghĩa vì nguồn và đích đều là $$\mathbb R$$.

### Hạn chế nguồn, thu hẹp đích và mở rộng ánh xạ {#restrictions-and-extensions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hạn chế và thu hẹp tập đích)</p>

Cho $$f\colon E\to F$$. Với $$L\subseteq E$$, ánh xạ **hạn chế trên** (restriction to) $$L$$ là $$f|_L\colon L\to F$$, có đồ thị $$G_f\cap(L\times F)$$. Với $$H\subseteq F$$ và $$f(E)\subseteq H$$, ánh xạ **thu hẹp đích** (corestriction) là $$f^H\colon E\to H$$, có cùng đồ thị $$G_f$$. Có thể thực hiện cả hai bước để được ánh xạ $$L\to H$$ miễn là $$f(L)\subseteq H$$. Nếu $$f\colon E\to E$$ và $$f(L)\subseteq L$$, ta gọi ánh xạ $$L\to L$$ thu được là ánh xạ do $$f$$ cảm sinh trên $$L$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Mở rộng của một ánh xạ)</p>

Nếu $$L\subseteq E$$ và $$f\colon L\to F$$, một **mở rộng** (extension) của $$f$$ lên $$E$$ là ánh xạ $$g\colon E\to F$$ thỏa $$g|_L=f$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Sự tồn tại của một ánh xạ mở rộng)</p>

Nếu $$F\ne\varnothing$$ thì mọi $$f\colon L\to F$$ đều mở rộng được lên $$E$$.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cố định một phần tử $$c\in F$$ và đặt

$$
g(x)=
\begin{cases}
f(x),& x\in L,\\
c,& x\in E\setminus L.
\end{cases}
$$

Mỗi đầu vào thuộc đúng một trong hai trường hợp, nên công thức xác định một ánh xạ $$g\colon E\to F$$. Trên $$L$$ ta có $$g(x)=f(x)$$. Nếu $$E\setminus L\ne\varnothing$$ và $$F$$ có ít nhất hai phần tử, hai lựa chọn khác nhau của $$c$$ cho hai mở rộng khác nhau.
</details>

**Ví dụ 4 (Cùng quy tắc bình phương trên những nguồn và đích khác nhau)**

Ánh xạ $$f\colon\mathbb R\to\mathbb R$$, $$f(x)=x^2$$ có thể thu hẹp đích xuống $$[0,\infty)$$ vì $$f(\mathbb R)=[0,\infty)$$. Ta cũng có thể vừa hạn chế nguồn xuống $$[0,\infty)$$ vừa thu hẹp đích xuống $$[0,\infty)$$. Ba ánh xạ có cùng công thức tính ở những điểm chung. Chúng khác nhau về nguồn hoặc đích, và ở phần tiếp theo ta sẽ dùng ví dụ này để thấy vì sao sự khác biệt đó ảnh hưởng đến đơn ánh và toàn ánh.

### Đơn ánh, toàn ánh và song ánh {#injective-surjective-bijective}

Cho ánh xạ $$f\colon E\to F$$. Với mỗi $$y\in F$$, tập tất cả các tạo ảnh của $$y$$ qua $$f$$ gọi là **thớ trên** (fiber over) $$y$$.

$$
f^{-1}(\{y\})=\{x\in E\mid f(x)=y\}.
$$

Trong các sơ đồ bên dưới, mỗi phần tử của tập nguồn (source) $$E$$ có đúng một mũi tên đi ra. Số mũi tên đi vào một phần tử $$y$$ của tập đích (codomain) $$F$$ biểu thị số phần tử trong thớ trên $$y$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đơn ánh)</p>

Ánh xạ $$f$$ là **đơn ánh** (injective) nếu hai phần tử có cùng ảnh thì chúng bằng nhau.

$$
\forall x_1,x_2\in E,\quad f(x_1)=f(x_2)\ \Longrightarrow\ x_1=x_2.
$$

Tương đương, mỗi $$y\in F$$ có **nhiều nhất một** tạo ảnh, tức $$\lvert f^{-1}(\{y\})\rvert\le 1$$. Để bác bỏ tính đơn ánh, chỉ cần tìm $$x_1\ne x_2$$ trong $$E$$ sao cho $$f(x_1)=f(x_2)$$.
</div>

<figure class="article-figure">
  <img src="{{ '/assets/function-injective.png' | relative_url }}" alt="Từ tập E sang tập F có ba mũi tên a đến 1, b đến 2 và c đến 4. Phần tử 3 không nhận mũi tên nào." width="1200" height="520" loading="lazy">
  <figcaption>Đơn ánh. Mỗi phần tử của F nhận nhiều nhất một mũi tên. Phần tử 3 có thớ rỗng.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Toàn ánh)</p>

Ánh xạ $$f$$ là **toàn ánh** (surjective) nếu với mỗi phần tử của tập đích, ta tìm được ít nhất một phần tử của tập nguồn ánh xạ đến nó.

$$
\forall y\in F,\ \exists x\in E,\quad f(x)=y.
$$

Tương đương, mọi thớ $$f^{-1}(\{y\})$$ với $$y\in F$$ đều khác rỗng, hay $$f(E)=F$$. Để bác bỏ tính toàn ánh, chỉ cần tìm $$y\in F\setminus f(E)$$.
</div>

<figure class="article-figure">
  <img src="{{ '/assets/function-surjective.png' | relative_url }}" alt="Từ tập E sang tập F có bốn mũi tên a đến 1, b và c cùng đến 2, d đến 3." width="1200" height="520" loading="lazy">
  <figcaption>Toàn ánh. Mỗi phần tử của F nhận ít nhất một mũi tên. Phần tử 2 có hai tạo ảnh là b và c.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Song ánh)</p>

Ánh xạ $$f$$ là **song ánh** (bijective) nếu mỗi phần tử của tập đích có đúng một tạo ảnh trong tập nguồn.

$$
\forall y\in F,\ \exists!x\in E,\quad f(x)=y.
$$

Ký hiệu $$\exists!$$ nghĩa là **tồn tại duy nhất**. Tương đương, $$\lvert f^{-1}(\{y\})\rvert=1$$ với mọi $$y\in F$$. Tính toàn ánh cho sự tồn tại, còn tính đơn ánh cho sự duy nhất. Vì vậy, $$f$$ là song ánh khi và chỉ khi vừa đơn ánh vừa toàn ánh.
</div>

<figure class="article-figure">
  <img src="{{ '/assets/function-bijective.png' | relative_url }}" alt="Từ tập E sang tập F có ba mũi tên a đến 1, b đến 2 và c đến 3. Mỗi phần tử đích nhận đúng một mũi tên." width="1200" height="520" loading="lazy">
  <figcaption>Song ánh. Mỗi phần tử của F nhận đúng một mũi tên, nên có thể đọc ngược mỗi mũi tên để tìm tạo ảnh duy nhất.</figcaption>
</figure>

**Nhận xét 3 (Các trường hợp suy ra ngay từ định nghĩa)**

Ánh xạ đồng nhất và ánh xạ rỗng $$\varnothing\to\varnothing$$ đều song ánh. Một song ánh từ $$E$$ lên chính $$E$$ gọi là **hoán vị** (permutation) của $$E$$. Phép nhúng $$j_{L,E}$$ luôn đơn ánh. Hạn chế nguồn của một đơn ánh vẫn đơn ánh, vì điều kiện đơn ánh đã đúng cho mọi cặp phần tử trong nguồn cũ. Mọi ánh xạ có nguồn là một singleton đều đơn ánh. Thu hẹp đích của $$f$$ xuống $$f(E)$$ luôn cho một toàn ánh.

**Ví dụ 5 (Phân loại ba ánh xạ bình phương)**

Ánh xạ $$\mathbb R\to\mathbb R$$, $$x\mapsto x^2$$ không đơn ánh do $$1^2=(-1)^2$$, và không toàn ánh do $$-1$$ không có tạo ảnh. Khi đích là $$[0,\infty)$$, nó toàn ánh vì với mỗi $$y\ge0$$ có thể lấy $$x=\sqrt y$$, còn cặp $$1,-1$$ vẫn cho thấy nó không đơn ánh. Với cả nguồn và đích bằng $$[0,\infty)$$, mỗi $$y$$ có đúng một căn bậc hai không âm. Ánh xạ này song ánh.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính đơn ánh và toàn ánh của hợp thành)</p>

Cho $$f\colon E\to F$$ và $$g\colon F\to H$$. Nếu cả hai đơn ánh thì $$g\circ f$$ đơn ánh, nếu cả hai toàn ánh thì $$g\circ f$$ toàn ánh, và nếu cả hai song ánh thì $$g\circ f$$ song ánh. Ngược lại, tính đơn ánh của $$g\circ f$$ suy ra tính đơn ánh của $$f$$, còn tính toàn ánh của $$g\circ f$$ suy ra tính toàn ánh của $$g$$.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$f,g$$ đều đơn ánh và $$g(f(x))=g(f(x'))$$, tính đơn ánh của $$g$$ cho $$f(x)=f(x')$$, rồi tính đơn ánh của $$f$$ cho $$x=x'$$. Nếu $$f,g$$ đều toàn ánh, với $$z\in H$$ ta chọn $$y\in F$$ sao cho $$g(y)=z$$ rồi chọn $$x\in E$$ sao cho $$f(x)=y$$. Khi ấy $$(g\circ f)(x)=z$$. Trường hợp song ánh kết hợp hai kết quả trên.

Nếu $$g\circ f$$ đơn ánh, đẳng thức $$f(x)=f(x')$$ kéo theo $$(g\circ f)(x)=(g\circ f)(x')$$ và do đó $$x=x'$$. Nếu $$g\circ f$$ toàn ánh, với mỗi $$z\in H$$ ta có $$z=g(f(x))$$ với một $$x\in E$$, nên $$f(x)\in F$$ là tạo ảnh của $$z$$ qua $$g$$.
</details>

**Ví dụ 6 (Hợp thành song ánh dù từng thừa số chỉ có một tính chất)**

Cho $$E=\{0\}$$, $$F=\{a,b\}$$, $$f\colon E\to F$$ với $$f(0)=a$$ và $$g\colon F\to E$$ với $$g(a)=g(b)=0$$. Khi đó $$g\circ f=\operatorname{id}_E$$ là song ánh. Tuy nhiên $$f$$ bỏ sót $$b$$, còn $$g$$ gửi hai đầu vào khác nhau đến cùng một giá trị.

### Ánh xạ nghịch đảo và tiên đề chọn {#inverses-and-choice}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nghịch đảo của một song ánh)</p>

Nếu $$f\colon E\to F$$ song ánh thì đồ thị đảo $$G^{\mathrm{op}}=\{(y,x)\in F\times E\mid (x,y)\in G_f\}$$ xác định một song ánh $$g\colon F\to E$$ thỏa hai đẳng thức sau.

$$
g\circ f=\operatorname{id}_E,\qquad f\circ g=\operatorname{id}_F.
$$
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với mỗi $$y\in F$$, tính toàn ánh cho ít nhất một $$x$$ với $$f(x)=y$$, còn tính đơn ánh cho nhiều nhất một $$x$$ như vậy. Do đó ta định nghĩa được $$g(y)$$ là $$x$$ duy nhất ấy. Thay $$y=f(x)$$ ta được $$g(f(x))=x$$. Ngược lại, định nghĩa $$g(y)$$ trực tiếp cho $$f(g(y))=y$$. Hai đẳng thức lần lượt cho tính toàn ánh và tính đơn ánh của $$g$$.
</details>

Ta gọi $$g$$ là **ánh xạ nghịch đảo** (inverse function) của $$f$$, ký hiệu $$f^{-1}$$. Ví dụ, nghịch đảo của $$x\mapsto x^2$$ từ $$[0,\infty)$$ lên chính nó là $$y\mapsto\sqrt y$$. Công thức $$\sqrt{x^2}=x$$ đúng trên miền này, và $$(\sqrt y)^2=y$$ đúng với mọi $$y\ge0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="axiom">Tiên đề</span> (Chọn một phần tử từ mỗi tập)</p>

Cho tập chỉ số $$I$$ và họ $$(E_i)_{i\in I}$$ gồm các tập khác rỗng. Tiên đề chọn (axiom of choice) khẳng định tồn tại một hàm $$c$$ sao cho $$c(i)\in E_i$$ với mọi $$i\in I$$. Nếu các tập $$E_i$$ đôi một rời nhau, phát biểu tương đương là tồn tại tập $$S\subseteq\bigcup_{i\in I}E_i$$ sao cho mỗi giao $$S\cap E_i$$ có đúng một phần tử.

Thật vậy, với họ rời nhau ta có thể lấy $$S=\{c(i)\mid i\in I\}$$. Ngược lại, phần tử duy nhất của $$S\cap E_i$$ xác định $$c(i)$$. Với một họ bất kỳ, gắn chỉ số vào phần tử bằng cách thay $$E_i$$ bởi $$\{i\}\times E_i$$ sẽ tạo thành một họ rời nhau, rồi bỏ chỉ số sau khi chọn.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nghịch đảo trái và nghịch đảo phải)</p>

Cho $$f\colon E\to F$$ với $$E,F$$ khác rỗng. Một ánh xạ $$\ell\colon F\to E$$ là **nghịch đảo trái** (left inverse) khi $$\ell\circ f=\operatorname{id}_E$$. Một ánh xạ $$r\colon F\to E$$ là **nghịch đảo phải** (right inverse) khi $$f\circ r=\operatorname{id}_F$$. Ta có

- $$f$$ đơn ánh khi và chỉ khi tồn tại nghịch đảo trái.
- Với tiên đề chọn, $$f$$ toàn ánh khi và chỉ khi tồn tại nghịch đảo phải.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$\ell$$ là nghịch đảo trái và $$f(x)=f(x')$$, áp dụng $$\ell$$ cho hai vế thu được $$x=x'$$. Nếu $$f$$ đơn ánh, thu hẹp đích xuống $$f(E)$$ cho song ánh $$E\to f(E)$$. Lấy nghịch đảo trên $$f(E)$$, rồi mở rộng ánh xạ đó ra $$F$$ bằng một giá trị cố định $$x_0\in E$$ trên $$F\setminus f(E)$$. Ánh xạ mở rộng $$\ell$$ thỏa $$\ell(f(x))=x$$ với mọi $$x\in E$$.

Nếu $$r$$ là nghịch đảo phải thì mỗi $$y\in F$$ có tạo ảnh $$r(y)$$. Nếu $$f$$ toàn ánh thì mỗi thớ $$f^{-1}(\{y\})$$ khác rỗng. Các thớ ứng với những $$y$$ khác nhau đôi một rời nhau, vì một đầu vào chỉ có một ảnh. Dùng tiên đề chọn lấy một phần tử $$r(y)$$ từ mỗi thớ, ta có $$f(r(y))=y$$.
</details>

**Nhận xét 4 (Vai trò của giả thiết và tiên đề chọn)**

Nếu $$E=\varnothing$$ và $$F\ne\varnothing$$, ánh xạ $$E\to F$$ vẫn đơn ánh, nhưng không có ánh xạ $$F\to E$$ để làm nghịch đảo trái. Khi có công thức chọn phần tử trong từng thớ, ta có thể dựng nghịch đảo phải trực tiếp. Chẳng hạn, với $$f\colon\mathbb R\to[0,\infty)$$, $$f(x)=x^2$$, quy tắc $$r(y)=\sqrt y$$ thỏa $$f(r(y))=y$$, còn $$r(f(x))=\lvert x\rvert$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đặc trưng song ánh bằng nghịch đảo hai phía)</p>

Với mọi $$f\colon E\to F$$, kể cả trường hợp tập rỗng, $$f$$ song ánh khi và chỉ khi tồn tại $$g\colon F\to E$$ thỏa $$g\circ f=\operatorname{id}_E$$ và $$f\circ g=\operatorname{id}_F$$. Khi đó $$g$$ duy nhất.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$f$$ song ánh thì đồ thị đảo cho ánh xạ nghịch đảo hai phía. Nếu có $$g$$ thỏa hai đẳng thức, áp dụng $$g$$ vào $$f(x)=f(x')$$ cho $$x=x'$$, còn mỗi $$y\in F$$ có tạo ảnh $$g(y)$$. Vậy $$f$$ song ánh. Để chứng minh tính duy nhất, cho $$\ell$$ là một nghịch đảo trái và $$r$$ là một nghịch đảo phải. Dùng tính kết hợp,

$$
\ell=\ell\circ\operatorname{id}_F
     =\ell\circ(f\circ r)
     =(\ell\circ f)\circ r
     =\operatorname{id}_E\circ r=r.
$$

Do đó hai nghịch đảo hai phía bất kỳ phải trùng nhau.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ánh xạ đối hợp)</p>

Ánh xạ $$u\colon E\to E$$ gọi là **đối hợp** (involution) nếu $$u\circ u=\operatorname{id}_E$$. Khi đó $$u$$ song ánh và $$u^{-1}=u$$ vì chính $$u$$ là nghịch đảo hai phía của nó.
</div>

**Ví dụ 7 (Phép lấy phần bù và đối ngẫu)**

Ánh xạ $$A\mapsto A^c$$ trên $$\mathcal P(\Omega)$$ là một đối hợp. Lấy phần bù trong $$A\subseteq B\cap C$$ đảo chiều bao hàm và đổi giao thành hợp. Vì vậy

$$
A\subseteq B\cap C\quad\Leftrightarrow\quad B^c\cup C^c\subseteq A^c.
$$

Chiều ngược lại thu được bằng cách lấy phần bù lần nữa.

### Ảnh trực tiếp và ảnh ngược của tập hợp {#direct-and-inverse-images}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ảnh trực tiếp và ảnh ngược qua một ánh xạ)</p>

Cho $$f\colon E\to F$$. Với $$A\subseteq E$$ và $$B\subseteq F$$, ảnh trực tiếp (direct image) của $$A$$ là tập các giá trị nhận được khi đầu vào chạy trong $$A$$. Ảnh ngược của $$B$$ là tập các đầu vào có giá trị nằm trong $$B$$.

$$
\begin{aligned}
f(A)&=\{y\in F\mid \exists x\in A,\ f(x)=y\},\\
f^{-1}(B)&=\{x\in E\mid f(x)\in B\}.
\end{aligned}
$$
</div>

**Nhận xét 5 (Hai cách dùng ký hiệu nghịch đảo)**

Ký hiệu $$f^{-1}(B)$$ cho ảnh ngược có nghĩa với mọi ánh xạ $$f$$. Ký hiệu $$f^{-1}(y)$$ cho giá trị của **ánh xạ nghịch đảo** được dùng khi $$f$$ song ánh. Trong trường hợp ấy, ảnh ngược của singleton là $$f^{-1}(\{y\})=\{f^{-1}(y)\}$$. Với ánh xạ bất kỳ, ảnh ngược của singleton có thể rỗng hoặc có nhiều phần tử.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Ảnh trực tiếp của hợp và giao)</p>

Với $$A,C\subseteq E$$, ta có

$$
\begin{aligned}
f(A\cup C)&=f(A)\cup f(C),\\
f(A\cap C)&\subseteq f(A)\cap f(C).
\end{aligned}
$$

Nếu $$f$$ đơn ánh, bao hàm ở dòng thứ hai là đẳng thức. Ta cũng có $$f(\varnothing)=\varnothing$$, và $$A\ne\varnothing$$ kéo theo $$f(A)\ne\varnothing$$.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Một giá trị $$y$$ thuộc $$f(A\cup C)$$ khi có một tạo ảnh nằm trong $$A$$ hoặc trong $$C$$. Điều này tương đương $$y\in f(A)\cup f(C)$$. Nếu một tạo ảnh thuộc $$A\cap C$$, giá trị của nó thuộc cả $$f(A)$$ lẫn $$f(C)$$, cho bao hàm thứ hai.

Với $$f$$ đơn ánh, nếu $$y\in f(A)\cap f(C)$$, chọn $$a\in A$$ và $$c\in C$$ sao cho $$f(a)=y=f(c)$$. Tính đơn ánh cho $$a=c$$, nên $$y=f(a)\in f(A\cap C)$$. Cuối cùng, tập rỗng không có đầu vào để tạo ra một giá trị, còn tập $$A$$ khác rỗng chứa một $$a$$ nên $$f(A)$$ chứa $$f(a)$$.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Ảnh ngược của hợp, giao và phần bù)</p>

Với $$B,D\subseteq F$$, ta có

$$
\begin{aligned}
f^{-1}(B\cup D)&=f^{-1}(B)\cup f^{-1}(D),\\
f^{-1}(B\cap D)&=f^{-1}(B)\cap f^{-1}(D),\\
f^{-1}(F\setminus B)&=E\setminus f^{-1}(B),\\
f^{-1}(\varnothing)&=\varnothing,\qquad f^{-1}(F)=E.
\end{aligned}
$$
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cố định $$x\in E$$. Với hợp, điều kiện $$f(x)\in B\cup D$$ tương đương $$f(x)\in B$$ hoặc $$f(x)\in D$$. Với giao, ta thay “hoặc” bằng “và”. Với phần bù, vì $$f(x)\in F$$, điều kiện $$f(x)\in F\setminus B$$ tương đương $$f(x)\notin B$$, tức $$x\notin f^{-1}(B)$$. Hai đẳng thức cuối theo việc mọi $$f(x)$$ đều thuộc $$F$$ và không giá trị nào thuộc $$\varnothing$$.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Lấy ảnh rồi lấy ảnh ngược và ngược lại)</p>

Với $$A\subseteq E$$ và $$B\subseteq F$$,

$$
\begin{aligned}
A&\subseteq f^{-1}(f(A)),\\
f(f^{-1}(B))&=B\cap f(E)\subseteq B.
\end{aligned}
$$

Bao hàm đầu là đẳng thức nếu $$f$$ đơn ánh. Bao hàm cuối là đẳng thức với mọi $$B\subseteq F$$ nếu $$f$$ toàn ánh.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$x\in A$$ thì $$f(x)\in f(A)$$, nên $$x\in f^{-1}(f(A))$$. Ngược lại, nếu $$x\in f^{-1}(f(A))$$, có $$a\in A$$ với $$f(x)=f(a)$$. Khi $$f$$ đơn ánh, ta suy ra $$x=a\in A$$.

Nếu $$y\in f(f^{-1}(B))$$, có $$x\in E$$ sao cho $$y=f(x)$$ và $$f(x)\in B$$. Vậy $$y\in B\cap f(E)$$. Ngược lại, với $$y\in B\cap f(E)$$, chọn $$x\in E$$ sao cho $$f(x)=y$$. Vì $$y\in B$$ nên $$x\in f^{-1}(B)$$, cho $$y\in f(f^{-1}(B))$$. Nếu $$f$$ toàn ánh thì $$f(E)=F$$ và giao ở vế phải bằng $$B$$.
</details>

**Ví dụ 8 (Khi các bao hàm là nghiêm ngặt)**

Xét $$f\colon\mathbb R\to\mathbb R$$, $$f(x)=x^2$$. Với $$A=\{-2\}$$ và $$C=\{2\}$$, ta có $$f(A\cap C)=\varnothing$$, còn $$f(A)\cap f(C)=\{4\}$$. Hai điểm $$-2$$ và $$2$$ cùng nằm trong thớ trên $$4$$, nên $$f^{-1}(f(A))=\{-2,2\}$$ chứa nghiêm ngặt $$A$$. Cuối cùng, với $$B=\{-1\}$$, ta có $$f^{-1}(B)=\varnothing$$ và $$f(f^{-1}(B))=\varnothing\subsetneq B$$.

## 3. Ánh xạ đơn điệu và đẳng cấu thứ tự {#monotone-maps}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ánh xạ đơn điệu)</p>

Cho $$f\colon E\to F$$ giữa hai tập có thứ tự. Các điều kiện sau được xét với mọi $$x,y\in E$$. Ánh xạ đơn điệu (monotone map) nếu nó tăng hoặc giảm.

- **Tăng** (increasing) nếu $$x\preceq_E y\Rightarrow f(x)\preceq_F f(y)$$.
- **Giảm** (decreasing) nếu $$x\preceq_E y\Rightarrow f(y)\preceq_F f(x)$$.
- **Tăng nghiêm ngặt** (strictly increasing) nếu $$x\prec_E y\Rightarrow f(x)\prec_F f(y)$$.
- **Giảm nghiêm ngặt** (strictly decreasing) nếu $$x\prec_E y\Rightarrow f(y)\prec_F f(x)$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính đơn ánh và phép hợp thành)</p>

Một ánh xạ tăng và đơn ánh luôn tăng nghiêm ngặt. Nếu nguồn có thứ tự toàn phần, một ánh xạ tăng nghiêm ngặt luôn đơn ánh. Hai kết quả tương tự đúng cho ánh xạ giảm. Hợp thành hai ánh xạ tăng hoặc hai ánh xạ giảm là ánh xạ tăng.
</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$x\prec_E y$$ thì tính tăng cho $$f(x)\preceq_F f(y)$$ và tính đơn ánh cho $$f(x)\ne f(y)$$. Vậy $$f(x)\prec_F f(y)$$. Nếu nguồn có thứ tự toàn phần và $$x\ne y$$, ta có $$x\prec_E y$$ hoặc $$y\prec_E x$$. Tính tăng nghiêm ngặt buộc hai ảnh khác nhau. Đảo thứ tự ở đích cho các kết quả tương ứng với hàm giảm. Khi hợp thành hai ánh xạ tăng, hai bước đều giữ chiều so sánh. Khi hợp thành hai ánh xạ giảm, mỗi bước đảo chiều nên hai lần đảo khôi phục chiều ban đầu.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đẳng cấu thứ tự)</p>

Song ánh $$f\colon E\to F$$ là một đẳng cấu thứ tự (order isomorphism) nếu cả $$f$$ và $$f^{-1}$$ đều tăng. Điều kiện tương đương là

$$
\forall x,y\in E,\qquad x\preceq_E y\quad\Longleftrightarrow\quad f(x)\preceq_F f(y).
$$
</div>

**Ví dụ 9 (Song ánh tăng và điều kiện phản ánh thứ tự)**

Lấy $$E=\{a,b\}$$ với thứ tự bằng nhau, và $$F=\{0,1\}$$ với $$0<1$$. Song ánh $$f(a)=0,\ f(b)=1$$ tăng vì cặp so sánh được trên $$E$$ chỉ có dạng $$x=x$$. Tuy nhiên $$0<1$$ mà $$f^{-1}(0)=a$$ và $$f^{-1}(1)=b$$ không so sánh được. Vì thế $$f$$ không là đẳng cấu thứ tự.

**Ví dụ 10 (Đảo thứ tự bằng phép lấy phần bù)**

Trên $$\mathcal P(\Omega)$$, ánh xạ $$A\mapsto A^c$$ là song ánh và giảm nghiêm ngặt theo bao hàm. Nếu $$A\subsetneq B$$ thì $$B^c\subseteq A^c$$. Chọn $$x\in B\setminus A$$ cho $$x\in A^c\setminus B^c$$, nên $$B^c\subsetneq A^c$$. Lấy phần bù hai lần khôi phục tập ban đầu.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992, bản in lại). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương I, § I.3 *Correspondances et applications* (tr. 14–21) và phần ánh xạ đơn điệu trong § I.6 *Relations d’ordre* (tr. 34–35). ISBN 978-2-04-016450-8.
