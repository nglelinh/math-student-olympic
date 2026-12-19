---
layout: page
title: "IMC 2001, ngày thi thứ nhất (Prague, 19–25/7/2001)"
lang: vi
permalink: /de-thi/imc/imc-2001-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2001, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 19&ndash;25/7/2001 (Prague) &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$n$$ là một số nguyên dương. Xét một ma trận cỡ $$n \times n$$ chứa các số $$1, 2, \ldots, n^2$$ được viết theo thứ tự bắt đầu từ góc trên bên trái và đi theo từng hàng từ trái sang phải. Ta chọn $$n$$ phần tử của ma trận sao cho mỗi hàng và mỗi cột có đúng một phần tử được chọn. Hỏi tổng các phần tử được chọn có thể nhận những giá trị nào?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$r, s, t$$ là các số nguyên dương đôi một nguyên tố cùng nhau. Nếu $$a$$ và $$b$$ là các phần tử của một nhóm nhân giao hoán có phần tử đơn vị $$e$$, thỏa mãn $$a^r = b^s = (ab)^t = e$$, hãy chứng minh rằng $$a = b = e$$.

Kết luận tương tự có còn đúng không nếu $$a$$ và $$b$$ thuộc một nhóm không giao hoán tùy ý?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Tìm giới hạn

$$
\lim_{t \nearrow 1} (1 - t) \sum_{n=1}^\infty \frac{t^n}{1 + t^n},
$$

trong đó $$t \nearrow 1$$ nghĩa là $$t$$ tiến tới $$1$$ từ phía dưới.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$k$$ là một số nguyên dương. Cho $$p(x)$$ là một đa thức bậc $$n$$ có các hệ số đều thuộc tập $$\{-1, 0, 1\}$$, và chia hết cho $$(x - 1)^k$$. Cho $$q$$ là một số nguyên tố sao cho $$\frac{q}{\ln q} < \frac{k}{\ln(n+1)}$$. Chứng minh rằng các căn bậc $$q$$ của đơn vị trong $$\mathbb{C}$$ đều là nghiệm của $$p(x)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$A$$ là một ma trận phức cỡ $$n \times n$$ sao cho $$A \neq \lambda I$$ với mọi $$\lambda \in \mathbb{C}$$. Chứng minh rằng $$A$$ đồng dạng với một ma trận có nhiều nhất một phần tử khác không trên đường chéo chính.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Giả sử các hàm khả vi $$a, b, f, g : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$
f(x) \ge 0,\; f'(x) \ge 0,\; g(x) > 0,\; g'(x) > 0 \quad \text{với mọi } x \in \mathbb{R},
$$

$$
\lim_{x \to \infty} a(x) = A > 0, \qquad \lim_{x \to \infty} b(x) = B > 0, \qquad \lim_{x \to \infty} f(x) = \lim_{x \to \infty} g(x) = \infty,
$$

và

$$
\frac{f'(x)}{g'(x)} + a(x)\frac{f(x)}{g(x)} = b(x).
$$

Chứng minh rằng

$$
\lim_{x \to \infty} \frac{f(x)}{g(x)} = \frac{B}{A + 1}.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Vì có đúng $$n$$ hàng và $$n$$ cột, cách chọn có dạng

$$
\{(j, \sigma(j)) : j = 1, \ldots, n\}
$$

trong đó $$\sigma \in S_n$$ là một hoán vị. Do đó tổng tương ứng bằng

$$
\begin{aligned}
\sum_{j=1}^n \bigl(n(j - 1) + \sigma(j)\bigr)
&= \sum_{j=1}^n nj - \sum_{j=1}^n n + \sum_{j=1}^n \sigma(j) \\
&= n \sum_{j=1}^n j - \sum_{j=1}^n n + \sum_{j=1}^n j \\
&= (n + 1)\frac{n(n + 1)}{2} - n^2 = \frac{n(n^2 + 1)}{2},
\end{aligned}
$$

điều này chứng tỏ tổng không phụ thuộc vào $$\sigma$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** 1. Tồn tại các số nguyên $$u$$ và $$v$$ sao cho $$us + vt = 1$$. Vì $$ab = ba$$, ta có

$$
ab = (ab)^{us+vt} = (ab)^{us}\bigl((ab)^t\bigr)^v = (ab)^{us} e = (ab)^{us} = a^{us}(b^s)^u = a^{us} e = a^{us}.
$$

Do đó $$b^r = e b^r = a^r b^r = (ab)^r = a^{usr} = (a^r)^{us} = e$$. Chọn các số nguyên $$x, y$$ sao cho $$xr + ys = 1$$, ta được

$$
b = b^{xr+ys} = (b^r)^x (b^s)^y = e.
$$

Chứng minh hoàn toàn tương tự ta cũng có $$a = e$$.

