---
layout: page
title: "IMC 2025, ngày thi thứ nhất (30/7/2025)"
lang: vi
permalink: /de-thi/imc/imc-2025-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2025, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 30/7/2025 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$P \in \mathbb{R}[x]$$ là một đa thức với hệ số thực, và giả sử $$\deg(P) \geqslant 2$$. Với mọi $$x \in \mathbb{R}$$, gọi $$\ell_x \subset \mathbb{R}^2$$ là tiếp tuyến của đồ thị của $$P$$ tại điểm $$(x, P(x))$$.

**(a)** Giả sử bậc của $$P$$ là số lẻ. Chứng minh rằng $$\displaystyle\bigcup_{x \in \mathbb{R}} \ell_x = \mathbb{R}^2$$.

**(b)** Có tồn tại một đa thức bậc chẵn mà đẳng thức trên vẫn đúng không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm khả vi liên tục hai lần, và giả sử $$\displaystyle\int_{-1}^{1} f(x) \, dx = 0$$ và $$f(1) = f(-1) = 1$$. Chứng minh rằng

$$
\int_{-1}^{1} \big(f''(x)\big)^2 \, dx \geqslant 15,
$$

và tìm tất cả các hàm như vậy mà dấu bằng xảy ra.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Ký hiệu $$S$$ là tập tất cả các ma trận thực đối xứng cỡ $$2025 \times 2025$$ có hạng 1 mà các phần tử nhận giá trị $$-1$$ hoặc $$+1$$. Cho $$A, B \in S$$ là các ma trận được chọn ngẫu nhiên, độc lập, theo phân phối đều. Tìm xác suất để $$A$$ và $$B$$ giao hoán, tức là $$AB = BA$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$a$$ là một số nguyên dương chẵn. Tìm tất cả các số thực $$x$$ sao cho

$$
\left\lfloor \sqrt[a]{b^a + x \cdot b^{a-1}} \right\rfloor = b^a + \lfloor x/a \rfloor \tag{1}
$$

đúng với mọi số nguyên dương $$b$$.

