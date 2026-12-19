# Danh mục Sách tuyển tập bài toán (nội bộ)

Khảo sát ngày 19/12/2026. Thư mục `docs/` không được đưa lên site. PDF chỉ dùng để đọc và đối chiếu, không lưu vào kho và không đăng lên site.

## Nguồn đã kiểm tra

1. **Э. А. Янович (2009)**, *Задачи студенческих математических олимпиад*, СПбГПУ, 96 trang — <https://www.yanovich.spb.ru/templates/papers/book.pdf> (tải được, bản gốc soạn bằng LaTeX).
   - Phần 1: Olympic Toán sinh viên SPbPU 2004–2008 (5 đề, trang 6–37, kèm lời giải và danh sách sinh viên đoạt giải).
   - Phần 2: Olympic Toán sinh viên các trường đại học kỹ thuật Saint Petersburg 2004–2008 (5 đề, trang 38–71, kèm lời giải).
   - Phần 3: Các công thức và định lý đặc biệt (Giới hạn, Bất đẳng thức, Chuỗi, Các công thức khác, trang 72–84).
   - Phần 4: Bài tập tự luyện (trang 85–94).
2. **И. С. Григорьева (2011)**, *Казанские студенческие олимпиады по математике. Сборник задач*, КФУ (Kazan), 48 trang — <https://kpfu.ru/staff_files/F1556774232/Stud..olimpiady.pdf> (tải được; đề 11 năm 1999, 2001–2010, kèm đáp số/gợi ý và lời giải chi tiết).

## Đợt 1 (đã làm)

| Phần | Số bài | Hình SVG | Đường dẫn |
|---|---|---|---|
| SPbPU 2004 (Mục 1.1) | 10 | không có hình | `/tuyen-tap/spbpu-yanovich/spbpu-2004/` |
| SPbPU 2005 (Mục 1.2) | 6 | không có hình | `/tuyen-tap/spbpu-yanovich/spbpu-2005/` |
| SPbPU 2006 (Mục 1.3) | 10 | không có hình | `/tuyen-tap/spbpu-yanovich/spbpu-2006/` |

Mỗi đề có bản tiếng Việt và bản tiếng Anh. Tạo trang mục lục `/tuyen-tap/spbpu-yanovich/`, `/en/tuyen-tap/spbpu-yanovich/` và `/en/tuyen-tap/`, cùng tệp dữ liệu `_data/spbpu_yanovich.yml`. Các trang mục lục được thêm vào `mezon_login.public_paths` trong `_config.yml`.

Ghi chú đối chiếu:

- Ở **SPbPU 2004, bài 7**: bản PDF gốc bị mất ký hiệu hằng số chặn trên sau dấu `<` (`x_n < , \forall n \in N`, do gõ chữ `С` Cyrillic trong chế độ toán học LaTeX); bản số hóa khôi phục thành `x_n < C` khớp với lời giải ("dãy $x_n$ bị chặn trên và tăng").
- Ở **SPbPU 2004, bài 9**: ký hiệu vết ma trận trong bản Nga là $\operatorname{Sp}$; bản tiếng Việt và tiếng Anh dùng ký hiệu chuẩn quốc tế $\operatorname{tr}$ (kèm chú thích).
- Ở **SPbPU 2005, bài 4**: bản gốc ký hiệu định thức là $\|AB - \lambda E\|$; bản số hóa dùng $\det(AB - \lambda I)$ cho nhất quán với ký hiệu hiện đại.
- Ở **SPbPU 2005, bài 6**: bản gốc in nhầm cận dưới tích phân đầu là `o` thay vì `0`; đã chuẩn hóa thành `0`.

## Đợt 2 (đã làm)

| Phần | Số bài | Hình SVG | Đường dẫn |
|---|---|---|---|
| SPbPU 2007 (Mục 1.4) | 6 | không có hình | `/tuyen-tap/spbpu-yanovich/spbpu-2007/` |
| SPbPU 2008 (Mục 1.5) | 11 | không có hình | `/tuyen-tap/spbpu-yanovich/spbpu-2008/` |

Hoàn tất toàn bộ Phần 1 sách Yanovich (5 đề 2004–2008, 43 bài kèm lời giải, song ngữ Việt–Anh).

Ghi chú đối chiếu:

- Ở **SPbPU 2007, bài 3**: bản PDF gốc in thiếu chữ `c` trong `Пусть n - неотрицательная последовательность` và thiếu `C` ở cuối `rac{1}{p^n} \ln c_n \le \ln`; bản số hóa khôi phục đầy đủ thành dãy `\{c_n\}` không âm và `\ln C`.
- Ở **SPbPU 2007, bài 4**: bản gốc gọi phần tử đường chéo là `n` và coi đó là biến của đa thức bậc `n`; bản số hóa giữ nguyên phát biểu và thêm ghi chú biến tạm `t` để tránh nhầm lẫn.

## Đợt 3 (đã làm)

