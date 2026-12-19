---
layout: page
title: "IMC 2017, ngày thi thứ nhất (2/8/2017)"
lang: vi
permalink: /de-thi/imc/imc-2017-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2017, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 2/8/2017 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Tìm tất cả các số phức $$\lambda$$ sao cho tồn tại một số nguyên dương $$n$$ và một ma trận thực $$A$$ cỡ $$n \times n$$ thỏa mãn $$A^2 = A^T$$ và $$\lambda$$ là một giá trị riêng của $$A$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$f : \mathbb{R} \to (0, \infty)$$ là một hàm khả vi, và giả sử tồn tại một hằng số $$L > 0$$ sao cho

$$
\vert f'(x) - f'(y)\vert \leqslant L\vert x - y\vert
$$

với mọi $$x, y$$. Chứng minh rằng

$$
\bigl(f'(x)\bigr)^2 < 2Lf(x)
$$

đúng với mọi $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Với mỗi số nguyên dương $$m$$, ký hiệu $$P(m)$$ là tích các ước nguyên dương của $$m$$ (ví dụ $$P(6) = 36$$). Với mỗi số nguyên dương $$n$$, xác định dãy

$$
a_1(n) = n, \qquad a_{k+1}(n) = P(a_k(n)) \quad (k = 1, 2, \ldots, 2016).
$$

Xác định xem với mọi tập con $$S \subseteq \{1, 2, \ldots, 2017\}$$, có tồn tại số nguyên dương $$n$$ thỏa mãn điều kiện sau hay không:

> Với mọi $$k$$ thỏa mãn $$1 \leqslant k \leqslant 2017$$, số $$a_k(n)$$ là số chính phương khi và chỉ khi $$k \in S$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Trong một thành phố có $$n$$ người, và mỗi người có đúng $$1000$$ người bạn (tình bạn luôn đối xứng). Chứng minh rằng có thể chọn ra một nhóm $$S$$ gồm một số người sao cho có ít nhất $$n/2017$$ người trong $$S$$ có đúng hai người bạn trong $$S$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$k$$ và $$n$$ là các số nguyên dương với $$n \geqslant k^2 - 3k + 4$$, và cho

$$
f(z) = z^{n-1} + c_{n-2} z^{n-2} + \cdots + c_0
$$

là một đa thức với hệ số phức thỏa mãn

$$
c_0 c_{n-2} = c_1 c_{n-3} = \cdots = c_{n-2} c_0 = 0.
$$

Chứng minh rằng $$f(z)$$ và $$z^n - 1$$ có nhiều nhất $$n - k$$ nghiệm chung.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Alexandr Bolbot, Đại học Tổng hợp Novosibirsk.*

**Lời giải.** Bình phương hai vế ta được

$$
A^4 = (A^2)^2 = (A^T)^2 = (A^2)^T = (A^T)^T = A,
$$

nên

$$
A^4 - A = 0;
$$

suy ra mọi giá trị riêng của $$A$$ đều là nghiệm của đa thức $$X^4 - X$$.

Các nghiệm của $$X^4 - X = X(X^3 - 1)$$ là $$0$$, $$1$$ và $$\dfrac{-1 \pm \sqrt{3} i}{2}$$. Để kiểm chứng các giá trị này đều đạt được, xét các ma trận

$$
A_0 = (0), \qquad A_1 = (1), \qquad
A_2 = \begin{pmatrix} -\frac{1}{2} & \frac{\sqrt{3}}{2} \\ -\frac{\sqrt{3}}{2} & -\frac{1}{2} \end{pmatrix}, \qquad
A_4 = \begin{pmatrix}
0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & -\frac{1}{2} & \frac{\sqrt{3}}{2} \\
0 & 0 & -\frac{\sqrt{3}}{2} & -\frac{1}{2}
\end{pmatrix}.
$$

Các số $$0$$ và $$1$$ lần lượt là giá trị riêng của các ma trận $$1 \times 1$$ là $$A_0$$ và $$A_1$$. Các số $$\dfrac{-1 \pm \sqrt{3} i}{2}$$ là giá trị riêng của $$A_2$$; dễ kiểm tra

$$
A_2^2 = \begin{pmatrix} -\frac{1}{2} & -\frac{\sqrt{3}}{2} \\ \frac{\sqrt{3}}{2} & -\frac{1}{2} \end{pmatrix} = A_2^T.
$$

Ma trận $$A_4$$ thể hiện tất cả bốn giá trị riêng có thể trong cùng một ma trận.

*Nhận xét.* Ma trận $$A_2$$ biểu diễn phép quay góc $$2\pi/3$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Jan Šustek, Đại học Ostrava.*

**Lời giải.** Chú ý rằng $$f'$$ thỏa mãn điều kiện Lipschitz, nên $$f'$$ liên tục và do đó khả tích địa phương.

Xét $$x \in \mathbb{R}$$ bất kỳ và đặt $$d = f'(x)$$. Ta cần chứng minh $$f(x) > \dfrac{d^2}{2L}$$.

Nếu $$d = 0$$ thì bất đẳng thức hiển nhiên đúng.

Nếu $$d > 0$$ thì giả thiết cho $$f'(x - t) \geqslant d - Lt$$; vế phải dương với $$0 \leqslant t < \frac{d}{L}$$. Lấy tích phân trên khoảng đó,

$$
f(x) > f(x) - f\bigl(x - \tfrac{d}{L}\bigr) = \int_0^{d/L} f'(x - t)\,dt \geqslant \int_0^{d/L} (d - Lt)\,dt = \frac{d^2}{2L}.
$$

Nếu $$d < 0$$ thì áp dụng $$f'(x + t) \leqslant d + Lt = -\vert d\vert + Lt$$ và lặp lại lập luận tương tự:

$$
f(x) > f(x) - f\bigl(x + \tfrac{\vert d\vert}{L}\bigr) = \int_0^{\vert d\vert/L} \bigl(-f'(x + t)\bigr)\,dt \geqslant \int_0^{\vert d\vert/L} (\vert d\vert - Lt)\,dt = \frac{d^2}{2L}.
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Matko Ljulj, Đại học Zagreb.*

**Lời giải.** Ta chứng minh đáp số là **có**; với mọi $$S \subseteq \{1, 2, \ldots, 2017\}$$ đều tồn tại $$n$$ phù hợp. Cụ thể, chọn $$n$$ là lũy thừa của $$2$$: $$n = 2^{w_1}$$ với một số nguyên không âm $$w_1$$. Viết $$a_k(n) = 2^{w_k}$$; khi đó

$$
2^{w_{k+1}} = a_{k+1}(n) = P(a_k(n)) = P(2^{w_k}) = 1 \cdot 2 \cdot 4 \cdots 2^{w_k} = 2^{\frac{w_k(w_k + 1)}{2}},
$$

nên

$$
w_{k+1} = \frac{w_k(w_k + 1)}{2}.
$$

Chứng minh sẽ hoàn tất nếu ta chỉ ra rằng với mỗi cách chọn $$S$$, tồn tại giá trị đầu $$w_1$$ sao cho $$w_k$$ chẵn khi và chỉ khi $$k \in S$$.

**Bổ đề.** Giả sử hai dãy $$(b_1, b_2, \ldots)$$ và $$(c_1, c_2, \ldots)$$ thỏa mãn $$b_{k+1} = \dfrac{b_k(b_k + 1)}{2}$$ và $$c_{k+1} = \dfrac{c_k(c_k + 1)}{2}$$ với mọi $$k \geqslant 1$$, và $$c_1 = b_1 + 2^m$$. Khi đó với mỗi $$k = 1, \ldots, m$$ ta có

$$
c_k \equiv b_k + 2^{m - k + 1} \pmod{2^{m - k + 2}}.
$$

Hệ quả trực tiếp là $$b_k \equiv c_k \pmod{2}$$ với $$1 \leqslant k \leqslant m$$ và $$b_{m+1} \equiv c_{m+1} + 1 \pmod{2}$$.

*Chứng minh.* Ta chứng minh bằng quy nạp. Với $$k = 1$$, ta có $$c_1 = b_1 + 2^m$$ nên khẳng định đúng.

Giả sử khẳng định đúng với $$k < m$$; khi đó với $$k + 1$$ ta có

$$
\begin{aligned}
c_{k+1} &= \frac{c_k(c_k + 1)}{2} \equiv \frac{(b_k + 2^{m-k+1})(b_k + 2^{m-k+1} + 1)}{2} \\
&= \frac{b_k^2 + 2^{m-k+2} b_k + 2^{2m-2k+2} + b_k + 2^{m-k+1}}{2} \\
&= \frac{b_k(b_k + 1)}{2} + 2^{m-k} + 2^{m-k+1} b_k + 2^{2m-2k+1} \\
&\equiv \frac{b_k(b_k + 1)}{2} + 2^{m-k} \pmod{2^{m-k+1}},
\end{aligned}
$$

do đó $$c_{k+1} \equiv b_{k+1} + 2^{m-(k+1)+1} \pmod{2^{m-(k+1)+2}}$$.

Quay lại bài toán, với mỗi $$1 \leqslant m \leqslant 2017$$ ta xây dựng quy nạp một dãy $$(v_1, v_2, \ldots)$$ thỏa mãn $$v_{k+1} = \dfrac{v_k(v_k + 1)}{2}$$ sao cho với mọi $$1 \leqslant k \leqslant m$$, $$v_k$$ chẵn khi và chỉ khi $$k \in S$$.

Với $$m = 1$$, chọn $$v_1 = 0$$ nếu $$1 \in S$$ hoặc $$v_1 = 1$$ nếu $$1 \notin S$$. Nếu đã có dãy $$(v_1, v_2, \ldots)$$ thỏa mãn cho $$m$$, ta xét dãy đó và dãy $$(v'_k)$$ xác định bởi $$v'_1 = v_1 + 2^m$$ và cùng hệ thức truy hồi $$v'_{k+1} = \dfrac{v'_k(v'_k + 1)}{2}$$. Theo Bổ đề, $$v_k \equiv v'_k \pmod{2}$$ với $$k \leqslant m$$, còn $$v_{m+1}$$ và $$v'_{m+1}$$ khác tính chẵn lẻ; vì vậy một trong hai dãy $$(v_k)$$ hoặc $$(v'_k)$$ thỏa mãn điều kiện cho $$m + 1$$.

Lặp lại quá trình này với $$m = 1, 2, \ldots, 2017$$, ta thu được dãy $$(w_k)$$ phù hợp.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Rooholah Majdodin và Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải.** Đặt $$d = 1000$$ và $$0 < p < 1$$. Chọn tập $$S$$ ngẫu nhiên sao cho mỗi người được chọn với xác suất $$p$$, độc lập với những người khác.

Xác suất để một người nhất định được chọn vào $$S$$ và có đúng hai người bạn trong $$S$$ là

$$
q = \binom{d}{2} p^3 (1 - p)^{d-2}.
$$

Chọn $$p = 3/(d + 1)$$ (đây là giá trị $$p$$ làm cực đại hóa $$q$$); khi đó

$$
q = \binom{d}{2} \left(\frac{3}{d + 1}\right)^3 \left(\frac{d - 2}{d + 1}\right)^{d-2} = \frac{27d(d - 1)}{2(d + 1)^3} \left(1 + \frac{3}{d - 2}\right)^{-(d-2)} > \frac{27d(d - 1)}{2(d + 1)^3} \cdot e^{-3} > \frac{1}{2017}.
$$

Do đó kỳ vọng số người trong $$S$$ có đúng hai người bạn trong $$S$$ là $$nq > \dfrac{n}{2017}$$, suy ra tồn tại một cách chọn $$S$$ có hơn $$\dfrac{n}{2017}$$ người như vậy *(ghi chú: PDF gốc viết tắt $$E\vert S\vert = nq$$ để chỉ kỳ vọng số người thỏa mãn trong $$S$$)*.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Vsevolod Lev và Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải.** Đặt $$M = \{z : z^n = 1\}$$, $$A = \{z \in M : f(z) \neq 0\}$$ và $$A^{-1} = \{z^{-1} : z \in A\}$$. Ta cần chứng minh $$\vert A\vert \geqslant k$$.

**Khẳng định.** $$A \cdot A^{-1} = M$$. Tức là với mọi $$\eta \in M$$, tồn tại các phần tử $$a, b \in A$$ sao cho $$ab^{-1} = \eta$$.

*Chứng minh.* Như đã biết, với mọi số nguyên $$m$$,

$$
\sum_{z \in M} z^m = \begin{cases} n & \text{nếu } n \mid m, \\ 0 & \text{trong trường hợp khác.} \end{cases}
$$

Đặt $$c_{n-1} = 1$$ và xét

$$
\begin{aligned}
\sum_{z \in M} z^2 f(z) f(\eta z) &= \sum_{z \in M} z^2 \left(\sum_{j=0}^{n-1} c_j z^j\right) \left(\sum_{\ell=0}^{n-1} c_\ell (\eta z)^\ell\right) = \sum_{j=0}^{n-1} \sum_{\ell=0}^{n-1} c_j c_\ell \eta^\ell \sum_{z \in M} z^{j+\ell+2} \\
&= \sum_{j=0}^{n-1} \sum_{\ell=0}^{n-1} c_j c_\ell \eta^\ell \begin{cases} n & \text{nếu } n \mid j + \ell + 2 \\ 0 & \text{khác} \end{cases} = c_{n-1}^2 n + \sum_{j=0}^{n-2} c_j c_{n-2-j} \eta^{n-2-j} n = n \neq 0.
\end{aligned}
$$

Do đó tồn tại $$b \in M$$ sao cho $$f(b) \neq 0$$ và $$f(\eta b) \neq 0$$, tức là $$b \in A$$ và $$a = \eta b \in A$$ thỏa mãn $$ab^{-1} = \eta$$.

Đếm hai lần các phần tử của $$M \setminus \{1\}$$, từ Khẳng định ta suy ra

$$
\vert A\vert(\vert A\vert - 1) \geqslant \vert M \setminus \{1\}\vert = n - 1 \geqslant k^2 - 3k + 3 > (k - 1)(k - 2),
$$

suy ra $$\vert A\vert > k - 1$$, tức là $$\vert A\vert \geqslant k$$.
</details>

<p class="mp-credit">Nguồn: IMC 2017, Blagoevgrad, Bulgaria, Day 1, August 2, 2017, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
