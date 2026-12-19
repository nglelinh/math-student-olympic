---
layout: page
title: "IMC 1999, ngày thi thứ nhất (Keszthely, 29/7–2/8/1999)"
lang: vi
permalink: /de-thi/imc/imc-1999-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1999, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, Keszthely, 29/7–2/8/1999 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** a) Chứng minh rằng với mọi $$m \in \mathbb{N}$$, tồn tại ma trận thực $$A$$ cỡ $$m \times m$$ thỏa mãn $$A^3 = A + I$$, với $$I$$ là ma trận đơn vị cỡ $$m \times m$$. *(6 điểm)*

b) Chứng minh rằng $$\det A > 0$$ với mọi ma trận thực $$A$$ cỡ $$m \times m$$ thỏa mãn $$A^3 = A + I$$. *(14 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Có tồn tại song ánh $$\pi : \mathbb{N} \to \mathbb{N}$$ sao cho

$$
\sum_{n=1}^{\infty} \frac{\pi(n)}{n^2} < \infty
$$

hay không? *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Giả sử hàm $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn bất đẳng thức

$$
\left\vert \sum_{k=1}^{n} 3^k \bigl(f(x + ky) - f(x - ky)\bigr) \right\vert \le 1 \tag{1}
$$

với mọi số nguyên dương $$n$$ và mọi $$x, y \in \mathbb{R}$$. Chứng minh rằng $$f$$ là hàm hằng. *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Tìm mọi hàm đơn điệu ngặt $$f : (0, +\infty) \to (0, +\infty)$$ sao cho $$f\left(\frac{x^2}{f(x)}\right) \equiv x$$. *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Trên lưới ô vuông $$n \times n$$ người ta đánh dấu $$2n$$ điểm. Chứng minh rằng tồn tại $$k > 1$$ và $$2k$$ điểm đánh dấu phân biệt $$a_1, \ldots, a_{2k}$$ sao cho $$a_1, a_2$$ cùng hàng; $$a_2, a_3$$ cùng cột; ...; $$a_{2k-1}, a_{2k}$$ cùng hàng; và $$a_{2k}, a_1$$ cùng cột. *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** a) Với mỗi $$1 < p < \infty$$, hãy tìm hằng số $$c_p < \infty$$ sao cho: với mọi hàm khả vi liên tục $$f : [-1, 1] \to \mathbb{R}$$ thỏa $$f(1) > f(-1)$$ và $$\vert f'(y)\vert \le 1$$ trên $$[-1, 1]$$, tồn tại $$x \in [-1, 1]$$ có $$f'(x) > 0$$ và

$$
\vert f(y) - f(x)\vert \le c_p (f'(x))^{1/p} \vert y - x\vert \qquad \forall y \in [-1, 1].
$$

*(10 điểm)*

b) Có tồn tại hằng số như thế khi $$p = 1$$ không? *(10 điểm)*
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** a) Ma trận đường chéo $$A = \lambda I$$ thỏa $$A^3 = A + I$$ khi và chỉ khi $$\lambda^3 = \lambda + 1$$, vì $$A^3 - A - I = (\lambda^3 - \lambda - 1)I$$. Phương trình bậc ba này luôn có ít nhất một nghiệm thực.

b) Đa thức $$p(x) = x^3 - x - 1$$ có một nghiệm thực dương $$\lambda_1$$ (do $$p(0) = -1 < 0$$) và hai nghiệm phức liên hợp $$\lambda_2, \lambda_3$$ (biệt thức là $$\left(\frac{-1}{3}\right)^3 + \left(\frac{-1}{2}\right)^2 = \frac{23}{108} > 0$$, hoặc xét cực trị địa phương).

Mọi giá trị riêng của $$A$$ đều thuộc $$\{\lambda_1, \lambda_2, \lambda_3\}$$. Vì $$A$$ là ma trận thực nên hai nghiệm liên hợp $$\lambda_2, \lambda_3$$ có cùng bội đại số $$\beta$$; gọi bội của $$\lambda_1$$ là $$\alpha$$. Khi đó

$$
\det A = \lambda_1^\alpha \lambda_2^\beta \lambda_3^\beta = \lambda_1^\alpha (\lambda_2 \lambda_3)^\beta > 0,
$$

