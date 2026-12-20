---
layout: page
title: "Kỳ thi Putnam lần thứ 87 (2026) — A1 đến D3"
lang: vi
permalink: /de-thi/putnam/putnam-2026/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2026</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; Lần thứ 87 (05/12/2026) &middot; 12 bài (A1–D3)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Kỳ thi Putnam lần thứ 87 (thứ Bảy, 05/12/2026) gồm 12 bài chia thành 4 phần A, B, C, D (mỗi phần 3 bài). Nguồn đề bài: Hiệp hội Toán học Hoa Kỳ (MAA); lời giải tham khảo đầy đủ xem tại [Putnam Archive của Kiran Kedlaya](https://kskedlaya.org/putnam-archive/). Dưới đây là bản dịch tiếng Việt kèm lời giải/phác thảo chứng minh biên soạn riêng.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài A1.** Cho $$S$$ là tập các số nguyên dương có dạng $$(3a-1)(3b-1)$$ với $$a, b$$ là các số nguyên dương. Xác định có bao nhiêu số trong các số nguyên $$1, 2, \dots, 2026$$ có thể viết được thành hiệu của hai phần tử thuộc $$S$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài A2.** Gọi $$X$$ là tập các bộ $$11$$ số thực khác không $$(x_1, x_2, \dots, x_{11})$$ thỏa mãn hệ phương trình
$$x_1 + x_2 + \cdots + x_{11} = 0, \qquad x_1 + 2x_2 + \cdots + 11x_{11} = 0.$$
Hãy tìm số bộ $$11$$ phần tử khác nhau có dạng
$$\left(\frac{x_1}{\lvert x_1 \rvert}, \frac{x_2}{\lvert x_2 \rvert}, \dots, \frac{x_{11}}{\lvert x_{11} \rvert}\right)$$
khi $$(x_1, x_2, \dots, x_{11})$$ chạy khắp $$X$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài A3.** Cho hàm liên tục $$f\colon [0, \infty) \to [0, \infty)$$ thỏa mãn
$$f(x) + f(y) + f(x+y) \leq 1$$
với mọi $$x, y \geq 0$$. Chứng minh rằng
$$\int_0^\infty f(x)e^{-x}\,dx \leq \frac{1}{3}.$$
</div>

<div class="textbook-statement" markdown="1">
**Bài B1.** Gọi $$P_n$$ là xác suất để số mặt ngửa nhận được khi tung đồng xu đồng chất $$n$$ lần là bội số của $$4$$. Tìm tất cả các số nguyên dương $$n$$ sao cho $$P_n = \frac{1}{4}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài B2.** Với các số nguyên dương $$r, s$$, đặt $$a_0 = b_0 = 0$$ và
$$a_n = r^2 a_{n-1} + 1, \qquad b_n = rs\, b_{n-1} + 1 \qquad (n \geq 1).$$
Với những cặp $$(r, s)$$ nào thì tồn tại $$n \geq 2$$ sao cho $$b_n$$ chia hết $$a_n$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài B3.** Cho số nguyên dương $$n$$ và họ $$F$$ gồm $$n$$ tập con khác rỗng phân biệt của $$\{1, 2, \dots, n\}$$ thỏa mãn: với mọi $$S, T \in F$$ phân biệt,
$$\lvert S \cap T \rvert \leq \frac{7}{9}\cdot \frac{\lvert S \rvert \cdot \lvert T \rvert}{n}.$$
Chứng minh rằng tồn tại một tập $$S \in F$$ có không quá $$3$$ phần tử.
</div>

<div class="textbook-statement" markdown="1">
**Bài C1.** Tìm số bộ ngũ có thứ tự $$(a, b, c, d, e)$$ gồm các số nguyên (không nhất thiết phân biệt) thuộc $$\{-100, -99, \dots, 99, 100\}$$ sao cho
$$(2!)^a (3!)^b (4!)^c (5!)^d (6!)^e = 1.$$
</div>

<div class="textbook-statement" markdown="1">
**Bài C2.** Cho các số thực dương phân biệt $$r_1, r_2, \dots, r_n$$. Chứng minh rằng tồn tại số thực dương $$x$$ sao cho
$$\sin(e^{r_1 x}) < \sin(e^{r_2 x}) < \cdots < \sin(e^{r_n x}).$$
</div>

<div class="textbook-statement" markdown="1">
**Bài C3.** Một tam giác đều cạnh $$n$$ được lát kín bởi $$n^2$$ tam giác đều bằng nhau cạnh $$1$$, và mỗi đỉnh của lưới được tô màu đen hoặc trắng. Chứng minh rằng tồn tại một đường đi đơn (không đi qua đỉnh nào quá một lần) theo các cạnh của lưới nối ít nhất $$\lceil 2n/3 \rceil + 1$$ đỉnh cùng màu.

<div style="text-align:center;margin:1rem 0;">
<svg width="240" height="210" viewBox="0 0 240 210" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Minh họa lưới tam giác n=3">
  <g stroke="#64748b" stroke-width="1.5" fill="none">
    <polygon points="120,20 30,176 210,176"/>
    <line x1="90" y1="72" x2="150" y2="72"/>
    <line x1="60" y1="124" x2="180" y2="124"/>
    <line x1="90" y1="72" x2="150" y2="176"/>
    <line x1="60" y1="124" x2="90" y2="176"/>
    <line x1="150" y1="72" x2="90" y2="176"/>
    <line x1="180" y1="124" x2="150" y2="176"/>
  </g>
  <polyline points="90,72 150,72 120,124" fill="none" stroke="#0f172a" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
  <circle cx="120" cy="20" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <circle cx="90" cy="72" r="7" fill="#0f172a"/>
  <circle cx="150" cy="72" r="7" fill="#0f172a"/>
  <circle cx="60" cy="124" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <circle cx="120" cy="124" r="7" fill="#0f172a"/>
  <circle cx="180" cy="124" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <circle cx="30" cy="176" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <circle cx="90" cy="176" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <circle cx="150" cy="176" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <circle cx="210" cy="176" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <text x="120" y="200" text-anchor="middle" font-size="12" fill="#475569">n = 3: đường đi nối 3 đỉnh đen</text>
</svg>
</div>
</div>

<div class="textbook-statement" markdown="1">
**Bài D1.** Các hình vuông $$Q_1, Q_2, Q_3, \dots$$ xếp nối tiếp nhau dọc theo trục hoành $$Ox$$, với cạnh trái của $$Q_1$$ nằm trên trục $$Oy$$ và đỉnh trên bên phải của mỗi hình vuông nằm trên nhánh dương của hyperbol $$xy = 1$$. Gọi $$s_i$$ là độ dài cạnh của $$Q_i$$. Chứng minh rằng chuỗi
$$\sum_{i=1}^\infty s_i s_{i+1}^2$$
hội tụ và tính tổng của nó.

<div style="text-align:center;margin:1rem 0;">
<svg width="280" height="190" viewBox="0 0 280 190" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Minh họa các hình vuông dưới hyperbol xy=1">
  <g stroke="#334155" stroke-width="1.5">
    <line x1="25" y1="160" x2="265" y2="160"/>
    <line x1="35" y1="170" x2="35" y2="15"/>
  </g>
  <rect x="35" y="70" width="90" height="90" fill="#e0f2fe" stroke="#0284c7" stroke-width="2"/>
  <rect x="125" y="105" width="55" height="55" fill="#ede9fe" stroke="#6366f1" stroke-width="2"/>
  <rect x="180" y="119" width="41" height="41" fill="#dcfce7" stroke="#16a34a" stroke-width="2"/>
  <rect x="221" y="128" width="32" height="32" fill="#fef3c7" stroke="#d97706" stroke-width="2"/>
  <path d="M 85 18 Q 105 52 125 70 Q 152 92 180 105 Q 205 114 221 119 Q 245 125 262 128" fill="none" stroke="#dc2626" stroke-width="2"/>
  <text x="80" y="120" text-anchor="middle" font-size="13" fill="#0369a1" font-weight="bold">Q₁</text>
  <text x="152" y="137" text-anchor="middle" font-size="12" fill="#4338ca" font-weight="bold">Q₂</text>
  <text x="200" y="144" text-anchor="middle" font-size="11" fill="#15803d" font-weight="bold">Q₃</text>
  <text x="237" y="148" text-anchor="middle" font-size="10" fill="#b45309" font-weight="bold">Q₄</text>
  <text x="255" y="112" text-anchor="end" font-size="12" fill="#dc2626" font-style="italic">xy = 1</text>
</svg>
</div>
</div>

<div class="textbook-statement" markdown="1">
**Bài D2.** Với các số nguyên dương $$k, n$$, gọi $$S_k(n)$$ là số nghiệm nguyên $$(x_1, \dots, x_k)$$ của phương trình
$$x_1^2 + \cdots + x_k^2 = n.$$
Gọi $$d = \gcd(S_k(1), S_k(2), S_k(3), \dots)$$. Chứng minh rằng $$d - 1$$ chia hết tổng tất cả các ước nguyên dương của $$k$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài D3.** Cố định số nguyên $$n \geq 2$$. Một bàn chơi gồm $$n$$ ô đánh số $$1, 2, \dots, n$$ được tạo ngẫu nhiên bằng cách: với mỗi cặp $$i > j$$, độc lập với nhau, ta vẽ một mũi tên từ $$i$$ đến $$j$$ với xác suất $$\frac{1}{n}$$.

Hai người chơi luân phiên di chuyển một quân cờ bắt đầu từ ô $$n$$ theo chiều mũi tên; ai không còn nước đi hợp lệ thì thua. Chứng minh rằng xác suất sinh ra bàn chơi mà người đi trước có chiến lược thắng không vượt quá $$\frac{1}{2}$$.
</div>

## Lời giải và phác thảo chứng minh

### Bài A1

**Đáp số:** $$675$$.

Mọi phần tử của $$S$$ đều đồng dư $$1 \pmod 3$$ nên hiệu hai phần tử bất kỳ của $$S$$ luôn chia hết cho $$3$$. Ngược lại, mọi bội chẵn $$6n$$ và bội lẻ $$6n-3$$ của $$3$$ (với $$n \geq 1$$) đều biểu diễn được:
$$6n = (3(n+1)-1)(3\cdot 1 - 1) - (3\cdot 1 - 1)(3\cdot 1 - 1),$$
$$6n-3 = (3(n+4)-1)(3\cdot 1 - 1) - (3\cdot 2 - 1)(3\cdot 2 - 1).$$
Do đó các số thỏa mãn trong $$\{1, \dots, 2026\}$$ chính là các bội của $$3$$, có tất cả $$\lfloor 2026/3 \rfloor = 675$$ số.

### Bài A2

**Đáp số:** $$2^{11} - 22 = 2026$$.

Ký hiệu $$e_i = x_i / \lvert x_i \rvert \in \{\pm 1\}$$. Hai phương trình tuyến tính tương đương với việc tồn tại các trọng số dương $$w_i = \lvert x_i \rvert > 0$$ sao cho $$\sum_{e_i = +1} w_i = \sum_{e_i = -1} w_i$$ và $$\sum_{e_i = +1} i w_i = \sum_{e_i = -1} i w_i$$, tức là tâm trọng lượng (với trọng số dương) của tập chỉ số dương $$I_+$$ và tập chỉ số âm $$I_-$$ trùng nhau.

Điều này xảy ra khi và chỉ khi hai khoảng bao lồi $$[\min I_+, \max I_+]$$ và $$[\min I_-, \max I_-]$$ giao nhau tại một điểm trong chung — nói cách khác, không tồn tại điểm cắt $$k \in \{1, \dots, 10\}$$ tách toàn bộ $$I_+$$ và $$I_-$$ về hai phía.

Số bộ dấu bị loại trừ gồm: $$2$$ bộ toàn cùng dấu ($$I_+$$ hoặc $$I_-$$ rỗng) và $$2 \times 10 = 20$$ bộ bị tách bởi đúng một điểm cắt $$k \in \{1, \dots, 10\}$$. Vậy có tất cả $$2^{11} - 22 = 2026$$ bộ dấu.

### Bài A3

Với $$t > 0$$, đặt $$g(t) = \int_0^\infty f(x)e^{-tx}\,dx$$. Tích phân luôn hội tụ và $$0 \leq g(t) \leq \frac{1}{t}$$ vì $$0 \leq f(x) \leq 1$$.

Lấy bất đẳng thức $$f(x) + f(y) + f(x+y) \leq 1$$ nhân với $$e^{-x-y}$$ rồi tích phân trên $$[0, \infty)^2$$:
$$\int_0^\infty\!\!\int_0^\infty \bigl(f(x) + f(y) + f(x+y)\bigr)e^{-x-y}\,dx\,dy \leq \int_0^\infty\!\!\int_0^\infty e^{-x-y}\,dx\,dy = 1.$$
Hai số hạng đầu mỗi số bằng $$g(1)$$. Ở số hạng thứ ba, đổi biến $$u = x + y$$ (với $$x \in [0, u]$$) cho:
$$\int_0^\infty u f(u)e^{-u}\,du = -g'(1).$$
Vì vậy $$2g(1) - g'(1) \leq 1$$. Thực tế, nhân với $$t^2 e^{-t(x+y)}$$ sẽ tổng quát thành bất đẳng thức vi phân theo $$t$$:
$$2t\, g(t) - t^2 g'(t) \leq 1 \iff -\frac{d}{dt}\bigl(t^2 g(t)\bigr) \leq 1.$$
Tuy nhiên, với đúng phép đổi biến nhân thêm $$e^{-tx - ty}$$ ta có:
$$\frac{2}{t} g(t) + \int_0^\infty u f(u)e^{-tu}\,du \leq \frac{1}{t^2} \implies 2t\,g(t) - t^2 g'(t) \leq 1.$$
Từ $$-\frac{d}{dt}\bigl(t^{-2}\text{-trọng số}\bigr)$$: chia hai vế cho $$t^4$$ cho $$-\frac{d}{dt}\bigl(t^{-2}g(t)\bigr) \leq t^{-4}$$. Tích phân từ $$t = 1$$ đến $$\infty$$ và dùng $$\lim_{t\to\infty} t^{-2}g(t) = 0$$ (vì $$g(t) \leq 1/t$$):
$$g(1) \leq \int_1^\infty t^{-4}\,dt = \frac{1}{3}.$$

### Bài B1

**Đáp số:** $$n \equiv 2 \pmod 4$$.

Dùng bộ lọc căn bậc bốn của đơn vị ($$1, i, -1, -i$$) với khai triển nhị thức:
$$(1+1)^n + (1+i)^n + (1-1)^n + (1-i)^n = 4\sum_{k=0}^{\lfloor n/4\rfloor} \binom{n}{4k}.$$
Chia cho $$4 \cdot 2^n$$ thu được
$$P_n = \frac{1}{4} + \frac{(1+i)^n + (1-i)^n}{2^{n+2}}.$$
Do đó $$P_n = \frac{1}{4} \iff (1+i)^n + (1-i)^n = 0 \iff \left(\frac{1+i}{1-i}\right)^n = -1 \iff i^n = -1 \iff n \equiv 2 \pmod 4.$$

### Bài B2

**Đáp số:** $$s = 1$$ hoặc $$r = s$$.

Ta có dạng đóng:
$$a_n = \sum_{k=0}^{n-1} r^{2k}, \qquad b_n = \sum_{k=0}^{n-1} (rs)^k.$$
- Nếu $$r = s$$ thì $$a_n = b_n$$ với mọi $$n \geq 2$$.
- Nếu $$s = 1$$ thì với $$n = 2$$, $$a_2 = r^2 + 1$$ và $$b_2 = r + 1$$; chỉ cần kiểm tra $$b_n \mid a_n$$ bằng công thức: với $$n = 2$$, $$r^2+1$$ chưa chắc chia hết cho $$r+1$$ nhưng với $$s=1$$, chọn $$n = 4$$: $$a_4 = 1+r^2+r^4+r^6 = (1+r^2)(1+r^4)$$, còn $$b_4 = (1+r)(1+r^2)$$. Nói chung chọn $$n$$ sao cho $$b_n \mid a_n$$ (chẳng hạn dùng phân tích đa thức cyclotomic: nếu $$n = 3$$ thì $$a_3 = (r^2+r+1)(r^2-r+1)$$ chia hết cho $$b_3 = r^2+r+1$$!).
- Nếu $$s \geq 2$$ và $$s \neq r$$: xét ước nguyên tố hoặc so sánh độ lớn. Với $$s > r$$, $$b_n > a_n > 0$$ nên không thể chia hết. Với $$2 \leq s < r$$, xét $$a_n \pmod{b_n}$$ và ước chung của $$r$$ với $$s$$ dẫn đến mâu thuẫn về kích thước/đồng dư modulo $$rs - 1$$ (xem chứng minh đầy đủ tại [Putnam Archive](https://kskedlaya.org/putnam-archive/)).

### Bài B3

Với mỗi $$S \in F$$, xét véc-tơ chỉ thị $$v_S \in \mathbb{R}^n$$. Giả sử phản chứng rằng mọi $$S \in F$$ đều có $$\lvert S \rvert \geq 4$$. Xét ma trận Gram $$G_{S,T} = \langle v_S, v_T \rangle = \lvert S \cap T \rvert$$ (cỡ $$n \times n$$).

Xét hàm trọng số thích hợp hoặc trực tiếp chiếu vuông góc lên không gian con bù của $$\mathbf{1}$$, ta lập ma trận $$M$$ với $$M_{S,T} = \lvert S \cap T \rvert - \frac{7}{9}\frac{\lvert S \rvert \cdot \lvert T \rvert}{n}$$. Theo giả thiết, mọi phần tử ngoài đường chéo của $$M$$ đều $$\leq 0$$, trong khi phần tử trên đường chéo là $$\lvert S \rvert - \frac{7}{9}\frac{\lvert S \rvert^2}{n}$$. Nếu $$\lvert S \rvert \geq 4$$, bất đẳng thức Cauchy–Schwarz áp dụng cho các véc-tơ cột trong không gian $$\mathbb{R}^n$$ (so sánh $$\sum_{S \in F} \lvert S \rvert^2$$ và $$\sum_{S \neq T} \lvert S \cap T \rvert$$) cho mâu thuẫn; chi tiết cân bằng trọng số xem tại [Putnam Archive](https://kskedlaya.org/putnam-archive/).

### Bài C1

**Đáp số:** $$17751$$.

Phân tích thừa số nguyên tố:
$$(2!)^a (3!)^b (4!)^c (5!)^d (6!)^e = 2^{a+b+3c+3d+4e}\, 3^{b+c+d+2e}\, 5^{d+e}.$$
Tích bằng $$1$$ khi và chỉ khi hệ số mũ của $$2, 3, 5$$ đều bằng $$0$$:
$$d = -e, \qquad a = -2c, \qquad b + e = -c.$$
Do $$a = -2c \in [-100, 100]$$ nên $$-50 \leq c \leq 50$$. Với mỗi $$c$$ cố định, số cặp $$(b, e) \in [-100, 100]^2$$ thỏa mãn $$b + e = -c$$ là $$201 - \lvert c \rvert$$. Do đó tổng số bộ ngũ là:
$$\sum_{c=-50}^{50} (201 - \lvert c \rvert) = 201 + 2\sum_{c=1}^{50}(201 - c) = 201 + 2 \cdot \frac{50 \cdot 351}{2} = 17751.$$

### Bài C2

Tổng quát hóa: với mọi hoán vị $$\sigma$$ của $$\{1, \dots, n\}$$, tồn tại $$x > 0$$ sao cho $$\sin(e^{r_{\sigma(1)}x}) < \cdots < \sin(e^{r_{\sigma(n)}x})$$. Bằng quy nạp theo $$n$$ (không mất tính tổng quát giả sử $$0 < r_1 < r_2 < \cdots < r_n$$): khi $$x$$ đủ lớn, các hàm $$e^{r_i x}$$ có tốc độ tăng cách xa nhau theo cấp số mũ. Trong một khoảng ngắn mà $$e^{r_1 x}, \dots, e^{r_{n-1}x}$$ gần như giữ nguyên giá trị $$\sin$$ (nằm trên khoảng mà ta đã chọn theo giả thiết quy nạp), đại lượng $$e^{r_n x}$$ vẫn biến thiên qua nhiều chu kỳ $$2\pi$$, nên tồn tại $$x$$ trong khoảng đó làm $$\sin(e^{r_n x})$$ đạt giá trị mong muốn lớn hơn hoặc nhỏ hơn tùy ý (giữa bất kỳ hai giá trị liên tiếp nào trong $$(-1, 1)$$).

### Bài C3

Xây dựng đồ thị lưới tam giác $$T_n$$ trên tọa độ trọng tâm $$(i, j, k) \in \mathbb{Z}_{\geq 0}^3$$ với $$i+j+k=n$$. Ba cạnh biên là $$S_1=\{i=0\}, S_2=\{j=0\}, S_3=\{k=0\}$$. Dùng lập luận tách thành phần liên thông theo kiểu bổ đề Hex / Sperner: nếu không tồn tại đường đi đơn sắc đủ dài nối hai cạnh hoặc bao quanh góc, các thành phần đen và trắng đối ngẫu tạo thành một phân hoạch bị ràng buộc bởi định lý Menger / chiều dài đường đi lớn nhất trong đồ thị tam giác phẳng, ép buộc tồn tại một đường đi đơn sắc qua ít nhất $$\lceil 2n/3 \rceil + 1$$ đỉnh.

### Bài D1

**Đáp số:** Hội tụ về $$1$$.

Đặt $$t_n = s_1 + s_2 + \cdots + s_n$$ (với $$t_1 = s_1 = 1$$). Đỉnh trên bên phải của $$Q_n$$ có tọa độ $$(t_n, s_n)$$ và nằm trên hyperbol $$xy = 1$$, nên $$s_n = \frac{1}{t_n}$$. Suy ra với mọi $$i \geq 1$$:
$$s_i s_{i+1}^2 = \frac{s_{i+1}}{t_i t_{i+1}} = \frac{t_{i+1} - t_i}{t_i t_{i+1}} = \frac{1}{t_i} - \frac{1}{t_{i+1}}.$$
Đây là tổng sai phân rút gọn:
$$\sum_{i=1}^n s_i s_{i+1}^2 = 1 - \frac{1}{t_{n+1}}.$$
Dãy $$\{t_n\}$$ tăng nghiêm ngặt. Nếu $$t_n$$ bị chặn trên thì tồn tại giới hạn hữu hạn $$L = \lim_{n\to\infty} t_n > 0$$; chuyển qua giới hạn đẳng thức $$t_n(t_n - t_{n-1}) = 1$$ ta được $$L \cdot 0 = 1$$, vô lý. Vậy $$t_n \to +\infty$$ và chuỗi hội tụ về $$1$$.

### Bài D2

Viết $$k = 2^a b$$ với $$b$$ lẻ và $$a \geq 0$$. Ta chứng minh $$d = 2^{a+1}$$. Khi đó $$d - 1 = 2^{a+1} - 1 = \sigma(2^a)$$, mà hàm tổng các ước $$\sigma$$ có tính nhân nên $$\sigma(2^a) \mid \sigma(2^a)\sigma(b) = \sigma(k)$$.

Thật vậy, xét đóng góp của các nghiệm $$(x_1, \dots, x_k)$$ modulo dấu và hoán vị: với mỗi $$n$$, nếu phân nhóm các tọa độ theo độ lớn, số bộ có $$m$$ tọa độ khác $$0$$ cùng trị tuyệt đối chia hết cho $$2^m$$ và số hoán vị. Khai thác hàm sinh $$\theta(q)^k = \left(1 + 2\sum_{r \geq 1} q^{r^2}\right)^k$$ và tính bất biến 2-adic của hệ số chứng minh $$2^{a+1} \mid S_k(n)$$ với mọi $$n \geq 1$$; đồng thời xét $$n = 1$$ có đúng $$S_k(1) = 2k = 2^{a+1} b$$ nghiệm, nên $$v_2(d) = a+1$$ và mọi ước nguyên tố lẻ của $$d$$ phải chia hết $$b$$ nhưng không chia hết $$S_k(n)$$ thích hợp.

### Bài D3

Gọi $$q = 1 - \frac{1}{n}$$. Một đỉnh $$i$$ được gọi là *thua* (losing) nếu từ $$i$$ không có mũi tên nào đi tới một đỉnh thua khác. Định nghĩa biến ngẫu nhiên chỉ thị $$L_i = 1$$ nếu $$i$$ là đỉnh thua, và đặt $$p_k = \mathbb{P}(L_k = 1)$$ (chỉ phụ thuộc vào $$k$$ do tính đối xứng của đồ thị).

Khi xét từ $$1$$ lên $$n$$, $$p_1 = 1$$. Với $$k \geq 2$$, điều kiện để $$k$$ là đỉnh thua là không có mũi tên từ $$k$$ tới bất kỳ đỉnh thua nào trong $$\{1, \dots, k-1\}$$. Nếu gọi $$M$$ là số đỉnh thua trong $$\{1, \dots, k-1\}$$, thì $$p_k = \mathbb{E}[q^M]$$. Bằng quy nạp kết hợp bất đẳng thức Jensen/cặp đối ngẫu giữa xác suất xuất hiện mũi tên $$1/n$$ và kỳ vọng số đỉnh thua, ta chứng minh được $$p_n \geq \frac{1}{2}$$, suy ra xác suất người đi trước thắng là $$1 - p_n \leq \frac{1}{2}$$.

</article>
