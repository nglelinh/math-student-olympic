# Danh mục Olympic Toán sinh viên Việt Nam (nội bộ)

Khảo sát ngày 19/12/2026. Thư mục docs/ không được đưa lên site. PDF chỉ dùng để đọc và đối chiếu, không lưu vào kho và không đăng lên site.

## Nguồn

Thư mục Google Drive "OLP_Toán_Tổng hợp" do chủ kho cung cấp ngày 19/12/2026. Phần dùng cho mục này là 8 cuốn kỷ yếu:

| Năm | Tệp | Ghi chú |
|---|---|---|
| 2023 | Ky-yeu-OSV-2023.pdf (145 trang, PDF LaTeX có lớp chữ) | Kỳ thi lần thứ 29, Huế, 2–8/4/2023. Đối chiếu thêm OSV23_DaisoB.pdf (đề Đại số Bảng B) và DapAn2023-GT.pdf (đáp án Giải tích) |
| 2022 | 2022_OSV_Ky_yeu.pdf (197 trang, PDF LaTeX có lớp chữ) | Kỳ thi lần thứ 28, năm 2022 |
| 2019 | OTSV2019_Ky_yeu.pdf (122 trang, PDF LaTeX có lớp chữ) | Kỳ thi lần thứ 27, Khánh Hòa, 1–7/4/2019 |
| 2018 | OTSV2018_Ky_yeu.pdf (160 trang, PDF LaTeX có lớp chữ) | Kỳ thi lần thứ 26, Quảng Bình, 9–15/4/2018 |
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
| 2019 | đã số hóa (đợt OSV VN 5) | đã số hóa (đợt OSV VN 5) | đã số hóa (đợt OSV VN 6) | đã số hóa (đợt OSV VN 6) |
| 2018 | đã số hóa (đợt OSV VN 7) | đã số hóa (đợt OSV VN 7) | đã số hóa (đợt OSV VN 8) | đã số hóa (đợt OSV VN 8) |
| 2017 | đã số hóa (đợt OSV VN 9) | đã số hóa (đợt OSV VN 9) | chưa | chưa |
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

## Đợt OSV VN 5 (đã làm)

| Đề | Số bài | Hình SVG |
|---|---|---|
| OSV 2019, Đại số Bảng A | 5 | không có hình; bảng thời gian công đoạn của Bài 2 dựng bằng bảng HTML |
| OSV 2019, Đại số Bảng B | 5 | không có hình; bảng thời gian công đoạn của Bài 2 dựng bằng bảng HTML |

Ghi chú đối chiếu (đã kiểm tra bằng ảnh trang PDF và sympy):

- Đại số A và B, Bài 4(b): kỷ yếu ghi tổng 10² + 9² + 7² + 4² = 264. Tổng đúng là 246; đếm vét cạn bằng máy cũng được 246. Đã sửa thành 246.
- Đại số B, Bài 5(a), Cách 1: khai triển định thức trong kỷ yếu ghi + a₂b₁c₃ − a₂b₃c₁, dấu của hai số hạng này bị đảo. Đã sửa thành − a₂b₁c₃ + a₂b₃c₁. Vì vậy danh sách ba tích bằng 1 và ba tích bằng 0 khi det A = 3 cũng được sửa lại. Khi det A = 3 thì mọi phần tử của A bằng 1, nhưng khi đó det A = 0, mâu thuẫn.
- Đại số A và B, Bài 4(a), Cách 1: tổng ghi 1 + 4 + 9 + 16; đã viết đủ số hạng đầu là 0 + 1 + 4 + 9 + 16 = 30.
- Đại số A và B, Bài 3(b): kỷ yếu có thêm Cách b3 với các chỉ số không khớp bài toán (B′₀, …, B′₉, f₁, …, f₁₀, giả sử k ≤ 8). Cách này không được đưa vào trang; hai cách còn lại đã đủ để giải.
- Đại số A, Bài 1: det A = (a − b)²((a + b)² − 4) và kết luận về hạng đã kiểm tra bằng sympy. Bài 2: nghiệm x₁ = … = x₅ = 4 đã kiểm tra lại. Đại số B, Bài 1: hạng bằng 2 đã kiểm tra lại.

Tiếp theo: Kỷ yếu 2019, Giải tích Bảng A và Bảng B.

**Đề thi chính thức bậc đại học của Kỷ yếu 2019 đã hoàn thành** (Đại số A, B, Giải tích A, B).

## Đợt OSV VN 6 (đã làm)

| Đề | Số bài | Hình SVG |
|---|---|---|
| OSV 2019, Giải tích Bảng A | 5 | không có hình |
| OSV 2019, Giải tích Bảng B | 5 | không có hình |

Ghi chú đối chiếu (đã kiểm tra bằng ảnh trang PDF và sympy):

