---
layout: page
title: "IMC 2010, ngày thi thứ nhất (26/7/2010)"
lang: vi
permalink: /de-thi/imc/imc-2010-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2010, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 26/7/2010 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$0 < a < b$$. Chứng minh rằng

$$
\int_a^b (x^2 + 1) e^{-x^2}\, dx \ge e^{-a^2} - e^{-b^2}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Tính tổng của chuỗi

$$
\sum_{k=0}^{\infty} \frac{1}{(4k + 1)(4k + 2)(4k + 3)(4k + 4)} = \frac{1}{1 \cdot 2 \cdot 3 \cdot 4} + \frac{1}{5 \cdot 6 \cdot 7 \cdot 8} + \cdots.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Định nghĩa dãy số $$x_1, x_2, \ldots$$ bằng quy nạp: $$x_1 = \sqrt{5}$$ và $$x_{n+1} = x_n^2 - 2$$ với mọi $$n \ge 1$$. Tính giới hạn

$$
\lim_{n \to \infty} \frac{x_1 \cdot x_2 \cdot x_3 \cdots x_n}{x_{n+1}}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho hai số nguyên $$a, b$$ và giả sử $$n$$ là một số nguyên dương sao cho tập hợp

$$
\mathbb{Z} \setminus \{a x^n + b y^n \mid x, y \in \mathbb{Z}\}
$$

là hữu hạn. Chứng minh rằng $$n = 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Giả sử $$a, b, c$$ là các số thực thuộc đoạn $$[-1, 1]$$ sao cho

$$
1 + 2abc \ge a^2 + b^2 + c^2.
$$

Chứng minh rằng

$$
1 + 2(abc)^n \ge a^{2n} + b^{2n} + c^{2n}
$$

với mọi số nguyên dương $$n$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Đề bài chính thức không ghi người đề xuất.*

**Lời giải 1.** Đặt $$f(x) = \int_0^x (t^2 + 1)e^{-t^2}\, dt$$ và $$g(x) = -e^{-x^2}$$; cả hai hàm đều tăng trên $$(0, +\infty)$$.

Theo định lý giá trị trung bình Cauchy, tồn tại số thực $$x \in (a, b)$$ sao cho

$$
\frac{f(b) - f(a)}{g(b) - g(a)} = \frac{f'(x)}{g'(x)} = \frac{(x^2 + 1)e^{-x^2}}{2x e^{-x^2}} = \frac{1}{2}\left(x + \frac{1}{x}\right) \ge \sqrt{x \cdot \frac{1}{x}} = 1.
$$

Suy ra

$$
\int_a^b (x^2 + 1)e^{-x^2}\, dx = f(b) - f(a) \ge g(b) - g(a) = e^{-a^2} - e^{-b^2}.
$$

**Lời giải 2.** Vì $$x^2 + 1 \ge 2x$$, ta có trực tiếp

$$
\int_a^b (x^2 + 1)e^{-x^2}\, dx \ge \int_a^b 2x e^{-x^2}\, dx = \bigl[-e^{-x^2}\bigr]_a^b = e^{-a^2} - e^{-b^2}.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Đề bài chính thức không ghi người đề xuất.*

**Lời giải 1.** Xét hàm số

$$
F(x) = \sum_{k=0}^{\infty} \frac{x^{4k+4}}{(4k + 1)(4k + 2)(4k + 3)(4k + 4)}.
$$

Chuỗi lũy thừa này hội tụ với $$\lvert x \rvert \le 1$$ và mục tiêu của ta là tính $$F(1)$$. Lấy đạo hàm $$4$$ lần ta được

$$
F^{(IV)}(x) = \sum_{k=0}^{\infty} x^{4k} = \frac{1}{1 - x^4}.
$$

Vì $$F(0) = F'(0) = F''(0) = F'''(0) = 0$$ và $$F$$ liên tục trái tại $$1$$ theo định lý Abel, tích phân $$4$$ lần ta thu được:

