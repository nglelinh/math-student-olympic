---
layout: page
title: "IMC 2003, ngày thi thứ hai (Cluj-Napoca, tháng 7/2003)"
lang: vi
permalink: /de-thi/imc/imc-2003-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2003, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, tháng 7/2003 (Cluj-Napoca) &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$A$$ và $$B$$ là các ma trận thực cỡ $$n \times n$$ sao cho $$AB + A + B = 0$$. Chứng minh rằng $$AB = BA$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Tính giới hạn

$$
\lim_{x \to 0+} \int_x^{2x} \frac{\sin^m t}{t^n}\,dt \qquad (m, n \in \mathbb{N}).
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$A$$ là một tập con đóng của $$\mathbb{R}^n$$ và gọi $$B$$ là tập tất cả các điểm $$b \in \mathbb{R}^n$$ sao cho tồn tại duy nhất một điểm $$a_0 \in A$$ thỏa mãn

$$
\lvert a_0 - b \rvert = \inf_{a \in A} \lvert a - b \rvert.
$$

Chứng minh rằng $$B$$ trù mật trong $$\mathbb{R}^n$$; tức là bao đóng của $$B$$ là $$\mathbb{R}^n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Tìm tất cả các số nguyên dương $$n$$ sao cho tồn tại một họ $$\mathcal{F}$$ gồm các tập con 3 phần tử của $$S = \{1, 2, \ldots, n\}$$ thỏa mãn hai điều kiện sau:

(i) với hai phần tử phân biệt bất kỳ $$a, b \in S$$, tồn tại duy nhất một tập $$A \in \mathcal{F}$$ chứa cả $$a$$ và $$b$$;

(ii) nếu $$a, b, c, x, y, z$$ là các phần tử của $$S$$ sao cho $$\{a, b, x\}, \{a, c, y\}, \{b, c, z\} \in \mathcal{F}$$ thì $$\{x, y, z\} \in \mathcal{F}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** (a) Chứng minh rằng với mỗi hàm số $$f : \mathbb{Q} \times \mathbb{Q} \to \mathbb{R}$$, tồn tại một hàm số $$g : \mathbb{Q} \to \mathbb{R}$$ sao cho $$f(x, y) \le g(x) + g(y)$$ với mọi $$x, y \in \mathbb{Q}$$.

(b) Tìm một hàm số $$f : \mathbb{R} \times \mathbb{R} \to \mathbb{R}$$ sao cho không tồn tại hàm số $$g : \mathbb{R} \to \mathbb{R}$$ nào thỏa mãn $$f(x, y) \le g(x) + g(y)$$ với mọi $$x, y \in \mathbb{R}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho dãy $$(a_n)_{n \in \mathbb{N}}$$ được xác định bởi

$$
a_0 = 1, \qquad a_{n+1} = \frac{1}{n+1} \sum_{k=0}^n \frac{a_k}{n - k + 2}.
$$

Tìm giới hạn

$$
\lim_{n \to \infty} \sum_{k=0}^n \frac{a_k}{2^k},
$$

nếu nó tồn tại.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Vì $$(A + I)(B + I) = AB + A + B + I = I$$ ($$I$$ là ma trận đơn vị), hai ma trận $$A + I$$ và $$B + I$$ là nghịch đảo của nhau. Do đó $$(A + I)(B + I) = (B + I)(A + I)$$, suy ra $$AB = BA$$. *(Ghi chú: bản PDF gốc in nhầm là $$AB + BA$$.)*
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Ta dùng tính chất $$\frac{\sin t}{t}$$ nghịch biến trên $$(0, \pi)$$ và $$\lim_{t \to 0+0} \frac{\sin t}{t} = 1$$. Với mọi $$x \in (0, \frac{\pi}{2})$$ và $$t \in [x, 2x]$$, ta có $$\frac{\sin 2x}{2x} < \frac{\sin t}{t} < 1$$ *(bản PDF gốc in nhầm thành $$\frac{\sin 2x}{2} x$$)*, do đó

$$
\left(\frac{\sin 2x}{2x}\right)^m \int_x^{2x} \frac{t^m}{t^n}\,dt < \int_x^{2x} \frac{\sin^m t}{t^n}\,dt < \int_x^{2x} \frac{t^m}{t^n}\,dt,
$$

$$
\int_x^{2x} \frac{t^m}{t^n}\,dt = x^{m-n+1} \int_1^2 u^{m-n}\,du.
$$

Thừa số $$\left(\frac{\sin 2x}{2x}\right)^m$$ tiến về $$1$$. Nếu $$m - n + 1 < 0$$ thì giới hạn của $$x^{m-n+1}$$ là $$+\infty$$; nếu $$m - n + 1 > 0$$ thì giới hạn là $$0$$. Nếu $$m - n + 1 = 0$$ thì $$x^{m-n+1} \int_1^2 u^{m-n}\,du = \ln 2$$. Vậy

