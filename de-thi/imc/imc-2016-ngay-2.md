---
layout: page
title: "IMC 2016, ngày thi thứ hai (28/7/2016)"
lang: vi
permalink: /de-thi/imc/imc-2016-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2016, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 28/7/2016 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$(x_1, x_2, \ldots)$$ là một dãy số thực dương thỏa mãn $$\sum_{n=1}^{\infty} \frac{x_n}{2n - 1} = 1$$. Chứng minh rằng

$$
\sum_{k=1}^{\infty} \sum_{n=1}^{k} \frac{x_n}{k^2} \le 2.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Hôm nay, Ivan Người Xưng Tội ưa thích các hàm liên tục $$f : [0, 1] \to \mathbb{R}$$ thỏa mãn $$f(x) + f(y) \ge \lvert x - y \rvert$$ với mọi cặp $$x, y \in [0, 1]$$. Tìm giá trị nhỏ nhất của $$\int_0^1 f$$ trên tất cả các hàm ưa thích.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$n$$ là một số nguyên dương, và ký hiệu $$\mathbb{Z}_n$$ là vành các số nguyên modulo $$n$$. Giả sử tồn tại một hàm $$f : \mathbb{Z}_n \to \mathbb{Z}_n$$ thỏa mãn cả ba tính chất sau với mọi $$x \in \mathbb{Z}_n$$:

(i) $$f(x) \neq x$$,

(ii) $$f(f(x)) = x$$,

(iii) $$f(f(f(x + 1) + 1) + 1) = x$$.

Chứng minh rằng $$n \equiv 2 \pmod 4$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$k$$ là một số nguyên dương. Với mỗi số nguyên không âm $$n$$, gọi $$f(n)$$ là số nghiệm $$(x_1, \ldots, x_k) \in \mathbb{Z}^k$$ của bất đẳng thức $$\lvert x_1 \rvert + \cdots + \lvert x_k \rvert \le n$$. Chứng minh rằng với mọi $$n \ge 1$$, ta có $$f(n - 1)f(n + 1) \le f(n)^2$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$A$$ là một ma trận phức cỡ $$n \times n$$ có mọi giá trị riêng có môđun không vượt quá $$1$$. Chứng minh rằng

$$
\lVert A^n \rVert \le \frac{n}{\ln 2} \lVert A \rVert^{n-1}.
$$

(Ở đây $$\lVert B \rVert = \sup_{\lVert x \rVert \le 1} \lVert Bx \rVert$$ với mọi ma trận $$B$$ cỡ $$n \times n$$ và $$\lVert x \rVert = \sqrt{\sum_{i=1}^{n} \lvert x_i \rvert^2}$$ với mọi vectơ phức $$x \in \mathbb{C}^n$$.)
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Gerhard J. Woeginger, Hà Lan.*

**Lời giải.** Bằng cách đổi thứ tự lấy tổng,

$$
\sum_{k=1}^{\infty} \sum_{n=1}^{k} \frac{x_n}{k^2} = \sum_{1 \le n \le k} \frac{x_n}{k^2} = \sum_{n=1}^{\infty} \left( x_n \sum_{k=n}^{\infty} \frac{1}{k^2} \right).
$$

Sau đó ta sử dụng đánh giá trên

$$
\sum_{k=n}^{\infty} \frac{1}{k^2} \le \sum_{k=n}^{\infty} \frac{1}{k^2 - \frac{1}{4}} = \sum_{k=n}^{\infty} \left(\frac{1}{k - \frac{1}{2}} - \frac{1}{k + \frac{1}{2}}\right) = \frac{1}{n - \frac{1}{2}}
$$

và thu được

$$
\sum_{k=1}^{\infty} \sum_{n=1}^{k} \frac{x_n}{k^2} = \sum_{n=1}^{\infty} \left( x_n \sum_{k=n}^{\infty} \frac{1}{k^2} \right) < \sum_{n=1}^{\infty} \left( x_n \cdot \frac{1}{n - \frac{1}{2}} \right) = 2 \sum_{n=1}^{\infty} \frac{x_n}{2n - 1} = 2.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải.** Giá trị nhỏ nhất của $$\int_0^1 f$$ là $$\frac{1}{4}$$.

