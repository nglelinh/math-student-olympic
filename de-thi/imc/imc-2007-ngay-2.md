---
layout: page
title: "IMC 2007, ngày thi thứ hai (6/8/2007)"
lang: vi
permalink: /de-thi/imc/imc-2007-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2007, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 6/8/2007, Blagoevgrad, Bulgaria &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm liên tục. Giả sử rằng với mọi $$c > 0$$, đồ thị của $$f$$ có thể được đưa về đồ thị của $$cf$$ chỉ bằng một phép tịnh tiến hoặc một phép quay. Điều đó có suy ra $$f(x) = ax + b$$ với một số thực $$a$$ và $$b$$ nào đó không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$x, y$$ và $$z$$ là các số nguyên sao cho $$S = x^4 + y^4 + z^4$$ chia hết cho $$29$$. Chứng minh rằng $$S$$ chia hết cho $$29^4$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$C$$ là một tập con đóng, bị chặn, khác rỗng của đường thẳng thực và $$f : C \to C$$ là một hàm không giảm, liên tục. Chứng minh rằng tồn tại một điểm $$p \in C$$ sao cho $$f(p) = p$$.

*(Một tập là đóng nếu phần bù của nó là hợp các khoảng mở. Hàm $$g$$ là không giảm nếu $$g(x) \leqslant g(y)$$ với mọi $$x \leqslant y$$.)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$n > 1$$ là một số nguyên dương lẻ và $$A = (a_{ij})_{i, j = 1, \ldots, n}$$ là ma trận cỡ $$n \times n$$ với

$$
a_{ij} = \begin{cases}
2 & \text{nếu } i = j \\
1 & \text{nếu } i - j \equiv \pm 2 \pmod{n} \\
0 & \text{trong trường hợp khác.}
\end{cases}
$$

Tìm $$\det A$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Với mỗi số nguyên dương $$k$$, tìm số $$n_k$$ nhỏ nhất sao cho tồn tại các ma trận thực cỡ $$n_k \times n_k$$ là $$A_1, A_2, \ldots, A_k$$ thỏa mãn đồng thời cả ba điều kiện sau:

(1) $$A_1^2 = A_2^2 = \cdots = A_k^2 = 0$$,

(2) $$A_i A_j = A_j A_i$$ với mọi $$1 \leqslant i, j \leqslant k$$, và

(3) $$A_1 A_2 \cdots A_k \neq 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$f \neq 0$$ là một đa thức với hệ số thực. Định nghĩa dãy đa thức $$f_0, f_1, f_2, \ldots$$ bởi $$f_0 = f$$ và $$f_{n+1} = f_n + f'_n$$ với mọi $$n \geqslant 0$$. Chứng minh rằng tồn tại một số $$N$$ sao cho với mọi $$n \geqslant N$$, tất cả các nghiệm của $$f_n$$ đều là số thực.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Không. Hàm số $$f(x) = e^x$$ cũng có tính chất này vì $$c e^x = e^{x + \log c}$$ (tức đồ thị của $$cf$$ thu được từ đồ thị của $$f$$ bằng một phép tịnh tiến theo phương ngang).
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Ta khẳng định rằng $$29 \mid x, y, z$$. Khi đó $$x^4 + y^4 + z^4$$ rõ ràng chia hết cho $$29^4$$.

Giả sử ngược lại rằng $$29$$ không chia hết đồng thời cả ba số $$x, y, z$$. Không mất tính tổng quát, giả sử $$29 \nmid x$$. Vì các lớp thặng dư môđun $$29$$ lập thành một trường, tồn tại $$w \in \mathbb{Z}$$ sao cho $$xw \equiv 1 \pmod{29}$$. Khi đó $$(xw)^4 + (yw)^4 + (zw)^4$$ cũng chia hết cho $$29$$. Do đó ta có thể giả sử $$x \equiv 1 \pmod{29}$$.

