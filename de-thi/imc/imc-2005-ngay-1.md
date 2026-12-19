---
layout: page
title: "IMC 2005, ngày thi thứ nhất (22–28/7/2005)"
lang: vi
permalink: /de-thi/imc/imc-2005-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2005, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế lần thứ 12 (IMC) &middot; Blagoevgrad &middot; Ngày thi thứ nhất, 22–28/7/2005 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$A$$ là ma trận cỡ $$n \times n$$ có phần tử ở vị trí $$(i, j)$$ bằng $$i + j$$ với mọi $$i, j = 1, 2, \ldots, n$$. Hạng của ma trận $$A$$ bằng bao nhiêu?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Với số nguyên $$n \ge 3$$, xét các tập hợp

$$
S_n = \{(x_1, x_2, \ldots, x_n) : \forall i\ x_i \in \{0, 1, 2\}\}
$$

$$
A_n = \{(x_1, x_2, \ldots, x_n) \in S_n : \forall i \le n - 2\ \vert\{x_i, x_{i+1}, x_{i+2}\}\vert \neq 1\}
$$

và

$$
B_n = \{(x_1, x_2, \ldots, x_n) \in S_n : \forall i \le n - 1\ (x_i = x_{i+1} \Rightarrow x_i \neq 0)\}.
$$

Chứng minh rằng $$\vert A_{n+1}\vert = 3 \cdot \vert B_n\vert$$.

