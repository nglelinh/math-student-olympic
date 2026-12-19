---
layout: page
title: "IMC 2000, ngày thi thứ nhất (London, 26–31/7/2000)"
lang: vi
permalink: /de-thi/imc/imc-2000-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2000, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, London, 26–31/7/2000 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Có đúng không nếu $$f : [0, 1] \to [0, 1]$$ là hàm

a) đơn điệu tăng

b) đơn điệu giảm

thì tồn tại $$x \in [0, 1]$$ sao cho $$f(x) = x$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$p(x) = x^5 + x$$ và $$q(x) = x^5 + x^2$$. Tìm tất cả các cặp số phức $$(w, z)$$ với $$w \ne z$$ sao cho $$p(w) = p(z)$$ và $$q(w) = q(z)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$A$$ và $$B$$ là hai ma trận vuông phức cùng cỡ và

$$
\operatorname{rank}(AB - BA) = 1.
$$

Chứng minh rằng $$(AB - BA)^2 = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** a) Chứng minh rằng nếu $$(x_i)$$ là một dãy giảm các số dương thì

$$
\left(\sum_{i=1}^{n} x_i^2\right)^{1/2} \le \sum_{i=1}^{n} \frac{x_i}{\sqrt{i}}.
$$

b) Chứng minh rằng tồn tại một hằng số $$C$$ sao cho nếu $$(x_i)$$ là một dãy giảm các số dương thì

$$
\sum_{m=1}^{\infty} \frac{1}{\sqrt{m}} \left(\sum_{i=m}^{\infty} x_i^2\right)^{1/2} \le C \sum_{i=1}^{\infty} x_i.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$R$$ là một vành có đặc số không (không nhất thiết giao hoán). Cho $$e, f$$ và $$g$$ là các phần tử lũy đẳng của $$R$$ thỏa mãn $$e + f + g = 0$$. Chứng minh rằng $$e = f = g = 0$$.

*($$R$$ có đặc số không nghĩa là, nếu $$a \in R$$ và $$n$$ là một số nguyên dương, thì $$na \ne 0$$ trừ khi $$a = 0$$. Một phần tử $$x$$ gọi là lũy đẳng nếu $$x = x^2$$.)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$f : \mathbb{R} \to (0, \infty)$$ là một hàm khả vi tăng sao cho $$\lim_{x \to \infty} f(x) = \infty$$ và $$f'$$ bị chặn.

Đặt $$F(x) = \int_0^x f$$. Định nghĩa dãy $$(a_n)$$ bằng quy nạp bởi

$$
a_0 = 1, \qquad a_{n+1} = a_n + \frac{1}{f(a_n)},
$$

và dãy $$(b_n)$$ đơn giản bởi $$b_n = F^{-1}(n)$$. Chứng minh rằng $$\lim_{n \to \infty} (a_n - b_n) = 0$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.**

a) Có.

*Chứng minh:* Đặt $$A = \{x \in [0, 1] : f(x) > x\}$$. Nếu $$f(0) = 0$$ thì ta xong; nếu không thì $$A$$ khác rỗng (vì $$0 \in A$$) và bị chặn, nên $$A$$ có cận trên đúng, gọi là $$a$$. Đặt $$b = f(a)$$.

*Trường hợp I:* $$a < b$$. Khi đó, sử dụng tính đơn điệu của $$f$$ và việc $$a$$ là cận trên đúng, ta có $$b = f(a) \le f((a + b)/2) \le (a + b)/2$$, mâu thuẫn với $$a < b$$.

*Trường hợp II:* $$a > b$$. Khi đó ta có $$b = f(a) \ge f((a + b)/2) > (a + b)/2$$, mâu thuẫn. Do đó ta phải có $$a = b$$.

b) Không. Chẳng hạn, xét

$$
f(x) = 1 - x/2 \quad \text{nếu } x \le 1/2
$$

và

$$
f(x) = 1/2 - x/2 \quad \text{nếu } x > 1/2.
$$

Đây rõ ràng là một phản ví dụ phù hợp.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải ngắn.** Đặt

$$
P(x, y) = \frac{p(x) - p(y)}{x - y} = x^4 + x^3y + x^2y^2 + xy^3 + y^4 + 1
$$

và

$$
Q(x, y) = \frac{q(x) - q(y)}{x - y} = x^4 + x^3y + x^2y^2 + xy^3 + y^4 + x + y.
$$

