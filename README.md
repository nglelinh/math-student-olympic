# math-student-olympic: Olympic Toán Sinh viên

Kho số hóa đề thi, lời giải và tuyển tập bài toán Olympic Toán Sinh viên (Jekyll + MathJax), đọc trực tuyến tại <https://math-student-olympic.pages.dev>. Trang không lưu hành bản PDF hay bản quét của tài liệu.

## Cấu trúc

- `index.html`: trang chủ, có lời đề tựa và lưới các mục.
- `tap-chi/`, `de-thi/`, `tuyen-tap/`: các mục, layout `smo_section`, liệt kê nguồn từ `_data/smo_sections.yml`.
- `nguon/index.md`: trang công khai "Nguồn tài liệu tham khảo".
- `docs/sources.md`: danh sách nguồn đầy đủ kèm liên kết (không đưa lên site).
- `_layouts/smo_index.html`, `_layouts/smo_section.html`: giao diện.

## Thêm nội dung

1. Tạo trang đề trong thư mục của mục tương ứng (`layout: smo_section` cho trang mục, hoặc trang đề riêng).
2. Cập nhật `_data/smo_sections.yml`.
3. Kiểm tra: `python3 tools/check_latex.py --root . --quiet` (phải 0 lỗi).

## Xây dựng và triển khai

```bash
bundle install
bundle exec jekyll build --config _config.yml,_config.cloudflare.yml
```

Push lên `main` thì workflow `.github/workflows/cloudflare-pages.yml` build, kiểm tra LaTeX và triển khai lên Cloudflare Pages. Đăng nhập bằng Mezon: xem `MEZON_LOGIN.md`.
