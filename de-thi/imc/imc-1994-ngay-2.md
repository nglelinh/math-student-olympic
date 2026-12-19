---
layout: page
title: "IMC 1994, ngày thi thứ hai (30/7/1994)"
lang: vi
permalink: /de-thi/imc/imc-1994-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1994, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) lần thứ 1 &middot; Plovdiv, Bulgaria &middot; Ngày thi thứ hai, 30/7/1994 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai của kỳ thi IMC đầu tiên (Plovdiv, Bulgaria, 30/7/1994) gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** *(14 điểm)* Cho $$f \in C^1[a, b]$$, $$f(a) = 0$$ và giả sử tồn tại $$\lambda \in \mathbb{R}$$, $$\lambda > 0$$, sao cho

$$
\lvert f'(x) \rvert \leqslant \lambda \lvert f(x) \rvert
$$

với mọi $$x \in [a, b]$$. Có đúng là $$f(x) = 0$$ với mọi $$x \in [a, b]$$ hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** *(14 điểm)* Cho $$f : \mathbb{R}^2 \to \mathbb{R}$$ xác định bởi $$f(x, y) = (x^2 - y^2)e^{-x^2 - y^2}$$.

a) Chứng minh rằng $$f$$ đạt giá trị nhỏ nhất và giá trị lớn nhất trên $$\mathbb{R}^2$$.

b) Tìm tất cả các điểm $$(x, y)$$ sao cho $$\frac{\partial f}{\partial x}(x, y) = \frac{\partial f}{\partial y}(x, y) = 0$$ và xác định tại mỗi điểm đó $$f$$ có cực tiểu hay cực đại (địa phương hoặc toàn cục) hay không.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** *(14 điểm)* Cho $$f$$ là một hàm giá trị thực có đạo hàm đến cấp $$n + 1$$ tại mọi điểm của $$\mathbb{R}$$. Chứng minh rằng với mỗi cặp số thực $$a < b$$ thỏa mãn

$$
\ln\!\left(\frac{f(b) + f'(b) + \cdots + f^{(n)}(b)}{f(a) + f'(a) + \cdots + f^{(n)}(a)}\right) = b - a,
$$

tồn tại một số $$c$$ trong khoảng mở $$(a, b)$$ sao cho

$$
f^{(n+1)}(c) = f(c).
$$

(Ký hiệu $$\ln$$ chỉ logarit tự nhiên.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** *(18 điểm)* Cho $$A$$ là ma trận đường chéo cỡ $$n \times n$$ có đa thức đặc trưng

$$
(x - c_1)^{d_1}(x - c_2)^{d_2}\cdots(x - c_k)^{d_k},
$$

trong đó $$c_1, c_2, \ldots, c_k$$ đôi một phân biệt (tức là $$c_1$$ xuất hiện $$d_1$$ lần trên đường chéo, $$c_2$$ xuất hiện $$d_2$$ lần trên đường chéo, v.v., và $$d_1 + d_2 + \cdots + d_k = n$$). Gọi $$V$$ là không gian tất cả các ma trận $$B$$ cỡ $$n \times n$$ sao cho $$AB = BA$$. Chứng minh rằng số chiều của $$V$$ là

$$
d_1^2 + d_2^2 + \cdots + d_k^2.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** *(18 điểm)* Cho $$x_1, x_2, \ldots, x_k$$ là các vectơ trong không gian Euclid $$m$$ chiều thỏa mãn $$x_1 + x_2 + \cdots + x_k = 0$$. Chứng minh rằng tồn tại một hoán vị $$\pi$$ của tập $$\{1, 2, \ldots, k\}$$ sao cho

$$
\left\lVert \sum_{i=1}^n x_{\pi(i)} \right\rVert \leqslant \left(\sum_{i=1}^k \lVert x_i \rVert^2\right)^{1/2} \quad \text{với mọi } n = 1, 2, \ldots, k.
$$

(Ký hiệu $$\lVert \cdot \rVert$$ chỉ chuẩn Euclid.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** *(22 điểm)* Tính giới hạn

$$
\lim_{N \to \infty} \frac{\ln^2 N}{N} \sum_{k=2}^{N-2} \frac{1}{\ln k \cdot \ln(N - k)}.
$$

(Ký hiệu $$\ln$$ chỉ logarit tự nhiên.)
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

Có, điều đó đúng. Giả sử phản chứng rằng tồn tại $$y \in (a, b]$$ sao cho $$f(y) \neq 0$$. Không mất tính tổng quát, giả sử $$f(y) > 0$$ (nếu $$f(y) < 0$$ thì xét $$-f$$). Do tính liên tục của $$f$$ và $$f(a) = 0$$, tồn tại $$c \in [a, y)$$ sao cho $$f(c) = 0$$ và $$f(x) > 0$$ với mọi $$x \in (c, y]$$.

Với mọi $$x \in (c, y]$$, ta có $$\lvert f'(x) \rvert \leqslant \lambda f(x)$$. Điều này kéo theo hàm $$g(x) = \ln f(x) - \lambda x$$ không tăng trên $$(c, y]$$, vì

$$
g'(x) = \frac{f'(x)}{f(x)} - \lambda \leqslant 0.
$$

Do đó $$\ln f(x) - \lambda x \geqslant \ln f(y) - \lambda y$$, tức là $$f(x) \geqslant e^{\lambda x - \lambda y} f(y)$$ với mọi $$x \in (c, y]$$. Cho $$x \to c^+$$, ta thu được

$$
0 = f(c) = f(c + 0) \geqslant e^{\lambda c - \lambda y} f(y) > 0,
$$

mâu thuẫn. Vậy $$f(x) = 0$$ với mọi $$x \in [a, b]$$.

</details>

<details markdown="1">
<summary>Bài 2</summary>

Ta có $$f(1, 0) = e^{-1}$$, $$f(0, 1) = -e^{-1}$$ và hàm $$t e^{-t}$$ giảm với $$t \geqslant 1$$, nên $$t e^{-t} \leqslant 2e^{-2}$$ với mọi $$t \geqslant 2$$. Do đó, với mọi $$(x, y) \notin M = \{(u, v) : u^2 + v^2 \leqslant 2\}$$, ta có

$$
\lvert f(x, y) \rvert \leqslant (x^2 + y^2)e^{-x^2 - y^2} \leqslant 2e^{-2} < e^{-1}.
$$

Vì vậy $$f$$ không thể đạt giá trị lớn nhất hoặc giá trị nhỏ nhất bên ngoài tập $$M$$. Câu a) suy ra từ tính compact của $$M$$ và tính liên tục của $$f$$.

