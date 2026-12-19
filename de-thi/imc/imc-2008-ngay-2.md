---
layout: page
title: "IMC 2008, ngày thi thứ hai (28/7/2008)"
lang: vi
permalink: /de-thi/imc/imc-2008-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2008, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 28/7/2008, Blagoevgrad, Bulgaria &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$n, k$$ là các số nguyên dương và giả sử đa thức $$x^{2k} - x^k + 1$$ chia hết $$x^{2n} + x^n + 1$$. Chứng minh rằng $$x^{2k} + x^k + 1$$ cũng chia hết $$x^{2n} + x^n + 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho hai elip phân biệt. Một tiêu điểm của elip thứ nhất trùng với một tiêu điểm của elip thứ hai. Chứng minh rằng hai elip có nhiều nhất hai điểm chung.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$n$$ là một số nguyên dương. Chứng minh rằng $$2^{n-1}$$ chia hết

$$
\sum_{0 \leqslant k < n/2} \binom{n}{2k + 1} 5^k.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Gọi $$\mathbb{Z}[x]$$ là vành các đa thức hệ số nguyên, và cho $$f(x), g(x) \in \mathbb{Z}[x]$$ là các đa thức khác hằng sao cho $$g(x)$$ chia hết $$f(x)$$ trong $$\mathbb{Z}[x]$$. Chứng minh rằng nếu đa thức $$f(x) - 2008$$ có ít nhất $$81$$ nghiệm nguyên phân biệt, thì bậc của $$g(x)$$ lớn hơn $$5$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$n$$ là một số nguyên dương, và xét ma trận $$A = (a_{ij})_{1 \leqslant i, j \leqslant n}$$, trong đó

$$
a_{ij} = \begin{cases}
1 & \text{nếu } i + j \text{ là số nguyên tố,} \\
0 & \text{trong trường hợp khác.}
\end{cases}
$$

Chứng minh rằng $$\lvert \det A \rvert = k^2$$ với một số nguyên $$k$$ nào đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$\mathcal{H}$$ là một không gian Hilbert thực vô hạn chiều, $$d > 0$$, và giả sử $$S$$ là một tập hợp điểm (không nhất thiết đếm được) trong $$\mathcal{H}$$ sao cho khoảng cách giữa hai điểm phân biệt bất kỳ trong $$S$$ bằng $$d$$. Chứng minh rằng tồn tại một điểm $$y \in \mathcal{H}$$ sao cho

$$
\left\{\frac{\sqrt{2}}{d}(x - y) : x \in S\right\}
$$

là một hệ trực chuẩn các vectơ trong $$\mathcal{H}$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Đặt $$f(x) = x^{2n} + x^n + 1$$, $$g(x) = x^{2k} - x^k + 1$$, $$h(x) = x^{2k} + x^k + 1$$. Số phức $$x_1 = \cos\left(\frac{\pi}{3k}\right) + i\sin\left(\frac{\pi}{3k}\right)$$ là một nghiệm của $$g(x)$$.

Đặt $$\alpha = \frac{\pi n}{3k}$$. Vì $$g(x)$$ chia hết $$f(x)$$ nên $$f(x_1) = 0$$ (từ $$g(x_1) = 0$$). Vậy

$$
0 = x_1^{2n} + x_1^n + 1 = (\cos 2\alpha + i\sin 2\alpha) + (\cos \alpha + i\sin \alpha) + 1 = (2\cos \alpha + 1)(\cos \alpha + i\sin \alpha).
$$

Do đó $$2\cos \alpha + 1 = 0$$, tức là $$\alpha = \pm \frac{2\pi}{3} + 2\pi c$$ với $$c \in \mathbb{Z}$$.

Cho $$x_2$$ là một nghiệm bất kỳ của đa thức $$h(x)$$. Vì $$h(x) = \frac{x^{3k} - 1}{x^k - 1}$$, các nghiệm của $$h(x)$$ đều phân biệt và có dạng $$x_2 = \cos\frac{2\pi s}{3k} + i\sin\frac{2\pi s}{3k}$$, trong đó $$s = 3a \pm 1$$, $$a \in \mathbb{Z}$$. Chỉ cần chứng minh $$f(x_2) = 0$$. Ta có