($$\vert A\vert$$ ký hiệu số phần tử của tập $$A$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$f : \mathbb{R} \to [0, \infty)$$ là một hàm khả vi liên tục. Chứng minh rằng

$$
\int_0^1 f^3(x)\,dx - f^2(0)\int_0^1 f(x)\,dx \le \max_{0 \le x \le 1} \vert f'(x)\vert \left(\int_0^1 f(x)\,dx\right)^2.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Tìm tất cả các đa thức $$P(x) = a_n x^n + a_{n-1} x^{n-1} + \ldots + a_1 x + a_0$$ ($$a_n \neq 0$$) thỏa mãn đồng thời hai điều kiện sau:

(i) $$(a_0, a_1, \ldots, a_n)$$ là một hoán vị của các số $$(0, 1, \ldots, n)$$

và

(ii) mọi nghiệm của $$P(x)$$ đều là số hữu tỉ.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$f : (0, \infty) \to \mathbb{R}$$ là một hàm khả vi liên tục hai lần sao cho

$$
\vert f''(x) + 2x f'(x) + (x^2 + 1) f(x)\vert \le 1
$$

với mọi $$x$$. Chứng minh rằng $$\lim_{x \to \infty} f(x) = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho một nhóm $$G$$, ký hiệu $$G(m)$$ là nhóm con sinh bởi các lũy thừa bậc $$m$$ của các phần tử trong $$G$$. Nếu $$G(m)$$ và $$G(n)$$ giao hoán, chứng minh rằng $$G(\gcd(m, n))$$ cũng giao hoán. ($$\gcd(m, n)$$ ký hiệu ước chung lớn nhất của $$m$$ và $$n$$.)
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải 1.** Với $$n = 1$$, hạng của $$A$$ là $$1$$. Giả sử $$n \ge 2$$. Vì $$A = (i)_{i,j=1}^n + (j)_{i,j=1}^n$$, ma trận $$A$$ là tổng của hai ma trận có hạng $$1$$. Do đó hạng của $$A$$ nhiều nhất là $$2$$. Định thức con $$2 \times 2$$ ở góc trên trái bằng $$-1$$ nên hạng của $$A$$ đúng bằng $$2$$.

Vậy hạng của $$A$$ bằng $$1$$ khi $$n = 1$$ và bằng $$2$$ khi $$n \ge 2$$.

**Lời giải 2.** Xét trường hợp $$n \ge 2$$. Với $$i = n, n - 1, \ldots, 2$$, trừ hàng thứ $$(i - 1)$$ vào hàng thứ $$i$$. Sau đó trừ hàng thứ hai vào tất cả các hàng phía dưới.

$$
\operatorname{rank} \begin{pmatrix} 2 & 3 & \ldots & n + 1 \\ 3 & 4 & \ldots & n + 2 \\ \vdots & \vdots & \ddots & \vdots \\ n + 1 & n + 2 & \ldots & 2n \end{pmatrix} = \operatorname{rank} \begin{pmatrix} 2 & 3 & \ldots & n + 1 \\ 1 & 1 & \ldots & 1 \\ \vdots & \vdots & \ddots & \vdots \\ 1 & 1 & \ldots & 1 \end{pmatrix} = \operatorname{rank} \begin{pmatrix} 1 & 2 & \ldots & n \\ 1 & 1 & \ldots & 1 \\ 0 & 0 & \ldots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \ldots & 0 \end{pmatrix} = 2.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải 1.** Mở rộng định nghĩa cho $$n = 1, 2$$. Xét các tập hợp sau:

$$
A'_n = \{(x_1, x_2, \ldots, x_n) \in A_n : x_{n-1} = x_n\}, \qquad A''_n = A_n \setminus A'_n,
$$

$$
B'_n = \{(x_1, x_2, \ldots, x_n) \in B_n : x_n = 0\}, \qquad B''_n = B_n \setminus B'_n
$$

và đặt $$a_n = \vert A_n\vert$$, $$a'_n = \vert A'_n\vert$$, $$a''_n = \vert A''_n\vert$$, $$b_n = \vert B_n\vert$$, $$b'_n = \vert B'_n\vert$$, $$b''_n = \vert B''_n\vert$$.

Dễ thấy các hệ thức sau cho các dãy $$a$$:

$$
\begin{cases}
a_n = a'_n + a''_n \\
a'_{n+1} = a''_n \\
a''_{n+1} = 2a'_n + 2a''_n
\end{cases}
$$

suy ra $$a_{n+1} = 2a_n + 2a_{n-1}$$.

Với các dãy $$b$$ ta có cùng các hệ thức:

$$
\begin{cases}
b_n = b'_n + b''_n \\
b'_{n+1} = b''_n \\
b''_{n+1} = 2b'_n + 2b''_n
\end{cases}
$$

do đó $$b_{n+1} = 2b_n + 2b_{n-1}$$.

Tính các giá trị đầu tiên của $$(a_n)$$ và $$(b_n)$$ ta được

$$
\begin{cases}
a_1 = 3, \quad a_2 = 9, \quad a_3 = 24 \\
b_1 = 3, \quad b_2 = 8
\end{cases}
$$

dẫn tới

$$
\begin{cases}
a_2 = 3b_1 \\
a_3 = 3b_2.
\end{cases}
$$

Bằng quy nạp, dễ dàng chứng minh $$a_{n+1} = 3b_n$$ với mọi $$n \ge 1$$.

**Lời giải 2.** Xem các $$x_i$$ là phần tử của $$\mathbb{Z}_3$$ và làm việc theo "môđun 3", ta có

$$
(x_1, x_2, \ldots, x_n) \in A_n \Rightarrow (x_1 + 1, x_2 + 1, \ldots, x_n + 1) \in A_n, \quad (x_1 + 2, x_2 + 2, \ldots, x_n + 2) \in A_n
$$

điều này có nghĩa là $$1/3$$ số phần tử của $$A_n$$ bắt đầu bằng $$0$$. Ta thiết lập một song ánh giữa tập con gồm tất cả các vectơ trong $$A_{n+1}$$ bắt đầu bằng $$0$$ và tập $$B_n$$ bởi

$$
(0, x_1, x_2, \ldots, x_n) \in A_{n+1} \longmapsto (y_1, y_2, \ldots, y_n) \in B_n
$$

$$
y_1 = x_1, \quad y_2 = x_2 - x_1, \quad y_3 = x_3 - x_2, \quad \ldots, \quad y_n = x_n - x_{n-1}
$$

(nếu $$y_k = y_{k+1} = 0$$ thì $$x_k - x_{k-1} = x_{k+1} - x_k = 0$$ với quy ước $$x_0 = 0$$, suy ra $$x_{k-1} = x_k = x_{k+1}$$, mâu thuẫn với định nghĩa của $$A_p$$; do đó ánh xạ được định nghĩa đúng).

Ánh xạ ngược được xác định bởi

$$
(y_1, y_2, \ldots, y_n) \in B_n \longmapsto (0, x_1, x_2, \ldots, x_n) \in A_{n+1}
$$

$$
x_1 = y_1, \quad x_2 = y_1 + y_2, \quad \ldots, \quad x_n = y_1 + y_2 + \cdots + y_n.
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải 1.** Đặt $$M = \max_{0 \le x \le 1} \vert f'(x)\vert$$. Từ bất đẳng thức $$-M \le f'(x) \le M$$, $$x \in [0, 1]$$, ta suy ra

$$
-M f(x) \le f(x) f'(x) \le M f(x), \qquad x \in [0, 1].
$$

Lấy tích phân ta được

$$
-M \int_0^x f(t)\,dt \le \frac{1}{2} f^2(x) - \frac{1}{2} f^2(0) \le M \int_0^x f(t)\,dt, \qquad x \in [0, 1]
$$

$$
-M f(x) \int_0^x f(t)\,dt \le \frac{1}{2} f^3(x) - \frac{1}{2} f^2(0) f(x) \le M f(x) \int_0^x f(t)\,dt, \qquad x \in [0, 1].
$$

Lấy tích phân bất đẳng thức cuối trên $$[0, 1]$$ ta được

$$
-M \left(\int_0^1 f(x)\,dx\right)^2 \le \int_0^1 f^3(x)\,dx - f^2(0) \int_0^1 f(x)\,dx \le M \left(\int_0^1 f(x)\,dx\right)^2
$$

$$\iff \int_0^1 f^3(x)\,dx - f^2(0) \int_0^1 f(x)\,dx \le M \left(\int_0^1 f(x)\,dx\right)^2.$$

**Lời giải 2.** Đặt $$M = \max_{0 \le x \le 1} \vert f'(x)\vert$$ và $$F(x) = -\int_x^1 f$$; khi đó $$F' = f$$, $$F(0) = -\int_0^1 f$$ và $$F(1) = 0$$. Tích phân từng phần:

$$
\begin{aligned}
\int_0^1 f^3 &= \int_0^1 f^2 \cdot F' = [f^2 F]_0^1 - \int_0^1 (f^2)' F \\
&= f^2(1) F(1) - f^2(0) F(0) - \int_0^1 2F f f' = f^2(0) \int_0^1 f - \int_0^1 2F f f'.
\end{aligned}
$$

Khi đó

$$
\int_0^1 f^3(x)\,dx - f^2(0) \int_0^1 f(x)\,dx = \int_0^1 2(-F) f f' \le \int_0^1 2(-F) f \vert f'\vert \le M \int_0^1 2(-F) f = M \cdot [-F^2]_0^1 = M \left(\int_0^1 f\right)^2.
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải 1.** Nhận xét rằng $$P(x)$$ không có nghiệm dương nào vì $$P(x) > 0$$ với mọi $$x > 0$$. Do đó có thể viết các nghiệm dưới dạng $$-\alpha_i$$, $$i = 1, 2, \ldots, n$$ với $$\alpha_i \ge 0$$. Nếu $$a_0 \neq 0$$ thì tồn tại $$k \in \mathbb{N}$$, $$1 \le k \le n - 1$$ sao cho $$a_k = 0$$; theo định lý Viète ta có

$$
\alpha_1 \alpha_2 \ldots \alpha_{n-k-1} \alpha_{n-k} + \alpha_1 \alpha_2 \ldots \alpha_{n-k-1} \alpha_{n-k+1} + \ldots + \alpha_{k+1} \alpha_{k+2} \ldots \alpha_{n-1} \alpha_n = \frac{a_k}{a_n} = 0,
$$

điều này vô lý vì vế trái dương. Do đó $$a_0 = 0$$ và một trong các nghiệm của đa thức, chẳng hạn $$-\alpha_n$$, phải bằng $$0$$. Xét đa thức $$Q(x) = a_n x^{n-1} + a_{n-1} x^{n-2} + \ldots + a_1$$, có các nghiệm $$-\alpha_i$$, $$i = 1, 2, \ldots, n - 1$$. Theo định lý Viète, với $$n \ge 3$$ ta có:

$$
\alpha_1 \alpha_2 \ldots \alpha_{n-1} = \frac{a_1}{a_n} \tag{1}
$$

$$
\alpha_1 \alpha_2 \ldots \alpha_{n-2} + \alpha_1 \alpha_2 \ldots \alpha_{n-3} \alpha_{n-1} + \ldots + \alpha_2 \alpha_3 \ldots \alpha_{n-1} = \frac{a_2}{a_n} \tag{2}
$$

$$
\alpha_1 + \alpha_2 + \ldots + \alpha_{n-1} = \frac{a_{n-1}}{a_n}. \tag{3}
$$

Chia (2) cho (1) ta được

$$
\frac{1}{\alpha_1} + \frac{1}{\alpha_2} + \ldots + \frac{1}{\alpha_{n-1}} = \frac{a_2}{a_1}. \tag{4}
$$

Từ (3) và (4), áp dụng bất đẳng thức AM-HM ta thu được

$$
\frac{a_{n-1}}{(n - 1)a_n} = \frac{\alpha_1 + \alpha_2 + \ldots + \alpha_{n-1}}{n - 1} \ge \frac{n - 1}{\frac{1}{\alpha_1} + \frac{1}{\alpha_2} + \ldots + \frac{1}{\alpha_{n-1}}} = \frac{(n - 1)a_1}{a_2},
$$

suy ra $$\frac{a_2 a_{n-1}}{a_1 a_n} \ge (n - 1)^2$$. Mặt khác $$\frac{n^2}{2} \ge \frac{a_2 a_{n-1}}{a_1 a_n} \ge (n - 1)^2$$ nên $$n \le 3$$. Như vậy các đa thức thỏa mãn (i) và (ii) chỉ có thể có bậc tối đa là $$3$$. Dễ dàng tìm được tất cả các đa thức đó là $$P(x) = x$$, $$P(x) = x^2 + 2x$$, $$P(x) = 2x^2 + x$$, $$P(x) = x^3 + 3x^2 + 2x$$ và $$P(x) = 2x^3 + 3x^2 + x$$. $$\square$$

**Lời giải 2.** Xét phân tích thành nhân tử bất khả quy của $$P$$ trong vành $$\mathbb{Z}[x]$$. Vì mọi nghiệm của $$P$$ đều hữu tỉ nên $$P$$ viết được thành tích của $$n$$ đa thức bậc nhất hệ số hữu tỉ. Do đó mọi nhân tử bất khả quy của $$P$$ đều bậc nhất và ta có thể viết

$$
P(x) = \prod_{k=1}^n (b_k x + c_k)
$$

với $$b_k, c_k$$ là các số nguyên. Vì hệ số cao nhất của $$P$$ dương nên ta có thể giả sử $$b_k > 0$$ với mọi $$k$$. Các hệ số của $$P$$ không âm nên $$P$$ không thể có nghiệm dương, suy ra $$c_k \ge 0$$. Không thể có hai giá trị $$k$$ phân biệt sao cho $$c_k = 0$$, vì khi đó $$a_0 = a_1 = 0$$. Vậy $$c_k > 0$$ trong ít nhất $$n - 1$$ trường hợp.

Thay $$x = 1$$:

$$
P(1) = a_n + \cdots + a_0 = 0 + 1 + \cdots + n = \frac{n(n + 1)}{2} = \prod_{k=1}^n (b_k + c_k) \ge 2^{n-1};
$$

do đó cần có $$2^{n-1} \le \frac{n(n + 1)}{2}$$, suy ra $$n \le 4$$. Hơn nữa số $$\frac{n(n + 1)}{2}$$ phải viết được dưới dạng tích của $$n - 1$$ số nguyên lớn hơn $$1$$.

Nếu $$n = 1$$, nghiệm duy nhất là $$P(x) = 1x + 0$$.

Nếu $$n = 2$$, ta có $$P(1) = 3 = 1 \cdot 3$$, nên một nhân tử phải là $$x$$, nhân tử kia là $$x + 2$$ hoặc $$2x + 1$$. Cả $$x(x + 2) = 1x^2 + 2x + 0$$ và $$x(2x + 1) = 2x^2 + 1x + 0$$ đều thỏa mãn.

Nếu $$n = 3$$, ta có $$P(1) = 6 = 1 \cdot 2 \cdot 3$$, nên một nhân tử là $$x$$, một nhân tử là $$x + 1$$, nhân tử thứ ba là $$x + 2$$ hoặc $$2x + 1$$. Hai đa thức là $$x(x + 1)(x + 2) = 1x^3 + 3x^2 + 2x + 0$$ và $$x(x + 1)(2x + 1) = 2x^3 + 3x^2 + 1x + 0$$ đều có đúng tập hệ số.

Với $$n = 4$$, không có nghiệm vì $$\frac{n(n + 1)}{2} = 10$$ không thể viết thành tích của $$3$$ số nguyên lớn hơn $$1$$.

Tổng cộng có 5 nghiệm: $$1x + 0$$, $$1x^2 + 2x + 0$$, $$2x^2 + 1x + 0$$, $$1x^3 + 3x^2 + 2x + 0$$ và $$2x^3 + 3x^2 + 1x + 0$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải 1.** Đặt $$g(x) = f'(x) + x f(x)$$; khi đó $$f''(x) + 2x f'(x) + (x^2 + 1) f(x) = g'(x) + x g(x)$$.

Ta chứng minh rằng nếu $$h$$ là một hàm khả vi liên tục sao cho $$h'(x) + x h(x)$$ bị chặn thì $$\lim_\infty h = 0$$. Áp dụng bổ đề này cho $$h = g$$ rồi cho $$h = f$$, ta được điều phải chứng minh.

Gọi $$M$$ là một chặn trên của $$\vert h'(x) + x h(x)\vert$$ và đặt $$p(x) = h(x) e^{x^2/2}$$. (Hàm $$e^{-x^2/2}$$ là một nghiệm của phương trình vi phân $$u'(x) + x u(x) = 0$$.) Khi đó