Như vậy ta cần chứng minh $$y^4 + z^4 \equiv -1 \pmod{29}$$, tức là $$y^4 \equiv -1 - z^4 \pmod{29}$$, là không thể. Chỉ có tám giá trị lũy thừa bậc bốn theo môđun $$29$$:

$$
\begin{aligned}
0 &\equiv 0^4, \\
1 &\equiv 1^4 \equiv 12^4 \equiv 17^4 \equiv 28^4 \pmod{29}, \\
7 &\equiv 8^4 \equiv 9^4 \equiv 20^4 \equiv 21^4 \pmod{29}, \\
16 &\equiv 2^4 \equiv 5^4 \equiv 24^4 \equiv 27^4 \pmod{29}, \\
20 &\equiv 6^4 \equiv 14^4 \equiv 15^4 \equiv 23^4 \pmod{29}, \\
23 &\equiv 3^4 \equiv 7^4 \equiv 22^4 \equiv 26^4 \pmod{29}, \\
24 &\equiv 4^4 \equiv 10^4 \equiv 19^4 \equiv 25^4 \pmod{29}, \\
25 &\equiv 11^4 \equiv 13^4 \equiv 16^4 \equiv 18^4 \pmod{29}.
\end{aligned}
$$

Các hiệu $$-1 - z^4$$ đồng dư lần lượt với $$28, 27, 21, 12, 8, 5, 4, 3 \pmod{29}$$. Không có lớp thặng dư nào trong số này xuất hiện trong danh sách các lũy thừa bậc bốn trên. Mâu thuẫn.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Giả sử ngược lại $$f(x) \neq x$$ với mọi $$x \in C$$. Gọi $$[a, b]$$ là đoạn đóng nhỏ nhất chứa $$C$$ (tồn tại vì $$C$$ khác rỗng, đóng và bị chặn, tức $$a = \min C$$ và $$b = \max C$$). Khi đó $$a, b \in C$$. Theo giả thiết, $$f(a) > a$$ và $$f(b) < b$$.

Đặt $$p = \sup\{x \in C : f(x) > x\}$$. Vì $$C$$ đóng nên $$p \in C$$, và vì $$f$$ liên tục nên $$f(p) \geqslant p$$; do $$f(p) \neq p$$ ta có $$f(p) > p$$. Theo định nghĩa của $$p$$, với mọi $$x \in C$$ mà $$x > p$$ thì ta có $$f(x) < x$$. Áp dụng điều này cho $$x = f(p) \in C$$ (vì $$f(p) > p$$), ta nhận được $$f(f(p)) < f(p)$$, trái với tính không giảm của $$f$$ (vì $$f(p) > p$$ kéo theo $$f(f(p)) \geqslant f(p)$$). Mâu thuẫn.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Nhận xét rằng $$A = B^2$$, trong đó $$B = (b_{ij})$$ là ma trận cỡ $$n \times n$$ với

$$
b_{ij} = \begin{cases}
1 & \text{nếu } i - j \equiv \pm 1 \pmod{n}, \\
0 & \text{trong trường hợp khác.}
\end{cases}
$$

Do đó chỉ cần tính $$\det B$$ (rồi lấy $$\det A = (\det B)^2$$).

*(Trường hợp $$n = 3$$: $$B = \begin{pmatrix} 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{pmatrix}$$ có $$\det B = 2$$, nên $$\det A = 4$$.)*

Để tính $$\det B$$ với $$n$$ lẻ tổng quát, khai triển định thức theo hàng thứ nhất, rồi khai triển cả hai định thức con theo cột thứ nhất:

$$
\begin{aligned}
\det B &= \begin{vmatrix}
0 & 1 & & & & 1 \\
1 & 0 & 1 & & & \\
& 1 & 0 & 1 & & \\
& & 1 & \ddots & \ddots & \\
& & & \ddots & 0 & 1 \\
& & & & 1 & 0 & 1 \\
1 & & & & & 1 & 0
\end{vmatrix}
= -\begin{vmatrix}
1 & 1 & & & & \\
& 0 & 1 & & & \\
& 1 & \ddots & \ddots & & \\
& & \ddots & 0 & 1 & \\
& & & 1 & 0 & 1 \\
1 & & & & 1 & 0
\end{vmatrix}
+ \begin{vmatrix}
1 & 0 & 1 & & & \\
& 1 & 0 & 1 & & \\
& & 1 & \ddots & \ddots & \\
& & & \ddots & 0 & 1 \\
& & & & 1 & 0 \\
1 & & & & & 1
\end{vmatrix} \\
&= -\left(
\begin{vmatrix}
0 & 1 & & & \\
1 & \ddots & \ddots & & \\
& \ddots & 0 & 1 & \\
& & 1 & 0 & 1 \\
& & & 1 & 0
\end{vmatrix}
- \begin{vmatrix}
1 & & & & \\
0 & 1 & & & \\
1 & \ddots & \ddots & & \\
& \ddots & 0 & 1 & \\
& & 1 & 0 & 1
\end{vmatrix}
\right)
+ \left(
\begin{vmatrix}
1 & 0 & 1 & & \\
& 1 & \ddots & \ddots & \\
& & \ddots & 0 & 1 \\
& & & 1 & 0 \\
& & & & 1
\end{vmatrix}
- \begin{vmatrix}
0 & 1 & & & \\
1 & 0 & 1 & & \\
& 1 & \ddots & \ddots & \\
& & \ddots & 0 & 1 \\
& & & 1 & 0
\end{vmatrix}
\right) \\
&= -(0 - 1) + (1 - 0) = 2,
\end{aligned}
$$

bởi vì ma trận thứ hai và thứ ba là tam giác dưới/trên có đường chéo toàn số $$1$$ (nên định thức bằng $$1$$), còn trong ma trận thứ nhất và thứ tư (cỡ lẻ $$n - 2$$) ta có tổ hợp tuyến tính $$\text{hàng}_1 - \text{hàng}_3 + \text{hàng}_5 - \cdots \pm \text{hàng}_{n-2} = \vec{0}$$ (nên định thức bằng $$0$$).

Vậy $$\det B = 2$$ và do đó $$\det A = 4$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Đáp số là $$n_k = 2^k$$.

*Chứng minh $$n_k \leqslant 2^k$$ (xây dựng):* Gọi $$V$$ là không gian vectơ thực số chiều $$2^k$$ có các vectơ cơ sở ký hiệu là $$[S]$$, trong đó $$S$$ chạy qua tất cả $$2^k$$ tập con của $$\{1, 2, \ldots, k\}$$. Định nghĩa các tự đồng cấu $$A_i : V \to V$$ bởi

$$
A_i[S] = \begin{cases}
0 & \text{nếu } i \in S, \\
[S \cup \{i\}] & \text{nếu } i \notin S
\end{cases}
$$

với mọi $$i = 1, 2, \ldots, k$$ và $$S \subset \{1, 2, \ldots, k\}$$. Dễ thấy $$A_i^2 = 0$$ và $$A_i A_j = A_j A_i$$ với mọi $$i, j$$. Hơn nữa,

$$
A_1 A_2 \cdots A_k[\varnothing] = [\{1, 2, \ldots, k\}] \neq 0,
$$

nên $$A_1 A_2 \cdots A_k \neq 0$$.

*Chứng minh $$n_k \geqslant 2^k$$:* Giả sử $$A_1, A_2, \ldots, A_k$$ là các ma trận thực cỡ $$n \times n$$ thỏa mãn ba điều kiện bài toán. Chọn một vectơ thực $$v \in \mathbb{R}^n$$ sao cho $$A_1 A_2 \cdots A_k v \neq 0$$. Ký hiệu $$\mathcal{P}$$ là tập tất cả các tập con của $$\{1, 2, \ldots, k\}$$.