$$
\begin{aligned}
f(x_2) &= x_2^{2n} + x_2^n + 1 = (\cos 4s\alpha + i\sin 4s\alpha) + (\cos 2s\alpha + i\sin 2s\alpha) + 1 \\
&= (2\cos 2s\alpha + 1)(\cos 2s\alpha + i\sin 2s\alpha) = 0,
\end{aligned}
$$

bởi vì $$2\cos(2s\alpha) + 1 = 2\cos\bigl(2s(\pm\frac{2\pi}{3} + 2\pi c)\bigr) + 1 = 2\cos\bigl(\frac{4\pi s}{3}\bigr) + 1 = 2\cos\bigl(\frac{4\pi}{3}(3a \pm 1)\bigr) + 1 = 0$$. Vậy $$h(x) \mid f(x)$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Ta đã biết một elip có thể được định nghĩa bởi một tiêu điểm (điểm $$F$$) và một đường chuẩn (đường thẳng $$\ell$$), là quỹ tích các điểm sao cho tỉ số giữa khoảng cách đến tiêu điểm và khoảng cách đến đường chuẩn bằng một hằng số tâm sai $$e < 1$$.

Do đó, nếu một điểm $$X$$ thuộc cả hai elip có chung tiêu điểm $$F$$ và các đường chuẩn tương ứng là $$\ell_1, \ell_2$$, thì

$$
e_1 \cdot d(X, \ell_1) = FX = e_2 \cdot d(X, \ell_2).
$$

Phương trình $$e_1 \cdot l_1(X) = \pm e_2 \cdot l_2(X)$$ (trong đó $$l_1, l_2$$ là các phương trình chuẩn hóa của đường thẳng $$\ell_1, \ell_2$$ sao cho $$l_i(F) > 0$$) xác định hai đường thẳng là tổ hợp tuyến tính của $$l_1, l_2$$. Tuy nhiên, vì mỗi elip nằm hoàn toàn về cùng một phía với tiêu điểm $$F$$ so với đường chuẩn của nó, nên chỉ dấu cộng $$e_1 \cdot l_1(X) = e_2 \cdot l_2(X)$$ mới khả thi. (Lưu ý rằng nếu hai đường chuẩn trùng nhau và $$e_1 = e_2$$ thì hai elip trùng nhau, trái giả thiết phân biệt.)

Như vậy mọi giao điểm của hai elip đều nằm trên cùng một đường thẳng. Giao của một đường thẳng với một elip có nhiều nhất hai điểm.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Theo công thức Binet, số Fibonacci thứ $$n$$ là

$$
F_n = \frac{1}{\sqrt{5}}\left(\left(\frac{1 + \sqrt{5}}{2}\right)^n - \left(\frac{1 - \sqrt{5}}{2}\right)^n\right).
$$

Khai triển theo nhị thức Newton, các số hạng lũy thừa chẵn của $$\sqrt{5}$$ triệt tiêu nhau, ta thu được

$$
F_n = \frac{1}{2^{n-1}}\left(\binom{n}{1} + \binom{n}{3} 5 + \cdots + \binom{n}{l} 5^{\frac{l-1}{2}}\right) = \frac{1}{2^{n-1}} \sum_{0 \leqslant k < n/2} \binom{n}{2k + 1} 5^k,
$$

trong đó $$l$$ là số lẻ lớn nhất không vượt quá $$n$$. Vì $$F_n$$ là một số nguyên, nên $$2^{n-1}$$ chia hết $$\sum_{0 \leqslant k < n/2} \binom{n}{2k + 1} 5^k$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Viết $$f(x) = g(x)h(x)$$ với $$h(x) \in \mathbb{Z}[x]$$.

Gọi $$a_1, \ldots, a_{81}$$ là $$81$$ nghiệm nguyên phân biệt của đa thức $$f(x) - 2008$$. Khi đó $$f(a_i) = g(a_i)h(a_i) = 2008$$ với mọi $$i = 1, \ldots, 81$$. Do đó $$g(a_1), \ldots, g(a_{81})$$ đều là các ước nguyên của $$2008$$.