$$
\vert p'(x)\vert = \vert h'(x) + x h(x)\vert e^{x^2/2} \le M e^{x^2/2}
$$

và

$$
\vert h(x)\vert = \frac{\vert p(x)\vert}{e^{x^2/2}} = \frac{\left\vert p(0) + \int_0^x p'\right\vert}{e^{x^2/2}} \le \frac{\vert p(0)\vert + M \int_0^x e^{x^2/2}\,dx}{e^{x^2/2}}.
$$

Vì $$\lim_{x \to \infty} e^{x^2/2} = \infty$$ và $$\lim_{x \to \infty} \frac{\int_0^x e^{t^2/2}\,dt}{e^{x^2/2}} = 0$$ (theo quy tắc L'Hôpital), suy ra $$\lim_{x \to \infty} h(x) = 0$$.

**Lời giải 2.** Áp dụng quy tắc L'Hôpital hai lần cho phân thức $$\frac{f(x) e^{x^2/2}}{e^{x^2/2}}$$. (Lưu ý rằng quy tắc L'Hôpital đúng khi mẫu số tiến tới vô cùng, không cần giả thiết gì về tử số.)

$$
\begin{aligned}
\lim_{x \to \infty} f(x) &= \lim_{x \to \infty} \frac{f(x) e^{x^2/2}}{e^{x^2/2}} = \lim_{x \to \infty} \frac{(f'(x) + x f(x)) e^{x^2/2}}{x e^{x^2/2}} \\
&= \lim_{x \to \infty} \frac{(f''(x) + 2x f'(x) + (x^2 + 1) f(x)) e^{x^2/2}}{(x^2 + 1) e^{x^2/2}} = \lim_{x \to \infty} \frac{f''(x) + 2x f'(x) + (x^2 + 1) f(x)}{x^2 + 1} = 0.
\end{aligned}
$$
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Đặt $$d = \gcd(m, n)$$. Dễ thấy $$\langle G(m), G(n) \rangle = G(d)$$; do đó chỉ cần kiểm tra tính giao hoán cho hai phần tử bất kỳ thuộc $$G(m) \cup G(n)$$, và vì vậy chỉ cần cho hai phần tử sinh $$a^m$$ và $$b^n$$. Xét giao hoán tử $$z = a^{-m} b^{-n} a^m b^n$$ của chúng; khi đó các hệ thức

$$
z = (a^{-m} b a^m)^{-n} b^n = a^{-m} (b^{-n} a b^n)^m
$$

chứng tỏ $$z \in G(m) \cap G(n)$$. Do đó $$z$$ thuộc tâm của $$G(d)$$. Từ hệ thức $$a^m b^n = b^n a^m z$$, dễ dàng suy ra bằng quy nạp rằng

$$
a^{ml} b^{nl} = b^{nl} a^{ml} z^{l^2}.
$$

Chọn $$l = m/d$$ và $$l = n/d$$, ta thu được $$z^{(m/d)^2} = z^{(n/d)^2} = e$$, điều này kéo theo $$z = e$$.
</details>

<p class="mp-credit">Nguồn: 12th IMC, Blagoevgrad, July 22–28, 2005, First Day, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