$$
\lim_{x \to 0+0} \int_x^{2x} \frac{\sin^m t}{t^n}\,dt = \begin{cases} 0, & m \ge n, \\ \ln 2, & n - m = 1, \\ +\infty, & n - m > 1. \end{cases}
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Xét $$b_0 \notin A$$ (nếu không thì $$b_0 \in A \subset B$$), đặt $$\varrho = \inf_{a \in A} \lvert a - b_0 \rvert$$. Giao của hình cầu tâm $$b_0$$ bán kính $$\varrho + 1$$ với tập $$A$$ là một tập compact nên tồn tại $$a_0 \in A$$ sao cho $$\lvert a_0 - b_0 \rvert = \varrho$$.

Ký hiệu $$\mathbf{B}_r(a) = \{x \in \mathbb{R}^n : \lvert x - a \rvert \le r\}$$ và $$\partial \mathbf{B}_r(a) = \{x \in \mathbb{R}^n : \lvert x - a \rvert = r\}$$ lần lượt là hình cầu đóng và mặt cầu tâm $$a$$ bán kính $$r$$.

Nếu $$a_0$$ không phải là điểm gần nhất duy nhất thì với mọi điểm $$a$$ trên đoạn thẳng mở $$(a_0, b_0)$$, ta có $$\mathbf{B}_{\lvert a - a_0 \rvert}(a) \subset \mathbf{B}_\varrho(b_0)$$ và $$\partial \mathbf{B}_{\lvert a - a_0 \rvert}(a) \cap \partial \mathbf{B}_\varrho(b_0) = \{a_0\}$$. Do đó $$(a_0, b_0) \subset B$$ và $$b_0$$ là một điểm tụ của $$B$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Điều kiện (i) cho phép định nghĩa một phép toán $$*$$ trên $$S$$ (với $$a \neq b$$) bởi

$$
a * b = c \iff \{a, b, c\} \in \mathcal{F}.
$$

Phép toán này chưa được định nghĩa đầy đủ (còn thiếu $$a * a$$). Từ (i), với $$a \neq b$$, phép toán thỏa mãn ba tính chất:

(a) $$a \neq a * b \neq b$$;
(b) $$a * b = b * a$$;
(c) $$a * (a * b) = b$$.

Điều kiện (ii) cho ta:

(e') $$x * (a * c) = x * y = z = b * c = (x * a) * c$$

với ba phần tử phân biệt bất kỳ $$x, a, c$$, tức là phép toán có tính kết hợp khi các đối số khác nhau. Để giữ tính kết hợp cho cả các đối số trùng nhau (sao cho $$b = a * (a * b) = (a * a) * b$$), ta thêm vào $$S$$ một phần tử mới ký hiệu là $$0$$ và đặt

(d) $$a * a = 0$$ và $$a * 0 = 0 * a = a$$.

Dễ kiểm tra rằng với mọi $$a, b, c \in S \cup \{0\}$$, các tính chất (a), (b), (c), (d) vẫn đúng, và

(e) $$a * b * c := (a * b) * c = a * (b * c)$$.

Như vậy $$(S \cup \{0\}, *)$$ là một nhóm giao hoán hữu hạn mà mọi phần tử khác đơn vị đều có cấp $$2$$. Vì cấp của mọi nhóm như vậy là một lũy thừa của $$2$$, ta suy ra $$\lvert S \cup \{0\} \rvert = n + 1 = 2^m$$, hay $$n = 2^m - 1$$ với một số nguyên $$m \ge 1$$.

Ngược lại, với $$n = 2^m - 1$$, ta xây dựng họ $$\mathcal{F}$$ thỏa mãn (i) và (ii) như sau: nếu $$a = a_0 + 2a_1 + \cdots + 2^{m-1} a_{m-1}$$ và $$b = b_0 + 2b_1 + \cdots + 2^{m-1} b_{m-1}$$ với $$a_i, b_i \in \{0, 1\}$$, ta đặt

$$
a * b = \lvert a_0 - b_0 \rvert + 2\lvert a_1 - b_1 \rvert + \cdots + 2^{m-1}\lvert a_{m-1} - b_{m-1} \rvert.
$$

Dễ kiểm tra rằng phép toán $$*$$ này thỏa mãn (a), (b), (c) và (e'). Vì thế nếu đưa vào $$\mathcal{F}$$ tất cả các bộ ba $$\{a, b, a * b\}$$ (với $$a \neq b$$) thì điều kiện (i) suy ra từ (a), (b), (c), còn điều kiện (ii) suy ra từ (e').

Đáp số: $$n = 2^m - 1$$ ($$m \ge 1$$; trường hợp $$n = 1$$ thỏa mãn hiển nhiên với $$\mathcal{F} = \varnothing$$).
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** (a) Gọi $$\phi : \mathbb{Q} \to \mathbb{N}$$ là một song ánh. Định nghĩa

$$
g(x) = \max\bigl\{\lvert f(s, t) \rvert : s, t \in \mathbb{Q},\; \phi(s) \le \phi(x),\; \phi(t) \le \phi(x)\bigr\}.
$$

Ta có $$f(x, y) \le \max\{g(x), g(y)\} \le g(x) + g(y)$$.

(b) Xét hàm số $$f(x, y) = \frac{1}{\lvert x - y \rvert}$$ khi $$x \neq y$$ và $$f(x, x) = 0$$. Giả sử phản chứng rằng tồn tại hàm $$g$$ như yêu cầu. Khi đó $$g(y) \ge \frac{1}{\lvert x - y \rvert} - g(x)$$ *(bản PDF gốc in nhầm là $$-f(x)$$)* với mọi $$x, y \in \mathbb{R}$$, $$x \neq y$$, suy ra với mỗi $$x \in \mathbb{R}$$, $$\lim_{y \to x} g(y) = \infty$$. Ta chứng minh không tồn tại hàm $$g$$ nào có giới hạn vô cùng tại mọi điểm của một đoạn đóng bị chặn $$[a, b]$$.

Với mỗi $$k \in \mathbb{N}_+$$, đặt $$A_k = \{x \in [a, b] : \lvert g(x) \rvert \le k\}$$.

Rõ ràng $$[a, b] = \bigcup_{k=1}^\infty A_k$$. Vì $$[a, b]$$ không đếm được nên tồn tại ít nhất một tập $$A_k$$ vô hạn (thậm chí không đếm được). Do đó trong $$A_k$$ có một dãy các số hạng đôi một phân biệt. Dãy này có một dãy con $$(x_n)_{n \in \mathbb{N}}$$ hội tụ về một điểm $$x \in [a, b]$$. Nhưng $$\lim_{y \to x} g(y) = \infty$$ kéo theo $$g(x_n) \to \infty$$, mâu thuẫn với $$\lvert g(x_n) \rvert \le k$$ với mọi $$n \in \mathbb{N}$$.

**Lời giải thứ hai cho câu (b).** Gọi $$S$$ là tập tất cả các dãy số thực. Lực lượng của $$S$$ là $$\lvert S \rvert = \lvert \mathbb{R} \rvert^{\aleph_0} = \bigl(2^{\aleph_0}\bigr)^{\aleph_0} = 2^{\aleph_0} = \lvert \mathbb{R} \rvert$$. Do đó tồn tại một song ánh $$h : \mathbb{R} \to S$$. Ta định nghĩa hàm $$f$$ như sau: với mọi số thực $$x$$ và số nguyên dương $$n$$, đặt $$f(x, n)$$ là số hạng thứ $$n$$ của dãy $$h(x)$$; nếu $$y$$ không phải là số nguyên dương thì đặt $$f(x, y) = 0$$.

Cho $$g : \mathbb{R} \to \mathbb{R}$$ bất kỳ. Xét dãy $$(n + g(n))_{n=1}^\infty \in S$$. Tồn tại số thực $$x$$ sao cho $$(n + g(n))_{n=1}^\infty = h(x)$$. Khi đó với mọi số nguyên dương $$n$$, $$f(x, n) = n + g(n)$$. Chọn $$n > g(x)$$, ta thu được $$f(x, n) = n + g(n) > g(x) + g(n)$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Xét hàm sinh $$f(x) = \sum_{n=0}^\infty a_n x^n$$. Bằng quy nạp ta có $$0 < a_n \le 1$$, nên chuỗi hội tụ tuyệt đối với $$\lvert x \rvert < 1$$, $$f(0) = 1$$ và hàm $$f$$ dương trên $$[0, 1)$$. Mục tiêu là tính $$f\!\left(\frac{1}{2}\right)$$.

Từ công thức truy hồi,

$$
\begin{aligned}
f'(x) &= \sum_{n=0}^\infty (n + 1) a_{n+1} x^n = \sum_{n=0}^\infty \sum_{k=0}^n \frac{a_k}{n - k + 2} x^n \\
&= \sum_{k=0}^\infty a_k x^k \sum_{n=k}^\infty \frac{x^{n-k}}{n - k + 2} = f(x) \sum_{m=0}^\infty \frac{x^m}{m + 2}.
\end{aligned}
$$

Do đó

$$
\begin{aligned}
\ln f(x) &= \ln f(x) - \ln f(0) = \int_0^x \frac{f'}{f} = \sum_{m=0}^\infty \frac{x^{m+1}}{(m + 1)(m + 2)} \\
&= \sum_{m=0}^\infty \left(\frac{x^{m+1}}{m + 1} - \frac{x^{m+1}}{m + 2}\right) = 1 + \left(1 - \frac{1}{x}\right) \sum_{m=0}^\infty \frac{x^{m+1}}{m + 1} = 1 + \left(1 - \frac{1}{x}\right) \ln \frac{1}{1 - x},
\end{aligned}
$$

$$
\ln f\!\left(\frac{1}{2}\right) = 1 - \ln 2,
$$

và vì vậy $$f\!\left(\frac{1}{2}\right) = \dfrac{e}{2}$$.
</details>

<p class="mp-credit">Nguồn: 10th IMC 2003, Cluj-Napoca, tháng 7/2003, Day 2, Problems và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