vì $$\lambda_1 > 0$$ và $$\lambda_2 \lambda_3 = \vert\lambda_2\vert^2 > 0$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải 1.** Không tồn tại. Với mọi hoán vị $$\pi$$ của $$\mathbb{N}$$ và mọi $$N \in \mathbb{N}$$, xét $$2N$$ số $$\pi(N + 1), \ldots, \pi(3N)$$. Trong đó có nhiều nhất $$N$$ số $$\le N$$, nên có ít nhất $$N$$ số $$> N$$. Vì vậy

$$
\sum_{n=N+1}^{3N} \frac{\pi(n)}{n^2} \ge \frac{1}{(3N)^2} \sum_{n=N+1}^{3N} \pi(n) > \frac{1}{9N^2} \cdot N^2 = \frac{1}{9}.
$$

Do đó chuỗi phân kỳ.

**Lời giải 2.** Với mọi $$n \in \mathbb{N}$$, vì $$\pi(1), \ldots, \pi(n)$$ là $$n$$ số nguyên dương phân biệt nên $$\pi(1) + \cdots + \pi(n) \ge 1 + \cdots + n = \frac{n(n+1)}{2}$$. Áp dụng phép biến đổi Abel:

$$
\begin{aligned}
\sum_{n=1}^{\infty} \frac{\pi(n)}{n^2} &= \sum_{n=1}^{\infty} (\pi(1) + \cdots + \pi(n)) \left(\frac{1}{n^2} - \frac{1}{(n + 1)^2}\right) \\
&\ge \sum_{n=1}^{\infty} \frac{n(n + 1)}{2} \cdot \frac{2n + 1}{n^2 (n + 1)^2} = \sum_{n=1}^{\infty} \frac{2n + 1}{2n(n + 1)} \ge \sum_{n=1}^{\infty} \frac{1}{n + 1} = \infty.
\end{aligned}
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Thay $$n$$ bởi $$n - 1$$ trong (1):

$$
\left\vert \sum_{k=1}^{n-1} 3^k \bigl(f(x + ky) - f(x - ky)\bigr) \right\vert \le 1. \tag{2}
$$

Trừ (2) khỏi (1) và dùng bất đẳng thức tam giác:

$$
\bigl\vert3^n (f(x + ny) - f(x - ny))\bigr\vert \le 2 \implies \vert f(x + ny) - f(x - ny)\vert \le \frac{2}{3^n}. \tag{3}
$$

Với mọi $$u, v \in \mathbb{R}$$ và mọi $$n \in \mathbb{N}$$, chọn $$x = \frac{u + v}{2}$$ và $$y = \frac{v - u}{2n}$$ để có $$x - ny = u$$ và $$x + ny = v$$. Khi đó (3) cho ta

$$
\vert f(u) - f(v)\vert \le \frac{2}{3^n}.
$$

Cho $$n \to \infty$$ ta được $$f(u) = f(v)$$, vậy $$f$$ là hàm hằng.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Đặt $$g(x) = \frac{f(x)}{x}$$. Phương trình trở thành $$g\left(\frac{x}{g(x)}\right) = g(x)$$. Bằng quy nạp thu được $$g\left(\frac{x}{g^n(x)}\right) = g(x)$$, tức là

$$
f\left(\frac{x}{g^n(x)}\right) = \frac{x}{g^{n-1}(x)}, \qquad n \in \mathbb{N}. \tag{1}
$$

Mặt khác, thay $$x$$ bởi $$f(x)$$ trong phương trình ban đầu và dùng tính đơn ánh của $$f$$, ta được $$\frac{f^2(x)}{f(f(x))} = x$$, tức là $$g(xg(x)) = g(x)$$. Quy nạp tiếp suy ra $$g(xg^n(x)) = g(x)$$, viết lại là

$$
f(xg^n(x)) = xg^{n-1}(x), \qquad n \in \mathbb{N}. \tag{2}
$$

Đặt $$f^{(m)} = \underbrace{f \circ f \circ \cdots \circ f}_{m\text{ lần}}$$. Từ (1) và (2) suy ra

$$
f^{(m)}(xg^n(x)) = xg^{n-m}(x), \qquad m, n \in \mathbb{N}. \tag{3}
$$