$$
F'''(y) = \int_0^y \frac{dx}{1 - x^4} = \frac{1}{2}\arctan y + \frac{1}{4}\ln(1 + y) - \frac{1}{4}\ln(1 - y),
$$

$$
F''(z) = \int_0^z F'''(y)\, dy = \frac{1}{2}z\arctan z - \frac{1}{4}\ln(1 + z^2) + \frac{1}{4}(1 + z)\ln(1 + z) + \frac{1}{4}(1 - z)\ln(1 - z),
$$

$$
F'(t) = \int_0^t F''(z)\, dz = \frac{1}{4}(-1 + t^2)\arctan t - \frac{1}{4}t\ln(1 + t^2) + \frac{1}{8}(1 + t)^2 \ln(1 + t) - \frac{1}{8}(1 - t)^2 \ln(1 - t),
$$

$$
\begin{aligned}
F(1) &= \int_0^1 F'(t)\, dt \\
&= \left[\frac{-3t + t^3}{12}\arctan t + \frac{1 - 3t^2}{24}\ln(1 + t^2) + \frac{(1 + t)^3}{24}\ln(1 + t) + \frac{(1 - t)^3}{24}\ln(1 - t)\right]_0^1 \\
&= \frac{\ln 2}{4} - \frac{\pi}{24}.
\end{aligned}
$$

**Nhận xét.** Việc tính toán ngắn gọn hơn nhiều nếu đổi thứ tự lấy tích phân:

$$
\begin{aligned}
F(1) &= \int_0^1 \int_0^t \int_0^z \int_0^y \frac{1}{1 - x^4}\, dx\, dy\, dz\, dt = \int_0^1 \frac{1}{1 - x^4} \left(\int_x^1 \int_y^1 \int_z^1 dt\, dz\, dy\right) dx \\
&= \int_0^1 \frac{1}{1 - x^4} \cdot \frac{(1 - x)^3}{6}\, dx = \left[-\frac{1}{6}\arctan x - \frac{1}{12}\ln(1 + x^2) + \frac{1}{3}\ln(1 + x)\right]_0^1 = \frac{\ln 2}{4} - \frac{\pi}{24}.
\end{aligned}
$$

**Lời giải 2.** Đặt

$$
A_m = \sum_{k=0}^m \frac{1}{(4k + 1)(4k + 2)(4k + 3)(4k + 4)} = \sum_{k=0}^m \left(\frac{1}{6}\cdot\frac{1}{4k+1} - \frac{1}{2}\cdot\frac{1}{4k+2} + \frac{1}{2}\cdot\frac{1}{4k+3} - \frac{1}{6}\cdot\frac{1}{4k+4}\right),
$$

$$
B_m = \sum_{k=0}^m \left(\frac{1}{4k+1} - \frac{1}{4k+3}\right), \quad C_m = \sum_{k=0}^m \left(\frac{1}{4k+1} - \frac{1}{4k+2} + \frac{1}{4k+3} - \frac{1}{4k+4}\right), \quad D_m = \sum_{k=0}^m \left(\frac{1}{4k+2} - \frac{1}{4k+4}\right).
$$

Dễ kiểm tra $$A_m = \frac{1}{3}C_m - \frac{1}{6}B_m - \frac{1}{6}D_m$$. Vì $$\lim C_m = \ln 2$$, $$\lim B_m = \frac{\pi}{4}$$ và $$\lim D_m = \frac{1}{2}\ln 2$$, ta được

$$
\lim_{m \to \infty} A_m = \frac{2C_m - B_m - D_m}{6}\Big\vert_{m \to \infty} = \frac{2\ln 2 - \frac{\pi}{4} - \frac{1}{2}\ln 2}{6} = \frac{1}{4}\ln 2 - \frac{\pi}{24}.
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Đề bài chính thức không ghi người đề xuất.*

