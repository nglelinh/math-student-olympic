---
layout: page
title: "IMC 2025, ngày thi thứ hai (31/7/2025)"
lang: vi
permalink: /de-thi/imc/imc-2025-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2025, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 31/7/2025 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 6 đến 10. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$f : (0, \infty) \to \mathbb{R}$$ là một hàm khả vi liên tục, và cho $$b > a > 0$$ là các số thực sao cho $$f(a) = f(b) = k$$. Chứng minh rằng tồn tại một điểm $$\xi \in (a, b)$$ sao cho

$$
f(\xi) - \xi f'(\xi) = k.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Gọi $$\mathbb{Z}_{>0}$$ là tập các số nguyên dương. Tìm tất cả các tập con khác rỗng $$M \subseteq \mathbb{Z}_{>0}$$ thỏa mãn cả hai tính chất sau:

**(a)** nếu $$x \in M$$ thì $$2x \in M$$,

**(b)** nếu $$x, y \in M$$ và $$x + y$$ chẵn thì $$\dfrac{x + y}{2} \in M$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Với một ma trận thực $$A \in M_n(\mathbb{R})$$ cỡ $$n \times n$$, ký hiệu $$A^R$$ là ma trận thu được bằng cách quay $$A$$ một góc $$90^\circ$$ ngược chiều kim đồng hồ. Ví dụ,

$$
\begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{pmatrix}^{\!R}
=
\begin{pmatrix} 3 & 6 & 9 \\ 2 & 5 & 8 \\ 1 & 4 & 7 \end{pmatrix}.
$$

Chứng minh rằng nếu $$A = A^R$$ thì với mọi giá trị riêng $$\lambda$$ của $$A$$, ta có $$\operatorname{Re} \lambda = 0$$ hoặc $$\operatorname{Im} \lambda = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 9.** Cho $$n$$ là một số nguyên dương. Xét quá trình ngẫu nhiên sau, tạo ra một dãy gồm $$n$$ số nguyên dương đôi một khác nhau $$X_1, X_2, \ldots, X_n$$.

Đầu tiên, $$X_1$$ được chọn ngẫu nhiên với $$\mathbb{P}(X_1 = i) = 2^{-i}$$ với mọi số nguyên dương $$i$$. Với $$1 \leqslant j \leqslant n - 1$$, sau khi đã chọn $$X_1, \ldots, X_j$$, sắp xếp các số nguyên dương còn lại theo thứ tự tăng dần thành $$n_1 < n_2 < \cdots$$, và chọn $$X_{j+1}$$ ngẫu nhiên với $$\mathbb{P}(X_{j+1} = n_i) = 2^{-i}$$ với mọi số nguyên dương $$i$$.

Đặt $$Y_n = \max\{X_1, \ldots, X_n\}$$. Chứng minh rằng

$$
\mathbb{E}[Y_n] = \sum_{i=1}^{n} \frac{2^i}{2^i - 1}
$$

trong đó $$\mathbb{E}[Y_n]$$ là kỳ vọng của $$Y_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 10.** Với mỗi số nguyên dương $$N$$, gọi $$S_N$$ là số cặp số nguyên $$1 \leqslant a, b \leqslant N$$ sao cho số $$(a^2 + a)(b^2 + b)$$ là một số chính phương. Chứng minh rằng giới hạn

$$
\lim_{N \to \infty} \frac{S_N}{N}
$$

tồn tại và tìm giá trị của nó.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: Alberto Cagnetta, Đại học Udine.*

**Lời giải.** Nhận xét rằng nếu xét $$g(x) = f(x)/x$$ và lấy đạo hàm, ta được

$$
g'(x) = \frac{xf'(x) - f(x)}{x^2},
$$

trong đó tử số gần như chính là biểu thức trong đề bài.

Bây giờ ta áp dụng định lý Cauchy cho các hàm $$g(x) = f(x)/x$$ và $$h(x) = 1/x$$, xác định trên $$[a, b]$$. Điều này cho ta sự tồn tại của một giá trị $$\xi \in [a, b]$$ sao cho

$$
\frac{g(a) - g(b)}{h(a) - h(b)} = \frac{g'(\xi)}{h'(\xi)}.
$$

Ở đây,

