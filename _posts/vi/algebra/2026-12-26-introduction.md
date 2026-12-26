---
title: "Giới thiệu"
slug: introduction
topics: [algebra]
order: 0
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Đại số là lĩnh vực rất ít được để ý đến do lý thuyết khá trừu tượng và khó nhìn thấy rõ được ứng dụng trong các bài toán thực tế, nhưng đây lại là lĩnh vực quan trọng bậc nhất vì chúng cung cấp cho chúng ta các cấu trúc toán học, là nền tảng cho toàn bộ lý thuyết toán hiện đại. Chuyên mục này khảo sát cách xây dựng các tập số, cách định nghĩa phép toán trên tập hợp và cách dùng các cấu trúc ấy để nghiên cứu đa thức. Chúng ta bắt đầu từ logic, tập hợp và ánh xạ, rồi đi qua các cấu trúc trừu tượng như nhóm, vành và trường. Phần cuối dùng phép chia và phân tích nhân tử để khảo sát nghiệm, phân thức và phương trình đại số. Các khái niệm như phép thế và đa thức tối tiểu cũng sẽ hữu ích khi học về đa thức của ma trận và thu gọn ma trận trong đại số tuyến tính.

Dưới đây là tóm tắt nhanh của 19 bài theo thứ tự trên trang, được sắp xếp theo một hướng logic nhất quán mà mình tin là các bạn sinh viên sẽ thấy dễ đọc và dễ theo dõi. Nếu không có ghi chú gì đặc biệt, mình khuyến khích các bạn sinh viên nên đọc các bài viết theo đúng trật tự để đảm bảo mạch logic xuyên suốt và nhất quán.

## 1. Tập hợp, quan hệ và số tự nhiên {#sets-and-relations}

- **[Tập hợp]({{ '/vi/writing/algebra/sets/' | relative_url }})** mở đầu bằng mệnh đề, lượng từ và các cách chứng minh, rồi giới thiệu quan hệ bao hàm, hợp, giao, phần bù, tập lũy thừa và tích Descartes. Tích Descartes cho ta các cặp có thứ tự, là đối tượng dùng để định nghĩa quan hệ ở bài kế tiếp.

- **[Quan hệ]({{ '/vi/writing/algebra/relations/' | relative_url }})** xem một quan hệ hai ngôi như một tập con của tích Descartes. Bài phân biệt quan hệ tương đương với quan hệ thứ tự, rồi giải thích lớp tương đương, phân hoạch, tập thương, cận và thứ tự toàn phần. Sang bài sau, ta đặt thêm điều kiện để một quan hệ xác định được duy nhất một ảnh cho mỗi phần tử của tập nguồn.

- **[Quan hệ hàm]({{ '/vi/writing/algebra/functional-relations/' | relative_url }})** xây dựng khái niệm ánh xạ từ quan hệ, rồi trình bày đơn ánh, toàn ánh, song ánh, nghịch ảnh và phép hợp thành. Phần cuối xét ánh xạ đơn điệu và đẳng cấu thứ tự. Bài số tự nhiên sau đó dùng ánh xạ kế tiếp để phát biểu các tiên đề Peano và dùng song ánh khi xét lực lượng.

- **[Tập số tự nhiên]({{ '/vi/writing/algebra/natural-numbers/' | relative_url }})** trình bày các tiên đề Peano, quy nạp, đệ quy, thứ tự và tính đếm được. Đệ quy cho phép định nghĩa phép cộng và phép nhân trên $$\mathbb N$$. Bài cấu trúc nhóm lấy các phép toán quen thuộc ấy làm điểm xuất phát để xét tính kết hợp, phần tử trung hòa và phần tử nghịch đảo.

## 2. Nhóm và các ví dụ về nhóm {#groups}

- **[Cấu trúc nhóm]({{ '/vi/writing/algebra/group-structure/' | relative_url }})** trừu tượng hóa phép toán thành luật hợp thành trong, rồi xây dựng monoid và nhóm. Bài còn trình bày nhóm con, đồng cấu, hạt nhân, nhóm tuần hoàn, lớp kề, tác động nhóm và nhóm thương. Từ định nghĩa tổng quát này, bài kế tiếp xét riêng các nhóm có luật hợp thành giao hoán.

- **[Nhóm giao hoán]({{ '/vi/writing/algebra/abelian-groups/' | relative_url }})** thêm tính giao hoán vào cấu trúc nhóm, dùng ký hiệu cộng để trình bày nhóm sinh, nhóm tuần hoàn, tổng trực tiếp và phân loại nhóm giao hoán hữu hạn. Bài sau nhìn phép hợp thành trên các song ánh. Các chu trình rời nhau vẫn giao hoán, nên ý tưởng về cấp của phần tử trong nhóm tuần hoàn giúp ta tính cấp của một hoán vị.

- **[Nhóm hoán vị]({{ '/vi/writing/algebra/permutation-groups/' | relative_url }})** xét nhóm đối xứng, cách tách hoán vị thành chu trình, chuyển vị, dấu và lớp liên hợp. Sau ví dụ về một nhóm được dựng bằng phép hợp thành, bài **Tập số nguyên** cho một cách dựng khác, dùng các lớp tương đương và phép cộng trên các lớp đó.

## 3. Từ số nguyên đến vành và trường {#integers-rings-and-fields}

- **[Tập số nguyên]({{ '/vi/writing/algebra/integers/' | relative_url }})** dùng quan hệ tương đương trên $$\mathbb N\times\mathbb N$$ để biểu diễn hiệu của hai số tự nhiên. Bài dựng phép cộng, phép nhân, thứ tự, giá trị tuyệt đối và phép nhúng $$\mathbb N$$ vào $$\mathbb Z$$. Hai phép toán trên $$\mathbb Z$$ cho ví dụ cụ thể để bài kế tiếp rút ra các tiên đề của vành.