Áp dụng giả thiết với $$0 \le x \le \frac{1}{2}$$, $$y = x + \frac{1}{2}$$, ta được

$$
f(x) + f\!\left(x + \tfrac{1}{2}\right) \ge \tfrac{1}{2}.
$$

Lấy tích phân,

$$
\int_0^1 f(x)\,\mathrm{d}x = \int_0^{1/2} \left(f(x) + f\!\left(x + \tfrac{1}{2}\right)\right)\mathrm{d}x \ge \int_0^{1/2} \tfrac{1}{2}\,\mathrm{d}x = \tfrac{1}{4}.
$$

Mặt khác, hàm $$f(x) = \left\lvert x - \tfrac{1}{2} \right\rvert$$ thỏa mãn điều kiện bài toán vì

$$
\lvert x - y \rvert = \left\lvert \left(x - \tfrac{1}{2}\right) + \left(\tfrac{1}{2} - y\right) \right\rvert \le \left\lvert x - \tfrac{1}{2} \right\rvert + \left\lvert \tfrac{1}{2} - y \right\rvert = f(x) + f(y),
$$

và đạt giá trị

$$
\int_0^1 f(x)\,\mathrm{d}x = \int_0^{1/2} \left(\tfrac{1}{2} - x\right)\mathrm{d}x + \int_{1/2}^1 \left(x - \tfrac{1}{2}\right)\mathrm{d}x = \frac{1}{8} + \frac{1}{8} = \frac{1}{4}.
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Ander Lamaison Vidarte, Trường Toán học Berlin, Đức.*

**Lời giải.** Từ tính chất (ii) ta thấy $$f$$ là toàn ánh, do đó $$f$$ là một hoán vị của các phần tử trong $$\mathbb{Z}_n$$ có cấp không vượt quá $$2$$. Vì vậy, hoán vị $$f$$ là tích của các phép chuyển vị rời nhau có dạng $$(x, f(x))$$. Tính chất (i) suy ra hoán vị này không có điểm bất động, nên $$n$$ phải là số chẵn và số phép chuyển vị đúng bằng $$n/2$$.

Xét hoán vị $$g(x) = f(x + 1)$$. Nếu $$g$$ là hoán vị lẻ thì $$g \circ g \circ g$$ cũng là hoán vị lẻ. Nhưng tính chất (iii) buộc $$g \circ g \circ g$$ là phép đồng nhất, vốn là hoán vị chẵn. Vậy $$g$$ không thể lẻ; $$g$$ phải là hoán vị chẵn. Hoán vị vòng $$h(x) = x - 1$$ có cấp $$n$$ là số chẵn, nên $$h$$ là hoán vị lẻ. Khi đó $$f(x) = (g \circ h)(x)$$ là hoán vị lẻ. Vì $$f$$ là tích của $$n/2$$ phép chuyển vị, suy ra $$n/2$$ phải là số lẻ, tức là $$n \equiv 2 \pmod 4$$.

*Nhận xét.* Tồn tại hàm thỏa mãn (i)–(iii) với mọi $$n \equiv 2 \pmod 4$$. Với $$n = 2$$ lấy $$f(1) = 2, f(2) = 1$$. Với $$n \ge 6$$, đặt $$n = 4k + 2$$, lấy một đa giác đều $$k + 2$$ cạnh và chia nó thành $$k$$ tam giác bằng $$k - 1$$ đường chéo. Vẽ một đường tròn cắt mỗi cạnh và mỗi đường chéo tại $$2$$ điểm; tổng cộng có $$4k + 2$$ giao điểm. Đánh số các giao điểm theo chiều kim đồng hồ quanh đường tròn. Trên mỗi cạnh và mỗi đường chéo có hai giao điểm; cho $$f$$ hoán đổi hai điểm đó cho nhau. Hàm $$f$$ này hiển nhiên thỏa mãn (i) và (ii). Với mỗi $$x$$, hoặc ta có $$f(x + 1) = x$$, hoặc việc cộng $$1$$ rồi tác động $$f$$ ba lần chính là đi một vòng quanh ba cạnh của một tam giác, nên hàm thỏa mãn (iii).
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Esteban Arreaga, Renan Finder và José Madrid, IMPA, Rio de Janeiro.*

