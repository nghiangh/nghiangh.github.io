---
title: "Cây quyết định"
slug: decision-tree
order: 80
topics: [machine-learning]
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Cây quyết định dự đoán bằng cách đưa đầu vào qua một chuỗi kiểm tra. Tại mỗi nút trong, một phép chia nhị phân kiểm tra một đặc trưng. Tại nút lá, cây trả về một nhãn lớp hoặc một giá trị số. Ta sẽ xây dựng cây bằng cách chia tham lam của thuật toán **cây phân loại và hồi quy (CART)**.

## Một phép chia ứng viên {#a-candidate-split}

Cho $$S$$ là tập hợp các chỉ số đào tạo đạt đến một nút, với $$n=\lvert S\rvert$$. Với tính năng số $$j$$ và ngưỡng $$s$$, xác định

$$
\begin{aligned}
S_L(j,s)&=\{i\in S:x_{ij}\le s\},\\
S_R(j,s)&=\{i\in S:x_{ij}>s\}.
\end{aligned}
$$

Hai nút con đều phải chứa ít nhất một quan sát. Với một đặc trưng có các giá trị quan sát phân biệt $$v_1<\cdots<v_m$$, chỉ cần xét trung điểm $$(v_r+v_{r+1})/2$$ để đại diện cho mọi phép chia khác nhau mà cả hai nút con đều khác rỗng. Di chuyển ngưỡng giữa hai giá trị liên tiếp đó không thay đổi tập quan sát ở hai bên.

## Cây phân loại {#classification-trees}

Cho $$n_c$$ là số lượng các mẫu trong nút với lớp $$c$$. Xác suất thực nghiệm của lớp đó là $$p_c=n_c/n$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title">Kết quả · Lớp chiếm đa số và độ hỗn tạp Gini</p>

Với hàm mất mát 0–1, dự đoán hằng tối ưu tại nút là lớp có $$p_c$$ lớn nhất. Độ hỗn tạp Gini của nút là $$G(S)=1-\sum_{c=1}^C p_c^2$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu nút dự đoán lớp $$a$$ cho mỗi ví dụ, nó sẽ dán nhãn đúng các mẫu $$n_a$$ của lớp đó. Vì vậy, sai số thực nghiệm của nó là

$$
\begin{aligned}
\frac1n\sum_{i\in S}\mathbf 1\{y_i\ne a\}
&=\frac{n-n_a}{n}\\
&=1-p_a.
\end{aligned}
$$

Cực tiểu hóa sai số tương đương với cực đại hóa $$p_a$$. Độ hỗn tạp Gini còn có một cách diễn giải khác. Lấy độc lập hai nhãn từ phân phối thực nghiệm tại nút. Xác suất để cả hai nhãn cùng bằng $$c$$ là $$p_c^2$$. Các biến cố tương ứng với các lớp khác nhau đôi một rời nhau, nên

$$
\begin{aligned}
\Pr(Y_1=Y_2)&=\sum_{c=1}^C p_c^2,\\
\Pr(Y_1\ne Y_2)&=1-\sum_{c=1}^C p_c^2=G(S).
\end{aligned}
$$

</details>

### Phép chia giảm độ hỗn tạp bao nhiêu? {#how-much-does-a-split-reduce-impurity}

Ký hiệu $$q=n_L/n$$ là tỉ lệ mẫu đi vào nút con trái và $$1-q=n_R/n$$ là tỉ lệ mẫu đi vào nút con phải. Dùng $$p_{L,c}$$ và $$p_{R,c}$$ cho tỉ lệ của từng lớp ở hai nút con. Lấy trung bình có trọng số độ hỗn tạp của hai nút con theo số mẫu ở mỗi nút, ta được mức giảm độ hỗn tạp sau phép chia

$$
\Delta_G=G(S)-qG(S_L)-(1-q)G(S_R).
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title">Kết quả · Mức giảm độ hỗn tạp Gini</p>

$$
\Delta_G=q(1-q)\sum_{c=1}^C(p_{L,c}-p_{R,c})^2\ge0.
$$

Mức giảm bằng không khi và chỉ khi hai nút con có cùng tỉ lệ ở mỗi lớp.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cộng số mẫu của từng lớp trong hai nút con cho số mẫu của lớp đó trong nút cha, nên $$p_c=qp_{L,c}+(1-q)p_{R,c}$$. Thay độ hỗn tạp của từng nút vào biểu thức mức giảm. Các số hạng hằng triệt tiêu vì $$1-q-(1-q)=0$$.

$$
\begin{aligned}
\Delta_G
&=\sum_{c=1}^C\left(
 q p_{L,c}^2+(1-q)p_{R,c}^2-p_c^2\right)\\
&=\sum_{c=1}^C\left(
 q p_{L,c}^2+(1-q)p_{R,c}^2
 -\bigl(qp_{L,c}+(1-q)p_{R,c}\bigr)^2\right)\\
&=q(1-q)\sum_{c=1}^C\left(
 p_{L,c}^2-2p_{L,c}p_{R,c}+p_{R,c}^2\right)\\
&=q(1-q)\sum_{c=1}^C(p_{L,c}-p_{R,c})^2.
\end{aligned}
$$

Đường thứ ba nhóm các điều khoản vuông và chéo sau sự mở rộng. Vì cả hai nút con đều khác rỗng, $$0<q<1$$. Do đó, mỗi hình vuông phải biến mất để mức giảm là không.

