---
layout: page
title: "IMC 1997, ngày thi thứ hai (2/8/1997, Plovdiv)"
lang: vi
permalink: /de-thi/imc/imc-1997-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1997, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Plovdiv, Bulgaria &middot; Ngày thi thứ hai, 2/8/1997 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Kỳ thi IMC lần thứ tư diễn ra từ ngày 30/7 đến ngày 4/8/1997 tại Plovdiv, Bulgaria. Đề thi ngày thứ hai gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$f$$ là một hàm không âm thuộc lớp $$C^3(\mathbb{R})$$ thỏa mãn $$f(0) = f'(0) = 0$$ và $$0 < f''(0)$$. Đặt

$$
g(x) = \left(\frac{\sqrt{f(x)}}{f'(x)}\right)'
$$

với $$x \neq 0$$ và $$g(0) = 0$$. Chứng minh rằng $$g$$ bị chặn trong một lân cận nào đó của $$0$$. Định lý này có còn đúng cho $$f \in C^2(\mathbb{R})$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$M$$ là một ma trận khả nghịch cỡ $$2n \times 2n$$ được biểu diễn dưới dạng ma trận khối

$$
M = \begin{bmatrix} A & B \\ C & D \end{bmatrix} \qquad \text{và} \qquad M^{-1} = \begin{bmatrix} E & F \\ G & H \end{bmatrix}.
$$

Chứng minh rằng $$\det M \cdot \det H = \det A$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Chứng minh rằng chuỗi

$$
\sum_{n=1}^{\infty} \frac{(-1)^{n-1} \sin(\log n)}{n^\alpha}
$$

hội tụ khi và chỉ khi $$\alpha > 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** a) Cho ánh xạ $$f : M_n \to \mathbb{R}$$ từ không gian $$M_n = \mathbb{R}^{n^2}$$ các ma trận thực cỡ $$n \times n$$ vào $$\mathbb{R}$$ là ánh xạ tuyến tính, tức là:

$$
f(A + B) = f(A) + f(B), \qquad f(cA) = cf(A) \tag{1}
$$

với mọi $$A, B \in M_n$$, $$c \in \mathbb{R}$$. Chứng minh rằng tồn tại duy nhất một ma trận $$C \in M_n$$ sao cho $$f(A) = \operatorname{tr}(AC)$$ với mọi $$A \in M_n$$. (Nếu $$A = \{a_{ij}\}_{i,j=1}^n$$ thì $$\operatorname{tr}(A) = \sum_{i=1}^{n} a_{ii}$$.)

b) Giả sử ngoài (1) ta còn có

$$
f(A \cdot B) = f(B \cdot A) \tag{2}
$$

với mọi $$A, B \in M_n$$. Chứng minh rằng tồn tại $$\lambda \in \mathbb{R}$$ sao cho $$f(A) = \lambda \cdot \operatorname{tr}(A)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$X$$ là một tập hợp tùy ý, và $$f : X \to X$$ là một song ánh. Chứng minh rằng tồn tại các ánh xạ $$g_1, g_2 : X \to X$$ sao cho $$f = g_1 \circ g_2$$ và $$g_1 \circ g_1 = \operatorname{id} = g_2 \circ g_2$$, trong đó $$\operatorname{id}$$ là ánh xạ đồng nhất trên $$X$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$f : [0, 1] \to \mathbb{R}$$ là một hàm số liên tục. Ta nói rằng $$f$$ “cắt trục hoành” tại $$x$$ nếu $$f(x) = 0$$ nhưng trong mọi lân cận của $$x$$ đều tồn tại $$y, z$$ sao cho $$f(y) < 0$$ và $$f(z) > 0$$.

a) Hãy cho một ví dụ về hàm liên tục “cắt trục hoành” vô hạn lần.

b) Một hàm liên tục có thể “cắt trục hoành” tại một tập không đếm được các điểm hay không?

Hãy giải thích câu trả lời của bạn.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

Đặt $$c = \frac{1}{2} f''(0) > 0$$. Ta có

$$
g = \frac{(f')^2 - 2ff''}{2(f')^2 \sqrt{f}},
$$

trong đó, nhờ giả thiết $$f \in C^3(\mathbb{R})$$:

$$
f(x) = cx^2 + O(x^3), \qquad f'(x) = 2cx + O(x^2), \qquad f''(x) = 2c + O(x).
$$

Do đó

