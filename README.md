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

## Ghi chú nội bộ về nội dung (không hiển thị trên site)

Từ 2026-12-20, trang không hiển thị bất kỳ text, nhãn hay huy hiệu nào về tiến độ / mức độ hoàn tất / trạng thái số hóa cho người đọc. Các trường `status` và `status_en` trước đây trong `_data/smo_sections.yml` (hiện trên huy hiệu thẻ ở trang chủ mục) đã được bỏ; nếu cần theo dõi nội bộ thì ghi ở đây, không thêm lại vào `_data`, layout hay trang nội dung.

Nội dung hiện có trên site (cập nhật 2026-12-20):

- Tạp chí: *Khai sáng Toán học* (*Математическое просвещение*), loạt 3 — 18 bài trong `_data/matpros.yml` (trang mục ghi 9 bài về Olympic Toán sinh viên từ các số 7, 10, 11, 12, 14, 16). Kvant có site riêng <https://math-kvant.pages.dev>.
- Mechmat MGU: 23 đề (6 Hình học & Tôpô, 17 Đại số 2006–2026).
- MIPT: 26 đề (2012–2026, 166 vị trí bài).
- SPbSU: 9 kỳ thi (1987–2015, 160 bài).
- IMC: 66 đề của 33 kỳ thi (1994–2026, 354 bài).
- Olympic Toán Sinh viên toàn quốc (Việt Nam): 32 đề (2016–2019, 2022–2025).
- Putnam: 12 kỳ (2015–2026, 144 bài).
- SPbPU Yanovich (2009): các đợt 1–7, 165 bài + 37 công thức & định lý.
- KFU Grigoryeva (2011): 11 đề (1999, 2001–2010, 89 bài kèm lời giải).
- A Brief IMC Training: 12 chương (27 ví dụ + 609 bài tập & đề IMC).
- Sadovnichiy & Podkolzin (1978): 560/560 bài, Chương I–III.