**Lời giải.** Đặt $$y_n = x_n^2$$. Khi đó $$y_{n+1} = (y_n - 2)^2$$ và $$y_{n+1} - 4 = y_n(y_n - 4)$$. Vì $$y_2 = 9 > 5$$, ta có $$y_3 = (y_2 - 2)^2 > 5$$ và bằng quy nạp $$y_n > 5$$ với mọi $$n \ge 2$$. Suy ra $$y_{n+1} - y_n = y_n^2 - 5y_n + 4 > 4$$ với mọi $$n \ge 2$$, nên $$y_n \to \infty$$.

Sử dụng $$y_{n+1} - 4 = y_n(y_n - 4)$$, ta có

$$
\begin{aligned}
\left(\frac{x_1 \cdot x_2 \cdot x_3 \cdots x_n}{x_{n+1}}\right)^2 &= \frac{y_1 \cdot y_2 \cdot y_3 \cdots y_n}{y_{n+1}} \\
&= \frac{y_{n+1} - 4}{y_{n+1}} \cdot \frac{y_1 \cdot y_2 \cdot y_3 \cdots y_n}{y_{n+1} - 4} = \frac{y_{n+1} - 4}{y_{n+1}} \cdot \frac{y_1 \cdot y_2 \cdot y_3 \cdots y_{n-1}}{y_n - 4} = \cdots \\
&= \frac{y_{n+1} - 4}{y_{n+1}} \cdot \frac{1}{y_1 - 4} = \frac{y_{n+1} - 4}{y_{n+1}} \to 1.
\end{aligned}
$$

Do đó (vì mọi $$x_n > 0$$)

$$
\lim_{n \to \infty} \frac{x_1 \cdot x_2 \cdot x_3 \cdots x_n}{x_{n+1}} = 1.
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Đề bài chính thức không ghi người đề xuất.*

**Lời giải.** Giả sử $$n > 1$$. Chú ý rằng ta có thể thay $$n$$ bởi một ước nguyên tố $$p$$ bất kỳ của $$n$$. Hơn nữa, $$a$$ và $$b$$ phải nguyên tố cùng nhau, vì nếu không thì các số không chia hết cho $$\gcd(a, b)$$ không thể biểu diễn dưới dạng $$a x^n + b y^n$$.

- Nếu $$p = 2$$, thì $$a x^2 + b y^2$$ không nhận hết các số dư theo môđun $$8$$. Thật vậy, nếu chẳng hạn $$b$$ chẵn thì $$a x^2$$ nhận nhiều nhất $$3$$ số dư môđun $$8$$, còn $$b y^2$$ nhận nhiều nhất $$2$$ số dư, nên $$a x^2 + b y^2$$ nhận nhiều nhất $$3 \times 2 = 6$$ số dư. Nếu cả $$a$$ và $$b$$ đều lẻ thì $$a x^2 + b y^2 \equiv x^2 \pm y^2 \pmod{4}$$; biểu thức $$x^2 + y^2$$ không bao giờ đồng dư $$3 \pmod{4}$$, còn $$x^2 - y^2$$ không bao giờ đồng dư $$2 \pmod{4}$$.
- Xét trường hợp $$p \ge 3$$. Các lũy thừa bậc $$p$$ nhận đúng $$p$$ số dư phân biệt theo môđun $$p^2$$. Thật vậy, $$(x + kp)^p \equiv x^p \pmod{p^2}$$, và các số $$0^p, 1^p, \ldots, (p - 1)^p$$ đôi một phân biệt ngay cả theo môđun $$p$$. Do đó $$a x^p + b y^p$$ nhận nhiều nhất $$p^2$$ số dư phân biệt môđun $$p^2$$.
  - Nếu nó nhận ít hơn $$p^2$$ số dư phân biệt môđun $$p^2$$, ta có vô hạn số không biểu diễn được.
  - Nếu nó nhận đủ $$p^2$$ số dư phân biệt môđun $$p^2$$, thì $$a x^p + b y^p$$ chia hết cho $$p^2$$ chỉ khi cả $$x$$ và $$y$$ đều chia hết cho $$p$$ (ứng với cặp số dư $$(0, 0)$$). Nhưng khi đó $$a x^p + b y^p$$ lại chia hết cho $$p^p$$ (và do đó chia hết cho $$p^3$$). Suy ra mọi số đồng dư $$p^2 \pmod{p^3}$$ đều không biểu diễn được — mâu thuẫn.