</details>

### Ví dụ tính toán {#worked-example}

Hãy lấy bốn giá trị tính năng thứ tự $$(1,2,3,4)$$ với các nhãn nhị phân tương ứng $$(0,0,1,1)$$. Ở nhà cha mẹ, $$G(S)=1-(1/2)^2-(1/2)^2=1/2$$.

- Ở ngưỡng $$1.5$$, nút con trái là thuần nhất và nút con phải có tỷ lệ $$1/3$$ và $$2/3$$. Độ hỗn tạp Gini của nó là $$4/9$$, tạo ra mức giảm $$1/2-(3/4)(4/9)=1/6$$.
- Ở ngưỡng $$2.5$$, cả hai nút con đều thuần nhất, tạo ra mức giảm $$1/2$$.
- Ở ngưỡng $$3.5$$, nút con hỗn hợp ở bên trái. Nó vẫn có ba điểm và độ hỗn tạp Gini $$4/9$$, vì vậy mức giảm là $$1/6$$.

Cây chọn $$2.5$$ vì nó cung cấp sự giảm lớn nhất.

## Cây hồi quy {#regression-trees}

Với các nhãn số, sự mất mát tại một lá dự đoán một liên tục $$a$$ là tổng số lỗi vuông. Để $$\bar y_S=(1/n)\sum_{i\in S}y_i$$

<div class="math-statement" markdown="block">

<p class="math-statement-title">Kết quả · Dự đoán ở nút lá và mức giảm tổng bình phương sai số</p>

Dự đoán lá tối ưu dưới mức mất vuông là $$\bar y_S$$. Chia nút làm giảm tổng số lỗi vuông bằng

$$
\Delta_{\mathrm{SSE}}
=\frac{n_Ln_R}{n}(\bar y_L-\bar y_R)^2.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giảm và thêm trung bình nút bên trong mỗi dư:

$$
\begin{aligned}
\sum_{i\in S}(y_i-a)^2
&=\sum_{i\in S}\bigl[(y_i-\bar y_S)+(\bar y_S-a)\bigr]^2\\
&=\sum_{i\in S}(y_i-\bar y_S)^2
 +2(\bar y_S-a)\sum_{i\in S}(y_i-\bar y_S)
 +n(\bar y_S-a)^2\\
&=\sum_{i\in S}(y_i-\bar y_S)^2+n(\bar y_S-a)^2.
\end{aligned}
$$

Thuật ngữ trung gian biến mất bởi vì các dư xung quanh tổng trung bình đến 0. Thời hạn cuối cùng được giảm thiểu ở mức $$a=\bar y_S$$.

Bây giờ áp dụng danh tính tương tự cho mỗi nút con, sử dụng $$a=\bar y_S$$. Giảm lỗi bình phương tối thiểu của mỗi nút con từ phần tương ứng với lỗi cha mẹ:

$$
\Delta_{\mathrm{SSE}}
=n_L(\bar y_L-\bar y_S)^2+n_R(\bar y_R-\bar y_S)^2.
$$

Tỷ lệ trung bình của người mẹ bằng $$q\bar y_L+(1-q)\bar y_R$$. Do đó, hai lệch là $$(1-q)(\bar y_L-\bar y_R)$$ và $$-q(\bar y_L-\bar y_R)$$, tương ứng. Thay thế cho

$$
\begin{aligned}
\Delta_{\mathrm{SSE}}
&=\bigl[n_L(1-q)^2+n_Rq^2\bigr](\bar y_L-\bar y_R)^2\\
&=nq(1-q)\bigl[(1-q)+q\bigr](\bar y_L-\bar y_R)^2\\
&=\frac{n_Ln_R}{n}(\bar y_L-\bar y_R)^2.
\end{aligned}
$$

</details>

Đối với các giá trị tính năng $$(1,2,3,4)$$ và câu trả lời $$(1,3,7,9)$$, ngưỡng $$2.5$$ cho con số trung bình $$2$$ và $$8$$. Tỷ lệ trung bình của mẹ là $$5$$ và lỗi vuông của nó là $$16+4+4+16=40$$. Mỗi nút con đóng góp $$2$$ sau khi chia sẻ, vì vậy mức giảm là $$40-4=36$$. Công thức cho cùng một kết quả vì $$(2\cdot2/4)(2-8)^2=36$$.

## Xây dựng cây {#growing-the-tree}

1. Bắt đầu từ gốc với tất cả các quan sát huấn luyện.
2. Tại nút hiện tại, đánh giá từng tính năng và ngưỡng được chấp nhận. Chọn chia với mức giảm lớn nhất.
3. Sử dụng cùng một thủ tục cho mỗi nút con, tôn trọng các giới hạn như độ sâu tối đa và kích thước lá tối thiểu. Sử dụng một lá khi không có chia làm theo các quy tắc dừng lại.
4. Để dự đoán cho một đầu vào mới, áp dụng các thử nghiệm từ gốc đến một lá và trả lại dự báo của lá.

Mỗi phân chia được chọn bằng cách sử dụng dữ liệu tại một nút. Sự tối ưu hóa địa phương này mang lại một cây tham lam và không thiết lập rằng cây kết quả làm giảm thiểu mục tiêu đào tạo trên tất cả các cấu trúc cây có thể.

## Tài liệu tham khảo {#references}

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