Giả sử phản chứng $$g(x_1) < g(x_2)$$. Ta chọn $$n \in \mathbb{N}$$ đủ lớn để $$x_1 g^n(x_1) \le x_2 g^n(x_2)$$. Khi $$m$$ chẵn thì $$f^{(m)}$$ là hàm tăng ngặt, nên từ (3) suy ra $$x_1^m g^{n-m}(x_1) \le x_2^m g^{n-m}(x_2)$$ *(bản gốc viết vậy khi áp dụng (3) cho $$m$$ chẵn)*. Tuy nhiên khi $$n$$ cố định và $$m$$ đủ lớn, bất đẳng thức ngược lại xảy ra, mâu thuẫn. Do đó $$g$$ là hằng số, tức là $$f(x) = Cx$$ với $$C > 0$$.

Thử lại trực tiếp thấy mọi hàm $$f(x) = Cx$$ ($$C > 0$$) đều thỏa mãn.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải 1.** Ta chứng minh kết quả mạnh hơn: với mọi lưới $$n \times k$$ có ít nhất $$n + k$$ điểm đánh dấu, luôn chọn được dãy điểm như yêu cầu.

Nếu tồn tại hàng hoặc cột chứa nhiều nhất $$1$$ điểm đánh dấu thì xóa hàng hoặc cột đó; khi ấy $$n + k$$ giảm $$1$$ còn số điểm đánh dấu giảm nhiều nhất $$1$$, nên điều kiện vẫn bảo toàn. Lặp lại cho đến khi mỗi hàng và mỗi cột còn lại đều có ít nhất $$2$$ điểm đánh dấu. (Do giả thiết có ít nhất $$2$$ điểm nên quá trình không xóa hết điểm.)

Xây dựng dãy điểm đánh dấu $$b_1, b_2, \ldots$$: chọn $$b_1$$ tùy ý; với mỗi $$n \ge 1$$, chọn $$b_{2n}$$ là một điểm đánh dấu khác cùng hàng với $$b_{2n-1}$$, và $$b_{2n+1}$$ là một điểm đánh dấu khác cùng cột với $$b_{2n}$$.

Gọi $$m$$ là chỉ số nhỏ nhất sao cho $$b_m = b_l$$ với một chỉ số $$l < m$$ nào đó.
- Nếu $$m - l$$ chẵn, các đoạn $$b_l b_{l+1}, b_{l+1} b_{l+2}, \ldots, b_{m-1} b_m$$ xen kẽ ngang và dọc. Chọn $$2k = m - l$$ và $$(a_1, \ldots, a_{2k}) = (b_l, \ldots, b_{m-1})$$ (nếu $$l$$ lẻ) hoặc $$(b_{l+1}, \ldots, b_m)$$ (nếu $$l$$ chẵn).
- Nếu $$m - l$$ lẻ, thì $$b_l = b_m$$, $$b_{l+1}$$ và $$b_{m-1}$$ cùng hàng hoặc cùng cột. Chọn $$2k = m - l - 1$$ và $$(a_1, \ldots, a_{2k}) = (b_{l+1}, \ldots, b_{m-1})$$ (nếu $$l$$ chẵn) hoặc $$(b_{l+2}, \ldots, b_{m-1}, b_{l+1})$$ (nếu $$l$$ lẻ).

**Lời giải 2.** Xét đồ thị hai phía $$G$$ có tập đỉnh gồm $$n$$ hàng và $$n$$ cột của lưới; nối hàng $$r$$ với cột $$c$$ nếu ô $$(r, c)$$ được đánh dấu.