- Giải tích Bảng A và B, Bài 1: đạo hàm của hàm lặp f(x) = ln(1 + x) − 2x/(2 + x) bằng x²/((1 + x)(2 + x)²), giới hạn của dãy bằng 0; đã kiểm tra lại.
- Giải tích Bảng B, Bài 2: công thức f'(x) in trong kỷ yếu đúng. Với dãy x_n = 1/(2πn) thì f'(x_n) → 0, với dãy y_n = 1/(π/2 + 2πn) thì f'(y_n) → 1, nên f' không liên tục tại 0; đã kiểm tra lại bằng sympy.
- Giải tích Bảng A và B, Bài 4(b): với f(x) = x(1 − x) thì hai tích phân bằng 1/6 và 1/4, khớp với kỷ yếu.
- Giải tích Bảng A và B, Bài 4, lời giải: câu "Từ (1) and (2)" có chữ tiếng Anh "and"; đã viết thành "và".
- Giải tích Bảng A, Bài 2, Cách 1: dòng ước lượng trong kỷ yếu thiếu dấu giá trị tuyệt đối ở vế trái (ghi g(x) − g(y)). Trang viết đủ |g(x) − g(y)| và gộp câu hoán đổi x, y ngay sau đó.
- Giải tích Bảng A và B, Bài 5(2), Cách 1: kỷ yếu chỉ nêu tích phân suy rộng phân kỳ. Trang thêm một câu: vì f ≥ 0 nên f(x) + ∫f cũng dần về +∞.
- Hai ví dụ của Bài 5(2) đều giảm, x f(x) → 0 và tích phân phân kỳ; đã kiểm tra lại.

Tiếp theo: Kỷ yếu OSV 2018, Đại số Bảng A và Bảng B.

## Đợt OSV VN 7 (đã làm)

| Đề | Số bài | Hình SVG |
|---|---|---|
| OSV 2018, Đại số Bảng A | 5 | 2 (một hình bổ sung cho Bài 5(a), bản VI và bản EN) |
| OSV 2018, Đại số Bảng B | 5 | dùng lại 2 hình trên |

Ghi chú đối chiếu (đã kiểm tra bằng ảnh trang PDF và sympy):

- Đại số Bảng B, Bài 3(b), Cách 1: kỷ yếu viết (A + A² + A³) = (E + A + A²)Ax = 0, thiếu x ở vế trái; đã viết lại (A + A² + A³)x = (E + A + A²)Ax = 0. Cùng chỗ đó, kỷ yếu ghi E + A + A² = (E − A)⁻¹. Vì A⁴ = 0 nên (E − A)⁻¹ = E + A + A² + A³. Trang chỉ giữ điều cần dùng là E + A + A² khả nghịch, và giải thích vì A + A² lũy linh.
- Đại số Bảng A và B, Bài 2(a): trong lời giải có chỗ ghi Aⁿ và 1/4ⁿ thay cho Aᵏ và 1/4ᵏ, và lưu ý ghi "quy nạp theo n". Đã đổi về k cho thống nhất. P⁻¹ và công thức xₖ, yₖ đúng, đã kiểm tra lại.
- Đại số Bảng A và B, Bài 2(b): đề hỏi dân số đô thị có vượt quá 80% hay không, tức yₖ > 4xₖ, nhưng lời giải chỉ xét trường hợp bằng nhau yₖ = 4xₖ. Trang thêm lập luận từ công thức ở ý (a): khi x = y thì yₖ − 4xₖ = −(4·4ᵏ + 5)x/(3·4ᵏ) < 0, nên không bao giờ vượt quá.
- Đại số Bảng A và B, Bài 4(c): dòng |t||x| = |tx| =< A|x| có dấu thừa; đã viết ≤. Câu "B|x| − |x| = y > 0" được viết rõ là véc tơ không âm và khác véc tơ không. Phần kết luận (vì sao giá trị riêng có mô đun lớn nhất là số thực dương) được viết thêm một đoạn ngắn.
- Đại số Bảng A, Bài 1; Bảng B, Bài 1 và Bài 3(a): các ma trận lũy thừa, hạng, định thức |A₄| = a⁴ − 14a² và |A₂₀₁₈| = a²⁰¹⁸ − 2 737 280 785 a²⁰¹⁶ đã kiểm tra bằng sympy và đúng.
- Bài 5(a) của cả hai bảng: 5 cách nối, đúng bằng số phân hoạch không cắt nhau của 6 điểm. Hình vẽ năm cách này không có trong kỷ yếu, được thêm làm hình bổ sung.

Tiếp theo: Kỷ yếu OSV 2018, Giải tích Bảng A và Bảng B.

**Đề thi chính thức bậc đại học của Kỷ yếu 2018 đã hoàn thành** (Đại số A, B, Giải tích A, B).

## Đợt OSV VN 8 (đã làm)

| Đề | Số bài | Hình SVG |
|---|---|---|
| OSV 2018, Giải tích Bảng A | 5 | 2 (hình Bài 4 vẽ lại từ hình trong kỷ yếu, bản VI và bản EN) |
| OSV 2018, Giải tích Bảng B | 5 | dùng lại 2 hình trên |

