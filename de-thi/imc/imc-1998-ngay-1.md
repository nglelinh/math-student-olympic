---
layout: page
title: "IMC 1998, ngày thi thứ nhất (Blagoevgrad, 29/7–3/8/1998)"
lang: vi
permalink: /de-thi/imc/imc-1998-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1998, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, Blagoevgrad, 29/7–3/8/1998 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** *(20 điểm)* Cho $$V$$ là một không gian vectơ thực $$10$$ chiều, và $$U_1, U_2$$ là hai không gian con tuyến tính sao cho $$U_1 \subseteq U_2$$, $$\dim_{\mathbb{R}} U_1 = 3$$ và $$\dim_{\mathbb{R}} U_2 = 6$$. Gọi $$\mathcal{E}$$ là tập tất cả các ánh xạ tuyến tính $$T : V \to V$$ có $$U_1$$ và $$U_2$$ là các không gian con bất biến (tức là $$T(U_1) \subseteq U_1$$ và $$T(U_2) \subseteq U_2$$). Tính số chiều của $$\mathcal{E}$$ như một không gian vectơ thực.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Chứng minh rằng mệnh đề sau đúng với $$n = 3$$ *(5 điểm)* và $$n = 5$$ *(7 điểm)*, và sai với $$n = 4$$ *(8 điểm)*:

"Với mọi hoán vị $$\pi_1$$ của $$\{1, 2, \ldots, n\}$$ khác phép đồng nhất, tồn tại một hoán vị $$\pi_2$$ sao cho mọi hoán vị $$\pi$$ đều có thể thu được từ $$\pi_1$$ và $$\pi_2$$ chỉ bằng các phép hợp (ví dụ $$\pi = \pi_1 \circ \pi_1 \circ \pi_2 \circ \pi_1$$)."
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$f(x) = 2x(1 - x)$$, $$x \in \mathbb{R}$$. Định nghĩa

$$
f_n = \underbrace{f \circ \cdots \circ f}_{n}.
$$

a) *(10 điểm)* Tìm $$\lim_{n \to \infty} \int_0^1 f_n(x)\,dx$$.

b) *(10 điểm)* Tính $$\int_0^1 f_n(x)\,dx$$ với $$n = 1, 2, \ldots$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** *(20 điểm)* Hàm số $$f : \mathbb{R} \to \mathbb{R}$$ khả vi hai lần và thỏa mãn $$f(0) = 2$$, $$f'(0) = -2$$ và $$f(1) = 1$$. Chứng minh rằng tồn tại số thực $$\xi \in (0, 1)$$ sao cho

$$
f(\xi) \cdot f'(\xi) + f''(\xi) = 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$P$$ là một đa thức đại số bậc $$n$$ có hệ số thực và tất cả các nghiệm đều thực.

a) *(15 điểm)* Chứng minh rằng với mọi số thực $$x$$, ta có bất đẳng thức:

$$
(n - 1)(P'(x))^2 \ge n P(x) P''(x). \tag{2}
$$

b) *(5 điểm)* Xét các trường hợp xảy ra dấu bằng.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$f : [0, 1] \to \mathbb{R}$$ là một hàm liên tục có tính chất: với mọi $$x, y \in [0, 1]$$,

$$
xf(y) + yf(x) \le 1.
$$

a) *(15 điểm)* Chứng minh rằng

$$
\int_0^1 f(x)\,dx \le \frac{\pi}{4}.
$$

b) *(5 điểm)* Tìm một hàm thỏa mãn điều kiện để xảy ra đẳng thức.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Trước hết chọn một cơ sở $$\{v_1, v_2, v_3\}$$ của $$U_1$$. Mở rộng cơ sở này bằng các vectơ $$v_4, v_5, v_6$$ để được một cơ sở của $$U_2$$. Tiếp tục mở rộng cơ sở của $$U_2$$ bằng các vectơ $$v_7, \ldots, v_{10}$$ để được một cơ sở của $$V$$.

Cho $$T \in \mathcal{E}$$ là một tự đồng cấu nhận $$U_1$$ và $$U_2$$ làm không gian con bất biến. Khi đó ma trận của $$T$$ trong cơ sở $$\{v_1, \ldots, v_{10}\}$$ có dạng

$$
\begin{bmatrix}
* & * & * & * & * & * & * & * & * & * \\
* & * & * & * & * & * & * & * & * & * \\
* & * & * & * & * & * & * & * & * & * \\
0 & 0 & 0 & * & * & * & * & * & * & * \\
0 & 0 & 0 & * & * & * & * & * & * & * \\
0 & 0 & 0 & * & * & * & * & * & * & * \\
0 & 0 & 0 & 0 & 0 & 0 & * & * & * & * \\
0 & 0 & 0 & 0 & 0 & 0 & * & * & * & * \\
0 & 0 & 0 & 0 & 0 & 0 & * & * & * & * \\
0 & 0 & 0 & 0 & 0 & 0 & * & * & * & *
\end{bmatrix}.
$$

Số chiều là tổng số vị trí tùy ý $$*$$:

$$
\dim_{\mathbb{R}} \mathcal{E} = 9 + 18 + 40 = 67.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Gọi $$S_n$$ là nhóm các hoán vị của $$\{1, 2, \ldots, n\}$$.

1) Khi $$n = 3$$ mệnh đề hiển nhiên: nếu $$x = (12)$$ thì chọn $$y = (123)$$; nếu $$x = (123)$$ thì chọn $$y = (12)$$. (Các phần tử cùng kiểu xích xử lý tương tự.)

2) Khi $$n = 4$$: xét $$x = (12)(34)$$. Giả sử tồn tại $$y \in S_4$$ sao cho $$S_4 = \langle x, y \rangle$$. Xét nhóm con chuẩn tắc

$$
K = \{\mathrm{id}, (12)(34), (13)(24), (14)(23)\}.
$$

Vì $$x \in K$$ và $$x, y$$ sinh toàn bộ $$S_4$$, nên nhóm thương $$S_4/K$$ chỉ gồm các lũy thừa của $$\bar{y} = yK$$, tức là $$S_4/K$$ là nhóm cyclic. Tuy nhiên dễ thấy nhóm thương này có bậc $$6$$ và không giao hoán (thực chất đẳng cấu với $$S_3$$), mâu thuẫn.

3) Khi $$n = 5$$:

a) Nếu $$x = (12)$$, chọn $$y = (12345)$$.

b) Nếu $$x = (123)$$, chọn $$y = (124)(35)$$. Khi đó $$y^3 x y^3 = (125)$$ và $$y^4 = (124)$$. Do đó $$(123), (124), (125) \in \langle x, y \rangle$$. Vì ba xích này sinh nhóm thay phiên $$A_5$$, ta có $$A_5 \subset \langle x, y \rangle$$. Hơn nữa $$y$$ là hoán vị lẻ, suy ra $$\langle x, y \rangle = S_5$$.

c) Nếu $$x = (123)(45)$$, như trong câu b) ta có thể chọn $$y = (124)$$.

d) Nếu $$x = (1234)$$, chọn $$y = (12345)$$. Khi đó $$(yx)^3 = (24) \in \langle x, y \rangle$$, $$x^2(24) = (13) \in \langle x, y \rangle$$ và $$y^2 = (13524) \in \langle x, y \rangle$$. Vì $$(13)$$ và $$(13524)$$ sinh $$S_5$$ nên $$\langle x, y \rangle = S_5$$.

e) Nếu $$x = (12)(34)$$, chọn $$y = (1354)$$. Khi đó $$y^2 x = (125)$$, $$y^3 x = (124)(53)$$ và theo câu c) ta được $$S_5 = \langle x, y \rangle$$.

f) Nếu $$x = (12345)$$, rõ ràng có thể chọn $$y = (12)$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** a) Cố định $$x = x_0 \in (0, 1)$$. Đặt $$x_n = f_n(x_0)$$ với $$n = 1, 2, \ldots$$. Dễ thấy $$x_1 \in (0, 1/2]$$, $$x_1 \le f(x_1) \le 1/2$$ và bằng quy nạp $$x_n \le f(x_n) \le 1/2$$. Vậy $$(x_n)$$ là dãy không giảm bị chặn trên; giới hạn $$l = \lim_{n \to \infty} x_n$$ thỏa $$l = 2l(1 - l)$$ nên $$l = 1/2$$. Theo định lý hội tụ đơn điệu,

$$
\lim_{n \to \infty} \int_0^1 f_n(x)\,dx = \frac{1}{2}.
$$

b) Ta chứng minh bằng quy nạp rằng

$$
f_n(x) = \frac{1}{2} - 2^{2^n - 1} \left(x - \frac{1}{2}\right)^{2^n} \tag{1}
$$

đúng với mọi $$n = 1, 2, \ldots$$. Với $$n = 1$$ điều này đúng vì $$f(x) = 2x(1 - x) = \frac{1}{2} - 2\left(x - \frac{1}{2}\right)^2$$. Giả sử (1) đúng với $$n = k$$, khi đó

$$
\begin{aligned}
f_{k+1}(x) = f_k(f(x)) &= \frac{1}{2} - 2^{2^k - 1}\left(\left(\frac{1}{2} - 2\left(x - \frac{1}{2}\right)^2\right) - \frac{1}{2}\right)^{2^k} \\
&= \frac{1}{2} - 2^{2^k - 1}\left(-2\left(x - \frac{1}{2}\right)^2\right)^{2^k} \\
&= \frac{1}{2} - 2^{2^{k+1} - 1}\left(x - \frac{1}{2}\right)^{2^{k+1}},
\end{aligned}
$$

chính là (1) với $$n = k + 1$$.

Sử dụng (1), ta tính được tích phân:

$$
\int_0^1 f_n(x)\,dx = \left[\frac{1}{2}x - \frac{2^{2^n - 1}}{2^n + 1}\left(x - \frac{1}{2}\right)^{2^n + 1}\right]_{x=0}^{1} = \frac{1}{2} - \frac{1}{2(2^n + 1)}.
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Xét hàm số