Vì $$2008 = 2^3 \cdot 251$$ (với $$2, 251$$ là hai số nguyên tố), số $$2008$$ có đúng $$2 \cdot (3 + 1)(1 + 1) = 16$$ ước nguyên (tính cả ước âm). Theo nguyên lý Dirichlet, vì $$81 > 16 \cdot 5$$, tồn tại ít nhất $$6$$ giá trị bằng nhau trong các số $$g(a_1), \ldots, g(a_{81})$$, chẳng hạn $$g(a_1) = g(a_2) = \cdots = g(a_6) = c$$.

Khi đó $$g(x) - c$$ là một đa thức khác hằng có ít nhất $$6$$ nghiệm phân biệt (là $$a_1, \ldots, a_6$$), suy ra $$\deg g = \deg(g - c) \geqslant 6 > 5$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Gọi một ma trận vuông cỡ $$(2k - 1) \times (2k - 1)$$ là *loại (B)* nếu nó có dạng

$$
\begin{pmatrix}
0 & b_{12} & 0 & \ldots & b_{1,2k-2} & 0 \\
b_{21} & 0 & b_{23} & \ldots & 0 & b_{2,2k-1} \\
0 & b_{32} & 0 & \ldots & b_{3,2k-2} & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\
b_{2k-2,1} & 0 & b_{2k-2,3} & \ldots & 0 & b_{2k-2,2k-1} \\
0 & b_{2k-1,2} & 0 & \ldots & b_{2k-1,2k-2} & 0
\end{pmatrix}
$$

(chỉ các phần tử ở vị trí $$(i, j)$$ với $$i + j$$ lẻ có thể khác $$0$$). Mọi ma trận loại (B) đều có định thức bằng $$0$$, vì $$k$$ cột lẻ của nó chỉ có phần tử khác $$0$$ trên $$k - 1$$ hàng chẵn nên phụ thuộc tuyến tính.

Gọi một ma trận vuông cỡ $$2k \times 2k$$ là *loại (C)* nếu nó có dạng

$$
C' = \begin{pmatrix}
0 & c_{11} & 0 & c_{12} & \ldots & 0 & c_{1,k} \\
c_{11} & 0 & c_{12} & 0 & \ldots & c_{1,k} & 0 \\
0 & c_{21} & 0 & c_{22} & \ldots & 0 & c_{2,k} \\
c_{21} & 0 & c_{22} & 0 & \ldots & c_{2,k} & 0 \\
\vdots & \vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\
0 & c_{k,1} & 0 & c_{k,2} & \ldots & 0 & c_{k,k} \\
c_{k,1} & 0 & c_{k,2} & 0 & \ldots & c_{k,k} & 0
\end{pmatrix}.
$$

Bằng cách hoán vị các hàng và các cột (đưa hàng/cột lẻ lên trước, chẵn ra sau), ta thấy

$$
\lvert \det C' \rvert = \left\lvert \det \begin{pmatrix} C & 0 \\ 0 & C \end{pmatrix} \right\rvert = \lvert \det C \rvert^2,
$$

trong đó $$C = (c_{ij})_{1 \leqslant i, j \leqslant k}$$. Như vậy trị tuyệt đối định thức của mọi ma trận loại (C) đều là một số chính phương.

Bây giờ gọi $$X'$$ là ma trận thu được từ $$A$$ bằng cách thay hàng đầu tiên bởi $$(1, 0, 0, \ldots, 0)$$, và $$Y$$ là ma trận thu được từ $$A$$ bằng cách thay phần tử $$a_{11} = 1$$ bởi $$0$$. Theo tính đa tuyến tính của định thức theo hàng thứ nhất,

$$
\det A = \det X' + \det Y.
$$

Mặt khác $$X' = \begin{pmatrix} 1 & 0 \\ v & X \end{pmatrix}$$ với $$X$$ là ma trận cỡ $$(n - 1) \times (n - 1)$$ (xóa hàng 1 và cột 1 của $$A$$), nên $$\det A = \det X + \det Y$$. Xét hai trường hợp:

- Nếu $$n$$ lẻ: $$X$$ có cỡ chẵn là ma trận loại (C), còn $$Y$$ có cỡ lẻ là ma trận loại (B) (do $$i + j = 2$$ đã bị đặt bằng $$0$$ nên chỉ các vị trí $$i + j$$ nguyên tố lẻ mới bằng $$1$$). Do đó $$\det Y = 0$$ và $$\lvert \det A \rvert = \lvert \det X \rvert$$ là số chính phương.
- Nếu $$n$$ chẵn: $$X$$ là ma trận loại (B), còn $$Y$$ là ma trận loại (C). Do đó $$\det X = 0$$ và $$\lvert \det A \rvert = \lvert \det Y \rvert$$ là số chính phương.

*(Ghi chú: trong bài toán này, tập các số nguyên tố có thể được thay bởi bất kỳ tập con nào của $$\{2\} \cup \{3, 5, 7, 9, 11, \ldots\}$$.)*
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Rõ ràng nếu $$\mathcal{B}$$ là một hệ trực chuẩn trong không gian Hilbert $$\mathcal{H}$$, thì $$\{(d/\sqrt{2})e : e \in \mathcal{B}\}$$ là một tập các điểm mà hai điểm phân biệt bất kỳ cách nhau đúng bằng $$d$$. Ta cần chứng minh mọi tập điểm cách đều nhau $$S$$ đều là ảnh tịnh tiến của một tập như vậy.

Trước hết nhận xét rằng với bốn điểm phân biệt bất kỳ $$x_1, x_2, x_3, x_4 \in S$$:

$$
\begin{aligned}
\langle x_2 - x_1, x_2 - x_1 \rangle &= d^2, \\
\langle x_2 - x_1, x_3 - x_1 \rangle &= \frac{1}{2}\bigl(\lVert x_2 - x_1 \rVert^2 + \lVert x_3 - x_1 \rVert^2 - \lVert x_2 - x_3 \rVert^2\bigr) = \frac{1}{2}d^2, \\
\langle x_2 - x_1, x_4 - x_3 \rangle &= \langle x_2 - x_1, x_4 - x_1 \rangle - \langle x_2 - x_1, x_3 - x_1 \rangle = \frac{1}{2}d^2 - \frac{1}{2}d^2 = 0.
\end{aligned}
$$

Điều này cho thấy tích vô hướng giữa hai tổ hợp tuyến tính hữu hạn dạng $$\sum_{i=1}^n \lambda_i x_i$$ với $$\sum_{i=1}^n \lambda_i = 0$$ hoàn toàn phổ quát (không phụ thuộc vào $$\mathcal{H}$$ hay $$S$$), và có thể tính trực tiếp bằng mô hình chuẩn trong $$\mathbb{R}^n$$ (các đỉnh của đơn hình đều cạnh $$d$$, ứng với $$\frac{d}{\sqrt{2}} e_i$$).

**Trường hợp 1: $$S = \{x_1, \ldots, x_n\}$$ hữu hạn.**

Đặt trọng tâm $$x = \frac{1}{n}(x_1 + \cdots + x_n)$$. Vì $$\mathcal{H}$$ vô hạn chiều, chọn một vectơ khác không $$z \in [\operatorname{span}(x_1 - x, \ldots, x_n - x)]^\perp$$ và tìm $$y = x + \lambda z$$ với $$\lambda \in \mathbb{R}$$. Với $$i \neq j$$, ta có

$$
\langle x_i - y, x_j - y \rangle = \langle x_i - x, x_j - x \rangle + \lambda^2 \lVert z \rVert^2.
$$

Tính trên mô hình chuẩn trong $$\mathbb{R}^n$$:

$$
\langle x_1 - x, x_2 - x \rangle = \frac{d^2}{2}\left(\frac{2}{n}\left(\frac{1}{n} - 1\right) + \frac{n - 2}{n^2}\right) = -\frac{d^2}{2n}.
$$

Do đó chọn $$\lambda = \frac{d}{\sqrt{2n}\lVert z \rVert}$$ sẽ làm cho các vectơ $$\frac{\sqrt{2}}{d}(x_i - y)$$ trực giao từng đôi một và đều có chuẩn bằng $$1$$ (vì $$\langle x_i - x, x_i - x \rangle = \frac{d^2}{2}\frac{n - 1}{n}$$, cộng thêm $$\lambda^2 \lVert z \rVert^2 = \frac{d^2}{2n}$$ cho đúng $$\frac{d^2}{2}$$).