2. Điều này không còn đúng. Xét hai chu trình $$a = (123)$$ và $$b = (34567)$$ trong nhóm đối xứng $$S_7$$. Khi đó $$ab = (1234567)$$ và $$a^3 = b^5 = (ab)^7 = e$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.**

$$
\begin{aligned}
\lim_{t \to 1-0} (1 - t) \sum_{n=1}^\infty \frac{t^n}{1 + t^n}
&= \lim_{t \to 1-0} \frac{1 - t}{-\ln t} \cdot (-\ln t) \sum_{n=1}^\infty \frac{t^n}{1 + t^n} \\
&= \lim_{t \to 1-0} (-\ln t) \sum_{n=1}^\infty \frac{1}{1 + e^{-n\ln t}} \\
&= \lim_{h \to +0} h \sum_{n=1}^\infty \frac{1}{1 + e^{nh}} = \int_0^\infty \frac{dx}{1 + e^x} = \ln 2.
\end{aligned}
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Viết $$p(x) = (x - 1)^k \cdot r(x)$$ và đặt $$\varepsilon_j = e^{2\pi i \cdot j/q}$$ ($$j = 1, 2, \ldots, q - 1$$). Đã biết đa thức $$x^{q-1} + x^{q-2} + \cdots + x + 1 = (x - \varepsilon_1)\cdots(x - \varepsilon_{q-1})$$ bất khả quy, nên hoặc tất cả $$\varepsilon_1, \ldots, \varepsilon_{q-1}$$ đều là nghiệm của $$r(x)$$, hoặc không có số nào là nghiệm.

Giả sử không có số nào trong $$\varepsilon_1, \ldots, \varepsilon_{q-1}$$ là nghiệm của $$r(x)$$. Khi đó $$\prod_{j=1}^{q-1} r(\varepsilon_j)$$ là một số nguyên khác $$0$$, và

$$
\begin{aligned}
(n + 1)^{q-1} &\ge \prod_{j=1}^{q-1} \lvert p(\varepsilon_j) \rvert = \left\lvert \prod_{j=1}^{q-1} (1 - \varepsilon_j)^k \right\rvert \cdot \left\lvert \prod_{j=1}^{q-1} r(\varepsilon_j) \right\rvert \\
&\ge \left\lvert \prod_{j=1}^{q-1} (1 - \varepsilon_j) \right\rvert^k = (1^{q-1} + 1^{q-2} + \cdots + 1^1 + 1)^k = q^k.
\end{aligned}
$$

Điều này mâu thuẫn với giả thiết $$\frac{q}{\ln q} < \frac{k}{\ln(n+1)}$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Ta chứng minh bằng quy nạp theo $$n$$. Với $$n = 1$$ không có gì để chứng minh. Với $$n = 2$$, viết $$A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$$. Nếu $$b \neq 0$$ hoặc $$c \neq 0$$ thì $$A$$ đồng dạng lần lượt với

$$
\begin{bmatrix} 1 & 0 \\ a/b & 1 \end{bmatrix} \begin{bmatrix} a & b \\ c & d \end{bmatrix} \begin{bmatrix} 1 & 0 \\ -a/b & 1 \end{bmatrix} = \begin{bmatrix} 0 & b \\ c - ad/b & a + d \end{bmatrix}
$$

hoặc

$$
\begin{bmatrix} 1 & -a/c \\ 0 & 1 \end{bmatrix} \begin{bmatrix} a & b \\ c & d \end{bmatrix} \begin{bmatrix} 1 & a/c \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & b - ad/c \\ c & a + d \end{bmatrix}.
$$

Nếu $$b = c = 0$$ và $$a \neq d$$ thì $$A$$ đồng dạng với

$$
\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} a & 0 \\ 0 & d \end{bmatrix} \begin{bmatrix} 1 & -1 \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} a & d - a \\ 0 & d \end{bmatrix},
$$

và ta quay lại trường hợp $$b \neq 0$$.

Giả sử $$n \ge 3$$ *(bản PDF gốc in nhầm là $$n > 3$$)* và khẳng định đúng với mọi $$n' < n$$. Viết $$A = \begin{bmatrix} A' & * \\ * & \beta \end{bmatrix}_n$$, trong đó $$A'$$ là ma trận cỡ $$(n - 1) \times (n - 1)$$. Rõ ràng ta có thể giả sử $$A' \neq \lambda' I$$, nên theo giả thiết quy nạp tồn tại $$P$$ sao cho $$P^{-1} A' P = \begin{bmatrix} 0 & * \\ * & \alpha \end{bmatrix}_{n-1}$$. Khi đó ma trận

$$
B = \begin{bmatrix} P^{-1} & 0 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} A' & * \\ * & \beta \end{bmatrix} \begin{bmatrix} P & 0 \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} P^{-1} A' P & * \\ * & \beta \end{bmatrix}
$$

