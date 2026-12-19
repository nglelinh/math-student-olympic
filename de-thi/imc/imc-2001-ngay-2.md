---
layout: page
title: "IMC 2001, ngày thi thứ hai (Prague, 19–25/7/2001)"
lang: vi
permalink: /de-thi/imc/imc-2001-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2001, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 19&ndash;25/7/2001 (Prague) &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$r, s \ge 1$$ là các số nguyên và $$a_0, a_1, \ldots, a_{r-1}, b_0, b_1, \ldots, b_{s-1}$$ là các số thực không âm sao cho

$$
(a_0 + a_1 x + a_2 x^2 + \cdots + a_{r-1} x^{r-1} + x^r)(b_0 + b_1 x + b_2 x^2 + \cdots + b_{s-1} x^{s-1} + x^s) = 1 + x + x^2 + \cdots + x^{r+s-1} + x^{r+s}.
$$

Chứng minh rằng mỗi $$a_i$$ và mỗi $$b_j$$ đều bằng $$0$$ hoặc $$1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$a_0 = \sqrt{2}$$, $$b_0 = 2$$, $$a_{n+1} = \sqrt{2 - \sqrt{4 - a_n^2}}$$, $$b_{n+1} = \dfrac{2b_n}{2 + \sqrt{4 + b_n^2}}$$.

(a) Chứng minh rằng các dãy $$(a_n)$$, $$(b_n)$$ giảm và hội tụ về $$0$$.

(b) Chứng minh rằng dãy $$(2^n a_n)$$ tăng, dãy $$(2^n b_n)$$ giảm và hai dãy này hội tụ về cùng một giới hạn.

(c) Chứng minh rằng tồn tại hằng số dương $$C$$ sao cho với mọi $$n$$: $$0 < b_n - a_n < \dfrac{C}{8^n}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Tìm số điểm lớn nhất trên mặt cầu đơn vị bán kính $$1$$ trong $$\mathbb{R}^n$$ sao cho khoảng cách giữa hai điểm bất kỳ trong chúng lớn hơn hẳn $$\sqrt{2}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$A = (a_{k, \ell})_{k, \ell = 1, \ldots, n}$$ là một ma trận phức cỡ $$n \times n$$ sao cho với mọi $$m \in \{1, \ldots, n\}$$ và $$1 \le j_1 < \cdots < j_m \le n$$, định thức của ma trận con chính $$(a_{j_k, j_\ell})_{k, \ell = 1, \ldots, m}$$ bằng $$0$$. Chứng minh rằng $$A^n = 0$$ và tồn tại một hoán vị $$\sigma \in S_n$$ sao cho ma trận

$$
(a_{\sigma(k), \sigma(\ell)})_{k, \ell = 1, \ldots, n}
$$

có tất cả các phần tử khác không nằm phía trên đường chéo chính.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Chứng minh rằng không tồn tại hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(0) > 0$$ và

$$
f(x + y) \ge f(x) + y f(f(x)) \quad \text{với mọi } x, y \in \mathbb{R}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Với mỗi số nguyên dương $$n$$, đặt $$f_n(\vartheta) = \sin\vartheta \cdot \sin(2\vartheta) \cdot \sin(4\vartheta) \cdots \sin(2^n \vartheta)$$. Chứng minh rằng với mọi số thực $$\vartheta$$ và mọi $$n$$,

$$
\lvert f_n(\vartheta) \rvert \le \frac{2}{\sqrt{3}} \lvert f_n(\pi/3) \rvert.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Khai triển tích ở vế trái, ta thu được các đẳng thức:

$$
a_0 b_0 = 1, \qquad a_0 b_1 + a_1 b_0 = 1, \qquad \ldots
$$

Trong số đó có các phương trình

$$
a_0 + a_1 b_{s-1} + a_2 b_{s-2} + \cdots = 1
$$

và

$$
b_0 + b_1 a_{r-1} + b_2 a_{r-2} + \cdots = 1.
$$

Từ các phương trình này suy ra $$a_0, b_0 \le 1$$. Kết hợp với $$a_0 b_0 = 1$$, ta được $$a_0 = b_0 = 1$$.

