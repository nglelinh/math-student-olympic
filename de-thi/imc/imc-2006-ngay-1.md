---
layout: page
title: "IMC 2006, ngày thi thứ nhất (20–26/7/2006)"
lang: vi
permalink: /de-thi/imc/imc-2006-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2006, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế lần thứ 13 (IMC) &middot; Odessa &middot; Ngày thi thứ nhất, 20–26/7/2006 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 6 bài, đánh số từ 1 đến 6 (mỗi bài 20 điểm). Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số thực. Chứng minh hoặc bác bỏ mỗi khẳng định sau đây.

(a) Nếu $$f$$ liên tục và $$\operatorname{range}(f) = \mathbb{R}$$ thì $$f$$ đơn điệu.

(b) Nếu $$f$$ đơn điệu và $$\operatorname{range}(f) = \mathbb{R}$$ thì $$f$$ liên tục.

(c) Nếu $$f$$ đơn điệu và $$f$$ liên tục thì $$\operatorname{range}(f) = \mathbb{R}$$.

*(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Tìm số các số nguyên dương $$x$$ thỏa mãn đồng thời hai điều kiện sau:

1. $$x < 10^{2006}$$;
2. $$x^2 - x$$ chia hết cho $$10^{2006}$$.

*(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$A$$ là một ma trận cỡ $$n \times n$$ với các phần tử nguyên và $$b_1, \ldots, b_k$$ là các số nguyên thỏa mãn $$\det A = b_1 \cdot \ldots \cdot b_k$$. Chứng minh rằng tồn tại các ma trận cỡ $$n \times n$$ là $$B_1, \ldots, B_k$$ với các phần tử nguyên sao cho $$A = B_1 \cdot \ldots \cdot B_k$$ và $$\det B_i = b_i$$ với mọi $$i = 1, \ldots, k$$.

*(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$f$$ là một hàm hữu tỉ (tức là thương của hai đa thức thực) và giả sử rằng $$f(n)$$ là một số nguyên với vô hạn số nguyên $$n$$. Chứng minh rằng $$f$$ là một đa thức.

*(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$a, b, c, d, e > 0$$ là các số thực sao cho $$a^2 + b^2 + c^2 = d^2 + e^2$$ và $$a^4 + b^4 + c^4 = d^4 + e^4$$. So sánh hai số $$a^3 + b^3 + c^3$$ và $$d^3 + e^3$$.

*(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Tìm tất cả các dãy số thực $$a_0, a_1, \ldots, a_n$$ với $$n \ge 1$$ và $$a_n \neq 0$$, sao cho mệnh đề sau đây đúng:

Nếu $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm khả vi $$n$$ lần và $$x_0 < x_1 < \ldots < x_n$$ là các số thực sao cho $$f(x_0) = f(x_1) = \ldots = f(x_n) = 0$$ thì tồn tại một số $$h \in (x_0, x_n)$$ để

$$
a_0 f(h) + a_1 f'(h) + \ldots + a_n f^{(n)}(h) = 0.
$$

*(20 điểm)*
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** (a) Sai. Xét hàm số $$f(x) = x^3 - x$$. Hàm này liên tục, $$\operatorname{range}(f) = \mathbb{R}$$ nhưng chẳng hạn $$f(0) = 0$$, $$f\left(\frac{1}{2}\right) = -\frac{3}{8}$$ và $$f(1) = 0$$, do đó $$f(0) > f\left(\frac{1}{2}\right)$$, $$f\left(\frac{1}{2}\right) < f(1)$$ nên $$f$$ không đơn điệu.

(b) Đúng. Trước hết giả sử $$f$$ không giảm. Với một số $$a$$ tùy ý, các giới hạn $$\lim_{a^-} f$$ và $$\lim_{a^+} f$$ đều tồn tại và $$\lim_{a^-} f \le \lim_{a^+} f$$. Nếu hai giới hạn này bằng nhau thì hàm số liên tục tại $$a$$. Ngược lại, nếu $$\lim_{a^-} f = b < \lim_{a^+} f = c$$, ta có $$f(x) \le b$$ với mọi $$x < a$$ và $$f(x) \ge c$$ với mọi $$x > a$$; do đó $$\operatorname{range}(f) \subset (-\infty, b) \cup (c, \infty) \cup \{f(a)\}$$ không thể bằng toàn bộ $$\mathbb{R}$$.

Với hàm $$f$$ không tăng, ta lập luận tương tự bằng cách đảo chiều các bất đẳng thức hoặc xét $$g(x) = -f(x)$$.

(c) Sai. Hàm số $$g(x) = \arctan x$$ đơn điệu và liên tục, nhưng $$\operatorname{range}(g) = (-\pi/2, \pi/2) \neq \mathbb{R}$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải 1.** Đặt $$S_k = \{0 < x < 10^k \mid x^2 - x \text{ chia hết cho } 10^k\}$$ và $$s(k) = \vert S_k\vert$$, $$k \ge 1$$. Gọi $$x = \overline{a_{k+1} a_k \ldots a_1}$$ là biểu diễn thập phân của một số nguyên $$x \in S_{k+1}$$, $$k \ge 1$$. Khi đó hiển nhiên $$y = \overline{a_k \ldots a_1} \in S_k$$. Ngược lại, cố định $$y = \overline{a_k \ldots a_1} \in S_k$$. Xem $$a_{k+1}$$ là chữ số thay đổi, ta có

$$
x^2 - x = (a_{k+1} 10^k + y)^2 - (a_{k+1} 10^k + y) = (y^2 - y) + a_{k+1} 10^k (2y - 1) + a_{k+1}^2 10^{2k}.
$$

Vì $$y^2 - y = 10^k z$$ với một số nguyên $$z$$, nên $$x^2 - x$$ chia hết cho $$10^{k+1}$$ khi và chỉ khi $$z + a_{k+1}(2y - 1) \equiv 0 \pmod{10}$$. Do $$y \equiv 3 \pmod{10}$$ rõ ràng không thể xảy ra (thực tế $$S_1 = \{1, 5, 6\}$$ nên $$\gcd(2y - 1, 10) = 1$$), đồng dư thức có đúng một nghiệm. Từ đó ta thu được một song ánh giữa $$S_{k+1}$$ và $$S_k$$ với mọi $$k \ge 1$$. Vậy $$s(2006) = s(1) = 3$$, vì $$S_1 = \{1, 5, 6\}$$.

**Lời giải 2.** Vì $$x^2 - x = x(x - 1)$$ và hai số $$x, x - 1$$ nguyên tố cùng nhau, nên một trong hai số phải chia hết cho $$2^{2006}$$ và một trong hai số (có thể trùng nhau) phải chia hết cho $$5^{2006}$$. Do đó $$x$$ phải thỏa mãn hai điều kiện:

$$
x \equiv 0 \text{ hoặc } 1 \pmod{2^{2006}};
$$

$$
x \equiv 0 \text{ hoặc } 1 \pmod{5^{2006}}.
$$

Tổng cộng có 4 trường hợp. Theo định lý phần dư Trung Hoa, trong mỗi trường hợp có duy nhất một nghiệm thuộc tập $$\{0, 1, \ldots, 10^{2006} - 1\}$$. Bốn số này đôi một phân biệt vì mỗi cặp cho số dư khác nhau theo môđun $$2^{2006}$$ hoặc $$5^{2006}$$. Hơn nữa, một trong các số này là $$0$$, không thỏa mãn điều kiện nguyên dương.

Vậy có $$3$$ nghiệm.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Bằng quy nạp, ta chỉ cần xét trường hợp $$k = 2$$. Hơn nữa, ta có thể nhân $$A$$ từ bên phải hoặc bên trái với bất kỳ ma trận nguyên nào có định thức $$1$$ mà không làm thay đổi bài toán. Do đó ta có thể giả sử $$A$$ là ma trận tam giác trên.

**Bổ đề.** Cho $$A$$ là một ma trận tam giác trên nguyên, và $$b, c$$ là các số nguyên thỏa mãn $$\det A = bc$$. Khi đó tồn tại các ma trận tam giác trên nguyên $$B, C$$ sao cho $$\det B = b$$, $$\det C = c$$, $$A = BC$$.

*Chứng minh.* Ta chứng minh bằng quy nạp theo $$n$$, trường hợp $$n = 1$$ là hiển nhiên. Giả sử khẳng định đúng với $$n - 1$$. Cho $$A, b, c$$ như trong phát biểu bổ đề. Đặt $$B_{nn} = \gcd(b, A_{nn})$$ và $$C_{nn} = \frac{A_{nn}}{B_{nn}}$$. Vì $$A_{nn}$$ chia hết $$bc$$, nên $$C_{nn}$$ chia hết $$\frac{b}{B_{nn}} c$$, từ đó suy ra $$C_{nn}$$ chia hết $$c$$. Do đó $$b' = \frac{b}{B_{nn}}$$ và $$c' = \frac{c}{C_{nn}}$$ đều là số nguyên. Gọi $$A'$$ là ma trận con $$(n - 1) \times (n - 1)$$ ở góc trên trái của $$A$$; khi đó $$\det A' = b' c'$$. Theo giả thiết quy nạp, ta tìm được phần $$(n - 1) \times (n - 1)$$ góc trên trái của $$B$$ và $$C$$ sao cho $$\det B = b$$, $$\det C = c$$ và $$A = BC$$ đúng trên ma trận con $$(n - 1) \times (n - 1)$$ góc trên trái của $$A$$. Còn lại ta cần xác định $$B_{i,n}$$ và $$C_{i,n}$$ sao cho $$A = BC$$ cũng đúng ở phần tử $$(i, n)$$ với mọi $$i < n$$.

Trước hết ta kiểm tra rằng $$B_{ii}$$ và $$C_{nn}$$ nguyên tố cùng nhau với mọi $$i < n$$. Vì $$B_{ii}$$ chia hết $$b'$$, nên chỉ cần chứng minh $$b'$$ và $$C_{nn}$$ nguyên tố cùng nhau, tức là

$$
\gcd\left(\frac{b}{\gcd(b, A_{nn})}, \frac{A_{nn}}{\gcd(b, A_{nn})}\right) = 1,
$$

điều này hiển nhiên. Bây giờ ta xác định $$B_{j,n}$$ và $$C_{j,n}$$ theo quy nạp lùi: giả sử đã xác định được $$B_{i,n}$$ và $$C_{i,n}$$ với mọi $$i = j + 1, j + 2, \ldots, n - 1$$. Khi đó $$B_{j,n}$$ và $$C_{j,n}$$ phải thỏa mãn

$$
A_{j,n} = B_{j,j} C_{j,n} + B_{j,j+1} C_{j+1,n} + \cdots + B_{j,n} C_{n,n}.
$$

Vì $$B_{j,j}$$ và $$C_{n,n}$$ nguyên tố cùng nhau, ta luôn chọn được các số nguyên $$C_{j,n}$$ và $$B_{j,n}$$ thỏa mãn phương trình này. Thực hiện lần lượt cho $$j = n - 1, n - 2, \ldots, 1$$, ta thu được $$B$$ và $$C$$ sao cho $$A = BC$$. $$\square$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Gọi $$S$$ là tập vô hạn các số nguyên sao cho hàm hữu tỉ $$f(x)$$ nhận giá trị nguyên với mọi $$x \in S$$.

Giả sử $$f(x) = p(x)/q(x)$$ trong đó $$p$$ là đa thức bậc $$k$$ và $$q$$ là đa thức bậc $$n$$. Khi đó các hệ số của $$p, q$$ thỏa mãn hệ phương trình tuyến tính $$p(x) = q(x) f(x)$$ với mọi $$x \in S$$ không phải nghiệm của $$q$$. Đây là một hệ phương trình tuyến tính theo các hệ số của $$p, q$$ với hệ số hữu tỉ. Vì hệ có nghiệm thực nên hệ có nghiệm hữu tỉ.

Do đó tồn tại các đa thức $$p', q'$$ với hệ số hữu tỉ sao cho $$p'(x) = q'(x) f(x)$$ với mọi $$x \in S$$ không phải nghiệm của $$q$$. Kết hợp với phương trình ban đầu, ta thấy $$p'(x) q(x) f(x) = p(x) q'(x) f(x)$$ với mọi $$x \in S$$ không phải nghiệm của $$q$$. Nếu $$x$$ không là nghiệm của $$p$$ hay $$q$$ thì $$f(x) \neq 0$$, suy ra $$p'(x) q(x) = p(x) q'(x)$$ với mọi $$x \in S$$ trừ hữu hạn nghiệm của $$p$$ và $$q$$. Vậy hai đa thức $$p' q$$ và $$p q'$$ bằng nhau tại vô hạn điểm nên $$p'(x) q(x) = p(x) q'(x)$$. Chia cho $$q(x) q'(x)$$, ta được $$p'(x)/q'(x) = p(x)/q(x) = f(x)$$. Như vậy $$f(x)$$ viết được dưới dạng thương của hai đa thức hệ số hữu tỉ. Quy đồng mẫu số rồi nhân lên, ta có thể viết $$f(x)$$ thành thương của hai đa thức hệ số nguyên.

Giả sử $$f(x) = p''(x)/q''(x)$$ với $$p'', q''$$ là các đa thức hệ số nguyên. Theo thuật toán chia Euler cho đa thức, tồn tại các đa thức $$s$$ và $$r$$ hệ số hữu tỉ sao cho $$p''(x) = q''(x) s(x) + r(x)$$ và bậc của $$r$$ nhỏ hơn bậc của $$q''$$. Chia cho $$q''(x)$$, ta được $$f(x) = s(x) + r(x)/q''(x)$$. Tồn tại một số nguyên $$N$$ sao cho $$N s(x)$$ có các hệ số nguyên. Khi đó $$N f(x) - N s(x)$$ là số nguyên với mọi $$x \in S$$. Tuy nhiên biểu thức này bằng hàm hữu tỉ $$N r / q''$$, có bậc mẫu lớn hơn bậc tử nên dần tới $$0$$ khi $$x \to \infty$$. Vì vậy với mọi $$x \in S$$ có trị tuyệt đối đủ lớn, $$N f(x) - N s(x) = 0$$ và do đó $$r(x) = 0$$. Vậy $$r$$ có vô hạn nghiệm nên $$r \equiv 0$$. Suy ra $$f(x) = s(x)$$, tức là $$f$$ là một đa thức.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Không mất tính tổng quát, giả sử $$a \ge b \ge c$$ và $$d \ge e$$. Đặt $$c^2 = e^2 + \Delta$$, $$\Delta \in \mathbb{R}$$. Khi đó $$d^2 = a^2 + b^2 + \Delta$$ và phương trình thứ hai suy ra

$$
a^4 + b^4 + (e^2 + \Delta)^2 = (a^2 + b^2 + \Delta)^2 + e^4, \qquad \Delta = -\frac{a^2 b^2}{a^2 + b^2 - e^2}.
$$

(Ở đây $$a^2 + b^2 - e^2 \ge \frac{2}{3}(a^2 + b^2 + c^2) - \frac{1}{2}(d^2 + e^2) = \frac{1}{6}(d^2 + e^2) > 0$$.)

Vì $$c^2 = e^2 - \frac{a^2 b^2}{a^2 + b^2 - e^2} = \frac{(a^2 - e^2)(e^2 - b^2)}{a^2 + b^2 - e^2} > 0$$, ta suy ra $$a > e > b$$.

Do đó $$d^2 = a^2 + b^2 - \frac{a^2 b^2}{a^2 + b^2 - e^2} < a^2$$ và $$a > d \ge e > b \ge c$$.

Xét hàm số $$f(x) = a^x + b^x + c^x - d^x - e^x$$, $$x \in \mathbb{R}$$. Ta chứng minh $$f(x)$$ chỉ có đúng hai không điểm là $$x = 2$$ và $$x = 4$$, đồng thời đổi dấu tại hai điểm đó. Giả sử phản chứng. Theo định lý Rolle, $$f'(x)$$ có ít nhất hai nghiệm phân biệt. Không mất tính tổng quát, giả sử $$a = 1$$. Khi đó $$f'(x) = \ln b \cdot b^x + \ln c \cdot c^x - \ln d \cdot d^x - \ln e \cdot e^x$$, $$x \in \mathbb{R}$$. Nếu $$f'(x_1) = f'(x_2) = 0$$ với $$x_1 < x_2$$ thì

$$
\ln b \cdot b^{x_i} + \ln c \cdot c^{x_i} = \ln d \cdot d^{x_i} + \ln e \cdot e^{x_i}, \qquad i = 1, 2,
$$

nhưng vì $$1 > d \ge e > b \ge c$$ ta có

$$
\frac{(-\ln b) \cdot b^{x_2} + (-\ln c) \cdot c^{x_2}}{(-\ln b) \cdot b^{x_1} + (-\ln c) \cdot c^{x_1}} \le b^{x_2 - x_1} < e^{x_2 - x_1} \le \frac{(-\ln d) \cdot d^{x_2} + (-\ln e) \cdot e^{x_2}}{(-\ln d) \cdot d^{x_1} + (-\ln e) \cdot e^{x_1}},
$$

mâu thuẫn. Do đó $$f(x)$$ giữ nguyên dấu trên mỗi khoảng $$(-\infty, 2)$$, $$(2, 4)$$ và $$(4, \infty)$$. Vì $$f(0) = 1$$ nên $$f(x) > 0$$ với $$x \in (-\infty, 2) \cup (4, \infty)$$ và $$f(x) < 0$$ với $$x \in (2, 4)$$. Đặc biệt, $$f(3) = a^3 + b^3 + c^3 - d^3 - e^3 < 0$$, tức là $$a^3 + b^3 + c^3 < d^3 + e^3$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Đặt $$A(x) = a_0 + a_1 x + \ldots + a_n x^n$$. Ta chứng minh rằng dãy $$a_0, \ldots, a_n$$ thỏa mãn tính chất đã cho khi và chỉ khi mọi nghiệm của đa thức $$A(x)$$ đều là số thực.

(a) Giả sử mọi nghiệm của $$A(x)$$ đều là số thực. Gọi $$I$$ là toán tử đồng nhất trên tập các hàm $$\mathbb{R} \to \mathbb{R}$$ và $$D$$ là toán tử đạo hàm. Với mỗi đa thức tùy ý $$P(x) = p_0 + p_1 x + \ldots + p_n x^n$$, viết $$P(D) = p_0 I + p_1 D + p_2 D^2 + \ldots + p_n D^n$$. Khi đó mệnh đề cần chứng minh viết lại là $$(A(D) f)(\xi) = 0$$.

Trước hết chứng minh cho $$n = 1$$. Xét hàm số

$$
g(x) = e^{\frac{a_0}{a_1} x} f(x).
$$

Vì $$g(x_0) = g(x_1) = 0$$, theo định lý Rolle tồn tại $$\xi \in (x_0, x_1)$$ sao cho

$$
g'(\xi) = \frac{a_0}{a_1} e^{\frac{a_0}{a_1}\xi} f(\xi) + e^{\frac{a_0}{a_1}\xi} f'(\xi) = \frac{e^{\frac{a_0}{a_1}\xi}}{a_1} (a_0 f(\xi) + a_1 f'(\xi)) = 0.
$$

Bây giờ giả sử $$n > 1$$ và mệnh đề đúng với $$n - 1$$. Viết $$A(x) = (x - c) B(x)$$ với $$c$$ là một nghiệm thực của đa thức $$A$$. Theo trường hợp $$n = 1$$, tồn tại các điểm $$y_0 \in (x_0, x_1)$$, $$y_1 \in (x_1, x_2)$$, $$\ldots$$, $$y_{n-1} \in (x_{n-1}, x_n)$$ sao cho $$f'(y_j) - c f(y_j) = 0$$ với mọi $$j = 0, 1, \ldots, n - 1$$. Áp dụng giả thiết quy nạp cho đa thức $$B(x)$$, hàm số $$g = f' - c f$$ và các điểm $$y_0, \ldots, y_{n-1}$$, ta được tồn tại $$\xi \in (y_0, y_{n-1}) \subset (x_0, x_n)$$ sao cho

$$
(B(D) g)(\xi) = (B(D)(D - cI) f)(\xi) = (A(D) f)(\xi) = 0.
$$

(b) Giả sử $$u + vi$$ là một nghiệm phức của đa thức $$A(x)$$ với $$v \neq 0$$. Xét phương trình vi phân tuyến tính $$a_n g^{(n)} + \ldots + a_1 g' + a_0 g = 0$$. Một nghiệm của phương trình này là $$g_1(x) = e^{ux} \sin vx$$, hàm có vô hạn không điểm.

Gọi $$k$$ là chỉ số nhỏ nhất sao cho $$a_k \neq 0$$. Chọn $$\varepsilon > 0$$ đủ nhỏ và đặt $$f(x) = g_1(x) + \varepsilon x^k$$. Khi $$\varepsilon$$ đủ nhỏ thì $$f$$ có đủ số nghiệm yêu cầu nhưng $$a_0 f + a_1 f' + \ldots + a_n f^{(n)} = k! \, a_k \varepsilon \neq 0$$ tại mọi điểm.
</details>

<p class="mp-credit">Nguồn: 13th IMC, Odessa, July 20–26, 2006, First Day, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