**Lời giải 1.** Ta chứng minh bằng quy nạp theo $$k$$. Nếu $$k = 1$$ thì $$f(n) = 2n + 1$$ và bất đẳng thức suy ra ngay từ bất đẳng thức AM–GM.

Giả sử $$k \ge 2$$ và mệnh đề đúng với $$k - 1$$. Gọi $$g(m)$$ là số nghiệm nguyên của $$\lvert x_1 \rvert + \cdots + \lvert x_{k-1} \rvert \le m$$; theo giả thiết quy nạp, $$g(m - 1)g(m + 1) \le g(m)^2$$, tương đương với

$$
\frac{g(0)}{g(1)} \le \frac{g(1)}{g(2)} \le \frac{g(2)}{g(3)} \le \cdots.
$$

Với mọi hằng số nguyên $$c$$, bất đẳng thức $$\lvert x_1 \rvert + \cdots + \lvert x_{k-1} \rvert + \lvert c \rvert \le n$$ có $$g(n - \lvert c \rvert)$$ nghiệm nguyên. Do đó, ta có hệ thức truy hồi

$$
f(n) = \sum_{c=-n}^{n} g(n - \lvert c \rvert) = g(n) + 2g(n - 1) + \cdots + 2g(0).
$$

Suy ra

$$
\begin{aligned}
\frac{f(n - 1)}{f(n)}
&= \frac{g(n - 1) + 2g(n - 2) + \cdots + 2g(0)}{g(n) + 2g(n - 1) + \cdots + 2g(1) + 2g(0)} \\
&\le \frac{g(n) + g(n - 1) + \bigl(g(n - 1) + \cdots + 2g(0) + 2 \cdot 0\bigr)}{g(n + 1) + g(n) + \bigl(g(n) + \cdots + 2g(1) + 2g(0)\bigr)} = \frac{f(n)}{f(n + 1)},
\end{aligned}
$$

điều phải chứng minh.

**Lời giải 2.** Trước hết ta tính hàm sinh của $$f(n)$$:

$$
\sum_{n=0}^{\infty} f(n) q^n = \sum_{(x_1, x_2, \ldots, x_k) \in \mathbb{Z}^k} \sum_{c=0}^{\infty} q^{\lvert x_1 \rvert + \lvert x_2 \rvert + \cdots + \lvert x_k \rvert + c} = \left(\sum_{x \in \mathbb{Z}} q^{\lvert x \rvert}\right)^k \frac{1}{1 - q} = \frac{(1 + q)^k}{(1 - q)^{k+1}}.
$$

Với mỗi $$a = 0, 1, \ldots$$, ký hiệu $$g_a(n)$$ ($$n = 0, 1, 2, \ldots$$) là các hệ số trong khai triển

$$
\frac{(1 + q)^a}{(1 - q)^{k+1}} = \sum_{n=0}^{\infty} g_a(n) q^n.
$$

Rõ ràng $$g_{a+1}(n) = g_a(n) + g_a(n - 1)$$ ($$n \ge 1$$) và $$g_a(0) = 1$$. Gọi một dãy số dương $$g(0), g(1), g(2), \ldots$$ là *tốt* nếu dãy $$\frac{g(n-1)}{g(n)}$$ ($$n = 1, 2, \ldots$$) là dãy tăng. Dễ dàng kiểm tra $$g_0$$ là dãy tốt:

$$
g_0(n) = \binom{k + n}{k}, \qquad \frac{g_0(n - 1)}{g_0(n)} = \frac{n}{k + n}.
$$

Nếu $$g$$ là dãy tốt thì dãy mới $$g'$$ xác định bởi $$g'(0) = g(0)$$, $$g'(n) = g(n) + g(n - 1)$$ ($$n \ge 1$$) cũng là dãy tốt, vì