Xét tiếp các phương trình còn lại, ta thấy mọi $$a_i$$ và mọi $$b_j$$ đều $$\le 1$$. Từ $$a_0 b_1 + a_1 b_0 = 1$$ suy ra trong hai số $$a_1, b_1$$ có một số bằng $$0$$ và số kia bằng $$1$$. Tiếp tục bằng quy nạp ta được điều phải chứng minh.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Rõ ràng $$a_1 = \sqrt{2 - \sqrt{2}} < \sqrt{2}$$ *(bản PDF gốc in nhầm là $$a_2 = \sqrt{2 - \sqrt{2}}$$)*. Vì hàm $$f(x) = \sqrt{2 - \sqrt{4 - x^2}}$$ đồng biến trên $$[0, 2]$$, từ $$a_0 > a_1$$ suy ra $$a_1 > a_2$$. Quy nạp đơn giản cho thấy $$(a_n)$$ là dãy giảm. Tương tự, $$(b_n)$$ giảm vì $$g(x) = \frac{2x}{2 + \sqrt{4 + x^2}} = 2 / \bigl(2/x + \sqrt{1 + 4/x^2}\bigr)$$ đồng biến. Bằng biến đổi đơn giản, ta có $$2f(x) > x$$ với mọi $$x \in (0, 2)$$, suy ra $$(2^n a_n)$$ tăng ngặt; và $$2g(x) < x$$ với mọi $$x \in (0, 2)$$, suy ra $$(2^n b_n)$$ giảm ngặt. Bằng quy nạp dễ thấy $$a_n^2 = \frac{4b_n^2}{4 + b_n^2}$$ với mọi $$n \ge 1$$. Vì giới hạn của dãy giảm các số dương $$(2^n b_n)$$ là hữu hạn nên

$$
\lim_{n \to \infty} 4^n a_n^2 = \lim_{n \to \infty} \frac{4 \cdot 4^n b_n^2}{4 + b_n^2} = \lim_{n \to \infty} 4^n b_n^2.
$$

Do đó hai giới hạn $$\lim 2^n a_n$$ và $$\lim 2^n b_n$$ bằng nhau và dương (vì $$(2^n a_n)$$ tăng ngặt). Sự tồn tại của hằng số $$C$$ suy ra trực tiếp từ đẳng thức

$$
2^n b_n - 2^n a_n = \left(4^n b_n^2 - \frac{4^{n+1} b_n^2}{4 + b_n^2}\right) / (2^n b_n + 2^n a_n) = \frac{(2^n b_n)^4}{4 + b_n^2} \cdot \frac{1}{4^n} \cdot \frac{1}{2^n(b_n + a_n)}
$$

và việc cả $$\lim 2^n b_n$$ lẫn $$\lim 2^n a_n$$ đều dương hữu hạn.

**Nhận xét.** Bài toán có thể giải ngắn gọn hơn bằng lượng giác khi nhận xét rằng $$a_n = 2\sin\frac{\pi}{2^{n+1}}$$ và $$b_n = 2\tan\frac{\pi}{2^{n+1}}$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Mặt cầu đơn vị trong $$\mathbb{R}^n$$ là

$$
S_{n-1} = \left\{ (x_1, \ldots, x_n) \in \mathbb{R}^n \;\middle\vert\; \sum_{k=1}^n x_k^2 = 1 \right\}.
$$

Bình phương khoảng cách giữa $$X = (x_1, \ldots, x_n)$$ và $$Y = (y_1, \ldots, y_n)$$ là

$$
d^2(X, Y) = \sum_{k=1}^n (x_k - y_k)^2.
$$

Ta có

$$
\begin{aligned}
d(X, Y) > \sqrt{2} &\iff d^2(X, Y) > 2 \\
&\iff \sum_{k=1}^n x_k^2 + \sum_{k=1}^n y_k^2 - 2\sum_{k=1}^n x_k y_k > 2 \\
&\iff \sum_{k=1}^n x_k y_k < 0.
\end{aligned}
$$

*(Ghi chú: bản PDF gốc in nhầm dấu thành $$+2\sum x_k y_k$$.)*

Do tính đối xứng của mặt cầu, ta có thể giả sử

$$
A_1 = (-1, 0, \ldots, 0).
$$

Với $$X = A_1$$, điều kiện $$\sum_{k=1}^n x_k y_k < 0$$ kéo theo $$y_1 > 0$$ với mọi $$Y \in M_n \setminus \{A_1\}$$.

Đặt $$X = (x_1, \overline{X})$$, $$Y = (y_1, \overline{Y}) \in M_n \setminus \{A_1\}$$ với $$\overline{X}, \overline{Y} \in \mathbb{R}^{n-1}$$. Ta có

$$
\sum_{k=1}^n x_k y_k < 0 \implies x_1 y_1 + \sum_{k=1}^{n-1} \overline{x}_k \overline{y}_k < 0 \iff \sum_{k=1}^{n-1} x'_k y'_k < 0,
$$

trong đó

$$
x'_k = \frac{\overline{x}_k}{\sqrt{\sum \overline{x}_k^2}}, \qquad y'_k = \frac{\overline{y}_k}{\sqrt{\sum \overline{y}_k^2}}.
$$

Do đó $$(x'_1, \ldots, x'_{n-1}),\, (y'_1, \ldots, y'_{n-1}) \in S_{n-2}$$ và thỏa mãn $$\sum_{k=1}^{n-1} x'_k y'_k < 0$$.