Đồ thị $$G$$ có $$2n$$ đỉnh và $$2n$$ cạnh. Vì mọi đồ thị $$N$$ đỉnh không có chu trình chỉ có tối đa $$N - 1$$ cạnh, nên $$G$$ phải chứa một chu trình. Chu trình này xen kẽ giữa hàng và cột, và các giao điểm tương ứng lập thành dãy $$2k$$ điểm đánh dấu cần tìm.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** a) Đặt $$g(x) = \max(0, f'(x))$$. Vì $$0 < \int_{-1}^{1} f'(x)\,dx = \int_{-1}^{1} g(x)\,dx + \int_{-1}^{1} (f'(x) - g(x))\,dx$$, ta suy ra

$$
\int_{-1}^{1} \vert f'(x)\vert\,dx = \int_{-1}^{1} g(x)\,dx + \int_{-1}^{1} (g(x) - f'(x))\,dx < 2 \int_{-1}^{1} g(x)\,dx.
$$

Giả sử phản chứng không tồn tại $$x \in [-1, 1]$$ thỏa mãn với hằng số $$c$$. Với mỗi $$t > 0$$ và mỗi $$x$$ có $$g(x) > t$$, tồn tại đoạn $$I_x = [x, y]$$ (hoặc $$[y, x]$$) sao cho $$\vert f(y) - f(x)\vert > c g(x)^{1/p} \vert y - x\vert > c t^{1/p} \vert I_x\vert$$. Chọn các đoạn rời nhau $$I_{x_i}$$ phủ ít nhất $$\frac{1}{3}$$ độ đo của tập $$\{g > t\}$$, và đặt $$I = \bigcup_i I_{x_i}$$. Khi đó

$$
c t^{1/p} \vert I\vert \le \int_I \vert f'(x)\vert\,dx \le \int_{-1}^{1} \vert f'(x)\vert\,dx < 2 \int_{-1}^{1} g(x)\,dx,
$$

suy ra

$$
\vert\{g > t\}\vert \le 3\vert I\vert < \frac{6}{c} t^{-1/p} \int_{-1}^{1} g(x)\,dx.
$$

Lấy tích phân theo $$t \in (0, 1]$$:

$$
\int_{-1}^{1} g(x)\,dx = \int_{0}^{1} \vert\{g > t\}\vert\,dt < \frac{6}{c} \cdot \frac{p}{p - 1} \int_{-1}^{1} g(x)\,dx,
$$

mâu thuẫn nếu chọn $$c_p = \frac{6p}{p - 1}$$.

b) Không. Với mọi $$c > 1$$, đặt $$\alpha = 1/c$$ và chọn $$0 < \varepsilon < 1$$ sao cho $$\left(\frac{1 + \varepsilon}{2\varepsilon}\right)^{-\alpha} < \frac{1}{4}$$. Chọn hàm chẵn liên tục $$g : [-1, 1] \to [-1, 1]$$ có $$g(x) = -1$$ khi $$\vert x\vert \le \varepsilon$$ và $$0 \le g(x) < \alpha \left(\frac{\vert x\vert + \varepsilon}{2\varepsilon}\right)^{-\alpha - 1}$$ khi $$\varepsilon < \vert x\vert \le 1$$ sao cho

$$
\int_{\varepsilon}^{1} g(t)\,dt > -\frac{\varepsilon}{2} + \int_{\varepsilon}^{1} \alpha\left(\frac{t + \varepsilon}{2\varepsilon}\right)^{-\alpha - 1} dt = -\frac{\varepsilon}{2} + 2\varepsilon\left(1 - \left(\frac{1 + \varepsilon}{2\varepsilon}\right)^{-\alpha}\right) > \varepsilon.
$$

Đặt $$f(x) = \int_0^x g(t)\,dt$$. Khi đó $$f(1) - f(-1) \ge -2\varepsilon + 2 \int_{\varepsilon}^{1} g(t)\,dt > 0$$. Nếu $$\varepsilon < x < 1$$, lấy $$y = -\varepsilon$$ thì

$$
\vert f(x) - f(y)\vert \ge 2\varepsilon - \int_{\varepsilon}^{x} g(t)\,dt \ge 2\varepsilon - \int_{\varepsilon}^{x} \alpha\left(\frac{t + \varepsilon}{2\varepsilon}\right)^{-\alpha - 1} dt = 2\varepsilon\left(\frac{x + \varepsilon}{2\varepsilon}\right)^{-\alpha} > \frac{g(x)\vert x - y\vert}{\alpha} = c f'(x)\vert x - y\vert.
$$

Trường hợp $$-1 < x < -\varepsilon$$ xét đối xứng với $$y = \varepsilon$$.
</details>

<p class="mp-credit">Nguồn: IMC 1999 (6th IMC), Keszthely, Hungary, Day 1, July 29–August 2, 1999, Problems and Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