$$
\frac{g'(n - 1)}{g'(n)} = \frac{g(n - 1) + g(n - 2)}{g(n) + g(n - 1)} = \frac{1 + \frac{g(n-2)}{g(n-1)}}{1 + \frac{g(n)}{g(n-1)}},
$$

trong đó quy ước $$g(-1) = 0$$. Vậy mỗi dãy $$g_1, g_2, \ldots, g_k = f$$ đều là dãy tốt, suy ra bất đẳng thức cần chứng minh.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Ian Morris và Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải 1.** Đặt $$r = \lVert A \rVert$$. Ta cần chứng minh $$\lVert A^n \rVert \le \frac{n}{\ln 2} r^{n-1}$$.

Như đã biết, chuẩn ma trận thỏa mãn $$\lVert XY \rVert \le \lVert X \rVert \cdot \lVert Y \rVert$$ với mọi ma trận $$X, Y$$, suy ra $$\lVert A^k \rVert \le \lVert A \rVert^k = r^k$$ với mọi số nguyên dương $$k$$.

Gọi $$\chi(t) = (t - \lambda_1)(t - \lambda_2) \cdots (t - \lambda_n) = t^n + c_1 t^{n-1} + \cdots + c_n$$ là đa thức đặc trưng của $$A$$. Theo công thức Viète ta có

$$
\lvert c_k \rvert = \left\lvert \sum_{1 \le i_1 < \cdots < i_k \le n} \lambda_{i_1} \cdots \lambda_{i_k} \right\rvert \le \sum_{1 \le i_1 < \cdots < i_k \le n} \lvert \lambda_{i_1} \cdots \lambda_{i_k} \rvert \le \binom{n}{k} \qquad (k = 1, 2, \ldots, n).
$$

Theo định lý Cayley–Hamilton ta có $$\chi(A) = 0$$, nên

$$
\lVert A^n \rVert = \lVert c_1 A^{n-1} + \cdots + c_n I \rVert \le \sum_{k=1}^{n} \binom{n}{k} \lVert A^{n-k} \rVert \le \sum_{k=1}^{n} \binom{n}{k} r^{n-k} = (1 + r)^n - r^n.
$$

Kết hợp với đánh giá tầm thường $$\lVert A^n \rVert \le r^n$$, ta được

$$
\lVert A^n \rVert \le \min\bigl(r^n, (1 + r)^n - r^n\bigr).
$$

Đặt $$r_0 = \frac{1}{\sqrt[n]{2} - 1}$$; dễ kiểm tra hai cận bằng nhau tại $$r = r_0$$, hơn nữa

$$
r_0 = \frac{1}{e^{\ln 2 / n} - 1} < \frac{n}{\ln 2}.
$$

Với $$r \le r_0$$, áp dụng cận tầm thường:

$$
\lVert A^n \rVert \le r^n \le r_0 \cdot r^{n-1} < \frac{n}{\ln 2} r^{n-1}.
$$

Với $$r > r_0$$, ta có

$$
\lVert A^n \rVert \le (1 + r)^n - r^n = r^{n-1} \cdot \frac{(1 + r)^n - r^n}{r^{n-1}}.
$$

Nhận xét rằng hàm $$f(r) = \frac{(1 + r)^n - r^n}{r^{n-1}}$$ nghịch biến vì tử số có bậc $$n - 1$$ và mọi hệ số đều dương, do đó

$$
\frac{(1 + r)^n - r^n}{r^{n-1}} < \frac{(1 + r_0)^n - r_0^n}{r_0^{n-1}} = r_0 \bigl((1 + 1/r_0)^n - 1\bigr) = r_0 < \frac{n}{\ln 2},
$$

suy ra $$\lVert A^n \rVert < \frac{n}{\ln 2} r^{n-1}$$.

**Lời giải 2.** Ta sử dụng các tính chất dễ chứng minh sau:

- Với mọi ma trận vuông $$A$$, tồn tại ma trận unita $$U$$ sao cho $$UAU^{-1}$$ là ma trận tam giác trên.
- Với mọi ma trận $$A, B$$, ta có $$\lVert A \rVert \le \lVert (A \mid B) \rVert$$ và $$\lVert B \rVert \le \lVert (A \mid B) \rVert$$, trong đó $$(A \mid B)$$ là ma trận ghép các cột của $$A$$ và $$B$$.
- Với mọi ma trận $$A, B$$, ta có $$\lVert A \rVert \le \left\lVert \binom{A}{B} \right\rVert$$ và $$\lVert B \rVert \le \left\lVert \binom{A}{B} \right\rVert$$, trong đó $$\binom{A}{B}$$ là ma trận ghép các hàng của $$A$$ và $$B$$.
- Việc thêm một hàng không hoặc một cột không vào ma trận không làm thay đổi chuẩn của nó.

Ta sẽ chứng minh bất đẳng thức mạnh hơn

$$
\lVert A^n \rVert \le n \lVert A \rVert^{n-1}
$$

cho mọi ma trận $$A$$ cỡ $$n \times n$$ có các giá trị riêng có môđun không vượt quá $$1$$. Quy nạp theo $$n$$. Trường hợp $$n = 1$$ là tầm thường. Không mất tính tổng quát, giả sử $$A$$ là ma trận tam giác trên:

$$
A = \begin{pmatrix}
a_{11} & a_{12} & \cdots & a_{1n} \\
0 & a_{22} & \cdots & a_{2n} \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & a_{nn}
\end{pmatrix}.
$$

Các giá trị riêng của $$A$$ chính là các phần tử trên đường chéo chính. Ta tách $$A$$ thành tổng $$3$$ ma trận $$A = X + Y + Z$$ như sau:

$$
X = \begin{pmatrix}
a_{11} & 0 & \cdots & 0 \\
0 & 0 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & 0
\end{pmatrix}, \quad
Y = \begin{pmatrix}
0 & a_{12} & \cdots & a_{1n} \\
0 & 0 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & 0
\end{pmatrix}, \quad
Z = \begin{pmatrix}
0 & 0 & \cdots & 0 \\
0 & a_{22} & \cdots & a_{2n} \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & a_{nn}
\end{pmatrix}.
$$

Gọi $$A'$$ là ma trận thu được từ $$A$$ bằng cách bỏ hàng đầu tiên và cột đầu tiên:

$$
A' = \begin{pmatrix}
a_{22} & \cdots & a_{2n} \\
\vdots & \ddots & \vdots \\
0 & \cdots & a_{nn}
\end{pmatrix}.
$$

Ta có $$\lVert X \rVert \le 1$$ vì $$\lvert a_{11} \rvert \le 1$$. Ta cũng có

$$
\lVert A' \rVert = \lVert Z \rVert \le \lVert Y + Z \rVert \le \lVert A \rVert.
$$

Ta phân tích $$A^n$$ như sau:

$$
A^n = X A^{n-1} + (Y + Z) A^{n-1}.
$$

Thay $$A = X + Y + Z$$ vào số hạng thứ hai và khai triển. Do các đẳng thức

$$
Y^2 = 0, \qquad YX = 0, \qquad ZY = 0, \qquad ZX = 0,
$$

chỉ còn lại các số hạng $$YZ^{n-1}$$ và $$Z^n$$. Do đó

$$
A^n = X A^{n-1} + (Y + Z) Z^{n-1}.
$$

Theo giả thiết quy nạp, $$\lVert A'^{n-1} \rVert \le (n - 1) \lVert A' \rVert^{n-2}$$, suy ra $$\lVert Z^{n-1} \rVert \le (n - 1) \lVert Z \rVert^{n-2} \le (n - 1) \lVert A \rVert^{n-2}$$. Vì vậy

$$
\lVert A^n \rVert \le \lVert X A^{n-1} \rVert + \lVert (Y + Z) Z^{n-1} \rVert \le \lVert A \rVert^{n-1} + (n - 1) \lVert Y + Z \rVert \lVert A \rVert^{n-2} \le n \lVert A \rVert^{n-1}.
$$
</details>

<p class="mp-credit">Nguồn: IMC 2016, Blagoevgrad, Bulgaria, Day 2, July 28, 2016, đề bài và lời giải chính thức, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