Ta cần tìm các cặp $$(w, z)$$ thỏa mãn $$P(w, z) = Q(w, z) = 0$$.

Từ $$P - Q = 0$$ ta có $$w + z = 1$$. Đặt $$c = wz$$. Sau một phép tính ngắn ta thu được $$c^2 - 3c + 2 = 0$$, có hai nghiệm $$c = 1$$ và $$c = 2$$. Từ hệ $$w + z = 1$$, $$wz = c$$ ta thu được các cặp sau:

$$
\left(\frac{1 \pm \sqrt{3}i}{2}, \frac{1 \mp \sqrt{3}i}{2}\right) \quad \text{và} \quad \left(\frac{1 \pm \sqrt{7}i}{2}, \frac{1 \mp \sqrt{7}i}{2}\right).
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Đặt $$C = AB - BA$$. Vì $$\operatorname{rank} C = 1$$, có nhiều nhất một giá trị riêng của $$C$$ khác $$0$$. Hơn nữa $$\operatorname{tr} C = 0$$, nên mọi giá trị riêng đều bằng $$0$$. Trong dạng chuẩn Jordan chỉ có thể có duy nhất một khối Jordan cỡ $$2 \times 2$$, do đó $$C^2 = 0$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.**

a) Ta có

$$
\left(\sum_{i=1}^{n} \frac{x_i}{\sqrt{i}}\right)^2 = \sum_{i, j}^{n} \frac{x_i x_j}{\sqrt{i}\sqrt{j}} \ge \sum_{i=1}^{n} \frac{x_i}{\sqrt{i}} \sum_{j=1}^{i} \frac{x_i}{\sqrt{j}} \ge \sum_{i=1}^{n} \frac{x_i}{\sqrt{i}} \cdot i \frac{x_i}{\sqrt{i}} = \sum_{i=1}^{n} x_i^2.
$$

b) Theo câu a), ta có

$$
\sum_{m=1}^{\infty} \frac{1}{\sqrt{m}} \left(\sum_{i=m}^{\infty} x_i^2\right)^{1/2} \le \sum_{m=1}^{\infty} \frac{1}{\sqrt{m}} \sum_{i=m}^{\infty} \frac{x_i}{\sqrt{i - m + 1}} = \sum_{i=1}^{\infty} x_i \sum_{m=1}^{i} \frac{1}{\sqrt{m}\sqrt{i - m + 1}}.
$$

Ta có thể chặn sắc nét biểu thức

$$
\sup_{i} \sum_{m=1}^{i} \frac{1}{\sqrt{m}\sqrt{i - m + 1}}
$$

bằng cách kiểm tra rằng nó không vượt quá

$$
\int_{0}^{i+1} \frac{1}{\sqrt{x}\sqrt{i + 1 - x}}\,dx = \pi.
$$

Cách khác, ta có thể nhận xét rằng

$$
\sum_{m=1}^{i} \frac{1}{\sqrt{m}\sqrt{i + 1 - m}} = 2 \sum_{m=1}^{i/2} \frac{1}{\sqrt{m}\sqrt{i + 1 - m}} \le 2 \frac{1}{\sqrt{i/2}} \sum_{m=1}^{i/2} \frac{1}{\sqrt{m}} \le 2 \frac{1}{\sqrt{i/2}} \cdot 2\sqrt{i/2} = 4.
$$
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Giả sử $$e + f + g = 0$$ với các phần tử lũy đẳng $$e, f, g \in R$$. Khi đó

$$
g = g^2 = (-(e + f))^2 = e + (ef + fe) + f = (ef + fe) - g,
$$

tức là $$ef + fe = 2g$$, suy ra giao hoán tử cộng

$$
[e, f] = ef - fe = [e, ef + fe] = 2[e, g] = 2[e, -e - f] = -2[e, f],
$$

tức là $$ef = fe$$ (vì $$R$$ có đặc số không). Do đó $$ef + fe = 2g$$ trở thành $$ef = g$$, nên $$e + f + ef = 0$$. Nhân với $$e$$, ta được $$e + 2ef = 0$$, và tương tự $$f + 2ef = 0$$, nên $$f = -2ef = e$$, suy ra $$e = f = g$$ theo tính đối xứng. Cuối cùng, $$3e = e + f + g = 0$$, tức là $$e = f = g = 0$$.