| Phần | Số bài | Hình SVG | Đường dẫn |
|---|---|---|---|
| Liên trường KT 2004 (Mục 2.1) | 12 | không có hình | `/tuyen-tap/spbpu-yanovich/spbpu-tech-2004/` |
| Liên trường KT 2005 (Mục 2.2) | 12 | 1 (`spbpu-tech-2005-p4-circles.svg`) | `/tuyen-tap/spbpu-yanovich/spbpu-tech-2005/` |

Tổng lũy kế đến hết Đợt 3: 7 đề (67 bài kèm lời giải, song ngữ Việt–Anh) và 1 hình vector SVG.

Ghi chú đối chiếu:

- Ở **Liên trường KT 2005, bài 5** (`∫₀¹ φ(ax) da = n φ(x)`): đổi biến `t = ax` thu được `∫₀ˣ φ(t) dt = n x φ(x)`, lấy đạo hàm hai vế cho `n x φ'(x) = (1 - n) φ(x)`, nên nghiệm đúng (với `n > 0`) là `φ(x) = C |x|^{(1-n)/n}`. Bản PDF gốc bị in nhầm thành `C exp((1-n)/(2n) x^2)` (giải nhầm phương trình `n φ' = (1-n) x φ`); bản số hóa tiếng Việt và tiếng Anh đã hiệu đính lời giải đúng và kèm chú thích.

## Đợt 4 (đã làm)

| Phần | Số bài | Hình SVG | Đường dẫn |
|---|---|---|---|
| Liên trường KT 2006 (Mục 2.3) | 12 | không có hình | `/tuyen-tap/spbpu-yanovich/spbpu-tech-2006/` |
| Liên trường KT 2007 (Mục 2.4) | 12 | không có hình | `/tuyen-tap/spbpu-yanovich/spbpu-tech-2007/` |

Tổng lũy kế đến hết Đợt 4: 9 đề (91 bài kèm lời giải, song ngữ Việt–Anh) và 1 hình vector SVG.

Ghi chú đối chiếu:

- Ở **Liên trường KT 2006, bài 5**: công thức hoành độ/tung độ giao điểm thứ hai `y₁` trong bản PDF gốc thiếu hệ số `2` ở `p²/y₀` (đúng là `y₁ = -2p²/y₀ - y₀`), nhưng đáp số cuối `(p/2, ±p)` chính xác; bản số hóa chứng minh ngắn gọn bằng AM–GM.
- Ở **Liên trường KT 2006, bài 10**: bản PDF gốc đổi biến nhầm `x + y = ±2√(a²+b²)` thành `z/a + t/b = ±2√(a²+b²)` nên bị hoán đổi `a, b` trong kết quả; phép đúng là `az + bt = ±2√(a²+b²)`, cho `x = 2a²/√(a²+b²), y = 2b²/√(a²+b²)`. Đã hiệu đính trong cả bản VI và EN.
- Ở **Liên trường KT 2007, bài 2**: đề in trên trang 57 là `e^{x²}(5x + 1)` trong khi lời giải trang 59 dùng `e^{x²}(5x + 4)` (ra `x = 3, -1/2`); bản số hóa giải đúng theo đề bài gốc (`x₁ = 0, x₂ = 5/2`) và kèm chú thích.

## Đợt 5 (đã làm)

| Phần | Số bài | Hình SVG | Đường dẫn |
|---|---|---|---|
| Liên trường KT 2008 (Mục 2.5) | 12 | 1 (`spbpu-tech-2008-p5-ode-graphs.svg`) | `/tuyen-tap/spbpu-yanovich/spbpu-tech-2008/` |

Hoàn tất **100% Phần 1 và Phần 2** sách Yanovich: 10 đề (103 bài kèm lời giải, song ngữ Việt–Anh) và 2 hình vector SVG.

Ghi chú đối chiếu:

- Ở **Liên trường KT 2008, bài 12**: bản PDF gốc ghi công thức chuẩn Frobenius `||A||² = Σ|a_ij|²` nhưng lại khẳng định `||A|| = ||B|| = ||A+B|| = 1` (điều này chỉ đúng với chuẩn toán tử/phổ khi ma trận khác không). Bản số hóa chứng minh trực tiếp bằng `X*QX = ||QX||² ∈ [0, 1]` nên chặt chẽ cho mọi hạng ma trận, kể cả `A = 0` hoặc `B = 0`.

## Đợt 6 (đã làm)

| Phần | Nội dung | Hình SVG | Đường dẫn |
|---|---|---|---|
| Phần 3 (tr. 72–84) | 37 công thức & định lý (Giới hạn, Bất đẳng thức, Chuỗi, Khác) | không có hình | `/tuyen-tap/spbpu-yanovich/spbpu-formulas/` |

Tổng lũy kế đến hết Đợt 6: 10 đề (103 bài kèm lời giải) + Phần 3 (cẩm nang 37 công thức & định lý), song ngữ Việt–Anh, 2 hình vector SVG.

## Đợt 7 (đã làm)