- **[Cấu trúc vành]({{ '/vi/writing/algebra/rings-and-integers/' | relative_url }})** khái quát phép cộng và phép nhân của số nguyên bằng các luật phân phối. Bài giới thiệu phần tử khả nghịch, ước của không, vành nguyên, vành con và đồng cấu vành. Khi đã phân biệt phần tử khác không với phần tử khả nghịch, ta có thể hỏi điều kiện nào cho phép chia cho mọi phần tử khác không. Đó là câu hỏi mở đầu bài cấu trúc trường.

- **[Cấu trúc trường]({{ '/vi/writing/algebra/field-structure/' | relative_url }})** trình bày vành chia, trường, trường con, đồng cấu, mở rộng trường và trường phân số của một vành nguyên. Bài tiếp theo áp dụng cách dựng trường phân số cho $$\mathbb Z$$ để thu được $$\mathbb Q$$.

- **[Cấu trúc số hữu tỷ]({{ '/vi/writing/algebra/rational-numbers/' | relative_url }})** dựng $$\mathbb Q$$ từ các lớp tương đương của cặp tử và mẫu nguyên, chứng minh $$\mathbb Q$$ là một trường và xác định thứ tự trên đó. Những phép cộng, nhân và lũy thừa đã gặp trên các tập số được hệ thống hóa trong bài kế tiếp.

- **[Các phép toán đại số]({{ '/vi/writing/algebra/algebraic-operations/' | relative_url }})** hệ thống hóa cách lặp một luật hợp thành trong, tính toán trong vành, làm việc với họ có giá hữu hạn, biểu diễn theo cơ số và đếm các cấu hình hữu hạn. Sau phần luyện cách tính trên các cấu trúc vừa dựng, bài số học trở lại $$\mathbb Z$$ để nghiên cứu chia hết và đồng dư.

## 4. Chia hết, ideal và số nguyên tố {#arithmetic-and-ideals}

- **[Số học trong ℤ và ℕ]({{ '/vi/writing/algebra/integer-arithmetic/' | relative_url }})** trình bày phép chia Euclid, đồng dư, ƯCLN, BCNN, đẳng thức Bézout và các lớp khả nghịch trong $$\mathbb Z/n\mathbb Z$$. Bài ideal tiếp theo diễn đạt các kết quả ấy bằng quan hệ bao hàm, tổng và giao của các ideal.

- **[Ideal của vành giao hoán]({{ '/vi/writing/algebra/commutative-ring-ideals/' | relative_url }})** chuyển từ việc xét từng ước sang xét tập các bội mà một phần tử sinh ra. Bài định nghĩa ideal, ideal chính và vành thương, rồi dùng tổng và giao của ideal để chứng minh lại các kết quả về ƯCLN, BCNN và Bézout. Bài số nguyên tố sau đó thu hẹp sự chú ý vào ideal nguyên tố và ideal tối đại.

- **[Số nguyên tố]({{ '/vi/writing/algebra/prime-numbers-and-ideals/' | relative_url }})** nối số nguyên tố với phần tử nguyên tố, ideal nguyên tố và ideal tối đại. Bài trình bày trường các lớp theo một số nguyên tố, các định lý Fermat và Wilson, cùng cách đọc ƯCLN và BCNN từ số mũ trong phân tích thừa số. Sang bài **Đa thức**, phép chia Euclid và phân tích thừa số lại xuất hiện, lần này trong $$K[X]$$.

## 5. Đa thức, phân thức và phương trình {#polynomials-and-equations}

- **[Đa thức]({{ '/vi/writing/algebra/polynomials/' | relative_url }})** dựng $$K[X]$$ từ các dãy hệ số có giá hữu hạn, rồi chứng minh phép chia Euclid, xây dựng ƯCLN và khảo sát đa thức bất khả quy cùng định lý phân tích duy nhất. Bài sau giữ nguyên đa thức hình thức và bổ sung phép thế để hỏi đa thức nhận giá trị nào tại một điểm hoặc tại một phần tử của đại số.

- **[Hàm đa thức]({{ '/vi/writing/algebra/polynomial-functions/' | relative_url }})** chuyển từ dãy hệ số sang phép thế, nghiệm, bội nghiệm, nội suy Lagrange và hệ thức Viète. Bài cũng xét phân tích trên $$\mathbb R$$, đồng dư theo đa thức và cách dựng một trường chứa nghiệm. Khi dùng các đa thức ấy làm tử và mẫu trong bài sau, nghiệm của mẫu rút gọn quyết định nơi không thể tính giá trị của phân thức.

- **[Phân thức hữu tỷ]({{ '/vi/writing/algebra/rational-fractions/' | relative_url }})** mở rộng $$K[X]$$ thành trường $$K(X)$$ bằng cách cho phép chia cho đa thức khác không. Bài trình bày dạng rút gọn, nghiệm, cực, phân tích thành phân thức đơn giản, miền xác định và khai triển thành chuỗi hình thức. Phần về phép thế và phép hợp thành chuẩn bị cho ý tưởng đổi biến ở bài phương trình.

- **[Phương trình đại số]({{ '/vi/writing/algebra/algebraic-equations/' | relative_url }})** bắt đầu bằng đa thức nhiều biến và hàm đa thức, rồi dùng đa thức đối xứng, Viète và công thức Newton để liên hệ hệ số với nghiệm. Phần sau giải phương trình bậc ba, bậc bốn và hạ bậc phương trình thuận nghịch.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