Gọi $$a_n$$ là số điểm lớn nhất trong $$\mathbb{R}^n$$; ta thu được $$a_n \le 1 + a_{n-1}$$, và với $$a_1 = 2$$ suy ra $$a_n \le n + 1$$.

Ta chứng minh $$a_n = n + 1$$ bằng cách chỉ ra tập $$M_n$$ gồm $$n + 1$$ điểm thỏa mãn yêu cầu:

$$
\begin{aligned}
A_1 &= (-1, 0, 0, 0, \ldots, 0, 0) \\
A_2 &= \left(\frac{1}{n},\, -c_1,\, 0,\, 0,\, \ldots,\, 0,\, 0\right) \\
A_3 &= \left(\frac{1}{n},\, \frac{1}{n-1}\cdot c_1,\, -c_2,\, 0,\, \ldots,\, 0,\, 0\right) \\
A_4 &= \left(\frac{1}{n},\, \frac{1}{n-1}\cdot c_1,\, \frac{1}{n-2}\cdot c_2,\, -c_3,\, \ldots,\, 0,\, 0\right) \\
&\;\;\vdots \\
A_{n-1} &= \left(\frac{1}{n},\, \frac{1}{n-1}\cdot c_1,\, \frac{1}{n-2}\cdot c_2,\, \frac{1}{n-3}\cdot c_3,\, \ldots,\, -c_{n-2},\, 0\right) \\
A_n &= \left(\frac{1}{n},\, \frac{1}{n-1}\cdot c_1,\, \frac{1}{n-2}\cdot c_2,\, \frac{1}{n-3}\cdot c_3,\, \ldots,\, \frac{1}{2}\cdot c_{n-2},\, -c_{n-1}\right) \\
A_{n+1} &= \left(\frac{1}{n},\, \frac{1}{n-1}\cdot c_1,\, \frac{1}{n-2}\cdot c_2,\, \frac{1}{n-3}\cdot c_3,\, \ldots,\, \frac{1}{2}\cdot c_{n-2},\, c_{n-1}\right)
\end{aligned}
$$

*(Ghi chú: đã hiệu đính hai lỗi chỉ số nhỏ trong bản PDF gốc ở $$A_4$$ và $$A_n$$.)*

trong đó

$$
c_k = \sqrt{\left(1 + \frac{1}{n}\right)\left(1 - \frac{1}{n - k + 1}\right)}, \qquad k = \overline{1, n - 1}.
$$

Ta có $$\sum_{k=1}^n x_k y_k = -\frac{1}{n} < 0$$ (với $$X \neq Y$$) và $$\sum_{k=1}^n x_k^2 = 1$$ với mọi $$X, Y \in \{A_1, \ldots, A_{n+1}\}$$. Các điểm này nằm trên mặt cầu đơn vị trong $$\mathbb{R}^n$$ và khoảng cách giữa hai điểm bất kỳ bằng

$$
d = \sqrt{2}\sqrt{1 + \frac{1}{n}} > \sqrt{2}.
$$

**Nhận xét.** Với $$n = 2$$, các điểm tạo thành tam giác đều nội tiếp đường tròn đơn vị; với $$n = 3$$ là tứ diện đều và trong $$\mathbb{R}^n$$ là một đơn hình đều $$n$$ chiều.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Ta chỉ cần chứng minh khẳng định thứ hai vì nó suy ra $$A^n = 0$$. Xét đồ thị có hướng $$G$$ gồm $$n$$ đỉnh $$V_1, \ldots, V_n$$ và có cung từ $$V_k$$ đến $$V_\ell$$ khi $$a_{k, \ell} \neq 0$$. Ta chứng minh $$G$$ không có chu trình.

Giả sử tồn tại chu trình và xét một chu trình có độ dài nhỏ nhất $$m$$. Gọi $$j_1 < \cdots < j_m$$ là các đỉnh của chu trình và $$\sigma_0 \in S_m$$ là hoán vị sao cho $$a_{j_k, j_{\sigma_0(k)}} \neq 0$$ với mọi $$k = 1, \ldots, m$$. Với mọi hoán vị khác $$\sigma \in S_m$$, phải tồn tại $$k \in \{1, \ldots, m\}$$ sao cho $$a_{j_k, j_{\sigma(k)}} = 0$$, nếu không ta sẽ có một chu trình khác trên cùng tập đỉnh và do đó tồn tại chu trình ngắn hơn. Cuối cùng,

$$
0 = \det(a_{j_k, j_\ell})_{k, \ell = 1, \ldots, m} = (-1)^{\operatorname{sign} \sigma_0} \prod_{k=1}^m a_{j_k, j_{\sigma_0(k)}} + \sum_{\sigma \neq \sigma_0} (-1)^{\operatorname{sign} \sigma} \prod_{k=1}^m a_{j_k, j_{\sigma(k)}} \neq 0,
$$