| Phần | Nội dung | Hình SVG | Đường dẫn |
|---|---|---|---|
| Phần 4 (tr. 85–94) | 22 bài tự luyện + 40 bài Olympic Internet toàn Nga 2009 (62 bài, không kèm lời giải gốc) | không có hình | `/tuyen-tap/spbpu-yanovich/spbpu-self-study/` |

**Hoàn tất 100% tuyển tập E. A. Yanovich (SPbPU, 2009):** 10 đề có lời giải (103 bài), Phần 3 (37 công thức & định lý), Phần 4 (62 bài tự luyện & Olympic Internet 2009) — tổng cộng **165 bài toán + 37 công thức/định lý**, song ngữ Việt–Anh, 2 hình vector SVG.

## Tuyển tập KFU Kazan — Đợt 8 (đã làm, hoàn tất 100%)

| Năm | Số bài | Đường dẫn |
|---|---|---|
| KFU 1999 | 7 | `/tuyen-tap/kfu-grigoryeva/kfu-1999/` |
| KFU 2001 | 7 | `/tuyen-tap/kfu-grigoryeva/kfu-2001/` |
| KFU 2002 | 8 | `/tuyen-tap/kfu-grigoryeva/kfu-2002/` |
| KFU 2003 | 8 | `/tuyen-tap/kfu-grigoryeva/kfu-2003/` |
| KFU 2004 | 9 | `/tuyen-tap/kfu-grigoryeva/kfu-2004/` |
| KFU 2005 | 7 | `/tuyen-tap/kfu-grigoryeva/kfu-2005/` |
| KFU 2006 | 7 (đánh số 1–6, 8) | `/tuyen-tap/kfu-grigoryeva/kfu-2006/` |
| KFU 2007 | 8 | `/tuyen-tap/kfu-grigoryeva/kfu-2007/` |
| KFU 2008 | 9 | `/tuyen-tap/kfu-grigoryeva/kfu-2008/` |
| KFU 2009 | 9 | `/tuyen-tap/kfu-grigoryeva/kfu-2009/` |
| KFU 2010 | 10 | `/tuyen-tap/kfu-grigoryeva/kfu-2010/` |

**Tổng tuyển tập KFU Kazan (Grigoryeva, 2011):** **11 đề, 89 bài toán kèm lời giải**, song ngữ Việt–Anh.

Ghi chú đối chiếu & hiệu đính nổi bật:

- **1999, bài 5:** OCR làm rơi dấu căn (`+ x` → `+ √x`); nghiệm đúng `f(x) = 1.6x² + 2.4x + √x`.
- **2001, bài 2:** phần đáp số gốc ghi nhầm `0`; lời giải đầy đủ và định lý kẹp cho giới hạn đúng là **`1`**.
- **2002, bài 7:** bổ sung đầy đủ trường hợp đặc biệt `b - a = 1`.
- **2003, bài 1 & 8(a):** sửa lỗi in `a_{n-1}x^n` → `a_{n-1}x`; sửa lập luận ngược dấu bất đẳng thức trong lời giải 8(a).
- **2004, bài 2(b):** bản PDF gốc làm rơi căn (`(1+i)/2` → `(1+i)/√2`). **Bài 9** thiếu cả gợi ý và lời giải gốc — đã bổ sung chứng minh bằng vết giao hoán tử.
- **2006:** sách gốc bỏ qua số 7 (đánh số 1–6, 8); giữ nguyên số hiệu và ghi chú ánh xạ sang nhãn `06-7` trong lời giải. **Bài 6** đảo thuật ngữ sinh học (Rh dương thay vì Rh âm là tính trạng lặn) — đã ghi chú.
- **2007, bài 6:** đề gốc thiếu dấu giá trị tuyệt đối trong chuẩn `||A|| = Σ|a_ij|`.
- **2008, bài 8:** sửa hai lỗi dấu trong lời giải gốc (`DF = -a + y(c + a)` và `x + y - 2xy ≤ x + y`).
- **2009, bài 3:** phần đáp số gốc ghi nhầm `2π`; lời giải đầy đủ và kiểm tra số cho kết quả đúng là **`π`**.
- **2010, bài 6:** phần đáp số gốc hoán đổi `|b| ≥ |a|` và `|b| ≤ |a|`; **bài 9:** kiểm tra ảnh PDF trang 13 xác nhận `f(m/n) = m/n³` (OCR đọc nhầm `m³/n`).

## Đề xuất đợt tiếp theo

- Đợt 2: SPbPU 2007 và 2008 (hoàn thành Phần 1 sách Yanovich).
- Cả hai tuyển tập SPbPU (Yanovich, 2009) và KFU Kazan (Grigoryeva, 2011) đã hoàn tất 100%. Có thể tiếp tục với IMC hoặc *Сборник задач по высшей математике* (V. A. Sadovnichiy).
- Đợt 4: Tuyển tập KFU Kazan (Grigoryeva, 2011 — 11 năm 1999, 2001–2010).