**Trường hợp 2: $$S$$ vô hạn.**

Chọn một dãy vô hạn $$T = \{x_1, x_2, \ldots\}$$ các điểm phân biệt trong $$S$$, và xét dãy trung bình

$$
y_n = \frac{1}{n}(x_1 + x_2 + \cdots + x_n).
$$

Ta chứng minh $$(y_n)$$ là một dãy Cauchy trong $$\mathcal{H}$$. Với $$m > n$$, tính trên mô hình chuẩn trong $$\mathbb{R}^m$$:

$$
\begin{aligned}
\lVert y_m - y_n \rVert^2 &= \frac{d^2}{2}\left\lVert \left(\frac{1}{m} - \frac{1}{n}, \ldots, \frac{1}{m} - \frac{1}{n}, \frac{1}{m}, \ldots, \frac{1}{m}\right)^\top \right\rVert_{\mathbb{R}^m}^2 \\
&= \frac{d^2}{2}\left(\frac{n(m - n)^2}{m^2 n^2} + \frac{m - n}{m^2}\right) = \frac{d^2}{2} \cdot \frac{m - n}{mn} = \frac{d^2}{2}\left(\frac{1}{n} - \frac{1}{m}\right) \to 0
\end{aligned}
$$

khi $$m, n \to \infty$$. Do tính đầy đủ của không gian Hilbert $$\mathcal{H}$$, tồn tại giới hạn $$y = \lim_{n \to \infty} y_n \in \mathcal{H}$$.

Với mọi $$n, p$$ phân biệt cố định và $$m > \max(n, p)$$, ta tính:

$$
\lVert x_n - y_m \rVert^2 = \frac{d^2}{2}\left[\frac{m - 1}{m^2} + \frac{(m - 1)^2}{m^2}\right] = \frac{d^2}{2} \cdot \frac{m - 1}{m} \to \frac{d^2}{2} \quad (m \to \infty),
$$

suy ra $$\lVert x_n - y \rVert = d/\sqrt{2}$$, và

$$
\langle x_n - y_m, x_p - y_m \rangle = \frac{d^2}{2}\left[\frac{m - 2}{m^2} - \frac{2}{m}\left(1 - \frac{1}{m}\right)\right] = -\frac{d^2}{2m} \to 0 \quad (m \to \infty),
$$

suy ra $$\langle x_n - y, x_p - y \rangle = 0$$. Vậy $$\left\{\frac{\sqrt{2}}{d}(x_n - y) : n \in \mathbb{N}\right\}$$ là một hệ trực chuẩn.

Cuối cùng, nếu $$S \setminus T$$ khác rỗng, với hai điểm phân biệt bất kỳ $$x', x'' \in S \setminus T$$, xét dãy $$T' = \{x', x'', x_1, x_2, \ldots\}$$. Dãy trung bình mới cũng hội tụ về đúng điểm $$y$$ đó:

$$
\lim_{n \to \infty} \frac{x' + x'' + x_1 + \cdots + x_n}{n + 2} = \lim_{n \to \infty} \frac{x_1 + \cdots + x_n}{n} = y.
$$

Áp dụng kết quả trên cho $$T'$$ cho thấy $$\left\{\frac{\sqrt{2}}{d}(x' - y), \frac{\sqrt{2}}{d}(x'' - y)\right\} \cup \left\{\frac{\sqrt{2}}{d}(x_n - y) : n \in \mathbb{N}\right\}$$ cũng trực chuẩn. Điều này đúng với mọi $$x', x'' \in S \setminus T$$, suy ra toàn bộ hệ $$\left\{\frac{\sqrt{2}}{d}(x - y) : x \in S\right\}$$ là một hệ trực chuẩn trong $$\mathcal{H}$$.
</details>

<p class="mp-credit">Nguồn: IMC 2008, Blagoevgrad, Bulgaria, Day 2, July 28, 2008, Problems and Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