$$
\frac{g'(\xi)}{h'(\xi)} = \frac{\dfrac{\xi f'(\xi) - f(\xi)}{\xi^2}}{-\dfrac{1}{\xi^2}} = f(\xi) - \xi f'(\xi)
$$

và

$$
\frac{g(a) - g(b)}{h(a) - h(b)} = \frac{\dfrac{f(a)}{a} - \dfrac{f(b)}{b}}{\dfrac{1}{a} - \dfrac{1}{b}} = k,
$$

từ đó hoàn tất phép chứng minh.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: Alexandr Bolbot, Đại học Tổng hợp Novosibirsk.*

**Lời giải.** Nhận xét rằng $$M$$ đóng với phép cộng vì $$x + y = \dfrac{2x + 2y}{2}$$. Do đó $$M$$ đóng với phép nhân với một số tự nhiên bất kỳ. Ngoài ra, $$M$$ chứa một số lẻ nào đó, vì $$x \in M \implies \dfrac{x + 2x}{2} = \dfrac{3x}{2} \in M$$, và ta có thể lặp lại cho đến khi loại hết các thừa số 2 ra khỏi một số.

Gọi $$d$$ là ước chung lớn nhất của tất cả các phần tử của $$M$$. Khi đó $$M \subseteq d\,\mathbb{Z}_{>0}$$ và $$d$$ lẻ. Vì $$d$$ có thể được biểu diễn dưới dạng

$$
d = v_1 a_1 + v_2 a_2 + \ldots + v_k a_k - v_{k+1} a_{k+1} - v_{k+2} a_{k+2} - \ldots - v_n a_n
$$

với $$a_i \in M$$ và $$v_i \in \mathbb{Z}_{>0}$$ nào đó, nên tồn tại hai phần tử của $$M$$ có hiệu bằng $$d$$.

Gọi $$c$$ là phần tử nhỏ nhất của $$M$$, $$c < a$$, và $$a, a + d \in M$$. Ta chọn $$x \in M$$ lớn nhất sao cho $$x < a$$. Khi đó các phần tử duy nhất của $$M$$ trong đoạn $$[x, a + d]$$ là $$x$$, $$a$$ và $$a + d$$, vì $$M \subseteq d\,\mathbb{Z}$$. Mặt khác, $$x < \dfrac{x + a}{2} < a$$, nên $$x + a$$ phải lẻ, do đó $$x + a + d$$ chẵn, và khi đó $$x < \dfrac{x + a + d}{2} < a + d$$ suy ra $$x = a - d$$. Vậy ta có phép kéo theo sau:

$$
(a, a + d \in M \text{ và } c < a) \implies a - d \in M.
$$

Tương tự, bằng cách lấy $$x \in M$$ là số nhỏ nhất sao cho $$x > a$$ (ta biết phần tử như vậy tồn tại vì $$2a \in M$$), ta được

$$
a - d, a \in M \implies a + d \in M.
$$

Từ đó ta được $$M$$ chính là tập các phần tử của cấp số cộng $$c + kd$$ ($$k \in \mathbb{Z}_{\geqslant 0}$$). Rõ ràng tập này thỏa mãn cả hai tính chất (a) và (b). Vậy ta đã chứng minh rằng $$M$$ thỏa mãn các tính chất này khi và chỉ khi $$M = \{nd \mid m \leqslant n \in \mathbb{N}\}$$ với $$m \in \mathbb{N}$$ nào đó và $$d$$ lẻ.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: Jan Kuś, Đại học Warwick.*

**Lời giải.** Nếu $$\lambda = 0$$ thì khẳng định đúng vì $$0 \in \mathbb{R}$$. Giả sử $$\lambda \neq 0$$ là một giá trị riêng của $$A$$ với một vectơ riêng tương ứng $$x \in \mathbb{C}^n \setminus \{0\}$$.

Trước hết ta biểu diễn phép toán $$A \mapsto A^R$$ bằng đại số. Phần tử ở vị trí $$(i, j)$$ của $$A$$ chuyển đến vị trí $$(n + 1 - j, i)$$ của $$A^R$$. Vì vậy phép quay được xác định bởi hệ thức $$(A^R)_{i,j} = A_{j, n+1-i}$$.

Gọi $$J$$ là ma trận có $$J_{i,j} = \delta_{i, n+1-j}$$. Phép chuyển vị $$A$$ rồi đảo ngược thứ tự các hàng cho ta ma trận $$JA^\top$$. Phần tử thứ $$(i, j)$$ của ma trận này là

$$
(JA^\top)_{i,j} = \sum_{k=1}^{n} J_{i,k} (A^\top)_{k,j} = (A^\top)_{n+1-i, j} = A_{j, n+1-i}.
$$

Điều này khớp với định nghĩa của $$A^R$$, nên ta có đẳng thức $$A^R = JA^\top$$. Lưu ý rằng ma trận $$J$$ đối xứng ($$J = J^\top$$) và là nghịch đảo của chính nó ($$J^2 = I$$).

Điều kiện đã cho $$A = A^R$$ vì thế có nghĩa là $$A = JA^\top$$. Nhân bên trái với $$J$$, ta được

$$
JA = J(JA^\top) = (J^2)A^\top = A^\top. \tag{$*$}
$$

Bây giờ xét tích vô hướng Hermite thông thường $$(u, v) = v^* u$$ trên $$\mathbb{C}^n$$. Ta tính $$(Ax, Ax)$$ theo hai cách. Cách thứ nhất, dùng việc $$x$$ là vectơ riêng ứng với $$\lambda$$:

$$
(Ax, Ax) = (\lambda x, \lambda x) = \lvert \lambda \rvert^2 \lVert x \rVert^2.
$$

Cách thứ hai, dùng tính chất của toán tử liên hợp và $$(*)$$:

$$
\begin{aligned}
(Ax, Ax) &= (A^* Ax, x) = (A^\top Ax, x) \\
&= (JA(\lambda x), x) = \lambda(JAx, x) = \lambda^2 (Jx, x).
\end{aligned}
$$

Kết hợp lại, ta được $$\lvert \lambda \rvert^2 \lVert x \rVert^2 = \lambda^2 (Jx, x)$$.

Số hạng $$(Jx, x)$$ là số thực, vì $$(Jx, x)^* = (J^* x, x) = (Jx, x)$$ do $$J$$ thực và đối xứng. Vì $$\lambda \neq 0$$ và $$x \neq 0$$, vế trái $$\lvert \lambda \rvert^2 \lVert x \rVert^2$$ là một số thực dương. Điều này suy ra $$\lambda^2 (x, Jx)$$ cũng phải là một số thực dương. Mà $$(x, Jx)$$ là số thực, nên $$\lambda^2$$ cũng là số thực.

Vậy hoặc $$\lambda$$ là số thực (nếu $$\lambda^2 > 0$$), hoặc phần thực của nó bằng 0 (nếu $$\lambda^2 < 0$$). Phép chứng minh hoàn tất.
</details>

<details markdown="1">
<summary>Bài 9</summary>

*Người đề xuất: Jan Kuś và Jun Yan, Đại học Warwick.*

**Lời giải 1.** Với mỗi $$j \in [n] = \{1, 2, \ldots, n\}$$, đặt $$Y_j = \max\{X_1, \ldots, X_j\}$$. Ta dùng quy nạp theo $$j$$ để chứng minh rằng

$$
\mathbb{E}[Y_j] = \sum_{i=1}^{j} \frac{2^i}{2^i - 1} \quad \text{với mọi } j \in [n].
$$

Trường hợp cơ sở $$j = 1$$ dễ dàng suy ra từ định nghĩa.

Với bước quy nạp, chỉ cần chứng minh $$\mathbb{E}[Y_{j+1} - Y_j] = \dfrac{2^{j+1}}{2^{j+1} - 1}$$ với mọi $$j \in [n - 1]$$. Lưu ý rằng $$Y_{j+1} \neq Y_j$$ khi và chỉ khi $$X_{j+1} > Y_j = \max\{X_1, \ldots, X_j\}$$, và khi đó $$Y_{j+1} = X_{j+1}$$. Vì vậy,

$$
\mathbb{E}[Y_{j+1} - Y_j] = \mathbb{P}[X_{j+1} > Y_j] \cdot \mathbb{E}[X_{j+1} - Y_j \mid X_{j+1} > Y_j].
$$

Để tính $$\mathbb{P}[X_{j+1} > Y_j]$$, lưu ý rằng với các số nguyên dương đôi một khác nhau cố định $$a_1, \ldots, a_j$$ và $$a > \max\{a_1, \ldots, a_j\}$$,

$$
\begin{aligned}
\mathbb{P}[(X_1, \ldots, X_{j+1}) = (a, a_1, \ldots, a_j)] &= \mathbb{P}[(X_1, \ldots, X_{j+1}) = (a_1, a, \ldots, a_j)]/2 \\
&= \mathbb{P}[(X_1, \ldots, X_{j+1}) = (a_1, a_2, a, \ldots, a_j)]/4 \\
&= \cdots = \mathbb{P}[(X_1, \ldots, X_{j+1}) = (a_1, \ldots, a_j, a)]/2^j.
\end{aligned}
$$

Do đó, lấy tổng theo mọi $$a_1, \ldots, a_j$$ có thể có và $$a > \max\{a_1, \ldots, a_j\}$$, ta thấy

$$
\mathbb{P}[X_{j+1} > Y_j] = \frac{2^j}{\sum_{i=0}^{j} 2^i} = \frac{2^j}{2^{j+1} - 1}.
$$

Để kết thúc, dễ thấy rằng

$$
\mathbb{E}[X_{j+1} - Y_j \mid X_{j+1} > Y_j] = \sum_{t=1}^{\infty} t \cdot \mathbb{P}[X_{j+1} = Y_j + t \mid X_{j+1} > Y_j] = \sum_{t=1}^{\infty} \frac{t}{2^t} = 2.
$$

**Lời giải 2.** Vì $$Y_n$$ nhận giá trị trong $$\mathbb{Z}_{>0}$$,

$$
\mathbb{E}[Y_n] = \sum_{k=1}^{\infty} \mathbb{P}[Y_n \geqslant k].
$$

Với mỗi $$k \in [n]$$, $$\mathbb{P}[Y_n \geqslant k] = 1$$, còn với mỗi $$k > n$$,

$$
\mathbb{P}[Y_n \geqslant k] = 1 - \mathbb{P}[Y_n < k] = 1 - \mathbb{P}[X_1, \ldots, X_n < k] = 1 - \prod_{i=1}^{n} \left(1 - \frac{1}{2^{k-i}}\right).
$$

Lưu ý rằng công thức này cũng đúng với mọi $$k \in [n]$$, vì số hạng $$i = k$$ trong tích bằng 0. Vậy chỉ cần chứng minh rằng

$$
\sum_{i=1}^{n} \frac{2^i}{2^i - 1} = \sum_{k=1}^{\infty} \left(1 - \prod_{i=1}^{n} \left(1 - \frac{1}{2^{k-i}}\right)\right).
$$

Trường hợp $$n = 1$$ dễ kiểm tra. Dùng quy nạp theo $$n$$, chỉ cần chứng minh rằng với mọi $$n \geqslant 2$$,

$$
\frac{1}{1 - \frac{1}{2^n}} = \sum_{k=1}^{\infty} \left(\prod_{i=1}^{n-1} \left(1 - \frac{1}{2^{k-i}}\right) - \prod_{i=1}^{n} \left(1 - \frac{1}{2^{k-i}}\right)\right) = \sum_{k=1}^{\infty} \left(\frac{1}{2^{k-n}} \prod_{i=1}^{n-1} \left(1 - \frac{1}{2^{k-i}}\right)\right).
$$

Thật vậy, với mọi $$N > n$$, sau khi nhân với $$1 - \frac{1}{2^n}$$, tổng ở vế phải rút gọn kiểu viễn vọng như sau:

$$
\begin{gathered}
\left(1 - \frac{1}{2^n}\right) \sum_{k=1}^{N} \left(\frac{1}{2^{k-n}} \prod_{i=1}^{n-1} \left(1 - \frac{1}{2^{k-i}}\right)\right)
= \sum_{k=1}^{N} \left(\left(\frac{1}{2^{k-n}} - \frac{1}{2^k}\right) \prod_{i=1}^{n-1} \left(1 - \frac{1}{2^{k-i}}\right)\right) \\
= \sum_{k=1}^{N} \left(\prod_{i=1}^{n} \left(1 - \frac{1}{2^{k+1-i}}\right) - \prod_{i=1}^{n} \left(1 - \frac{1}{2^{k-i}}\right)\right)
= \prod_{i=1}^{n} \left(1 - \frac{1}{2^{N+1-i}}\right).
\end{gathered}
$$

Cho $$N$$ tiến ra vô cùng thì phép chứng minh hoàn tất.

**Lời giải 3 (phác thảo).** Có thể chứng minh bằng quy nạp hoặc một phương pháp khác rằng với mọi dãy số nguyên dương $$a_1 < a_2 < \cdots < a_n$$,

$$
\mathbb{P}[\{X_1, \ldots, X_n\} = \{a_1, \ldots, a_n\}] = 2^{-\sum_{i=1}^{n} a_i} \prod_{i=1}^{n} (2^i - 1).
$$

Với mọi $$a_1 < a_2 < \cdots < a_n$$, đặt $$d_1 = a_1$$ và $$d_{i+1} = a_{i+1} - a_i$$ với $$i \in [n - 1]$$, khi đó

$$
\mathbb{P}[\{X_1, \ldots, X_n\} = \{d_1, d_1 + d_2, \ldots, d_1 + \cdots + d_n\}] = 2^{-\sum_{i=1}^{n} (n+1-i) d_i} \prod_{i=1}^{n} (2^i - 1).
$$

Lưu ý rằng $$(a_1, \ldots, a_n) \mapsto (d_1, \ldots, d_n)$$ là một song ánh giữa các dãy tăng ngặt trong $$\mathbb{Z}_{>0}$$ có độ dài $$n$$ và $$(\mathbb{Z}_{>0})^n$$, nên, dùng $$\sum_{i \geqslant 1} x^i = x/(1 - x)$$ và $$\sum_{i \geqslant 1} i x^i = x/(1 - x)^2$$, ta được

$$
\begin{gathered}
\mathbb{E}[Y_n] = \prod_{i=1}^{n} (2^i - 1) \sum_{d_1, \ldots, d_n \geqslant 1} \left(\sum_{i=1}^{n} d_i\right) 2^{-\sum_{j=1}^{n} (n+1-j) d_j} \\
= \prod_{i=1}^{n} (2^i - 1) \sum_{i=1}^{n} \left(\sum_{d_i \geqslant 1} d_i \, 2^{-(n+1-i) d_i}\right) \prod_{j \neq i} \left(\sum_{d_j \geqslant 1} 2^{-(n+1-j) d_j}\right)
= \cdots = \sum_{i=1}^{n} \frac{2^i}{2^i - 1}.
\end{gathered}
$$
</details>

<details markdown="1">
<summary>Bài 10</summary>

*Người đề xuất: Besfort Shala, Đại học Bristol.*

**Lời giải.** Trong suốt lời giải, ta dùng ký hiệu Vinogradov $$A \ll B$$ với nghĩa $$A = O(B)$$, tức là tồn tại một hằng số $$C > 0$$, không phụ thuộc vào các đại lượng $$A$$ và $$B$$, sao cho $$\lvert A \rvert \leqslant C \lvert B \rvert$$ trên toàn bộ miền xác định của $$A$$ và $$B$$ (ở đây miền đó luôn là khoảng $$[1, \infty)$$).

Ta sẽ chứng minh rằng giới hạn bằng 1, ứng với các nghiệm tầm thường $$a = b$$. Lưu ý rằng $$(a^2 + a)(b^2 + b)$$ là số chính phương khi và chỉ khi $$a^2 + a = d z_1^2$$ và $$b^2 + b = d z_2^2$$ với $$d$$ không có ước chính phương nào khác 1 và $$z_1, z_2 \in \mathbb{Z}_{>0}$$. Từ đây trở đi, mọi tổng theo $$d$$ đều lấy trên các số nguyên dương không có ước chính phương khác 1. Nhân các phương trình với 4 và đặt $$y_i = 2z_i$$, ta được

$$
S_N = \sum_{d \ll N^2} c_d(N)^2 + O(1),
$$

trong đó $$c_d(N)$$ là số nghiệm của $$(2k + 1)^2 - d y^2 = 1$$ với $$1 \leqslant k \leqslant N$$ và $$1 \leqslant y \leqslant N/2$$, $$y$$ chẵn. Ngoài mục đích nhận diện các nghiệm tầm thường, ta sẽ làm việc với phương trình Pell $$x^2 - d y^2 = 1$$ với $$1 \leqslant x, y \ll N$$. Tách tổng thành

$$
\sum_{\substack{d \ll N^2 \\ c_d(N) \leqslant 1}} c_d(N) + \sum_{\substack{d \ll N^2 \\ c_d(N) > 1}} c_d(N)^2.
$$

Lưu ý rằng nếu $$d \gg N$$ thì độ lớn của nghiệm thứ hai $$x_2 = x_1^2 + d y_1^2$$ (sinh ra từ $$x_2 + y_2 \sqrt{d} = (x_1 + y_1 \sqrt{d})^2$$, trong đó $$x_1 + y_1 \sqrt{d}$$ là nghiệm cơ bản) là $$\gg d \gg N$$. Do đó ta có thể giả sử $$d \ll N$$ nếu $$c_d(N) > 1$$ (với cách chọn hằng số ẩn phù hợp). Ký hiệu tổng thứ hai là $$E$$ (viết tắt của sai số, mà ta sẽ chặn ngay sau đây). Tổng thứ nhất dễ dàng biến đổi thành tương đương với $$N$$ (sai khác một lượng $$E$$), dùng việc cố định $$x = 2a + 1 \leqslant 2N + 1$$ thì xác định được $$d$$ không có ước chính phương khác 1 và số chính phương $$y^2$$, cụ thể là

$$
\begin{gathered}
\sum_{\substack{d \ll N^2 \\ c_d(N) \leqslant 1}} c_d(N)
= \sum_{d \ll N^2} \sum_{\substack{1 \leqslant a \leqslant N \\ 1 \leqslant y \leqslant \frac{N}{2}}} \chi_{(2a+1)^2 - d y^2 = 1} + O(E) \\
= \sum_{a=1}^{N} \sum_{d, y} \chi_{(2a+1)^2 - 1 = d y^2} + O(E) = N + O(E).
\end{gathered}
$$

Ở đây $$\chi_{\,\cdot\,}$$ là hàm đặc trưng (nhận giá trị 0 nếu điều kiện $$\cdot$$ không thỏa mãn, và 1 nếu ngược lại).

Bây giờ ta chặn tổng sai số $$E$$. Lưu ý rằng các nghiệm của phương trình Pell $$x^2 - d y^2 = 1$$ tăng theo cấp số mũ, nên $$c_d(N) \ll \log N$$. Điều này có nghĩa là ta có thể giả sử $$N \gg d \gg N^{1-\delta}$$ với một $$\delta > 0$$ cố định đủ nhỏ, vì phần đóng góp của $$d \ll N^{1-\delta}$$ bị chặn bởi $$N^{1-\delta} \log N$$. Từ $$x^2 - d y^2 = 1$$, ta có $$d \gg N^{1-\delta}$$ suy ra $$y \ll N^{1/2 + \delta}$$.

Cố định mỗi $$y \ll N^{\delta/2}$$ cho $$\ll N^{1-\delta}$$ cách chọn $$x$$ (do đó cũng cho $$d$$). Vậy ta có thể giả sử $$N^{1/2 + \delta} \gg y \gg N^{\delta/2}$$, vì phần đóng góp của $$y \ll N^{\delta/2}$$ bị chặn bởi $$N^{1-\delta/2}$$.

Bằng cách xếp $$x$$ theo các lớp thặng dư modulo $$y^2$$ và chia khoảng $$[1, 2N + 1]$$ thành các khoảng có độ dài $$y^2$$, ta được rằng mỗi giá trị $$N^{\delta/2} \ll y \ll N^{1/2 + \delta}$$ cho $$\ll N g(y)/y^2$$ cách chọn $$x$$ (do đó cũng cho $$d$$) vì $$y^2 \mid x^2 + 1$$, trong đó $$g(y) = \lvert \{1 \leqslant x \leqslant y^2 : x^2 + 1 \equiv 0 \pmod{y^2}\} \rvert$$. Theo lý thuyết số sơ cấp, $$g$$ là hàm nhân tính và $$g(p^k) \leqslant 2$$ với mọi lũy thừa nguyên tố $$p^k$$. Đặc biệt, ta được $$g(n) \leqslant \tau(n) \ll n^{\varepsilon}$$ với mọi $$\varepsilon > 0$$ (điều này không khó chứng minh trực tiếp cho $$g$$, nhưng cũng có thể dùng như một kết quả quen thuộc về hàm số ước $$\tau$$). Do đó phần đóng góp của các $$y$$ như vậy là

$$
\ll \sum_{N^{\delta/2} \ll y \ll N^{1/2 + \delta}} \frac{N g(y)}{y^2} \ll N^{1 - \delta/2 + \varepsilon},
$$

điều này chấp nhận được nếu chọn $$\varepsilon > 0$$ đủ nhỏ. Ta kết luận $$S_N = N(1 + o(1))$$, như mong muốn.

**Nhận xét.** Có một họ vô hạn thứ hai gồm các nghiệm có "cỡ" $$\sqrt{N}$$, cho bởi $$a = 4b(b + 1)$$. Điều này cho thấy

$$
\limsup_{N \to \infty} \frac{S_N - N}{\sqrt{N}} > 0.
$$
</details>


<p class="mp-credit">Nguồn: IMC 2025, Second Day, July 31, 2025, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