Ghi chú đối chiếu (đã kiểm tra bằng ảnh trang PDF và sympy):

- Giải tích Bảng A và B, Bài 5: trong kỷ yếu, ví dụ g(x) = arctan x có giới hạn bằng 1 được đặt ngay sau ý 1 mà không ghi là ý 2; hai ví dụ tiếp theo, arctan(x² + x) và 1 − e^(−x), được ghi là "Cách 1" và "Cách 2" nhưng đều cho giới hạn bằng +∞, nên là ví dụ cho ý 3. Trang xếp lại: arctan x là ví dụ của ý 2, hai hàm còn lại là hai cách của ý 3. Các giới hạn đã kiểm tra bằng sympy.
- Giải tích Bảng A, Bài 3, Cách 2 và Cách 3: hai dòng này trong kỷ yếu ghi kèm tên sinh viên và trường. Trang không đưa các tên này vào.
- Giải tích Bảng A, Bài 3, Cách 3: kết luận trong kỷ yếu viết max |∫f|; đề bài yêu cầu max ∫f. Hai đại lượng này liên hệ vì max ∫f ≤ max |∫f|, nên kết luận vẫn đúng. Trang giữ cách trình bày của kỷ yếu.
- Giải tích Bảng B, Bài 2: f'(x) = 2x sin(1/x) − cos(1/x) đúng. Với x_n = 1/(2nπ) thì g(x_n) = −2nπ → −∞, với y_n = 1/((2n+1)π) thì g(y_n) = (2n+1)π → +∞; đã kiểm tra lại.
- Giải tích Bảng A và B, Bài 1: đẳng thức ở ý 2 và giới hạn bằng 1 ở ý 3 đã kiểm tra lại. Bài 4: tan θ = 3x/(1 + 4x²), lớn nhất khi OA = 1/2 km và OB = 2 km; đã kiểm tra lại.
- Hình Bài 4 trong kỷ yếu là ảnh; đã vẽ lại bằng SVG theo đúng bố cục.

Tiếp theo: Kỷ yếu OSV 2017, Đại số Bảng A và Bảng B.

## Đợt OSV VN 9 (đã làm)

| Đề | Số bài | Hình SVG |
|---|---|---|
| OSV 2017, Đại số Bảng A | 4 | 4 (sơ đồ giao thông Bài 2 và vườn cây Bài 3, vẽ lại từ hình trong kỷ yếu, mỗi hình có bản VI và bản EN) |
| OSV 2017, Đại số Bảng B | 4 | dùng lại 2 hình vườn cây (VI và EN) |

Ghi chú đối chiếu (đã kiểm tra bằng ảnh trang PDF và sympy):

- Đại số Bảng A và B, Bài 3(c): kỷ yếu kết luận \(2\binom{19}{4} + \binom{17}{5} = 13940\). Ở trường hợp hai cây đánh dấu không bị chặt, 5 chỉ số nằm trong \(\{1, \ldots, 28\}\) và phép đổi biến trừ 0, 2, 4, 6, 8 cho cận trên \(28 - 8 = 20\), nên số bộ là \(\binom{20}{5} = 15504\). Đáp số đúng là \(7752 + 15504 = 23256\), khớp với đếm vét cạn. Ở trường hợp thứ nhất, điều kiện in \(c - a > 2\); phép đổi biến dùng các hiệu liên tiếp nên điều kiện đúng là \(c - b > 2\). Trang ghi đáp số đã sửa kèm ghi chú.
- Đại số Bảng A, Bài 4, Cách 2, trường hợp 3: kỷ yếu viết "tồn tại \(c < x_2\) để \(P(x) = 0\)"; trang viết "tồn tại nghiệm \(c \leqslant x_1\)" và ghi chú.
- Đại số Bảng B, Bài 4, Cách 2: hệ thức in \((1 - r/n)R(x) = (x - b)R'(x)\); từ \(nP = (x - b)P'\) hệ thức đúng là \((n - r)R = (x - b)R'\). Kết luận \(r = n\) không đổi. Trang dùng hệ thức đúng và ghi chú.
- Đại số Bảng B, Bài 4, Cách 3: trong tổng (\(**\)), mẫu số in \(x - \alpha_k\), đúng là \(x - \alpha_i\); dòng giới hạn in "= 0 = m2", ý đúng là giới hạn bằng \(m_2\). Trang đã sửa và ghi chú.
- Bài 1 (A và B), Bài 2 Bảng A, Bài 2 Bảng B: các kết quả \(x_n = 2^{n+1} - 1\), lưu lượng xe và các trường hợp theo \(m\) đã kiểm tra lại bằng sympy, đúng.

Tiếp theo: Kỷ yếu OSV 2017, Giải tích Bảng A và Bảng B.