đồng dạng với $$A$$ và có đường chéo chính là $$(0, 0, \ldots, 0, \alpha, \beta)$$. Mặt khác, ta cũng có thể xem $$B = \begin{bmatrix} 0 & * \\ * & C \end{bmatrix}_n$$ với $$C$$ cỡ $$(n - 1) \times (n - 1)$$ có đường chéo $$(0, \ldots, 0, \alpha, \beta)$$. Nếu áp dụng được giả thiết quy nạp cho $$C$$, ta có $$Q^{-1} C Q = D$$ với $$D = \begin{bmatrix} 0 & * \\ * & \gamma \end{bmatrix}_{n-1}$$, khi đó ma trận

$$
E = \begin{bmatrix} 1 & 0 \\ 0 & Q^{-1} \end{bmatrix} \cdot B \cdot \begin{bmatrix} 1 & 0 \\ 0 & Q \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & Q^{-1} \end{bmatrix} \begin{bmatrix} 0 & * \\ * & C \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 0 & Q \end{bmatrix} = \begin{bmatrix} 0 & * \\ * & D \end{bmatrix}
$$

đồng dạng với $$A$$ và có đường chéo chính $$(0, 0, \ldots, 0, \gamma)$$, đúng như yêu cầu.

Bước quy nạp chỉ có thể thất bại khi $$n - 1 = 2$$ và ma trận sau khi nhân với $$P$$ có dạng

$$
P^{-1} A P = \begin{bmatrix} 0 & a & b \\ c & d & 0 \\ e & 0 & d \end{bmatrix}
$$

với $$d \neq 0$$. Các số $$a, b, c, e$$ không thể đồng thời bằng $$0$$. Chẳng hạn nếu $$b \neq 0$$, $$A$$ đồng dạng với

$$
\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & 0 & 1 \end{bmatrix} \begin{bmatrix} 0 & a & b \\ c & d & 0 \\ e & 0 & d \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ -1 & 0 & 1 \end{bmatrix} = \begin{bmatrix} -b & a & b \\ c & d & 0 \\ e - b - d & a & b + d \end{bmatrix}.
$$

Thực hiện lại nửa bước quy nạp, đường chéo của ma trận thu được sẽ là $$(0, d - b, d + b)$$ (vết không đổi) và bước quy nạp hoàn tất. Các trường hợp $$a \neq 0$$, $$c \neq 0$$ và $$e \neq 0$$ hoàn toàn tương tự.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Lấy $$0 < \varepsilon < A$$ tùy ý. Với $$x$$ đủ lớn, ta có $$f(x) > 0$$, $$g(x) > 0$$, $$\lvert a(x) - A \rvert < \varepsilon$$, $$\lvert b(x) - B \rvert < \varepsilon$$ và

$$
\begin{aligned}
B - \varepsilon < b(x) &= \frac{f'(x)}{g'(x)} + a(x)\frac{f(x)}{g(x)} < \frac{f'(x)}{g'(x)} + (A + \varepsilon)\frac{f(x)}{g(x)} \\
&< \frac{(A + \varepsilon)(A + 1)}{A} \cdot \frac{f'(x)\bigl(g(x)\bigr)^A + A \cdot f(x) \cdot \bigl(g(x)\bigr)^{A-1} \cdot g'(x)}{(A + 1) \cdot \bigl(g(x)\bigr)^A \cdot g'(x)} \\
&= \frac{(A + \varepsilon)(A + 1)}{A} \cdot \frac{\bigl(f(x) \cdot (g(x))^A\bigr)'}{\bigl((g(x))^{A+1}\bigr)'}, \tag{1}
\end{aligned}
$$

do đó

$$
\frac{\bigl(f(x) \cdot (g(x))^A\bigr)'}{\bigl((g(x))^{A+1}\bigr)'} > \frac{A(B - \varepsilon)}{(A + \varepsilon)(A + 1)}. \tag{2}
$$

Tương tự, với $$x$$ đủ lớn,

$$
\frac{\bigl(f(x) \cdot (g(x))^A\bigr)'}{\bigl((g(x))^{A+1}\bigr)'} < \frac{A(B + \varepsilon)}{(A - \varepsilon)(A + 1)}. \tag{3}
$$

Cho $$\varepsilon \to 0$$, ta thu được

$$
\lim_{x \to \infty} \frac{\bigl(f(x) \cdot (g(x))^A\bigr)'}{\bigl((g(x))^{A+1}\bigr)'} = \frac{B}{A + 1}.
$$

Áp dụng quy tắc l'Hôpital, suy ra

$$
\lim_{x \to \infty} \frac{f(x)}{g(x)} = \lim_{x \to \infty} \frac{f(x) \cdot (g(x))^A}{(g(x))^{A+1}} = \frac{B}{A + 1}.
$$
</details>

<p class="mp-credit">Nguồn: 8th IMC 2001, Prague, Cộng hòa Séc, 19&ndash;25/7/2001, First Day, Problems và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