Với mỗi tập $$X = \{x_1, x_2, \ldots, x_r\} \in \mathcal{P}$$, định nghĩa $$A_X = A_{x_1} A_{x_2} \cdots A_{x_r}$$ (với $$A_\varnothing = I$$) và $$v_X = A_X v$$. Viết $$\bar{X} = \{1, 2, \ldots, k\} \setminus X$$ là phần bù của $$X$$.

Ta chứng minh họ $$2^k$$ vectơ $$\{v_X : X \in \mathcal{P}\}$$ độc lập tuyến tính. Giả sử có một quan hệ phụ thuộc tuyến tính không tầm thường

$$
\sum_{Y \in \mathcal{P}} c_Y v_Y = 0.
$$

Trong các tập $$Y$$ có $$c_Y \neq 0$$, chọn một tập $$X$$ có lực lượng $$\lvert X \rvert$$ nhỏ nhất. Tác động toán tử $$A_{\bar{X}}$$ lên hai vế:
- Với mọi $$Y \neq X$$ có $$c_Y \neq 0$$, vì $$\lvert Y \rvert \geqslant \lvert X \rvert$$ và $$Y \neq X$$ nên $$Y \not\subseteq X$$, tức tồn tại phần tử $$y \in Y \setminus X = Y \cap \bar{X}$$. Khi đó
  $$A_{\bar{X}} v_Y = A_{\bar{X} \setminus \{y\}} A_y^2 v_{Y \setminus \{y\}} = 0$$
  do các ma trận giao hoán và $$A_y^2 = 0$$.
- Với $$Y = X$$, ta có $$A_{\bar{X}} v_X = A_{\bar{X}} A_X v = A_1 A_2 \cdots A_k v \neq 0$$.

Từ đó suy ra $$c_X A_1 A_2 \cdots A_k v = 0$$, nên $$c_X = 0$$, mâu thuẫn. Vậy $$\{v_X : X \in \mathcal{P}\}$$ độc lập tuyến tính trong $$\mathbb{R}^n$$, suy ra $$n \geqslant \lvert \mathcal{P} \rvert = 2^k$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Để chứng minh, ta cần hai bổ đề sau.

**Bổ đề 1.** Với mọi đa thức $$g$$, ký hiệu $$d(g)$$ là khoảng cách nhỏ nhất giữa hai nghiệm thực phân biệt bất kỳ của nó ($$d(g) = \infty$$ nếu $$g$$ có nhiều nhất một nghiệm thực). Giả sử $$g$$ và $$g + g'$$ đều có bậc $$k \geqslant 2$$ và có $$k$$ nghiệm thực phân biệt. Khi đó $$d(g + g') \geqslant d(g)$$.

*Chứng minh Bổ đề 1.* Gọi $$x_1 < x_2 < \cdots < x_k$$ là các nghiệm của $$g$$. Giả sử phản chứng tồn tại hai nghiệm $$a, b$$ của $$g + g'$$ thỏa mãn $$0 < b - a < d(g)$$. Khi đó $$a, b$$ không thể là nghiệm của $$g$$, và

$$
\frac{g'(a)}{g(a)} = \frac{g'(b)}{g(b)} = -1. \tag{1}
$$