$$
(f'(x))^2 = 4c^2 x^2 + O(x^3), \qquad 2f(x)f''(x) = 4c^2 x^2 + O(x^3),
$$

và

$$
2(f'(x))^2 \sqrt{f(x)} = 2(4c^2 x^2 + O(x^3)) \vert x\vert \sqrt{c + O(x)}.
$$

Hàm $$g$$ bị chặn trong một lân cận của $$0$$ vì

$$
\frac{2(f'(x))^2 \sqrt{f(x)}}{\vert x\vert^3} \xrightarrow[x \to 0]{} 8c^{5/2} \neq 0
$$

và $$(f'(x))^2 - 2f(x)f''(x) = O(x^3)$$.

Định lý **không** còn đúng với mọi hàm $$C^2(\mathbb{R})$$. Thật vậy, xét hàm

$$
f(x) = (x + \vert x\vert^{3/2})^2 = x^2 + 2x^2 \sqrt{\vert x\vert} + \vert x\vert^3,
$$

rõ ràng $$f \in C^2(\mathbb{R})$$, không âm, $$f(0) = f'(0) = 0$$ và $$f''(0) = 2 > 0$$. Với $$x > 0$$,

$$
g(x) = \frac{1}{2}\left(\frac{1}{1 + \frac{3}{2}\sqrt{x}}\right)' = -\frac{1}{2} \cdot \frac{1}{\left(1 + \frac{3}{2}\sqrt{x}\right)^2} \cdot \frac{3}{4} \cdot \frac{1}{\sqrt{x}} \xrightarrow[x \to 0^+]{} -\infty.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

Gọi $$I$$ là ma trận đơn vị cỡ $$n \times n$$. Vì $$MM^{-1} = I_{2n}$$, ta có $$AF + BH = 0$$ và $$CF + DH = I$$. Khi đó

$$
\det M \cdot \det H = \det \begin{bmatrix} A & B \\ C & D \end{bmatrix} \cdot \det \begin{bmatrix} I & F \\ 0 & H \end{bmatrix} = \det \begin{bmatrix} A & 0 \\ C & I \end{bmatrix} = \det A.
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

Đặt $$f(t) = \frac{\sin(\log t)}{t^\alpha}$$. Ta có

$$
f'(t) = \frac{-\alpha}{t^{\alpha+1}} \sin(\log t) + \frac{\cos(\log t)}{t^{\alpha+1}}.
$$

Do đó $$\vert f'(t)\vert \leqslant \frac{1 + \alpha}{t^{\alpha+1}}$$ với mọi $$\alpha > 0$$. Theo định lý giá trị trung bình Lagrange, với mỗi $$n$$ tồn tại $$\theta \in (0, 1)$$ sao cho

$$
\vert f(n + 1) - f(n)\vert = \vert f'(n + \theta)\vert \leqslant \frac{1 + \alpha}{n^{\alpha+1}}.
$$

Vì $$\sum_{n=1}^{\infty} \frac{1 + \alpha}{n^{\alpha+1}} < +\infty$$ với $$\alpha > 0$$ và $$f(n) \xrightarrow[n \to \infty]{} 0$$, suy ra chuỗi

$$
\sum_{n=1}^{\infty} (-1)^{n-1} f(n) = \sum_{n=1}^{\infty} (f(2n - 1) - f(2n))
$$

hội tụ (tổng các cặp hội tụ tuyệt đối, và số hạng tổng quát tiến về $$0$$).

Bây giờ ta cần chứng minh rằng $$\frac{\sin(\log n)}{n^\alpha}$$ không tiến về $$0$$ khi $$\alpha \leqslant 0$$. Chỉ cần xét trường hợp $$\alpha = 0$$.

Ta chứng minh rằng $$a_n = \sin(\log n)$$ không tiến về $$0$$. Giả sử ngược lại. Với mọi $$n > e^2$$, tồn tại $$k_n \in \mathbb{N}$$ và $$\lambda_n \in \left[-\frac{1}{2}, \frac{1}{2}\right]$$ sao cho $$\frac{\log n}{\pi} = k_n + \lambda_n$$. Khi đó $$\vert a_n\vert = \sin(\pi \vert\lambda_n\vert)$$. Vì $$a_n \to 0$$ nên $$\lambda_n \to 0$$.

Ta có

$$
k_{n+1} - k_n = \frac{\log(n + 1) - \log n}{\pi} - (\lambda_{n+1} - \lambda_n) = \frac{1}{\pi} \log\left(1 + \frac{1}{n}\right) - (\lambda_{n+1} - \lambda_n).
$$

Vì vế phải tiến về $$0$$, ta có $$\vert k_{n+1} - k_n\vert < 1$$ với mọi $$n$$ đủ lớn. Do $$k_n$$ nguyên nên tồn tại $$n_0$$ sao cho $$k_n = k_{n_0}$$ với mọi $$n > n_0$$. Khi đó $$\frac{\log n}{\pi} = k_{n_0} + \lambda_n$$ với mọi $$n > n_0$$. Vì $$\lambda_n \to 0$$, điều này mâu thuẫn với $$\log n \to \infty$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

a) Ký hiệu $$E_{ij}$$ là các ma trận thuộc cơ sở chính tắc của $$M_n$$ (có phần tử $$1$$ tại vị trí $$(i, j)$$ và $$0$$ ở mọi vị trí khác). Với bất kỳ ma trận $$A = \{a_{ij}\}_{i,j=1}^n \in M_n$$, ta có $$A = \sum_{i,j=1}^{n} a_{ij} E_{ij}$$. Nếu $$f(A) = \operatorname{tr}(AC)$$ với $$C = \{c_{ij}\}_{i,j=1}^n$$ thì

$$
f(E_{ji}) = \operatorname{tr}(E_{ji} C) = c_{ij}.
$$

Ngược lại, định nghĩa $$C$$ bởi $$c_{ij} = f(E_{ji})$$, thì theo tính tuyến tính (1),

$$
f(A) = \sum_{i,j=1}^{n} a_{ij} f(E_{ij}) = \sum_{i,j=1}^{n} a_{ij} c_{ji} = \operatorname{tr}(AC).
$$

Điều này chứng tỏ sự tồn tại và duy nhất của $$C$$.

b) Gọi $$L$$ là không gian con $$(n^2 - 1)$$-chiều của $$M_n$$ gồm tất cả các ma trận có vết bằng $$0$$. Các ma trận $$E_{ij}$$ (với $$i \neq j$$) và $$E_{ii} - E_{nn}$$ (với $$i = 1, \ldots, n - 1$$) lập thành một cơ sở tuyến tính của $$L$$. Vì

$$
E_{ij} = E_{ij} \cdot E_{jj} - E_{jj} \cdot E_{ij} \qquad (i \neq j),
$$

$$
E_{ii} - E_{nn} = E_{in} \cdot E_{ni} - E_{ni} \cdot E_{in} \qquad (i = 1, \ldots, n - 1),
$$

nên tính chất (2) kéo theo $$f$$ triệt tiêu đồng nhất trên $$L$$. Bây giờ, với mọi $$A \in M_n$$, ta có $$A - \frac{1}{n} \operatorname{tr}(A) \cdot E \in L$$ (trong đó $$E$$ là ma trận đơn vị), do đó

$$
f(A) = \frac{1}{n} f(E) \cdot \operatorname{tr}(A).
$$

Vậy $$\lambda = \frac{1}{n} f(E)$$ thỏa mãn yêu cầu.
</details>

<details markdown="1">
<summary>Bài 5</summary>

Với mọi số tự nhiên $$n$$, đặt $$f^n = \underbrace{f \circ f \circ \cdots \circ f}_{n \text{ lần}}$$, $$f^0 = \operatorname{id}$$, và $$f^{-n} = (f^{-1})^n$$. Với mỗi $$x \in X$$, xét quỹ đạo $$T(x) = \{f^n(x) : n \in \mathbb{Z}\}$$.

Các tập $$T(x)$$ ứng với các phần tử $$x$$ khác nhau hoặc trùng nhau hoặc rời nhau từng đôi một, và mỗi tập đều được ánh xạ song ánh lên chính nó bởi $$f$$. Do đó chỉ cần chứng minh định lý trên từng quỹ đạo $$A = T(x)$$.

- Nếu $$A$$ hữu hạn, giả sử $$\vert A\vert = n$$, ta có thể đồng nhất $$A$$ với tập đỉnh của một đa giác đều $$n$$ cạnh và xem $$f$$ là phép quay một góc $$\frac{2\pi}{n}$$. Phép quay này luôn phân tích được thành hợp của hai phép đối xứng trục bảo toàn đa giác đều đó (nếu $$n$$ chẵn thì chọn hai trục đối xứng tạo với nhau góc $$\frac{\pi}{n}$$; nếu $$n = 2k + 1$$ lẻ thì chọn hai trục đối xứng tạo với nhau góc $$k \frac{2\pi}{n}$$).
- Nếu $$A$$ vô hạn, ta có thể đồng nhất $$A$$ với $$\mathbb{Z}$$ và xem $$f(m) = m + 1$$ với mọi $$m \in \mathbb{Z}$$. Khi đó định nghĩa $$g_1$$ là phép đối xứng qua $$\frac{1}{2}$$ (tức là $$g_1(m) = 1 - m$$) và $$g_2$$ là phép đối xứng qua $$0$$ (tức là $$g_2(m) = -m$$). Rõ ràng $$g_1^2 = g_2^2 = \operatorname{id}$$ và $$(g_1 \circ g_2)(m) = 1 - (-m) = m + 1 = f(m)$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

a) Xét hàm $$f(x) = x \sin \frac{1}{x}$$ với $$x \in (0, 1]$$ và $$f(0) = 0$$. Hàm này liên tục trên $$[0, 1]$$ và cắt trục hoành tại tất cả các điểm $$x_n = \frac{1}{n\pi}$$ ($$n = 1, 2, \ldots$$).

b) **Có.** Xét tập Cantor

$$
C = \left\{x \in [0, 1) : x = \sum_{j=1}^{\infty} b_j 3^{-j}, \; b_j \in \{0, 2\}\right\}.
$$

Tồn tại một đơn ánh $$h : [0, 1) \to C$$: với $$x = \sum_{j=1}^{\infty} a_j 2^{-j}$$, $$a_j \in \{0, 1\}$$, đặt $$h(x) = \sum_{j=1}^{\infty} (2a_j) 3^{-j}$$. Do đó $$C$$ là tập không đếm được.

Với $$k = 1, 2, \ldots$$ và $$i = 0, 1, 2, \ldots, 2^{k-1} - 1$$, đặt

$$
a_{k,i} = 3^{-k} \left(6 \sum_{j=0}^{k-2} a_j 3^j + 1\right), \qquad b_{k,i} = 3^{-k} \left(6 \sum_{j=0}^{k-2} a_j 3^j + 2\right),
$$

trong đó $$i = \sum_{j=0}^{k-2} a_j 2^j$$, $$a_j \in \{0, 1\}$$. Khi đó

$$
[0, 1) \setminus C = \bigcup_{k=1}^{\infty} \bigcup_{i=0}^{2^{k-1}-1} (a_{k,i}, b_{k,i}),
$$

tức là tập Cantor gồm tất cả các điểm có biểu diễn tam phân chỉ dùng chữ số $$0$$ và $$2$$, còn phần bù gồm các điểm có ít nhất một chữ số $$1$$. Như vậy $$\bigcup_{i=0}^{2^{k-1}-1} (a_{k,i}, b_{k,i})$$ là tập tất cả các điểm (trừ các đầu mút $$a_{k,i}$$) có chữ số $$1$$ ở vị trí thứ $$k$$ và chữ số $$0$$ hoặc $$2$$ ở các vị trí thứ $$j < k$$.

Nhận thấy tập các điểm có ít nhất một chữ số bằng $$1$$ trù mật khắp nơi trên $$[0, 1]$$, ta định nghĩa

$$
f(x) = \sum_{k=1}^{\infty} (-1)^k g_k(x),
$$

trong đó $$g_k$$ là hàm liên tục tuyến tính từng khúc với giá trị tại các nút là

$$
g_k\left(\frac{a_{k,i} + b_{k,i}}{2}\right) = 2^{-k}, \qquad g_k(0) = g_k(1) = g_k(a_{k,i}) = g_k(b_{k,i}) = 0
$$

với $$i = 0, 1, \ldots, 2^{k-1} - 1$$.

Do chuỗi hội tụ đều nên $$f$$ liên tục, và vì các khoảng $$(a_{k,i}, b_{k,i})$$ đôi một rời nhau, tại mỗi điểm thuộc $$C$$ ta có $$f(x) = 0$$, đồng thời trong mọi lân cận của điểm đó đều có các khoảng ứng với cả $$k$$ chẵn lẫn $$k$$ lẻ nên $$f$$ nhận cả giá trị dương và âm. Vậy $$f$$ “cắt trục hoành” tại mọi điểm của tập Cantor $$C$$.
</details>

<p class="mp-credit">Nguồn: Fourth International Competition for University Students in Mathematics (IMC 1997), Plovdiv, Bulgaria, Second day — August 2, 1997, Problems and Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
