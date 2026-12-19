# Danh mục Olympic Toán sinh viên Việt Nam (nội bộ)

Khảo sát ngày 19/12/2026. Thư mục docs/ không được đưa lên site. PDF chỉ dùng để đọc và đối chiếu, không lưu vào kho và không đăng lên site.

## Nguồn

Thư mục Google Drive "OLP_Toán_Tổng hợp" do chủ kho cung cấp ngày 19/12/2026. Phần dùng cho mục này là 8 cuốn kỷ yếu:

| Năm | Tệp | Ghi chú |
|---|---|---|
| 2023 | Ky-yeu-OSV-2023.pdf (145 trang, PDF LaTeX có lớp chữ) | Kỳ thi lần thứ 29, Huế, 2–8/4/2023. Đối chiếu thêm OSV23_DaisoB.pdf (đề Đại số Bảng B) và DapAn2023-GT.pdf (đáp án Giải tích) |
| 2022 | 2022_OSV_Ky_yeu.pdf | |
| 2019 | OTSV2019_Ky_yeu.pdf | |
| 2018 | OTSV2018_Ky_yeu.pdf | |
| 2017 | OTSV2017_Ky_Yeu.pdf | |
| 2016 | OTSV2016_Ky_yeu.pdf | |
| 2015 | OTSV2015_Ky_yeu.pdf | |
| 2014 | OTSV2014_Ky_yeu.pdf | |

Không dùng: đề THPT trong kỷ yếu, hai tệp ghi chú nội bộ, slide tích phân số, các giáo trình và bài giảng lưu hành nội bộ.

## Phạm vi

Chỉ số hóa đề thi chính thức bậc đại học (Đại số Bảng A, Đại số Bảng B, Giải tích Bảng A, Giải tích Bảng B) kèm hướng dẫn giải. Bỏ phần diễn văn, danh sách ban tổ chức và đề THPT. Các bài đề xuất của các trường trong kỷ yếu để dành cho giai đoạn sau nếu chủ kho muốn.

## Lộ trình 8 năm

| Năm | Đại số A | Đại số B | Giải tích A | Giải tích B |
|---|---|---|---|---|
| 2023 | đã số hóa (đợt OSV VN 1) | đã số hóa (đợt OSV VN 1) | đã số hóa (đợt OSV VN 2) | đã số hóa (đợt OSV VN 2) |
| 2022 | chưa | chưa | chưa | chưa |
| 2019 | chưa | chưa | chưa | chưa |
| 2018 | chưa | chưa | chưa | chưa |
| 2017 | chưa | chưa | chưa | chưa |
| 2016 | chưa | chưa | chưa | chưa |
| 2015 | chưa | chưa | chưa | chưa |
| 2014 | chưa | chưa | chưa | chưa |

## Đợt OSV VN 1 (đã làm)

Mở mục /de-thi/olympic-sinh-vien-viet-nam/ và /en/de-thi/olympic-sinh-vien-viet-nam/ (thêm vào public_paths), tạo _data/osv_vn.yml, bật mục "Olympic Toán Sinh viên toàn quốc (Việt Nam)" trong _data/smo_sections.yml.

| Đề | Số bài | Hình SVG |
|---|---|---|
| OSV 2023, Đại số Bảng A | 5 | không có hình |
| OSV 2023, Đại số Bảng B | 5 | không có hình |

Ghi chú đối chiếu (lỗi in trong kỷ yếu, đã sửa trên trang):

- Đại số A, Bài 1(b): kỷ yếu ghi điều kiện thuộc hạt nhân là a_1740 = a_1742 = ... = a_2023 = 0 (thiếu a_1741), và ghi "một cơ sở của Ker(f)", "dim Ker(f)" thay cho Ker(g). Đã sửa thành a_1740 = a_1741 = ... và Ker(g).
- Đại số A, Bài 2(b): kỷ yếu ghi a_1 = a_1 a_11 − a_2 a_21, nhưng từ phương trình thứ nhất phải là a_1 = a_1 a_11 + a_2 a_21; bước lấy trị tuyệt đối sau đó vẫn đúng. Đã sửa dấu. Chỗ max{|a_1|, |a_2| > 0 thiếu dấu ngoặc, đã viết lại max{|a_1|, |a_2|}.
- Đại số B, Bài 1(a): kỷ yếu viết f(x) = −(x + 2a + 1) det(...), nhưng cộng hàng 2 và hàng 3 vào hàng 1 cho hệ số +(x + 2a + 1); dấu trừ nằm ở định thức con, bằng −(x^2 − (2a+1)x + a^2 + a + 1). Kết quả cuối −(x + 4045)(x^2 − 4045x + 4090507) đúng (đã kiểm tra bằng sympy). Đã viết lại bước trung gian cho đúng dấu.
- Đề Đại số Bảng B trong kỷ yếu khớp với OSV23_DaisoB.pdf.

## Đợt OSV VN 2 (đã làm)

| Đề | Số bài | Hình SVG |
|---|---|---|
| OSV 2023, Giải tích Bảng A | 5 | hình dòng sông của Bài 3 (có trong bản gốc) |
| OSV 2023, Giải tích Bảng B | 5 | hình dòng sông của Bài 3 và hình đồ thị f, f′ của Bài 5 (có trong bản gốc) |

Hình lời giải của Bài 4 (đa thức P và hàm f, hàm g hình tam giác) không vẽ lại.

Ghi chú đối chiếu (đã sửa trên trang):

- Giải tích B, Bài 5: đề trong kỷ yếu đánh số các ý là (b), (c), (c). Đáp án chính thức DapAn2023-GT.pdf và hướng dẫn giải đánh số (a), (b), (c); đã dùng (a), (b), (c).
- Giải tích A, Bài 4(b): kỷ yếu và đáp án ghi “kết quả của ý (b) vẫn đúng”, phải là “ý (a)”.
- Giải tích B, Bài 4(b): kỷ yếu ghi “các hàm trong lời giải ý (b)”, phải là “ý (a)”.
- Giải tích A, Bài 5(c): bước cuối ghi f′(c)/f(c) = f′(c)/f(c) ≥ M, chưa nói vì sao suy ra f(c)^2 ≤ f′(c). Đã viết rõ: vì −1/2 < x_0 − 1/2 < 0 nên f′(c)/f(c) > M, và vì f(c) ≤ M nên f′(c)/f(c) ≥ f(c).

**Đề thi chính thức bậc đại học của Kỷ yếu 2023 đã hoàn thành** (Đại số A, B, Giải tích A, B). Tiếp theo: đề thi chính thức bậc đại học của Kỷ yếu 2022, để phủ đề chính thức của cả 8 năm trước; các bài đề xuất trong kỷ yếu để sau.
