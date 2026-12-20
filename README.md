# Portfolio nghiên cứu

Website Jekyll cho GitHub Pages với hồ sơ, hướng nghiên cứu và các chuyên mục bài viết.

## Cập nhật nội dung

- Các trang chính nằm trong `en/` (tiếng Anh) và `vi/` (tiếng Việt). Chỉnh các trang chuyên mục trong `writing/en/` và `writing/vi/`.
- Điền họ tên, chức danh, đơn vị, email và URL hồ sơ học thuật trong `_data/profile.yml`. Các liên kết chỉ hiện khi có giá trị. Tiểu sử và hai hướng nghiên cứu hiện là nội dung minh họa.
- Ảnh đại diện lấy từ trường `portrait` trong `_data/profile.yml`. Đổi đường dẫn này khi thay ảnh.
- Thêm bài Markdown vào `_posts/en/<topic>/` theo mẫu `YYYY-MM-DD-ten-bai.md`. Điền `title`, `slug`, `summary` và `topics` trong front matter. Danh sách chuyên mục nằm trong `_data/topics.yml`.
- URL của bài có dạng `/writing/<topic>/<slug>/`. Jekyll lấy mã chuyên mục từ thư mục đã cấu hình trong `_config.yml`. Dùng `slug` duy nhất trong thư mục đó, ví dụ `introduction`. Nếu bài thuộc nhiều chuyên mục, đặt tệp trong thư mục của chuyên mục chính và liệt kê các chuyên mục trong `topics`.
- Khi thêm chuyên mục mới, thêm mã vào `_data/topics.yml`, cấu hình `category` cho thư mục bài của cả hai ngôn ngữ trong `_config.yml`, tạo trang tiếng Anh trong `writing/en/` và trang tiếng Việt trong `writing/vi/` và thêm tên tiếng Việt ở `_data/ui.yml`.

## Thêm bản tiếng Việt

- Bài tiếng Anh nằm trong `_posts/en/<topic>/`. Bản tiếng Việt tương ứng nằm trong `_posts/vi/<topic>/`, dùng cùng tên tệp và `slug`. Hai thư mục đều dùng cấu trúc theo chủ đề.
- Các bản sao tiếng Anh trong `_posts/vi/` là bản nháp. Sau khi dịch `title`, `summary` và nội dung bài, đổi `published: false` thành `published: true`. Khi thêm bài mới, có thể sao chép [file mẫu](_posts/vi/translation-template.md) và giữ `topics`, `order`, `authors`, `math` theo bài gốc.
- Jekyll tạo URL theo cấu hình thư mục. Ví dụ, `/writing/statistics/hypergeometric-distribution/` ghép với `/vi/writing/statistics/hypergeometric-distribution/`. Trong bản dịch, thêm `/vi` vào liên kết đến bài đã có bản tiếng Việt. Các tệp trong `/assets/` dùng chung.

Trang chủ, công bố, tác giả và chuyên mục giữ ngôn ngữ đã chọn khi điều hướng. Chuyên mục tiếng Việt liệt kê các bài đã có bản dịch. Với bài tiếng Anh chưa được dịch, nút Tiếng Việt mở chuyên mục tiếng Việt tương ứng.

## Tác giả bài viết

Thêm hồ sơ vào `_data/contributors.yml`. Mỗi hồ sơ dùng một mã dạng `ten-tac-gia` và có trường `name`. Có thể thêm `role`, `affiliation`, `portrait` (đường dẫn trong `assets`), `website` và `google_scholar` (URL đầy đủ đến hồ sơ Google Scholar).

Nếu thiếu `portrait`, trang Contributors thử tải ảnh từ hồ sơ công khai có URL `https://scholar.google.com/citations?user=...`. Khi ảnh không tải được hoặc chưa có hồ sơ Google Scholar, trang hiển thị chữ cái đầu của tên.

Trong front matter của bài, điền `authors: [ten-tac-gia]` hoặc `authors: [ten-tac-gia, dong-tac-gia]` theo thứ tự muốn hiển thị. Bài không khai báo `authors` dùng hồ sơ mặc định của Nghia Hieu Nguyen từ `_data/profile.yml`.

## Thứ tự bài viết

Thêm `order: 10` vào front matter để đặt vị trí của bài trong chuyên mục. Số nhỏ hơn hiện trước. Có thể dùng `10`, `20`, `30` để dễ chèn bài ở giữa. Các bài không có `order` xuất hiện sau, theo ngày đăng mới nhất trước.

## Công thức LaTeX

Đặt `math: true` trong front matter của bài. Dùng `$$x_i \in E$$` cho công thức trong dòng. Với công thức riêng một dòng, đặt hai dấu phân cách `$$` trên hai dòng riêng và chừa một dòng trống trước và sau khối.

## Thêm công bố

Mở `_data/publications.yml` và thêm một mục cho mỗi công bố.

```yaml
- title: "Paper title"
  authors: "First Author, Second Author"
  venue: "Journal or Conference"
  year: 2026
  url: "https://doi.org/10.xxxx/xxxx"
```

Điền `title` và `year` cho mỗi mục. Có thể bỏ `authors`, `venue` hoặc `url` nếu chưa có dữ liệu. Trang **Publication** sắp xếp theo năm mới nhất. Dùng URL DOI hoặc trang chính thức của bài.

## Thêm bài tuyển chọn

Thêm vài bài nổi bật vào `_data/selected_papers.yml` theo cùng mẫu YAML ở trên. Mục **Selected Papers** trên Home hiển thị theo thứ tự bạn nhập. Nếu muốn một bài xuất hiện trên cả Home và Publication, thêm bài đó vào cả hai tệp.

## Xem trên máy

Dùng Ruby 3.2 trở lên và Bundler, sau đó chạy các lệnh dưới đây.

```sh
ruby -v
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

Nếu `ruby -v` hiện Ruby 2.6 của macOS và rbenv đã có Ruby 3.2.4, chạy các lệnh sau từ thư mục repository.

```sh
export RBENV_VERSION=3.2.4
rbenv exec bundle config set --local path vendor/bundle
rbenv exec bundle install
rbenv exec bundle exec jekyll serve
```

Mở `http://localhost:4000/`.

## GitHub Pages

Sau khi đưa các tệp lên `main`, vào **Settings → Pages → Build and deployment**, chọn **Deploy from a branch**, rồi chọn **main** và **/(root)**. Với remote hiện tại, URL dự kiến là `https://nghiangh.github.io/nghiangh.uit.github.io/`. Nếu chuyển sang repository `nghiangh.github.io`, đặt `baseurl: ""` trong `_config.yml`.

## AI Ethical Statement

Most of this blog was built with the help of Codex, except for the writing itself. All the articles are written by me - AI is only used to tidy up the formatting or check code and formula syntax.