$$
g(x) = \frac{1}{2} f^2(x) + f'(x).
$$

Vì $$g(0) = 0$$ và $$g'(x) = f(x) f'(x) + f''(x)$$, theo định lý Rolle chỉ cần chứng minh tồn tại $$0 < \eta \le 1$$ sao cho $$g(\eta) = 0$$.

a) Nếu $$f$$ không có nghiệm trên $$[0, 1]$$, xét

$$
h(x) = \frac{x}{2} - \frac{1}{f(x)}.
$$

Vì $$h(0) = h(1) = -\frac{1}{2}$$, tồn tại $$\eta \in (0, 1)$$ sao cho $$h'(\eta) = 0$$. Mà $$g = f^2 \cdot h'$$, nên $$g(\eta) = 0$$.

b) Nếu $$f$$ có ít nhất một nghiệm trong $$[0, 1]$$, gọi $$z_1$$ là nghiệm nhỏ nhất và $$z_2$$ là nghiệm lớn nhất (tập nghiệm đóng). Theo giả thiết, $$0 < z_1 \le z_2 < 1$$.

Hàm $$f$$ dương trên $$[0, z_1)$$ và $$(z_2, 1]$$, suy ra $$f'(z_1) \le 0$$ và $$f'(z_2) \ge 0$$. Vậy $$g(z_1) = f'(z_1) \le 0$$ và $$g(z_2) = f'(z_2) \ge 0$$. Theo định lý giá trị trung gian, tồn tại $$\eta \in [z_1, z_2]$$ sao cho $$g(\eta) = 0$$.

*Nhận xét.* Với hàm $$f(x) = \frac{2}{x + 1}$$, mọi giả thiết đều thỏa và $$f \cdot f' + f'' \equiv 0$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Khi $$n = 1$$ hai vế của (2) đều đồng nhất bằng $$0$$. Giả sử $$n > 1$$. Gọi $$x_1, \ldots, x_n$$ là các nghiệm thực của $$P$$. Rõ ràng (2) đúng khi $$x = x_i$$ ($$i = 1, \ldots, n$$), và dấu bằng xảy ra khi và chỉ khi $$P'(x_i) = 0$$, tức là $$x_i$$ là nghiệm bội của $$P$$.

Bây giờ giả sử $$x$$ không phải là nghiệm của $$P$$. Dùng các đẳng thức

$$
\frac{P'(x)}{P(x)} = \sum_{i=1}^{n} \frac{1}{x - x_i}, \qquad \frac{P''(x)}{P(x)} = \sum_{1 \le i < j \le n} \frac{2}{(x - x_i)(x - x_j)},
$$

ta tìm được

$$
(n - 1)\left(\frac{P'(x)}{P(x)}\right)^2 - n\frac{P''(x)}{P(x)} = \sum_{i=1}^{n} \frac{n - 1}{(x - x_i)^2} - \sum_{1 \le i < j \le n} \frac{2}{(x - x_i)(x - x_j)} = \sum_{1 \le i < j \le n} \left(\frac{1}{x - x_i} - \frac{1}{x - x_j}\right)^2 \ge 0.
$$

Điều này chứng minh (2). Để dấu bằng xảy ra với mọi số thực $$x$$, điều kiện cần là $$x_1 = x_2 = \cdots = x_n$$. Thử lại trực tiếp thấy nếu $$P(x) = c(x - x_1)^n$$ thì (2) trở thành đồng nhất thức.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** a) Thực hiện phép đổi biến $$x = \sin\theta$$ và $$x = \cos\theta$$, ta thấy tích phân bằng

$$
\int_0^{\pi/2} f(\sin\theta)\cos\theta\,d\theta
$$

và cũng bằng

$$
\int_0^{\pi/2} f(\cos\theta)\sin\theta\,d\theta.
$$

Cộng hai biểu thức và áp dụng giả thiết với $$x = \sin\theta$$, $$y = \cos\theta$$:

$$
2\int_0^1 f(x)\,dx = \int_0^{\pi/2} \bigl(\sin\theta\, f(\cos\theta) + \cos\theta\, f(\sin\theta)\bigr)\,d\theta \le \int_0^{\pi/2} 1\,d\theta = \frac{\pi}{2},
$$

suy ra $$\int_0^1 f(x)\,dx \le \frac{\pi}{4}$$.

b) Chọn $$f(x) = \sqrt{1 - x^2}$$. Nếu $$x = \sin\theta$$ và $$y = \sin\phi$$ ($$\theta, \phi \in [0, \pi/2]$$) thì

$$
xf(y) + yf(x) = \sin\theta\cos\phi + \sin\phi\cos\theta = \sin(\theta + \phi) \le 1,
$$

và rõ ràng $$\int_0^1 \sqrt{1 - x^2}\,dx = \frac{\pi}{4}$$.
</details>

<p class="mp-credit">Nguồn: IMC 1998 (5th IMC), Blagoevgrad, Bulgaria, Day 1, July 29–August 3, 1998, Problems and Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
