---
title: Giới thiệu
slug: introduction
topics: [probability]
order: 0
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Chuyên mục này dành cho sinh viên ngành Khoa học dữ liệu tại Trường Đại học Công nghệ Thông tin, ĐHQG-HCM. Mục tiêu là xây dựng nền tảng vững chắc về các cấu trúc toán học hiện đại như không gian metric, không gian tôpô và không gian đo (measure space). Mình trình bày lý thuyết và chứng minh bằng ngôn ngữ của độ đo dương (positive measure) và tích phân Lebesgue, theo cách tiếp cận thường gặp trong các giáo trình xác suất và thống kê hiện đại.

Chuyên mục gồm hai phần. Phần đầu có 7 bài về kiến thức nền tảng, và nội dung này sẽ được đào sâu trong chuyên mục Giải tích hàm. Phần sau có 9 bài về nền tảng của lý thuyết xác suất, trong đó có hai định luật số lớn quan trọng là tiền đề cho sự ra đời của lĩnh vực thống kê.

Dưới đây là nội dung chính của từng bài.

- **Không gian metric (metric space):** Tìm hiểu cách đo khoảng cách giữa hai đối tượng trong một tập hợp. Từ trực giác về khoảng cách, bài viết giới thiệu tập mở (open set), tập đóng (closed set) và xét cách các phép toán trên tập hợp bảo toàn những tính chất này.

- **Không gian tôpô (topological space):** Đối với những không gian chưa được trang bị metric, chúng ta vẫn có thể định nghĩa tập mở và tập đóng bằng các phép toán trên tập hợp. Cấu trúc trừu tượng này cung cấp công cụ để nghiên cứu giới hạn, sự hội tụ và tính liên tục và không cần đến sự xuất hiện của độ đo.

- **Không gian đo được (measurable space):** Một biến cố (event) là một tập hợp các kết quả sơ cấp (elementary outcome) và xảy ra khi kết quả quan sát được là một biến cố sơ cấp (elementary event) thuộc tập hợp đó. Giao của các biến cố biểu diễn việc chúng cùng xảy ra, còn hợp biểu diễn việc ít nhất một biến cố xảy ra. Không gian đo được gồm một tập các biến cố sơ cấp, gọi là không gian mẫu (sample space), và một họ các tập con của không gian mẫu đóng đối với phép lấy hiệu và phép hợp đếm được, do đó cũng đóng đối với phép giao đếm được. Đây là cấu trúc cơ sở để xây dựng lý thuyết xác suất.

- **Không gian đo (measure space):** Khi trang bị một độ đo dương cho không gian đo được, ta thu được một không gian đo. Độ đo dương là hàm tập hợp thỏa mãn một số tiên đề. Độ đo xác suất (probability measure) là một trường hợp của độ đo dương, với giá trị thuộc $$[0 \dots 1]$$.

- **Độ đo dương:** Bài viết nghiên cứu kỹ hơn các tính chất của độ đo dương, giới thiệu những cấu trúc như $$\pi-\text{system}$$ và $$\lambda-\text{system}$$, rồi trình bày sự tồn tại và tính duy nhất của độ đo dương trên một $$\sigma-\text{algebra}$$. Đây là phần nội dung nâng cao, sinh viên có thể bỏ qua ở lần đọc đầu tiên.

- **Tích phân Lebesgue (Lebesgue integral):** Tích phân Riemann (Riemann integral) là một công cụ quan trọng trong giải tích, nhưng việc xây dựng tích phân này có thể khó khăn với những miền xác định phức tạp. Tích phân Lebesgue mở rộng cách tiếp cận và là ngôn ngữ phổ biến trong các giáo trình xác suất và thống kê hiện đại. Nhiều định lý có thể được phát biểu và chứng minh tự nhiên hơn bằng ngôn ngữ này.

- **Không gian định chuẩn (normed space):** Chuẩn (norm) đo độ lớn của từng phần tử. Một không gian vectơ được trang bị chuẩn gọi là không gian định chuẩn. Cấu trúc này khái quát hóa trường hợp Euclid. Vì biến ngẫu nhiên là hàm đo được (measurable function), ta có thể dùng tích phân Lebesgue để xây dựng chuẩn (thật ra là bán chuẩn, *seminorm*) trên không gian biến ngẫu nhiên.

- **Biến ngẫu nhiên (random variable):** Nghiên cứu các tính chất của biến ngẫu nhiên, gồm moment, kỳ vọng (expectation) và phương sai (variance).

- **Kỳ vọng:** Phân tích kỹ khái niệm kỳ vọng và các đại lượng liên quan.

- **Phân phối (distribution):** Tìm hiểu các dạng phân phối, gồm phân phối hỗn hợp (mixed distribution) và phân phối đồng thời (joint distribution).

- **Tính độc lập (independence):** Nhiều mô hình lấy mẫu giả sử các biến ngẫu nhiên độc lập. Bài viết xem xét ảnh hưởng của giả thiết này lên các dạng kỳ vọng.

- **Các họ phân phối đặc biệt (special families of distributions):** Nghiên cứu cách phân phối biến đổi qua phép đồng dạng (scaling) và phép tịnh tiến, cùng với tính ổn định và tính khả phân vô hạn (infinite divisibility).

- **Hội tụ của biến ngẫu nhiên (convergence of random variables):** Trình bày bốn dạng hội tụ của biến ngẫu nhiên. Đây là kiến thức cần thiết để phát biểu và chứng minh các luật số lớn.

- **Luật số lớn (law of large numbers, LLN):** Phát biểu và chứng minh luật số lớn yếu (weak law of large numbers) và luật số lớn mạnh (strong law of large numbers).

- **Định lý giới hạn trung tâm:** Phát biểu và chứng minh định lý giới hạn trung tâm (CLT).

Trừ những trường hợp mình ghi chú riêng, sinh viên nên đọc các bài theo thứ tự để có đủ nền tảng cho bài tiếp theo.