Vì $$\frac{g'}{g} = \sum_{i=1}^k \frac{1}{x - x_i}$$ nghịch biến ngặt trên mỗi khoảng giữa hai nghiệm liên tiếp của $$g$$, phải tồn tại chỉ số $$j$$ sao cho $$a < x_j < b$$.

Với mọi $$i = 1, 2, \ldots, k - 1$$, ta có $$x_{i+1} - x_i \geqslant d(g) > b - a$$, nên $$a - x_i > b - x_{i+1}$$. Nếu $$i < j$$ thì cả hai vế đều âm; nếu $$i \geqslant j$$ thì cả hai vế đều dương. Trong cả hai trường hợp ta đều có $$\frac{1}{a - x_i} < \frac{1}{b - x_{i+1}}$$, và do đó

$$
\frac{g'(a)}{g(a)} = \sum_{i=1}^{k-1} \frac{1}{a - x_i} + \underbrace{\frac{1}{a - x_k}}_{< 0} < \sum_{i=1}^{k-1} \frac{1}{b - x_{i+1}} + \underbrace{\frac{1}{b - x_1}}_{> 0} = \frac{g'(b)}{g(b)},
$$

mâu thuẫn với (1). $$\square$$

Bây giờ ta quay lại chứng minh bài toán. Ký hiệu $$m = \deg f$$. Ta chứng minh bằng quy nạp theo $$m$$ rằng $$f_n$$ có $$m$$ nghiệm thực phân biệt với mọi $$n$$ đủ lớn. Các trường hợp $$m = 0, 1$$ hiển nhiên; giả sử $$m \geqslant 2$$. Không mất tính tổng quát, giả sử $$f$$ monic (hệ số cao nhất bằng $$1$$).

Theo giả thiết quy nạp, kết quả đúng với $$f'$$ (lưu ý $$(f_n)' = (f')_n$$), nên bằng cách bỏ qua hữu hạn số hạng đầu, ta có thể giả sử $$f'_n$$ có $$m - 1$$ nghiệm thực phân biệt với mọi $$n$$. Ký hiệu các nghiệm này theo thứ tự giảm dần là

$$
x_1^{(n)} > x_2^{(n)} > \cdots > x_{m-1}^{(n)}.
$$

Khi đó $$f_n$$ đạt cực tiểu địa phương tại $$x_1^{(n)}, x_3^{(n)}, x_5^{(n)}, \ldots$$ và đạt cực đại địa phương tại $$x_2^{(n)}, x_4^{(n)}, x_6^{(n)}, \ldots$$.

Nhận xét rằng trên mỗi khoảng $$(x_{i+1}^{(n)}, x_i^{(n)})$$, hàm $$f'_{n+1} = f'_n + f''_n$$ phải có một nghiệm (áp dụng định lý Rolle cho hàm $$e^x f'_n(x)$$); điều tương tự đúng với khoảng $$(-\infty, x_{m-1}^{(n)})$$. Do $$f'_{n+1}$$ chỉ có bậc $$m - 1$$, trong mỗi khoảng trong số $$m - 1$$ khoảng này $$f'_{n+1}$$ có *đúng một* nghiệm. Điều này cho ta sự xen kẽ:

$$
x_1^{(n)} > x_1^{(n+1)} > x_2^{(n)} > x_2^{(n+1)} > x_3^{(n)} > x_3^{(n+1)} > \cdots \tag{2}
$$

**Bổ đề 2.** Ta có $$\lim_{n \to \infty} f_n(x_j^{(n)}) = -\infty$$ nếu $$j$$ lẻ, và $$\lim_{n \to \infty} f_n(x_j^{(n)}) = +\infty$$ nếu $$j$$ chẵn.

Bổ đề 2 lập tức suy ra kết quả bài toán: với $$n$$ đủ lớn, mọi giá trị cực đại của $$f_n$$ đều dương và mọi giá trị cực tiểu của $$f_n$$ đều âm, cùng với giới hạn tại $$\pm\infty$$ suy ra $$f_n$$ có $$m$$ nghiệm thực phân biệt.

*Chứng minh Bổ đề 2.* Đặt $$d = \min\{d(f'), 1\}$$; theo Bổ đề 1, $$d(f'_n) \geqslant d$$ với mọi $$n$$. Đặt $$\varepsilon = \frac{(m - 1) d^{m-1}}{m^{m-1}} > 0$$. Ta sẽ chứng minh rằng

$$
f_{n+1}(x_j^{(n+1)}) \geqslant f_n(x_j^{(n)}) + \varepsilon \quad \text{với } j \text{ chẵn.} \tag{3}
$$

(Trường hợp $$j$$ lẻ chứng minh tương tự.) Để làm điều này, viết tắt $$f = f_n$$, $$b = x_j^{(n)}$$, và chọn $$a$$ thỏa mãn $$d \leqslant b - a \leqslant 1$$ sao cho $$f'$$ không có nghiệm trong khoảng $$(a, b)$$. Định nghĩa $$\xi$$ bởi hệ thức $$b - \xi = \frac{1}{m}(b - a)$$; khi đó $$\xi \in (a, b)$$. Ta sẽ chứng minh $$f(\xi) + f'(\xi) \geqslant f(b) + \varepsilon$$.

Nhận xét rằng (vì $$x_i^{(n)} \leqslant a$$ với $$i > j$$ và $$x_i^{(n)} > b$$ với $$i < j$$ — dùng quy ước đánh số tăng dần cho $$x_i^{(n)}$$ trong tính toán này):

$$
\frac{f''(\xi)}{f'(\xi)} = \sum_{i=1}^{m-1} \frac{1}{\xi - x_i^{(n)}} = \sum_{i < j} \underbrace{\frac{1}{\xi - x_i^{(n)}}}_{< \frac{1}{\xi - a}} + \frac{1}{\xi - b} + \sum_{i > j} \underbrace{\frac{1}{\xi - x_i^{(n)}}}_{< 0} < (m - 1)\frac{1}{\xi - a} + \frac{1}{\xi - b} = 0.
$$

Đẳng thức cuối cùng đúng do định nghĩa của $$\xi$$ (vì $$\xi - a = (m - 1)(b - \xi)$$). Vì $$f'$$ dương và $$\frac{f''}{f'}$$ giảm trên $$(a, b)$$, nên $$f''$$ âm trên $$(\xi, b)$$. Do đó $$f'$$ giảm trên $$(\xi, b)$$, suy ra

$$
f(b) - f(\xi) = \int_\xi^b f'(t)\,\mathrm{d}t \leqslant \int_\xi^b f'(\xi)\,\mathrm{d}t = (b - \xi) f'(\xi).
$$

Vì vậy,

$$
\begin{aligned}
f(\xi) + f'(\xi) &\geqslant f(b) - (b - \xi) f'(\xi) + f'(\xi) \\
&= f(b) + \bigl(1 - (b - \xi)\bigr) f'(\xi) \\
&= f(b) + \left(1 - \frac{1}{m}(b - a)\right) f'(\xi) \\
&\geqslant f(b) + \left(1 - \frac{1}{m}\right) f'(\xi).
\end{aligned}
$$

Kết hợp với đánh giá (vì $$f$$ monic bậc $$m$$ nên $$f'$$ có hệ số cao nhất $$m$$):

$$
f'(\xi) = \lvert f'(\xi) \rvert = m \prod_{i=1}^{m-1} \underbrace{\lvert \xi - x_i^{(n)} \rvert}_{\geqslant \lvert \xi - b \rvert} \geqslant m \lvert \xi - b \rvert^{m-1} \geqslant \frac{d^{m-1}}{m^{m-2}},
$$

ta thu được

$$
f(\xi) + f'(\xi) \geqslant f(b) + \frac{m - 1}{m} \cdot \frac{d^{m-1}}{m^{m-2}} = f(b) + \varepsilon.
$$

Vì $$\xi \in (x_{j+1}^{(n)}, x_j^{(n)})$$ và $$x_j^{(n+1)}$$ là điểm cực đại của $$f_{n+1} = f + f'$$ trên khoảng này, ta suy ra $$f_{n+1}(x_j^{(n+1)}) \geqslant f_{n+1}(\xi) = f(\xi) + f'(\xi) \geqslant f(b) + \varepsilon$$, chứng minh (3). Bổ đề 2 được hoàn tất. $$\square$$
</details>

<p class="mp-credit">Nguồn: IMC 2007, Blagoevgrad, Bulgaria, Day 2, August 6, 2007, Problems and Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