Vậy $$n = 1$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Đề bài chính thức không ghi người đề xuất.*

**Lời giải 1.** Xét ma trận đối xứng

$$
A = \begin{pmatrix} 1 & a & b \\ a & 1 & c \\ b & c & 1 \end{pmatrix}.
$$

Theo giả thiết ta có $$\det A \ge 0$$ và $$\det \begin{pmatrix} 1 & a \\ a & 1 \end{pmatrix}, \det \begin{pmatrix} 1 & b \\ b & 1 \end{pmatrix}, \det \begin{pmatrix} 1 & c \\ c & 1 \end{pmatrix} \ge 0$$. Do đó $$A$$ nửa xác định dương, nên $$A = B^2$$ với một ma trận thực đối xứng $$B$$ nào đó.

Gọi các hàng của $$B$$ là $$x, y, z$$. Khi đó $$\lvert x \rvert = \lvert y \rvert = \lvert z \rvert = 1$$, $$a = x \cdot y$$, $$b = y \cdot z$$ và $$c = z \cdot x$$. Xét các lũy thừa tenxơ bậc $$n$$ là $$X = x^{\otimes n}$$, $$Y = y^{\otimes n}$$, $$Z = z^{\otimes n}$$ trong $$\mathbb{R}^{3^n}$$. Khi đó $$\lvert X \rvert = \lvert Y \rvert = \lvert Z \rvert = 1$$, $$X \cdot Y = a^n$$, $$Y \cdot Z = b^n$$ và $$Z \cdot X = c^n$$.

Do đó ma trận

$$
\begin{pmatrix} 1 & a^n & b^n \\ a^n & 1 & c^n \\ b^n & c^n & 1 \end{pmatrix},
$$

là ma trận Gram của ba vectơ trong $$\mathbb{R}^{3^n}$$, nên nửa xác định dương. Định thức của nó là $$1 + 2(abc)^n - a^{2n} - b^{2n} - c^{2n} \ge 0$$.

**Lời giải 2.** Điều kiện đã cho có thể viết lại dưới dạng

$$
(a - bc)^2 \le (1 - b^2)(1 - c^2). \tag{1}
$$

Theo bất đẳng thức Cauchy–Schwarz,

$$
\begin{aligned}
\bigl(a^{n-1} + a^{n-2} bc + \cdots + b^{n-1} c^{n-1}\bigr)^2 &\le \bigl(\lvert a \rvert^{n-1} + \lvert a \rvert^{n-2} \lvert bc \rvert + \cdots + \lvert bc \rvert^{n-1}\bigr)^2 \\
&\le \bigl(1 + \lvert bc \rvert + \cdots + \lvert bc \rvert^{n-1}\bigr)^2 \\
&\le \bigl(1 + \lvert b \rvert^2 + \cdots + \lvert b \rvert^{2(n-1)}\bigr)\bigl(1 + \lvert c \rvert^2 + \cdots + \lvert c \rvert^{2(n-1)}\bigr).
\end{aligned}
$$

Nhân bất đẳng thức này với (1), ta thu được

$$
\begin{aligned}
(a - bc)^2\bigl(a^{n-1} + a^{n-2} bc + \cdots + b^{n-1} c^{n-1}\bigr)^2 &\le \bigl((1 - b^2)(1 + \lvert b \rvert^2 + \cdots + \lvert b \rvert^{2(n-1)})\bigr)\bigl((1 - c^2)(1 + \lvert c \rvert^2 + \cdots + \lvert c \rvert^{2(n-1)})\bigr), \\
(a^n - b^n c^n)^2 &\le (1 - b^{2n})(1 - c^{2n}), \\
1 + 2(abc)^n &\ge a^{2n} + b^{2n} + c^{2n}.
\end{aligned}
$$
</details>

<p class="mp-credit">Nguồn: IMC 2010, Blagoevgrad, Bulgaria, Day 1, July 26, 2010, imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