mâu thuẫn.

Vì $$G$$ không có chu trình nên tồn tại một thứ tự tôpô, tức là một hoán vị $$\sigma \in S_n$$ sao cho $$k < \ell$$ mỗi khi có cung từ $$V_{\sigma(k)}$$ đến $$V_{\sigma(\ell)}$$. Dễ thấy hoán vị này thỏa mãn yêu cầu bài toán.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Giả sử tồn tại hàm số thỏa mãn bất đẳng thức. Nếu $$f(f(x)) \le 0$$ với mọi $$x$$ thì với mọi $$y \le 0$$, $$f(x + y) \ge f(x) + y f(f(x)) \ge f(x)$$, nên $$f$$ là hàm nghịch biến. Từ $$f(0) > 0 \ge f(f(x))$$ suy ra $$f(x) > 0$$ với mọi $$x$$, mâu thuẫn. Vậy tồn tại $$z$$ sao cho $$f(f(z)) > 0$$. Khi đó $$f(z + x) \ge f(z) + x f(f(z))$$ kéo theo $$\lim_{x \to \infty} f(x) = +\infty$$ và do đó $$\lim_{x \to \infty} f(f(x)) = +\infty$$. Đặc biệt, tồn tại $$x, y > 0$$ sao cho $$f(x) \ge 0$$, $$f(f(x)) > 1$$, $$y \ge \frac{x + 1}{f(f(x)) - 1}$$ và $$f(f(x + y + 1)) \ge 0$$. Khi đó $$f(x + y) \ge f(x) + y f(f(x)) \ge x + y + 1$$ và do đó

$$
\begin{aligned}
f(f(x + y)) &\ge f(x + y + 1) + \bigl(f(x + y) - (x + y + 1)\bigr) f(f(x + y + 1)) \\
&\ge f(x + y + 1) \ge f(x + y) + f(f(x + y)) \\
&\ge f(x) + y f(f(x)) + f(f(x + y)) > f(f(x + y)).
\end{aligned}
$$

Mâu thuẫn này hoàn tất lời giải.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Ta chứng minh rằng $$g(\vartheta) = \lvert \sin\vartheta \rvert \lvert \sin(2\vartheta) \rvert^{1/2}$$ đạt giá trị lớn nhất bằng $$(\sqrt{3}/2)^{3/2}$$ tại các điểm $$2^k \pi/3$$ ($$k$$ là số nguyên dương). Điều này có thể kiểm tra bằng đạo hàm hoặc bất đẳng thức cổ điển:

$$
\begin{aligned}
\lvert g(\vartheta) \rvert &= \lvert \sin\vartheta \rvert \lvert \sin(2\vartheta) \rvert^{1/2} = \frac{\sqrt{2}}{\sqrt[4]{3}} \left(\sqrt[4]{\lvert \sin\vartheta \rvert \cdot \lvert \sin\vartheta \rvert \cdot \lvert \sin\vartheta \rvert \cdot \lvert \sqrt{3}\cos\vartheta \rvert}\right)^2 \\
&\le \frac{\sqrt{2}}{\sqrt[4]{3}} \cdot \frac{3\sin^2\vartheta + 3\cos^2\vartheta}{4} = \left(\frac{\sqrt{3}}{2}\right)^{3/2}.
\end{aligned}
$$

Do đó

$$
\begin{aligned}
\left\lvert \frac{f_n(\vartheta)}{f_n(\pi/3)} \right\rvert
&= \left\lvert \frac{g(\vartheta) \cdot g(2\vartheta)^{1/2} \cdot g(4\vartheta)^{3/4} \cdots g(2^{n-1}\vartheta)^E}{g(\pi/3) \cdot g(2\pi/3)^{1/2} \cdot g(4\pi/3)^{3/4} \cdots g(2^{n-1}\pi/3)^E} \right\rvert \cdot \left\lvert \frac{\sin(2^n\vartheta)}{\sin(2^n\pi/3)} \right\rvert^{1 - E/2} \\
&\le \left\lvert \frac{\sin(2^n\vartheta)}{\sin(2^n\pi/3)} \right\rvert^{1 - E/2} \le \left(\frac{1}{\sqrt{3}/2}\right)^{1 - E/2} \le \frac{2}{\sqrt{3}},
\end{aligned}
$$

trong đó $$E = \frac{2}{3}\bigl(1 - (-1/2)^n\bigr)$$. Đây chính là bất đẳng thức cần chứng minh.
</details>

<p class="mp-credit">Nguồn: 8th IMC 2001, Prague, Cộng hòa Séc, 19&ndash;25/7/2001, Second Day, Problems và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
