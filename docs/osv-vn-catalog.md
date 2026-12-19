# Danh mục Olympic Toán sinh viên Việt Nam (nội bộ)

Khảo sát ngày 19/12/2026. Thư mục docs/ không được đưa lên site. PDF chỉ dùng để đọc và đối chiếu, không lưu vào kho và không đăng lên site.

## Nguồn

Thư mục Google Drive "OLP_Toán_Tổng hợp" do chủ kho cung cấp ngày 19/12/2026. Phần dùng cho mục này là 8 cuốn kỷ yếu:

| Năm | Tệp | Ghi chú |
|---|---|---|
| 2023 | Ky-yeu-OSV-2023.pdf (145 trang, PDF LaTeX có lớp chữ) | Kỳ thi lần thứ 29, Huế, 2–8/4/2023. Đối chiếu thêm OSV23_DaisoB.pdf (đề Đại số Bảng B) và DapAn2023-GT.pdf (đáp án Giải tích) |
| 2022 | 2022_OSV_Ky_yeu.pdf (197 trang, PDF LaTeX có lớp chữ) | Kỳ thi lần thứ 28, năm 2022 |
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
| 2022 | đã số hóa (đợt OSV VN 3) | đã số hóa (đợt OSV VN 3) | đã số hóa (đợt OSV VN 4) | đã số hóa (đợt OSV VN 4) |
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

## Đợt OSV VN 3 (đã làm)

| Đề | Số bài | Hình SVG |
|---|---|---|
| OSV 2022, Đại số Bảng A | 5 | không có hình; bảng tỉ lệ thành tố của Bài 2 dựng bằng bảng HTML |
| OSV 2022, Đại số Bảng B | 5 | không có hình; bảng tỉ lệ thành tố của Bài 2 dựng bằng bảng HTML |

Ghi chú đối chiếu (đã kiểm tra bằng ảnh trang PDF và sympy):

- Đại số A và B, Bài 4(b): từ (a + d)c = 0, kỷ yếu suy ra ngay c = 0 mà chưa giải thích. Đã thêm bước: từ (a + d)b = 1 suy ra a + d ≠ 0, do đó c = 0.
- Đại số A, Bài 1(a): định thức ghi bằng ký hiệu |D_n| trong kỷ yếu; trên trang dùng det D_n. Kết quả 2n! khi n lẻ, 0 khi n chẵn đã kiểm tra lại.
- Đại số B, Bài 1: det A = −2abc và ma trận nghịch đảo đã kiểm tra bằng sympy. Bài 3: Q đã kiểm tra thỏa mãn Q⁻¹AQ. Bài 5(b): chỉ có một cách điền, khớp với kỷ yếu.

Tiếp theo: Kỷ yếu 2022, Giải tích Bảng A và Bảng B.

## Đợt OSV VN 4 (đã làm)

| Đề | Số bài | Hình SVG |
|---|---|---|
| OSV 2022, Giải tích Bảng A | 5 | hình thang và giá đỡ của Bài 4 (đề và lời giải, có trong bản gốc); đồ thị phản ví dụ của Bài 3(c) và đồ thị hàm làm dấu đẳng thức xảy ra ở Bài 5(c) (có trong phần hướng dẫn giải của bản gốc) |
| OSV 2022, Giải tích Bảng B | 5 | hình thang và giá đỡ của Bài 4 (đề và lời giải, có trong bản gốc) |

Ghi chú đối chiếu (đã kiểm tra bằng ảnh trang PDF và sympy):

- Giải tích A và B, Bài 2(b): kỷ yếu ghi 0 ≤ |f(x)/x| ≤ x với x ≠ 0. Với x < 0, vế phải âm còn vế trái không âm, nên bất đẳng thức này sai. Đã sửa thành 0 ≤ |f(x)/x| ≤ |x|.
- Giải tích A, Bài 1(c): kỷ yếu dừng ở bất đẳng thức suy ra từ (n + 1)S − 1 ≥ S và ghi “Đây là điều vô lý”, chưa nói vì sao. Đã thêm câu giải thích: vế trái nhỏ hơn hẳn vế phải vì mỗi số hạng của vế trái nhỏ hơn số hạng tương ứng của vế phải. Cũng đã ghi rõ vì sao S là số nguyên dương.
- Giải tích A, Bài 2(c): ở chỗ x ≠ kπ, kỷ yếu chứng minh f không liên tục nhưng không nói rằng điều đó kéo theo không khả vi. Đã thêm câu này, và thêm câu kết luận: f khả vi đúng tại các điểm kπ.
- Giải tích A, Bài 3(c): đã thêm câu kết luận từ f′(x_n) = 0 và f′(y_n) = 27/512: giới hạn của f′ khi x dần ra +∞ không tồn tại. Giá trị h′(1/4) = 27/512 và h″(1/2) = −3/8 đã kiểm tra bằng sympy.
- Giải tích A và B, Bài 4: đã kiểm tra bằng sympy công thức của f′(x), điểm x_0 và hai công thức chiều dài ngắn nhất. Đã ghi rõ x_0 ≤ p/2 hay x_0 > p/2 trong từng trường hợp.

**Đề thi chính thức bậc đại học của Kỷ yếu 2022 đã hoàn thành** (Đại số A, B, Giải tích A, B). Tiếp theo: Kỷ yếu OSV 2019, Đại số Bảng A và Bảng B.
