---
layout: page
title: "Kỳ thi Putnam lần thứ 72 (2011) — A1 đến B6"
lang: vi
permalink: /de-thi/putnam/putnam-2011/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2011</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; Lần thứ 72 (03/12/2011) &middot; 12 bài (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Kỳ thi Putnam lần thứ 72 (thứ Bảy, 03/12/2011) gồm 12 bài chia thành 2 buổi thi: buổi sáng (A1–A6) và buổi chiều (B1–B6). Nguồn đề bài: Hiệp hội Toán học Hoa Kỳ (MAA); lời giải tham khảo đầy đủ xem tại [Putnam Archive của Kiran Kedlaya](https://kskedlaya.org/putnam-archive/).

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài A1.** Định nghĩa một *đường xoắn ốc tăng* trong mặt phẳng là dãy các điểm nguyên $$P_0 = (0, 0), P_1, \dots, P_n$$ ($$n \geq 2$$) thỏa mãn:
- các đoạn thẳng có hướng $$P_0 P_1, P_1 P_2, \dots, P_{n-1} P_n$$ lần lượt đi theo các hướng tọa độ Đông (cho $$P_0 P_1$$), Bắc, Tây, Nam, Đông, v.v.;
- độ dài của các đoạn thẳng này dương và tăng ngặt.

Hỏi có bao nhiêu điểm nguyên $$(x, y)$$ với $$0 \leq x \leq 2011$$, $$0 \leq y \leq 2011$$ *không thể* là điểm cuối $$P_n$$ của bất kỳ đường xoắn ốc tăng nào?
</div>

<div class="textbook-statement" markdown="1">
**Bài A2.** Cho $$a_1, a_2, \dots$$ và $$b_1, b_2, \dots$$ là hai dãy số thực dương thỏa mãn $$a_1 = b_1 = 1$$ và $$b_n = b_{n-1} a_n - 2$$ với $$n = 2, 3, \dots$$. Giả sử dãy $$(b_j)$$ bị chặn. Chứng minh rằng chuỗi
$$S = \sum_{n=1}^\infty \frac{1}{a_1 \cdots a_n}$$
hội tụ và tính giá trị của $$S$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài A3.** Tìm số thực $$c$$ và số dương $$L$$ sao cho
$$\lim_{r \to \infty} \frac{r^c \int_0^{\pi/2} x^r \sin x \, dx}{\int_0^{\pi/2} x^r \cos x \, dx} = L.$$
</div>

<div class="textbook-statement" markdown="1">
**Bài A4.** Với những số nguyên dương $$n$$ nào thì tồn tại một ma trận vuông cấp $$n$$ có các phần tử nguyên sao cho tích vô hướng của mỗi hàng với chính nó là số chẵn, còn tích vô hướng của hai hàng bất kỳ phân biệt là số lẻ?
</div>

<div class="textbook-statement" markdown="1">
**Bài A5.** Cho $$F: \mathbb{R}^2 \to \mathbb{R}$$ và $$g: \mathbb{R} \to \mathbb{R}$$ là các hàm khả vi liên tục cấp hai thỏa mãn:
- $$F(u, u) = 0$$ với mọi $$u \in \mathbb{R}$$;
- với mọi $$x \in \mathbb{R}$$, $$g(x) > 0$$ và $$x^2 g(x) \leq 1$$;
- với mọi $$(u, v) \in \mathbb{R}^2$$, vectơ $$\nabla F(u, v)$$ hoặc bằng $$\mathbf{0}$$ hoặc cùng phương với $$\langle g(u), -g(v) \rangle$$.

Chứng minh rằng tồn tại hằng số $$C$$ sao cho với mọi $$n \geq 2$$ và mọi $$x_1, \dots, x_{n+1} \in \mathbb{R}$$, ta có
$$\min_{i \neq j} \lvert F(x_i, x_j) \rvert \leq \frac{C}{n}.$$
</div>

<div class="textbook-statement" markdown="1">
**Bài A6.** Cho $$G$$ là một nhóm giao hoán có $$n$$ phần tử và $$\{g_1 = e, g_2, \dots, g_k\} \subsetneq G$$ là một tập sinh gồm $$k$$ phần tử phân biệt của $$G$$. Một con xúc xắc đặc biệt chọn ngẫu nhiên đồng xác suất một trong các phần tử $$g_1, \dots, g_k$$; tung xúc xắc $$m$$ lần và nhân các phần tử thu được để được phần tử $$g \in G$$. Chứng minh rằng tồn tại số thực $$b \in (0, 1)$$ sao cho
$$\lim_{m \to \infty} \frac{1}{b^{2m}} \sum_{x \in G} \left(\mathrm{Prob}(g = x) - \frac{1}{n}\right)^2$$
tồn tại, dương và hữu hạn.
</div>

<div class="textbook-statement" markdown="1">
**Bài B1.** Cho $$h, k$$ là các số nguyên dương. Chứng minh rằng với mọi $$\epsilon > 0$$, tồn tại các số nguyên dương $$m, n$$ sao cho
$$\epsilon < \lvert h\sqrt{m} - k\sqrt{n} \rvert < 2\epsilon.$$
</div>

<div class="textbook-statement" markdown="1">
**Bài B2.** Gọi $$S$$ là tập tất cả các bộ ba có thứ tự $$(p, q, r)$$ các số nguyên tố sao cho phương trình $$px^2 + qx + r = 0$$ có ít nhất một nghiệm hữu tỉ. Những số nguyên tố nào xuất hiện trong ít nhất $$7$$ bộ thuộc $$S$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài B3.** Cho $$f$$ và $$g$$ là hai hàm thực xác định trên một khoảng mở chứa $$0$$, với $$g(0) \neq 0$$ và $$g$$ liên tục tại $$0$$. Nếu cả $$fg$$ và $$f/g$$ đều khả vi tại $$0$$ thì $$f$$ có nhất thiết khả vi tại $$0$$ hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài B4.** Trong một giải đấu, $$2011$$ người chơi gặp nhau $$2011$$ ván, mỗi ván có đủ $$2011$$ người tham gia và kết thúc với mỗi người thắng hoặc thua. Kết quả được lưu trong hai ma trận $$2011 \times 2011$$ là $$T = (T_{hk})$$ và $$W = (W_{hk})$$, ban đầu $$T = W = 0$$. Sau mỗi ván, với mọi cặp $$(h, k)$$ (kể cả $$h = k$$), nếu $$h$$ và $$k$$ có cùng kết quả (cùng thắng hoặc cùng thua) thì $$T_{hk}$$ tăng thêm $$1$$; nếu $$h$$ thắng và $$k$$ thua thì $$W_{hk}$$ tăng thêm $$1$$ còn $$W_{kh}$$ giảm đi $$1$$. Chứng minh rằng khi giải kết thúc, $$\det(T + iW)$$ là một số nguyên không âm chia hết cho $$2^{2010}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài B5.** Cho dãy số thực $$a_1, a_2, \dots$$ thỏa mãn tồn tại hằng số $$A$$ sao cho với mọi $$n$$,
$$\int_{-\infty}^\infty \left(\sum_{i=1}^n \frac{1}{1 + (x - a_i)^2}\right)^2 dx \leq An.$$
Chứng minh rằng tồn tại hằng số $$B > 0$$ sao cho với mọi $$n$$,
$$\sum_{i, j = 1}^n \left(1 + (a_i - a_j)^2\right) \geq B n^3.$$
</div>

<div class="textbook-statement" markdown="1">
**Bài B6.** Cho $$p$$ là số nguyên tố lẻ. Chứng minh rằng có ít nhất $$\frac{p+1}{2}$$ giá trị $$n \in \{0, 1, 2, \dots, p-1\}$$ sao cho
$$\sum_{k=0}^{p-1} k!\, n^k$$
không chia hết cho $$p$$ (quy ước $$0^0 = 1$$).
</div>

## Lời giải & gợi ý

### Bài A1

**Đáp số:** $$10053$$.

Với $$n = 2$$, đường xoắn ốc đi Đông $$d_1$$ rồi Bắc $$d_2 > d_1$$ nên phủ hết các điểm $$0 < x < y$$. Xét thêm $$n = 5$$ và $$n = 6$$: điểm $$(x, y)$$ với $$x \geq 1, y \geq 2$$ hoặc $$x \geq y \geq 4$$ đều đạt được. Các điểm không đạt được trong $$[0, 2011]^2$$ gồm: $$(0, y)$$ ($$0 \leq y \leq 2011$$: $$2012$$ điểm), $$(x, 0)$$ và $$(x, 1)$$ ($$1 \leq x \leq 2011$$: $$4022$$ điểm), $$(x, 2)$$ ($$2 \leq x \leq 2011$$: $$2010$$ điểm), và $$(x, 3)$$ ($$3 \leq x \leq 2011$$: $$2009$$ điểm). Tổng cộng $$2012 + 4022 + 2010 + 2009 = 10053$$ điểm.

### Bài A2

**Đáp số:** $$S = \frac{3}{2}$$.

Từ $$a_n = \frac{b_n + 2}{b_{n-1}}$$ ($$n \geq 2$$), ta có $$\frac{1}{a_1 \cdots a_n} = \frac{b_1 b_2 \cdots b_{n-1}}{(b_2 + 2)\cdots(b_n + 2)} = \frac{3}{2}\left(\prod_{j=1}^{n-1} \frac{b_j}{b_j + 2} - \prod_{j=1}^n \frac{b_j}{b_j + 2}\right)$$ với $$b_1 = 1$$. Do đó tổng riêng phần rút gọn thành
$$S_m = \frac{3}{2}\left(1 - \prod_{j=1}^m \frac{b_j}{b_j + 2}\right).$$
Vì $$(b_j)$$ bị chặn trên bởi $$M > 0$$, nên $$0 < \frac{b_j}{b_j + 2} \leq \frac{M}{M + 2} < 1$$, suy ra tích tiến về $$0$$ và $$S = \frac{3}{2}$$.

### Bài A3

**Đáp số:** $$c = -1$$ và $$L = \frac{2}{\pi}$$.

Tích phân từng phần mẫu số cho $$\int_0^{\pi/2} x^r \cos x\,dx = \frac{(\pi/2)^r}{1} \cdot 0 + \frac{1}{r+1} \int_0^{\pi/2} x^{r+1} \sin x\,dx$$ — chính xác hơn, đặt $$I_r = \int_0^{\pi/2} x^r \sin x\,dx$$ và $$J_r = \int_0^{\pi/2} x^r \cos x\,dx$$. Tích phân từng phần:
$$J_r = \left.\frac{x^{r+1}}{r+1}\cos x\right\rvert_0^{\pi/2} + \frac{1}{r+1}\int_0^{\pi/2} x^{r+1}\sin x\,dx = \frac{I_{r+1}}{r+1}.$$
Suy ra tỉ số cần tìm bằng $$\frac{r^c (r+1) I_r}{I_{r+1}}$$. Vì khối lượng tích phân $$I_r$$ tập trung gần $$x = \pi/2$$, ta có $$\frac{I_{r+1}}{I_r} \to \frac{\pi}{2}$$, nên chọn $$c = -1$$ cho giới hạn $$L = \frac{2}{\pi}$$.

### Bài A4

**Đáp số:** Tất cả các số nguyên dương lẻ $$n$$.

Với $$n$$ lẻ, ma trận $$A = J - I$$ (với $$J$$ toàn số $$1$$) có tích vô hướng mỗi hàng với chính nó bằng $$n - 1$$ (chẵn), còn hai hàng khác nhau bằng $$n - 2$$ (lẻ). Ngược lại, nếu $$n$$ chẵn thì trên $$\mathbb{F}_2$$, ma trận $$M = A A^T \equiv J - I \pmod{2}$$ có $$\det(J - I) = (-1)^{n-1}(n - 1) \equiv 1 \pmod{2}$$ nên $$A$$ khả nghịch trên $$\mathbb{F}_2$$. Nhưng tổng các phần tử trên mỗi hàng của $$A$$ đều chẵn (vì $$v \cdot v \equiv \sum v_i \equiv 0 \pmod{2}$$), suy ra $$A \mathbf{1} \equiv \mathbf{0} \pmod{2}$$, mâu thuẫn với tính khả nghịch của $$A$$.

### Bài A5

Đặt $$G(x) = \int_0^x g(t)\,dt$$. Vì $$0 < g(x) \leq \min(M, x^{-2})$$ nên $$G$$ tăng ngặt và bị chặn trên toàn $$\mathbb{R}$$: $$\lvert G(x) \rvert \leq K$$. Điều kiện $$\nabla F(u, v) \parallel \langle g(u), -g(v) \rangle$$ tương đương $$\frac{\partial F}{\partial u} g(v) + \frac{\partial F}{\partial v} g(u) = 0$$, tức đạo hàm của $$F$$ theo đường mức $$G(u) - G(v) = \text{const}$$ bằng $$0$$. Do đó $$F(u, v) = H(G(u) - G(v))$$ với $$H(0) = 0$$ và $$H$$ Lipschitz trên $$[-2K, 2K]$$. Theo nguyên lý Dirichlet trên $$n + 1$$ điểm $$G(x_i) \in [-K, K]$$, tồn tại $$i \neq j$$ với $$\lvert G(x_i) - G(x_j) \rvert \leq \frac{2K}{n}$$, dẫn đến $$\lvert F(x_i, x_j) \rvert \leq \frac{C}{n}$$.

### Bài A6

Xét toán tử chuyển xác suất trên không gian hàm $$\mathbb{C}^G$$. Vì $$G$$ giao hoán, các đặc trưng $$\chi \in \widehat{G}$$ là hệ cơ sở trực chuẩn các vectơ riêng với giá trị riêng $$\lambda_\chi = \frac{1}{k}\sum_{j=1}^k \chi(g_j)$$. Theo công thức Plancherel,
$$\sum_{x \in G} \left(\mathrm{Prob}(g = x) - \frac{1}{n}\right)^2 = \frac{1}{n} \sum_{\chi \neq 1} \lvert \lambda_\chi \rvert^{2m}.$$
Vì $$g_1 = e$$ và $$\{g_1, \dots, g_k\}$$ sinh ra $$G$$, mọi $$\chi \neq 1$$ thỏa $$\lvert \lambda_\chi \rvert < 1$$ (và có ít nhất một $$\chi \neq 1$$ với $$\lambda_\chi \neq 0$$ vì tập sinh là tập con thực sự của $$G$$). Đặt $$b = \max_{\chi \neq 1} \lvert \lambda_\chi \rvert \in (0, 1)$$, giới hạn tồn tại, dương và hữu hạn.

### Bài B1

Chọn hai số nguyên dương $$a, b$$ sao cho $$\frac{3\epsilon}{hk} < \frac{b}{a} < \frac{4\epsilon}{hk}$$ và $$3a^2 > b$$ (chỉ cần chọn $$a$$ đủ lớn). Đặt $$m = k^2(a^2 + b)$$ và $$n = h^2 a^2$$. Khi đó
$$h\sqrt{m} - k\sqrt{n} = hk\left(\sqrt{a^2 + b} - a\right) = \frac{hkb}{\sqrt{a^2 + b} + a}.$$
Vì $$2a < \sqrt{a^2 + b} + a < 3a$$ (do $$b < 3a^2$$), ta có
$$\epsilon < \frac{hkb}{3a} < h\sqrt{m} - k\sqrt{n} < \frac{hkb}{2a} < 2\epsilon.$$

### Bài B2

**Đáp số:** Chỉ hai số nguyên tố $$2$$ và $$5$$.

Phương trình có nghiệm hữu tỉ khi và chỉ khi $$\Delta = q^2 - 4pr = s^2$$ với $$s$$ nguyên không âm, hay $$(q - s)(q + s) = 4pr$$. Phân tích các cách chia ước của $$4pr$$ cho thấy chỉ có hữu hạn họ nghiệm: $$p = 2, r = 5$$ hoặc hoán vị cho các bộ $$(2, 5, 2), (2, 5, 3), (3, 5, 2), (2, 7, 5), (5, 7, 2), (2, 11, 5), (5, 11, 2)$$ (nên $$2$$ và $$5$$ đều xuất hiện ít nhất $$7$$ lần). Với mọi số nguyên tố khác, phân tích trường hợp $$q - s \in \{2, 2p, 2r\}$$ cho thấy mỗi số nguyên tố khác chỉ xuất hiện tối đa $$6$$ lần trong $$S$$.

### Bài B3

**Đáp số:** Có.

Nếu $$f(0) = 0$$ thì viết $$f(x) = \frac{f(x)}{g(x)} \cdot g(x)$$. Vì $$(f/g)(0) = 0$$ và $$g$$ liên tục tại $$0$$,
$$\lim_{x \to 0} \frac{f(x) - f(0)}{x} = \lim_{x \to 0} \frac{(f/g)(x)}{x} \cdot g(x) = (f/g)'(0)\, g(0).$$
Nếu $$f(0) \neq 0$$ thì trên một lân cận đủ nhỏ của $$0$$, $$fg$$ và $$f/g$$ đều khả vi nên liên tục và cùng dấu với $$f(0)g(0)$$ và $$f(0)/g(0)$$, suy ra $$(fg)(f/g) = f^2$$ dương và khả vi tại $$0$$; lấy căn bậc hai (giữ nguyên dấu của $$f(0)$$) suy ra $$f$$ khả vi tại $$0$$.

### Bài B4

Với mỗi ván $$j$$ ($$1 \leq j \leq 2011$$) và người chơi $$k$$, đặt $$a_{jk} = 1$$ nếu người $$k$$ thắng và $$a_{jk} = i$$ nếu người $$k$$ thua. Xét ma trận $$A = (a_{jk})$$; phần tử $$(h, k)$$ của $$A^* A$$ bằng $$\sum_j \overline{a_{jh}} a_{jk}$$, trong đó mỗi ván hòa góp $$1$$ còn mỗi ván $$h$$ thắng $$k$$ thua góp $$i$$ (ngược lại góp $$-i$$). Do đó $$T + iW = A^* A$$, suy ra $$\det(T + iW) = \lvert \det A \rvert^2$$ là số nguyên không âm. Chia mỗi hàng của $$A$$ cho phần tử đầu (đều có môđun $$1$$) rồi trừ cột $$1$$ khỏi các cột $$2, \dots, 2011$$: mọi phần tử ở $$2010$$ cột sau đều là $$0$$ hoặc $$\pm(1 - i)$$, nên $$(1 - i)^{2010} \mid \det A$$, dẫn đến $$2^{2010} = \lvert 1 - i \rvert^{4020} \mid \lvert \det A \rvert^2 = \det(T + iW)$$.

### Bài B5

Khai triển bình phương trong tích phân:
$$\int_{-\infty}^\infty \frac{dx}{(1 + (x - a_i)^2)(1 + (x - a_j)^2)} = \frac{2\pi}{4 + (a_i - a_j)^2} \geq \frac{\pi}{2\left(1 + (a_i - a_j)^2\right)}.$$
Áp dụng bất đẳng thức Cauchy–Schwarz:
$$n^4 = \left(\sum_{i, j = 1}^n 1\right)^2 \leq \left(\sum_{i, j = 1}^n \frac{1}{1 + (a_i - a_j)^2}\right) \left(\sum_{i, j = 1}^n \left(1 + (a_i - a_j)^2\right)\right).$$
Vì tổng thứ nhất bị chặn trên bởi $$\frac{2A}{\pi} n$$, suy ra $$\sum_{i, j = 1}^n (1 + (a_i - a_j)^2) \geq \frac{\pi}{2A} n^3$$.

### Bài B6

Đặt $$P(n) = \sum_{k=0}^{p-1} k!\, n^k$$. Với $$n = 0$$ thì $$P(0) = 1 \not\equiv 0 \pmod{p}$$. Với $$n \in \mathbb{F}_p^\times$$, dùng định lý Wilson $$k! (p - 1 - k)! \equiv (-1)^{k+1} \pmod{p}$$ để biến đổi $$P(n)$$ theo đa thức bậc $$p - 1$$ hoặc xét đa thức $$f(x) = \sum_{k=0}^{p-1} k!\, x^k \in \mathbb{F}_p[x]$$ thỏa phương trình vi phân $$x^2 f'(x) + (x - 1) f(x) \equiv -1 + x^p \pmod{p}$$. Tại mỗi nghiệm $$n \in \mathbb{F}_p^\times$$ của $$f$$, $$f'(n) = 0$$ không thể xảy ra trừ khi... (chính xác hơn, mọi nghiệm $$n \in \mathbb{F}_p^\times$$ của $$f$$ đều có bội $$1$$ hoặc phân tích bậc của $$\gcd(f(x), x^{p-1} - 1)$$, chứng minh số nghiệm của $$f$$ trong $$\mathbb{F}_p^\times$$ không vượt quá $$\frac{p - 1}{2}$$). Do đó có ít nhất $$p - \frac{p - 1}{2} = \frac{p + 1}{2}$$ giá trị $$n$$ thỏa $$p \nmid P(n)$$.

</article>