Đối với câu b), từ $$\frac{\partial f}{\partial x}(x, y) = 2x(1 - x^2 + y^2)e^{-x^2 - y^2} = 0$$, ta thu được

$$
x(1 - x^2 + y^2) = 0. \tag{1}
$$

Tương tự, từ $$\frac{\partial f}{\partial y}(x, y) = -2y(1 + x^2 - y^2)e^{-x^2 - y^2} = 0$$, ta thu được

$$
y(1 + x^2 - y^2) = 0. \tag{2}
$$

Tất cả các nghiệm $$(x, y)$$ của hệ (1)–(2) là $$(0, 0)$$, $$(0, 1)$$, $$(0, -1)$$, $$(1, 0)$$ và $$(-1, 0)$$.

- Tại $$(1, 0)$$ và $$(-1, 0)$$, ta có $$f(1, 0) = f(-1, 0) = e^{-1}$$ và $$f$$ đạt cực đại toàn cục.
- Tại $$(0, 1)$$ và $$(0, -1)$$, ta có $$f(0, 1) = f(0, -1) = -e^{-1}$$ và $$f$$ đạt cực tiểu toàn cục.
- Điểm $$(0, 0)$$ không phải là điểm cực trị vì $$f(x, 0) = x^2 e^{-x^2} > 0$$ với mọi $$x \neq 0$$ và $$f(0, y) = -y^2 e^{-y^2} < 0$$ với mọi $$y \neq 0$$.

</details>

<details markdown="1">
<summary>Bài 3</summary>

Đặt