(Ở đây $$\lfloor x \rfloor$$ là số nguyên lớn nhất không vượt quá $$x$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Với mỗi số nguyên dương $$n$$, đặt $$[n] = \{1, 2, \ldots, n\}$$. Ký hiệu $$S_n$$ là tập tất cả các song ánh từ $$[n]$$ vào $$[n]$$, và $$T_n$$ là tập tất cả các ánh xạ từ $$[n]$$ vào $$[n]$$. Định nghĩa *cấp* $$\operatorname{ord}(\tau)$$ của một ánh xạ $$\tau \in T_n$$ là số ánh xạ phân biệt trong tập $$\{\tau, \tau \circ \tau, \tau \circ \tau \circ \tau, \ldots\}$$, trong đó $$\circ$$ là phép hợp thành. Cuối cùng, đặt

$$
f(n) = \max_{\tau \in S_n} \operatorname{ord}(\tau) \quad \text{và} \quad g(n) = \max_{\tau \in T_n} \operatorname{ord}(\tau).
$$

Chứng minh rằng $$g(n) < f(n) + n^{0.501}$$ với mọi $$n$$ đủ lớn.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Mike Daas, Viện Toán học Max Planck, Bonn.*

**Lời giải.**

**(a)** Giả sử bậc của $$P$$ là số lẻ, và cho $$(a, b) \in \mathbb{R}^2$$ là một điểm bất kỳ. Với $$r \in \mathbb{R}$$, phương trình của $$\ell_r$$ là

$$
\ell_r = \big\{ (x, y) \in \mathbb{R}^2 \mid y = P'(r)(x - r) + P(r) \big\}.
$$

Do đó, đường thẳng này đi qua điểm $$(a, b)$$ khi và chỉ khi

$$
b = aP'(r) + P(r) - rP'(r).
$$

Đây là một phương trình đa thức theo $$r$$, luôn có nghiệm thực nếu ta chỉ ra được rằng bậc của nó là số lẻ. Thật vậy, nếu $$P(r) = cr^n + \ldots$$ mô tả số hạng bậc cao nhất, thì vế phải của phương trình trên có số hạng bậc cao nhất là $$(c - nc)r^n$$. Vì $$c \neq 0$$ và ta đã giả sử $$n \geqslant 2$$, nên $$c - nc \neq 0$$. Do đó vế phải có cùng bậc với $$P$$, và phép chứng minh hoàn tất.

**(b)** Nếu bậc của $$P$$ là số chẵn thì điều này không bao giờ đúng, vì theo cùng lập luận, bậc của $$aP'(r) + P(r) - rP'(r)$$ bây giờ là số chẵn, do đó hàm này có giá trị nhỏ nhất (hoặc lớn nhất) toàn cục trên tập số thực, và với những giá trị $$b$$ nằm dưới (hoặc trên) giá trị đó thì không có nghiệm thực $$r$$ nào.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Alberto Cagnetta, Đại học Udine, Ý.*

**Lời giải.** Nếu $$g$$ là một hàm bất kỳ khả vi liên tục hai lần trên $$[-1, 1]$$, thì áp dụng bất đẳng thức Cauchy–Schwarz cho $$f''$$ và $$g$$ rồi lấy tích phân từng phần hai lần, ta được

$$
\begin{gathered}
\sqrt{\int_{-1}^{1} (f'')^2 \cdot \int_{-1}^{1} g^2} \\
\geqslant \int_{-1}^{1} f'' g = f'(1)g(1) - f'(-1)g(-1) - \int_{-1}^{1} f' g' \\
= f'(1)g(1) - f'(-1)g(-1) \\
\qquad - \big(f(1)g'(1) - f(-1)g'(-1)\big) + \int_{-1}^{1} f g'' \\
= f'(1)g(1) - f'(-1)g(-1) - g'(1) + g'(-1) \\
\qquad + \int_{-1}^{1} f g''.
\end{gathered} \tag{1}
$$

Để loại bỏ các số hạng $$f'(1)g(1)$$ và $$f'(-1)g(-1)$$, ta sẽ chọn $$g$$ sao cho $$g(1) = g(-1) = 0$$. Hơn nữa, nếu $$g''$$ là hằng số, tức $$g$$ là một đa thức bậc không quá hai, thì $$\int_{-1}^{1} f g'' = g'' \int_{-1}^{1} f = 0$$. Do đó, hợp lý khi áp dụng (1) với $$g(x) = (1 + x)(1 - x) = 1 - x^2$$.

Với cách chọn này,

$$
g(1) = g(-1) = 0, \qquad g'(1) = -2, \qquad g'(-1) = 2, \qquad g'' \equiv -2,
$$

và

$$
\int_{-1}^{1} g^2 = \int_{-1}^{1} (1 - 2x^2 + x^4) \, dx = \frac{16}{15},
$$

nên ta được

$$
\sqrt{\int_{-1}^{1} (f'')^2 \cdot \frac{16}{15}} \geqslant 0 - 0 - g'(1) + g'(-1) + 0 = 4, \qquad \int_{-1}^{1} (f'')^2 \geqslant 15.
$$

Dấu bằng trong bất đẳng thức Cauchy–Schwarz ở (1) chỉ xảy ra nếu tồn tại một số thực $$\lambda$$ sao cho $$f''(x) = \lambda g(x)$$ hầu khắp nơi trên $$[-1, 1]$$; do $$f''$$ và $$g$$ liên tục, ta có $$f'' = \lambda g$$ trên toàn đoạn $$[-1, 1]$$. Vì vậy $$f(x)$$ phải có dạng

$$
f(x) = \lambda\left(\frac{x^2}{2} - \frac{x^4}{12}\right) + ax + b, \quad \text{với } \lambda, a, b \in \mathbb{R}.
$$

Từ $$\int_{-1}^{1} f(x) \, dx = 0$$, ta được $$0 = \frac{\lambda}{3} - \frac{\lambda}{10} + 2b$$, nên $$b = -\frac{3}{20}\lambda$$. Hơn nữa, điều kiện $$f(1) = f(-1) = 1$$ suy ra

$$
\lambda\left(\frac{1}{2} - \frac{1}{12}\right) + a - \frac{3}{20}\lambda = f(1) = 1 = f(-1) = \lambda\left(\frac{1}{2} - \frac{1}{12}\right) - a - \frac{3}{20}\lambda,
$$

nên $$a = 0$$ và $$\lambda = \frac{15}{4}$$.

Kết luận, dấu bằng xảy ra khi và chỉ khi

$$
f(x) = \frac{15}{4} \cdot \left(\frac{x^2}{2} - \frac{x^4}{12} - \frac{3}{20}\right) = \frac{-5x^4 + 30x^2 - 9}{16} \quad \text{với mọi } x \in [-1, 1].
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Marian Panțiruc, Đại học Kỹ thuật “Gheorghe Asachi” Iași, Romania.*

**Lời giải.** Đặt $$n = 2025$$. Trước hết, ta mô tả các ma trận trong $$S$$.

Giả sử $$A = (a_{ij})_{i,j=1}^{n} \in S$$. Vì $$\operatorname{rk} A = 1$$, với mọi $$1 < i, j \leqslant n$$, ta có

$$
\det \begin{pmatrix} a_{11} & a_{1j} \\ a_{i1} & a_{ij} \end{pmatrix} = a_{11} a_{ij} - a_{i1} a_{1j} = a_{11} a_{ij} - a_{i1} a_{j1} = 0.
$$

Nếu $$a_{11} = 1$$ thì điều này có nghĩa là $$a_{ij} = a_{i1} a_{j1}$$. Trong trường hợp này, đặt $$u = (a_{11}, a_{21}, \ldots, a_{n1})^{\top} = (1, a_{21}, \ldots, a_{n1})^{\top}$$; khi đó $$A = \big(a_{i1} a_{j1}\big) = uu^{\top}$$. Ngược lại, nếu $$a_{11} = -1$$, ta có $$a_{ij} = -a_{i1} a_{j1}$$. Trong trường hợp đó, đặt $$u = (-a_{11}, -a_{21}, \ldots, -a_{n1})^{\top} = (1, -a_{21}, \ldots, -a_{n1})^{\top}$$; khi đó $$A = -\big(a_{i1} a_{j1}\big) = -uu^{\top}$$.

Do đó, mọi ma trận trong $$S$$ đều viết được một cách duy nhất dưới dạng $$\pm uu^{\top}$$ với một vectơ $$u = (1, u_2, \ldots, u_n)^{\top}$$ sao cho $$u_2, \ldots, u_n \in \{\pm 1\}$$. (Chú ý rằng điều kiện $$\operatorname{rk}(uu^{\top}) = 1$$ được thỏa mãn.) Đặc biệt, ta có $$\lvert S \rvert = 2^n$$, vì dấu và các tọa độ $$u_2, \ldots, u_n$$ có thể được chọn độc lập.

Bây giờ, nếu $$A = \pm uu^{\top}$$ và $$B = \pm vv^{\top}$$ là các phần tử của $$S$$, thì

$$
AB = \pm(uu^{\top})(vv^{\top}) = \pm u(u^{\top} v)v^{\top} = \pm u \cdot \langle u, v \rangle \cdot v^{\top} = \pm \langle u, v \rangle \cdot \big(u_i v_j\big)_{i,j=1}^{n}
$$

và tương tự $$BA = \pm \langle u, v \rangle \cdot \big(v_i u_j\big)_{i,j=1}^{n}$$.

Vì $$n = 2025$$ là số lẻ, suy ra $$\langle u, v \rangle \neq 0$$. Cột thứ nhất của các ma trận $$uv^{\top} = \big(u_i v_j\big)_{i,j=1}^{n}$$ và $$vu^{\top} = \big(v_i u_j\big)_{i,j=1}^{n}$$ lần lượt là $$u$$ và $$v$$. Do đó $$AB = BA$$ khi và chỉ khi $$u = v$$; nói cách khác, khi $$A = \pm B$$.

Với mỗi $$A \in S$$, có đúng hai ma trận $$B \in S$$ thích hợp, nên xác suất để $$A, B$$ giao hoán là $$\dfrac{2}{\lvert S \rvert} = \dfrac{1}{2^{n-1}}$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Yagub Aliyev, Đại học ADA, Baku, Azerbaijan.*

**Lời giải.** Ta sẽ chỉ ra rằng nếu $$a = 2$$ thì phải có $$x \in [-1, 2) \cup [3, 4)$$, còn nếu không thì $$x \in [-1, a)$$.

Giả sử $$\lfloor x/a \rfloor = m$$. Khi đó $$m \leqslant x/a < m + 1$$, và

$$
am \leqslant x < a(m + 1). \tag{2}
$$

Lấy $$b = 1$$. Khi đó

$$
\left\lfloor \sqrt[a]{1 + x} \right\rfloor = 1 + \lfloor x/a \rfloor. \tag{3}
$$

Từ (3) suy ra $$\left\lfloor \sqrt[a]{1 + x} \right\rfloor = 1 + m$$, hay $$1 + m \leqslant \sqrt[a]{1 + x} < 2 + m$$, hay

$$
(1 + m)^a - 1 \leqslant x < (2 + m)^a - 1, \tag{4}
$$

trong đó ta đã dùng một sự kiện hiển nhiên là $$m \geqslant -1$$. Thật vậy, số $$\sqrt[a]{1 + x}$$, và do đó số $$\left\lfloor \sqrt[a]{1 + x} \right\rfloor = 1 + m$$, là không âm. Theo bất đẳng thức Bernoulli, hai bất đẳng thức sau đây, dùng để so sánh (2) và (4), là đúng:

$$
am \leqslant (1 + m)^a - 1, \tag{5}
$$

$$
a(m + 1) \leqslant \big(1 + (m + 1)\big)^a - 1, \tag{6}
$$

trong đó ở (5), dấu bằng xảy ra khi và chỉ khi $$m = 0$$, còn ở (6), dấu bằng xảy ra khi và chỉ khi $$m = -1$$. Từ (2), (4)–(6), suy ra

$$
(m + 1)^a - 1 \leqslant x < a(m + 1). \tag{7}
$$

Từ (7) suy ra $$(m + 1)^a - 1 < a(m + 1)$$. Do đó

$$
(m + 1)^a \leqslant a(m + 1). \tag{8}
$$

Từ (8) suy ra $$m + 1 \leqslant a^{\frac{1}{a-1}}$$. Nếu $$a > 2$$ thì $$m + 1 < a^{\frac{1}{a-1}} < 2$$, vì $$2^{a-1} > a$$ với $$a > 2$$ (có thể chứng minh bằng quy nạp) và $$1 < a^{\frac{1}{a-1}} < 2$$ không phải là số nguyên. Do đó, nếu $$a > 2$$ thì $$m = 0$$ hoặc $$m = -1$$. Nếu $$a = 2$$ thì $$m = -1$$, $$m = 0$$ hoặc $$m = 1$$. Từ (7) suy ra đẳng thức (3) chỉ đúng với các giá trị $$-1 \leqslant x < 0$$ ($$m = -1$$), $$0 \leqslant x < a$$ ($$m = 0$$) nếu $$a > 2$$, và $$-1 \leqslant x < 0$$ ($$m = -1$$), $$0 \leqslant x < 2$$ ($$m = 0$$) và $$3 \leqslant x < 4$$ ($$m = 1$$) nếu $$a = 2$$.

Bây giờ ta chứng minh rằng với các giá trị $$x$$ đó, đẳng thức (1) đúng với mọi số nguyên dương $$b$$. Từ (7) suy ra $$b^a + (m + 1)^a - 1 \leqslant b^a + x < b^a + a(m + 1)$$ và

$$
1 + \frac{(m + 1)^a - 1}{b^a} \leqslant 1 + \frac{x}{b^a} < 1 + \frac{a(m + 1)}{b^a}. \tag{9}
$$

Theo bất đẳng thức Bernoulli,

$$
1 + \frac{a(m + 1)}{b^a} \leqslant \left(1 + \frac{m + 1}{b^a}\right)^a, \tag{10}
$$

trong đó dấu bằng xảy ra khi và chỉ khi $$m = -1$$. Dễ kiểm tra rằng với $$m = 1$$ (nếu $$a = 2$$), $$m = 0$$ và $$m = -1$$, bất đẳng thức sau đúng:

$$
\left(1 + \frac{m}{b^a}\right)^a \leqslant 1 + \frac{(m + 1)^a - 1}{b^a}. \tag{11}
$$

Từ (9)–(11) suy ra

$$
\left(1 + \frac{m}{b^a}\right)^a \leqslant 1 + \frac{x}{b^a} < \left(1 + \frac{m + 1}{b^a}\right)^a. \tag{12}
$$

Từ (12) suy ra

$$
b^a + m \leqslant \sqrt[a]{b^a + x \cdot b^{a-1}} < b^a + m + 1,
$$

$$
b^a + \lfloor x/a \rfloor \leqslant \sqrt[a]{b^a + x \cdot b^{a-1}} < b^a + \lfloor x/a \rfloor + 1.
$$

Do đó đẳng thức (1) đúng.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp Saint Petersburg.*

**Lời giải.** Với mọi $$\tau \in T_n$$, ta cần chứng minh rằng $$\operatorname{ord}(\tau) \leqslant f(n) + n^{0.501}$$ (nếu $$n$$ đủ lớn). Ký hiệu $$C(\tau)$$ là tập các phần tử $$x \in [n]$$ sao cho $$\tau^k(x) = \underbrace{\tau(\ldots \tau(x) \ldots)}_{k} = x$$ với $$k > 0$$ nào đó. Hiển nhiên $$C(\tau)$$ là một tập bất biến đối với $$\tau$$; đặt $$\tau_c = \tau\rvert_{C(\tau)}$$, đó là một hoán vị trên $$C(\tau)$$.

Gọi $$N$$ là cấp của hoán vị $$\tau_c$$ này; rõ ràng $$N \leqslant g(n)$$. Xét một phần tử bất kỳ $$x \in [n] \setminus C(\tau)$$. Dãy $$x, \tau(x), \tau^2(x), \ldots$$ cuối cùng trở nên tuần hoàn, nhưng không tuần hoàn ngay từ đầu, vì $$x \notin C(\tau)$$.

Gọi $$h(x) > 0$$ là số nhỏ nhất sao cho $$\tau^{h(x)}(x)$$ nằm trong chu kỳ; tương đương, đây là số nhỏ nhất sao cho $$\tau^{h(x)}(x) \in C(\tau)$$. Đặt $$R = \max_{x \in [n] \setminus C(\tau)} h(x)$$. Chú ý rằng $$\tau^R(x) = \tau^{R+N}(x)$$ với mọi $$x \in [n]$$, vì $$\tau^R(x) \in C(\tau)$$ với mọi $$x \in [n]$$. Do đó $$\operatorname{ord}(\tau) \leqslant N + R$$. Vậy nếu $$R < n^{0.501}$$ thì ta đã xong.

Bây giờ giả sử $$R \geqslant n^{0.501}$$, tức là $$h(x) \geqslant n^{0.501}$$ với $$x \notin C(\tau)$$ nào đó. Điều này suy ra $$\lvert C(\tau) \rvert \leqslant n - n^{0.501}$$. Xét độ dài các chu trình của hoán vị $$\tau_c$$. Ta khẳng định rằng tồn tại một số nguyên tố $$p < n^{0.501}$$ không chia hết độ dài nào trong số đó. Thật vậy, nếu không, tổng độ dài các chu trình của $$\tau_c$$ không nhỏ hơn tổng tất cả các số nguyên tố không vượt quá $$n^{0.501}$$ (vì mỗi số nguyên dương không nhỏ hơn tổng các ước nguyên tố của nó, điều này lại suy ra từ $$ab \geqslant a + b$$ với $$a, b \geqslant 2$$). Nhưng với $$n$$ lớn, số các số nguyên tố nhỏ hơn $$n^{0.501}$$ ít nhất là $$n^{0.5009}$$, theo một dạng yếu của định lý số nguyên tố (dạng này cũng có nhiều chứng minh ngắn). Do đó tổng của chúng vượt quá $$n$$, mâu thuẫn.

Bây giờ ta có thể xét hoán vị $$\tau_0 \in S_n$$ tác động như $$\tau_c$$ trên $$C(\tau)$$ và có một chu trình độ dài $$p$$ trên $$[n] \setminus C(\tau)$$. Cấp của $$\tau_0$$ không nhỏ hơn $$p \cdot N$$, do đó $$N \leqslant f(n)/p \leqslant f(n)/2$$, và theo lập luận ở trên ta được $$\operatorname{ord}(\tau) \leqslant N + R \leqslant f(n)/2 + n < f(n)$$ với $$n$$ lớn.
</details>

<p class="mp-credit">Nguồn: IMC 2025, First Day, July 30, 2025, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