*(Ghi chú trong tài liệu gốc: "For part (i) just omit some of this.")*
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Từ các giả thiết, rõ ràng $$F$$ là hàm tăng và $$\lim_{n \to \infty} b_n = \infty$$.

Theo định lý Lagrange và hệ thức truy hồi $$a_{k+1} = a_k + \frac{1}{f(a_k)}$$ (đánh số (1)), với mọi số nguyên $$k \ge 0$$ tồn tại số thực $$\xi \in (a_k, a_{k+1})$$ sao cho

$$
F(a_{k+1}) - F(a_k) = f(\xi)(a_{k+1} - a_k) = \frac{f(\xi)}{f(a_k)}. \tag{2}
$$

Do tính đơn điệu, $$f(a_k) \le f(\xi) \le f(a_{k+1})$$, nên

$$
1 \le F(a_{k+1}) - F(a_k) \le \frac{f(a_{k+1})}{f(a_k)} = 1 + \frac{f(a_{k+1}) - f(a_k)}{f(a_k)}. \tag{3}
$$

Cộng các bất đẳng thức (3) với $$k = 0, \ldots, n - 1$$ và thay $$F(b_n) = n$$, ta có

$$
F(b_n) < n + F(a_0) \le F(a_n) \le F(b_n) + F(a_0) + \sum_{k=0}^{n-1} \frac{f(a_{k+1}) - f(a_k)}{f(a_k)}. \tag{4}
$$

Từ hai bất đẳng thức đầu ta đã có $$a_n > b_n$$ và $$\lim_{n \to \infty} a_n = \infty$$.

Cho $$\varepsilon$$ là một số dương bất kỳ. Chọn một số nguyên $$K_\varepsilon$$ sao cho $$f(a_{K_\varepsilon}) > \frac{2}{\varepsilon}$$. Nếu $$n$$ đủ lớn, thì

$$
\begin{aligned}
F(a_0) + \sum_{k=0}^{n-1} \frac{f(a_{k+1}) - f(a_k)}{f(a_k)} &= \left(F(a_0) + \sum_{k=0}^{K_\varepsilon - 1} \frac{f(a_{k+1}) - f(a_k)}{f(a_k)}\right) + \sum_{k=K_\varepsilon}^{n-1} \frac{f(a_{k+1}) - f(a_k)}{f(a_k)} \\
&< O_\varepsilon(1) + \frac{1}{f(a_{K_\varepsilon})} \sum_{k=K_\varepsilon}^{n-1} (f(a_{k+1}) - f(a_k)) \\
&< O_\varepsilon(1) + \frac{\varepsilon}{2}(f(a_n) - f(a_{K_\varepsilon})) < \varepsilon f(a_n).
\end{aligned} \tag{5}
$$

Các bất đẳng thức (4) và (5) cùng nhau cho biết với mọi $$\varepsilon > 0$$, nếu $$n$$ đủ lớn thì

$$
F(a_n) - F(b_n) < \varepsilon f(a_n).
$$

Một lần nữa, theo định lý Lagrange, tồn tại số thực $$\zeta \in (b_n, a_n)$$ sao cho

$$
F(a_n) - F(b_n) = f(\zeta)(a_n - b_n) > f(b_n)(a_n - b_n), \tag{6}
$$

do đó

$$
f(b_n)(a_n - b_n) < \varepsilon f(a_n). \tag{7}
$$

Gọi $$B$$ là một cận trên của $$f'$$. Áp dụng $$f(a_n) < f(b_n) + B(a_n - b_n)$$ vào (7):

$$
f(b_n)(a_n - b_n) < \varepsilon (f(b_n) + B(a_n - b_n)),
$$

$$
(f(b_n) - \varepsilon B)(a_n - b_n) < \varepsilon f(b_n). \tag{8}
$$

Do $$\lim_{n \to \infty} f(b_n) = \infty$$, nhân tử thứ nhất dương với $$n$$ đủ lớn, và ta có

$$
a_n - b_n < \varepsilon \frac{f(b_n)}{f(b_n) - \varepsilon B} < 2\varepsilon \tag{9}
$$

với $$n$$ đủ lớn.

Như vậy, với $$\varepsilon > 0$$ bất kỳ ta đã chứng minh được $$0 < a_n - b_n < 2\varepsilon$$ khi $$n$$ đủ lớn.
</details>

<p class="mp-credit">Nguồn: IMC 2000, London, Day 1, July 26–31, 2000, Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