$$
g(x) = \bigl(f(x) + f'(x) + \cdots + f^{(n)}(x)\bigr) e^{-x}.
$$

Từ giả thiết, ta có $$g(a) = g(b)$$. Theo định lý Rolle, tồn tại $$c \in (a, b)$$ sao cho $$g'(c) = 0$$. Tính đạo hàm (tổng rút gọn):

$$
g'(x) = \bigl(f^{(n+1)}(x) - f(x)\bigr) e^{-x}.
$$

Thay $$x = c$$ vào ta được $$f^{(n+1)}(c) = f(c)$$, điều phải chứng minh.

</details>

<details markdown="1">
<summary>Bài 4</summary>

Đặt $$A = (a_{ij})_{i,j=1}^n$$, $$B = (b_{ij})_{i,j=1}^n$$, $$AB = (x_{ij})_{i,j=1}^n$$ và $$BA = (y_{ij})_{i,j=1}^n$$. Vì $$A$$ là ma trận đường chéo, ta có $$x_{ij} = a_{ii} b_{ij}$$ và $$y_{ij} = a_{jj} b_{ij}$$.

Do đó phương trình $$AB = BA$$ tương đương với

$$
(a_{ii} - a_{jj}) b_{ij} = 0 \quad \text{với mọi } i, j = 1, 2, \ldots, n.
$$

Vì vậy $$b_{ij} = 0$$ nếu $$a_{ii} \neq a_{jj}$$, còn nếu $$a_{ii} = a_{jj}$$ thì $$b_{ij}$$ có thể chọn tùy ý. Với mỗi $$m = 1, 2, \ldots, k$$, số cặp chỉ số $$(i, j)$$ sao cho $$a_{ii} = a_{jj} = c_m$$ là $$d_m^2$$. Do đó số chiều của không gian $$V$$ là

$$
d_1^2 + d_2^2 + \cdots + d_k^2.
$$

</details>

<details markdown="1">
<summary>Bài 5</summary>

Ta xây dựng hoán vị $$\pi$$ bằng quy nạp. Đặt $$\pi(1) = 1$$. Giả sử $$\pi$$ đã được xác định cho $$i = 1, 2, \ldots, n$$ sao cho

$$
\left\lVert \sum_{i=1}^n x_{\pi(i)} \right\rVert^2 \leqslant \sum_{i=1}^n \lVert x_{\pi(i)} \rVert^2. \tag{1}
$$

Rõ ràng (1) đúng với $$n = 1$$. Ta sẽ chọn $$\pi(n + 1)$$ sao cho (1) vẫn đúng với $$n + 1$$ thay cho $$n$$.

Đặt $$y = \sum_{i=1}^n x_{\pi(i)}$$ và $$A = \{1, 2, \ldots, k\} \setminus \{\pi(i) : i = 1, 2, \ldots, n\}$$. Giả sử phản chứng rằng $$(y, x_r) > 0$$ với mọi $$r \in A$$. Khi đó

$$
\left(y, \sum_{r \in A} x_r\right) > 0.
$$

Mà $$y + \sum_{r \in A} x_r = 0$$, nên ta suy ra $$-(y, y) > 0$$, vô lý. Do đó tồn tại $$r \in A$$ sao cho

$$
(y, x_r) \leqslant 0. \tag{2}
$$

Chọn $$\pi(n + 1) = r$$. Sử dụng (2) và (1), ta có

$$
\begin{aligned}
\left\lVert \sum_{i=1}^{n+1} x_{\pi(i)} \right\rVert^2 &= \lVert y + x_r \rVert^2 = \lVert y \rVert^2 + 2(y, x_r) + \lVert x_r \rVert^2 \\
&\leqslant \lVert y \rVert^2 + \lVert x_r \rVert^2 \\
&\leqslant \sum_{i=1}^n \lVert x_{\pi(i)} \rVert^2 + \lVert x_r \rVert^2 = \sum_{i=1}^{n+1} \lVert x_{\pi(i)} \rVert^2,
\end{aligned}
$$

chứng tỏ (1) đúng với $$n + 1$$. Bằng quy nạp, ta xây dựng được $$\pi$$ cho mọi $$n = 1, 2, \ldots, k$$. Cuối cùng, từ (1) ta nhận được

$$
\left\lVert \sum_{i=1}^n x_{\pi(i)} \right\rVert^2 \leqslant \sum_{i=1}^n \lVert x_{\pi(i)} \rVert^2 \leqslant \sum_{i=1}^k \lVert x_i \rVert^2,
$$

lấy căn bậc hai hai vế ta thu được bất đẳng thức cần chứng minh.

</details>

<details markdown="1">
<summary>Bài 6</summary>

Đặt $$A_N = \frac{\ln^2 N}{N} \sum_{k=2}^{N-2} \frac{1}{\ln k \cdot \ln(N - k)}$$. Rõ ràng với mọi $$k \in \{2, \ldots, N - 2\}$$, ta có $$\ln k < \ln N$$ và $$\ln(N - k) < \ln N$$, nên

$$
A_N \geqslant \frac{\ln^2 N}{N} \cdot \frac{N - 3}{\ln^2 N} = 1 - \frac{3}{N}. \tag{1}
$$

Lấy số nguyên $$M$$ thỏa mãn $$2 \leqslant M < N/2$$. Sử dụng tính chất hàm $$\frac{1}{\ln k \cdot \ln(N - k)}$$ giảm trên $$[2, N/2]$$ và tính đối xứng qua $$N/2$$, ta được

$$
\begin{aligned}
A_N &= \frac{\ln^2 N}{N} \left\{\sum_{k=2}^M + \sum_{k=M+1}^{N-M-1} + \sum_{k=N-M}^{N-2}\right\} \frac{1}{\ln k \cdot \ln(N - k)} \\
&\leqslant \frac{\ln^2 N}{N} \left\{2\,\frac{M - 1}{\ln 2 \cdot \ln(N - 2)} + \frac{N - 2M - 1}{\ln M \cdot \ln(N - M)}\right\} \\
&\leqslant \frac{2}{\ln 2} \cdot \frac{M \ln N}{N} + \left(1 - \frac{2M}{N}\right) \frac{\ln N}{\ln M} + O\!\left(\frac{1}{\ln N}\right).
\end{aligned}
$$

Chọn $$M = \left\lfloor \frac{N}{\ln^2 N} \right\rfloor + 1$$ để nhận được

$$
A_N \leqslant \left(1 - \frac{2}{\ln^2 N}\right) \frac{\ln N}{\ln N - 2\ln\ln N} + O\!\left(\frac{1}{\ln N}\right) \leqslant 1 + O\!\left(\frac{\ln\ln N}{\ln N}\right). \tag{2}
$$

Từ các đánh giá (1) và (2), theo định lý kẹp ta suy ra

$$
\lim_{N \to \infty} \frac{\ln^2 N}{N} \sum_{k=2}^{N-2} \frac{1}{\ln k \cdot \ln(N - k)} = 1.
$$

</details>
</article>
