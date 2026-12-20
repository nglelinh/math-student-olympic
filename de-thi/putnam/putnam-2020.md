---
layout: page
title: "Kỳ thi Putnam lần thứ 81 (2020) — A1 đến B6"
lang: vi
permalink: /de-thi/putnam/putnam-2020/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2020</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; Lần thứ 81 (20/02/2021) &middot; 12 bài (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Kỳ thi Putnam lần thứ 81 (diễn ra thứ Bảy, 20/02/2021 do ảnh hưởng đại dịch) gồm 12 bài chia thành 2 buổi thi: buổi sáng (A1–A6) và buổi chiều (B1–B6). Nguồn đề bài: Hiệp hội Toán học Hoa Kỳ (MAA); lời giải tham khảo đầy đủ xem tại [Putnam Archive của Kiran Kedlaya](https://kskedlaya.org/putnam-archive/).

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài A1.** Có bao nhiêu số nguyên dương $$N$$ thỏa mãn đồng thời:
(i) $$N$$ chia hết cho $$2020$$;
(ii) $$N$$ có tối đa $$2020$$ chữ số trong hệ thập phân;
(iii) các chữ số thập phân của $$N$$ gồm một dãy liên tiếp các chữ số $$1$$ theo sau bởi một dãy liên tiếp các chữ số $$0$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài A2.** Cho số nguyên không âm $$k$$. Tính tổng
$$\sum_{j=0}^k 2^{k-j} \binom{k+j}{j}.$$
</div>

<div class="textbook-statement" markdown="1">
**Bài A3.** Đặt $$a_0 = \pi/2$$ và $$a_n = \sin(a_{n-1})$$ với $$n \geq 1$$. Hỏi chuỗi $$\sum_{n=1}^\infty a_n^2$$ hội tụ hay phân kỳ?
</div>

<div class="textbook-statement" markdown="1">
**Bài A4.** Xét dải ngang gồm $$N+2$$ ô vuông, hai ô đầu và cuối tô đen, $$N$$ ô giữa tô trắng. Mỗi bước chọn ngẫu nhiên đều một ô trắng, chọn ngẫu nhiên một trong hai ô kề nó (xác suất $$1/2$$ mỗi bên) rồi tô đen ô kề đó (nếu chưa đen). Lặp lại cho tới khi mọi ô trắng còn lại chỉ kề với ô đen. Gọi $$w(N)$$ là kỳ vọng số ô trắng còn lại. Tìm $$\lim_{N \to \infty} \frac{w(N)}{N}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài A5.** Gọi $$a_n$$ là số tập con $$S$$ các số nguyên dương sao cho $$\sum_{k \in S} F_k = n$$, với $$F_1 = 1, F_2 = 1, F_{k+2} = F_{k+1} + F_k$$. Tìm số nguyên $$n$$ lớn nhất sao cho $$a_n = 2020$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài A6.** Với số nguyên dương $$N$$, đặt
$$f_N(x) = \sum_{n=0}^N \frac{N + 1/2 - n}{(N+1)(2n+1)} \sin((2n+1)x).$$
Tìm hằng số $$M$$ nhỏ nhất sao cho $$f_N(x) \leq M$$ với mọi $$N$$ và mọi $$x \in \mathbb{R}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài B1.** Với số nguyên dương $$n$$, gọi $$d(n)$$ là tổng các chữ số nhị phân của $$n$$. Tính
$$S = \sum_{k=1}^{2020} (-1)^{d(k)} k^3 \pmod{2020}.$$
</div>

<div class="textbook-statement" markdown="1">
**Bài B2.** Cho $$1 \leq k < n$$. Alice và Bob chơi trò chơi với $$k$$ quân chốt trên một hàng $$n$$ lỗ, ban đầu nằm ở $$k$$ lỗ trái nhất. Mỗi nước đi hợp lệ dịch chuyển một chốt sang một lỗ trống bất kỳ nằm bên phải nó. Hai người đi luân phiên, Alice đi trước; ai đến lượt không đi được sẽ thua. Tìm tất cả cặp $$(n, k)$$ để Alice có chiến lược thắng.
</div>

<div class="textbook-statement" markdown="1">
**Bài B3.** Cho $$x_0 = 1$$ và $$0 < \delta < 1$$. Với mỗi $$n \geq 0$$, chọn ngẫu nhiên đều $$x_{n+1} \in [0, x_n]$$. Gọi $$Z$$ là giá trị $$n$$ nhỏ nhất để $$x_n < \delta$$. Tìm kỳ vọng $$\mathbb{E}[Z]$$ theo $$\delta$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài B4.** Với $$n \geq 1$$, gọi $$V_n$$ là tập các bộ $$(2n+1)$$ số nguyên $$\mathbf{v} = (s_0, \dots, s_{2n})$$ sao cho $$s_0 = s_{2n} = 0$$ và $$\lvert s_j - s_{j-1} \rvert = 1$$ với mọi $$1 \leq j \leq 2n$$. Đặt $$q(\mathbf{v}) = 1 + \sum_{j=1}^{2n-1} 3^{s_j}$$, và gọi $$M(n)$$ là trung bình của $$\frac{1}{q(\mathbf{v})}$$ trên mọi $$\mathbf{v} \in V_n$$. Tính $$M(2020)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài B5.** Với $$j \in \{1, 2, 3, 4\}$$, cho các số phức $$z_j$$ thỏa mãn $$\lvert z_j \rvert = 1$$ và $$z_j \neq 1$$. Chứng minh rằng
$$3 - z_1 - z_2 - z_3 - z_4 + z_1 z_2 z_3 z_4 \neq 0.$$
</div>

<div class="textbook-statement" markdown="1">
**Bài B6.** Chứng minh rằng với mọi số nguyên dương $$n$$,
$$\sum_{k=1}^n (-1)^{\lfloor k(\sqrt{2} - 1) \rfloor} \geq 0.$$
</div>

## Lời giải và phác thảo chứng minh

### Bài A1

**Đáp số:** $$508536$$.

Mọi số thỏa (ii) và (iii) có dạng $$N = \frac{10^a - 10^b}{9}$$ với $$0 \leq b < a \leq 2020$$. Điều kiện $$2020 \mid N$$ (với $$2020 = 2^2 \cdot 5 \cdot 101$$) tương đương $$10^b(10^{a-b} - 1)$$ chia hết cho $$9, 20, 101$$. Do $$10 \equiv 1 \pmod 9$$ luôn thỏa, $$b \geq 2$$ đảm bảo chia hết cho $$20$$, và $$4 \mid (a - b)$$ đảm bảo chia hết cho $$101$$. Đếm các cặp $$(a, b)$$ thỏa mãn cho
$$\sum_{b=2}^{2019} \left\lfloor \frac{2020 - b}{4} \right\rfloor = 504 \cdot 1009 = 508536.$$

### Bài A2

**Đáp số:** $$4^k$$.

Gọi $$S_k$$ là tổng cần tính. Áp dụng đồng nhất thức Pascal $$\binom{k+j}{j} = \binom{k-1+j}{j} + \binom{k-1+j}{j-1}$$ và thu gọn cho hệ thức truy hồi $$S_k = 4S_{k-1}$$, kết hợp $$S_0 = 1$$ suy ra $$S_k = 4^k$$.

### Bài A3

**Đáp số:** Chuỗi phân kỳ.

Do $$a_1 = 1$$ và $$\sin x \geq x - x^3/6$$ trên $$[0, 1]$$, chứng minh quy nạp $$a_n \geq \frac{1}{\sqrt{n}}$$ với mọi $$n \geq 1$$. Do đó $$a_n^2 \geq \frac{1}{n}$$, so sánh với chuỗi điều hòa suy ra chuỗi phân kỳ.

### Bài A4

**Đáp số:** $$\frac{1}{e}$$.

Lập hệ thức truy hồi cho $$w(N)$$ theo ô trắng đầu tiên bị tô đen (và tính xác suất tách thành hai dải độc lập nhỏ hơn). Giải phương trình hàm sinh hoặc hệ thức tuyến tính thu được $$\lim_{N \to \infty} \frac{w(N)}{N} = e^{-1}$$.

### Bài A5

**Đáp số:** $$n = F_{4040} - 1$$.

Dựa vào hệ thức $$F_1 + \cdots + F_{m-2} = F_m - 1$$ và công thức truy hồi đếm số cách biểu diễn Zeckendorf mở rộng $$a_n$$, ta chứng minh $$a_{F_{2k}-1} = k$$ và không tồn tại $$n > F_{2k} - 1$$ có $$a_n \leq k$$. Thay $$k = 2020$$ thu được $$n = F_{4040} - 1$$.

### Bài A6

**Đáp số:** $$M = \frac{\pi}{4}$$.

Viết lại $$f_N(x) = \frac{1}{2}\sum_{n=0}^N \bigl(\frac{2}{2n+1} - \frac{1}{N+1}\bigr)\sin((2n+1)x)$$. Bằng cách lấy đạo hàm và đánh giá tổng lượng giác, giá trị cực đại tiến tới $$\frac{\pi}{4}$$ (tương ứng đỉnh của chuỗi Fourier sóng vuông) khi $$N \to \infty$$.

### Bài B1

**Đáp số:** $$1990 \pmod{2020}$$ (tức $$-30 \pmod{2020}$$).

Từ đồng nhất thức đa thức sinh
$$\prod_{j=0}^{10} (1 - x^{2^j}) = \sum_{k=0}^{2047} (-1)^{d(k)} x^k,$$
tác động toán tử $$\bigl(x\frac{d}{dx}\bigr)^3$$ rồi thế $$x = 1$$ cho $$\sum_{k=0}^{2047} (-1)^{d(k)} k^3 = 0$$. Tương tự $$\sum_{k=2016}^{2047} (-1)^{d(k)} k^3 = 0$$, nên phần còn lại chỉ gồm $$k = 2016, \dots, 2020$$:
$$S \equiv (-1)^6 \cdot 0 + \cdots \equiv -30 \equiv 1990 \pmod{2020}.$$

### Bài B2

**Đáp số:** Alice thắng khi và chỉ khi ít nhất một trong hai số $$n, k$$ là số lẻ.

Khi $$n, k$$ đều chẵn, Bob có chiến lược ghép cặp đối xứng giữ bất biến. Ngược lại, nếu $$n$$ hoặc $$k$$ lẻ, Alice đưa trạng thái về dạng $$(n', k')$$ cả hai chẵn sau đúng một nước đi (chẳng hạn dịch chốt cuối cùng sang lỗ phải nhất).

### Bài B3

**Đáp số:** $$\mathbb{E}[Z] = 1 - \ln \delta$$.

Đặt $$f(\delta) = \mathbb{E}[Z]$$. Tách điều kiện theo $$x_1 = c \in [0, 1]$$:
$$f(\delta) = \delta + \int_\delta^1 \bigl(1 + f(\delta/c)\bigr)\,dc = 1 + \delta \int_\delta^1 \frac{f(u)}{u^2}\,du.$$
Lấy đạo hàm theo $$\delta$$ thu được phương trình vi phân $$f'(\delta) = -1/\delta$$, kết hợp $$f(1) = 1$$ suy ra $$f(\delta) = 1 - \ln\delta$$.

### Bài B4

**Đáp số:** $$\frac{1}{4040}$$.

Tổng quát hóa với $$a > 0$$ bất kỳ: $$q(\mathbf{v}) = 1 + \sum_{j=1}^{2n-1} a^{s_j}$$. Nhóm các đường đi $$\mathbf{v} \in V_n$$ thành các lớp tương đương gồm $$2n$$ phép dịch vòng quanh (cyclic shifts) và cộng $$\frac{1}{q(\mathbf{v})}$$ trong mỗi lớp ta được đúng $$1$$. Do đó $$M(n) = \frac{1}{2n}$$, nên $$M(2020) = \frac{1}{4040}$$.

### Bài B5

Đưa bài toán về kiểm tra bất đẳng thức $$\lvert 3 - z_1 - z_2 - z_3 \rvert^2 - \lvert 1 - z_1 z_2 z_3 \rvert^2 > 0$$ khi $$z_1, z_2, z_3 \neq 1$$ có môđun $$1$$ (từ giả thiết suy ra $$\lvert 3 - z_1 - z_2 - z_3 - z_4 \rvert = 1$$). Khai triển lượng giác theo $$\alpha, \beta, \gamma$$ cho thấy biểu thức luôn dương khi cả ba góc đều không là bội của $$2\pi$$.

### Bài B6

Dãy dấu $$(-1)^{\lfloor k(\sqrt{2}-1)\rfloor}$$ chia thành các khối xen kẽ các số $$+1$$ và $$-1$$ với độ dài luân phiên $$3, 2, 3, 2, \dots$$ (từ khai triển liên phân số của $$\sqrt{2}$$ / từ Sturmian). Kiểm tra quy nạp tổng tiền tố trên từng cụm chứng minh tổng luôn không âm với mọi $$n \geq 1$$.

</article>
