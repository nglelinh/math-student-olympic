---
layout: page
title: "IMC 2023, ngày thi thứ nhất (2/8/2023)"
lang: vi
permalink: /de-thi/imc/imc-2023-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2023, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 2/8/2023 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Tìm tất cả các hàm $$f : \mathbb{R} \to \mathbb{R}$$ có đạo hàm cấp hai liên tục và thỏa mãn đẳng thức $$f(7x + 1) = 49f(x)$$ với mọi $$x \in \mathbb{R}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$A$$, $$B$$ và $$C$$ là các ma trận cỡ $$n \times n$$ với các phần tử phức thỏa mãn

$$
\begin{gathered}
A^2 = B^2 = C^2 \\
\text{và} \quad B^3 = ABC + 2I.
\end{gathered}
$$

Chứng minh rằng $$A^6 = I$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Tìm tất cả các đa thức $$P$$ hai biến với hệ số thực thỏa mãn đồng nhất thức

$$
P(x, y)P(z, t) = P(xz - yt, xt + yz).
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$p$$ là một số nguyên tố và $$k$$ là một số nguyên dương. Giả sử các số $$a_i = i^k + i$$ với $$i = 0, 1, \ldots, p - 1$$ lập thành một hệ thặng dư đầy đủ theo môđun $$p$$. Tập các số dư có thể có của $$a_2$$ khi chia cho $$p$$ là gì?
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cố định các số nguyên dương $$n$$ và $$k$$ sao cho $$2 \leqslant k \leqslant n$$ và một tập $$M$$ gồm $$n$$ loại quả. Một *hoán vị* là một dãy $$x = (x_1, x_2, \ldots, x_n)$$ sao cho $$\{x_1, \ldots, x_n\} = M$$. Ivan thích một số (ít nhất một) trong các hoán vị này. Anh ấy nhận ra rằng với mọi hoán vị được thích $$x$$, tồn tại $$k$$ chỉ số $$i_1 < i_2 < \ldots < i_k$$ có tính chất sau: với mọi $$1 \leqslant j < k$$, nếu anh ấy đổi chỗ $$x_{i_j}$$ và $$x_{i_{j+1}}$$, thì anh ấy thu được một hoán vị được thích khác.

Chứng minh rằng anh ấy thích ít nhất $$k!$$ hoán vị.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Alex Avdiushenko, Đại học Neapolis Paphos, Síp.*

**Gợi ý:**

- Điểm bất động của $$7x + 1$$ là $$-1/6$$.
- Lấy đạo hàm hai lần sẽ triệt tiêu hệ số $$49$$.

**Lời giải.** Lấy đạo hàm hai lần hai vế của phương trình, ta được

$$
\begin{gathered}
f''(7x + 1) = f''(x) \quad \text{hay} \\
f''(x) = f''\left(\frac{x - 1}{7}\right).
\end{gathered} \tag{1}
$$

Lấy một số $$x \in \mathbb{R}$$ tùy ý, và dựng một dãy bằng hệ thức truy hồi

$$
x_0 = x, \qquad x_{k+1} = \frac{x_k - 1}{7}.
$$

Theo (1), các giá trị của $$f''$$ tại mọi điểm của dãy này đều bằng nhau. Giới hạn của dãy này là $$-\frac{1}{6}$$, vì $$x_{k+1} + \frac{1}{6} = \frac{1}{7}\left(x_k + \frac{1}{6}\right)$$.

Do $$f''$$ liên tục, các giá trị của $$f''$$ tại mọi điểm của dãy này đều bằng $$f''\left(-\frac{1}{6}\right)$$, điều này có nghĩa là $$f''(x)$$ là một hằng số.

Khi đó $$f$$ là một đa thức bậc không quá hai, $$f(x) = ax^2 + bx + c$$. Thay biểu thức này vào phương trình ban đầu, ta được một hệ phương trình, từ đó tìm được $$a = 36c$$, $$b = 12c$$, và do đó

$$
f(x) = c(6x + 1)^2.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Mike Daas, Đại học Leiden.*

**Gợi ý:** Phân tích $$B^3 - ABC$$ thành nhân tử.

**Lời giải.** Nhận xét rằng $$B^3 = A^2B$$, từ đó suy ra

$$
\begin{gathered}
A^2B - ABC = 2I \\
\implies A(AB - BC) = 2I.
\end{gathered}
$$

Tương tự, dùng $$B^3 = BC^2$$, ta tìm được

$$
\begin{gathered}
BC^2 - ABC = 2I \\
\implies (BC - AB)C = 2I.
\end{gathered}
$$

Suy ra $$A$$ là nghịch đảo trái của $$(AB - BC)/2$$, còn $$-C$$ là nghịch đảo phải. Do đó $$A = -C$$, và như vậy phải có $$ABA = 2I - B^3$$. Suy ra $$ABA$$ phải giao hoán với $$B$$, và do đó $$(AB)^2 = (BA)^2$$. Bây giờ ta tính

$$
\begin{gathered}
(AB - BA)(AB + BA) \\
= (AB)^2 + AB^2A - BA^2B - (BA)^2 \\
= (AB)^2 + A^4 - B^4 - (AB)^2 = 0.
\end{gathered}
$$

Tuy nhiên, trước đó ta đã nhận xét rằng ma trận $$AB - BC = AB + BA$$ phải khả nghịch. Vì vậy, phải có $$AB = BA$$. Ta kết luận rằng $$ABA = A^2B = B^3$$, và do đó dễ dàng suy ra $$B^3 = I$$. Cuối cùng, $$A^6 = B^6 = (B^3)^2 = I^2 = I$$, hoàn tất chứng minh.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Giorgi Arabidze, Đại học Tự do Tbilisi, Gruzia.*

**Gợi ý:** Các đa thức $$(x+iy)^n$$ và $$(x-iy)^m$$ là các nghiệm phức tầm thường. Giả sử $$P(x, y) = (x + iy)^n(x - iy)^m Q(x, y)$$, trong đó $$Q(x, y)$$ không chia hết cho $$x + iy$$ cũng như cho $$x - iy$$, và xét $$Q(x, y)$$.

**Lời giải.** Trước hết ta tìm tất cả các đa thức $$P(x, y)$$ với hệ số phức thỏa mãn điều kiện của đề bài. Đa thức đồng nhất bằng không rõ ràng thỏa mãn điều kiện. Xét các đa thức khác.

Cho $$i^2 = -1$$ và $$P(x, y) = (x + iy)^n(x - iy)^m Q(x, y)$$, trong đó $$n$$ và $$m$$ là các số nguyên không âm và $$Q(x, y)$$ là một đa thức với hệ số phức không chia hết cho $$x + iy$$ cũng như cho $$x - iy$$. Theo đề bài ta có $$Q(x, y)Q(z, t) = Q(xz - yt, xt + yz)$$. Chú ý rằng $$z = t = 0$$ cho $$Q(x, y)Q(0, 0) = Q(0, 0)$$. Nếu $$Q(0, 0) \neq 0$$ thì $$Q(x, y) = 1$$ với mọi $$x$$ và $$y$$. Vậy $$P(x, y) = (x + iy)^n(x - iy)^m$$. Bây giờ xét trường hợp $$Q(0, 0) = 0$$.

Cho $$x = iy$$ và $$z = -it$$. Ta có $$Q(iy, y)Q(-it, t) = Q(0, 0) = 0$$ với mọi $$y$$ và $$t$$. Vì $$Q(x, y)$$ không chia hết cho $$x - iy$$ nên $$Q(iy, y)$$ không đồng nhất bằng không, và vì $$Q(x, y)$$ không chia hết cho $$x + iy$$ nên $$Q(-it, t)$$ không đồng nhất bằng không. Vậy tồn tại $$y$$ và $$t$$ sao cho $$Q(iy, y) \neq 0$$ và $$Q(-it, t) \neq 0$$, điều này là không thể vì $$Q(iy, y)Q(-it, t) = 0$$ với mọi $$y$$ và $$t$$.

Cuối cùng, các đa thức $$P(x, y)$$ với hệ số phức thỏa mãn điều kiện của đề bài là $$P(x, y) = 0$$ và $$P(x, y) = (x + iy)^n(x - iy)^m$$. Rõ ràng nếu $$n \neq m$$ thì $$P(x, y) = (x + iy)^n(x - iy)^m$$ không thể là đa thức với hệ số thực. Vậy ta cần $$n = m$$, và trong trường hợp này $$P(x, y) = (x + iy)^n(x - iy)^n = (x^2 + y^2)^n$$.

Vậy đáp số của bài toán là $$P(x, y) = 0$$ và $$P(x, y) = (x^2 + y^2)^n$$, trong đó $$n$$ là một số nguyên không âm bất kỳ.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Tigran Hakobyan, Đại học Tổng hợp Yerevan, Armenia.*

**Gợi ý:** Xét $$\displaystyle\prod_{i=0}^{p-1}(i^k + i)$$.

**Lời giải.** Trước hết nhận xét rằng $$p = 2$$ không thỏa mãn điều kiện, nên $$p$$ phải là một số nguyên tố lẻ.

**Bổ đề.** Nếu $$p > 2$$ là một số nguyên tố và $$\mathbb{F}_p$$ là trường gồm $$p$$ phần tử, thì với mọi số nguyên $$1 \leqslant n < p$$ ta có đẳng thức sau trong trường $$\mathbb{F}_p$$

$$
\prod_{\alpha \in \mathbb{F}_p^*}(1 + \alpha^n) =
\begin{cases}
0, \ \text{nếu} \\ \ \dfrac{p-1}{\gcd(p-1,\, n)} \ \text{chẵn} \\[6pt]
2^n, \ \text{trong trường hợp còn lại}
\end{cases}
$$

*Chứng minh.* Ta có thể giả sử $$n \mid p - 1$$ vì dễ chứng minh rằng tập các lũy thừa bậc $$n$$ của các phần tử của $$\mathbb{F}_p^*$$ trùng với tập các lũy thừa bậc $$\gcd(p-1, n)$$ của chính các phần tử đó. Giả sử $$t_1, t_2, \ldots, t_n$$ là các nghiệm của đa thức $$t^n + 1 \in \mathbb{F}_p[x]$$ trong một mở rộng nào đó của trường $$\mathbb{F}_p$$. Suy ra

$$
\begin{gathered}
\prod_{\alpha \in \mathbb{F}_p^*}(1 + \alpha^n) = \prod_{\alpha \in \mathbb{F}_p^*} \prod_{i=1}^{n}(\alpha - t_i) \\
= \prod_{i=1}^{n} \prod_{\alpha \in \mathbb{F}_p^*}(\alpha - t_i) = \prod_{i=1}^{n} \prod_{\alpha \in \mathbb{F}_p^*}(t_i - \alpha) \\
= \prod_{i=1}^{n} \Phi(t_i),
\end{gathered}
$$

trong đó ta định nghĩa $$\Phi(t) = \displaystyle\prod_{\alpha \in \mathbb{F}_p^*}(t - \alpha) = t^{p-1} - 1$$. Do đó

$$
\begin{gathered}
\prod_{\alpha \in \mathbb{F}_p^*}(1 + \alpha^n) = \prod_{i=1}^{n}(t_i^{p-1} - 1) \\
= \prod_{i=1}^{n}\left((t_i^n)^{\frac{p-1}{n}} - 1\right) = \prod_{i=1}^{n}\left((-1)^{\frac{p-1}{n}} - 1\right) \\
=
\begin{cases}
0, \ \text{nếu } \dfrac{p-1}{n} \ \text{chẵn} \\[6pt]
2^n, \ \text{trong trường hợp còn lại}
\end{cases}
\end{gathered}
$$

Bây giờ quay lại bài toán của ta. Giả sử các số $$i^k + i$$, $$0 \leqslant i \leqslant p - 1$$ lập thành một hệ thặng dư đầy đủ theo môđun $$p$$. Suy ra

$$
\prod_{\alpha \in \mathbb{F}_p^*}(\alpha^k + \alpha) = \prod_{\alpha \in \mathbb{F}_p^*} \alpha
$$

nên $$\displaystyle\prod_{\alpha \in \mathbb{F}_p^*}(\alpha^{k-1} + 1) = 1$$ trong $$\mathbb{F}_p$$. Theo Bổ đề, điều này có nghĩa là $$2^{k-1} = 1$$ trong $$\mathbb{F}_p$$, hay tương đương, $$2^{k-1} \equiv 1 \pmod{p}$$. Do đó $$a_2 = 2^k + 2 \equiv 4 \pmod{p}$$, nên số dư của $$a_2$$ khi chia cho $$p$$ là $$4$$ khi $$p > 3$$, hoặc là $$1$$ khi $$p = 3$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Ivan Mitrofanov, Trường Sư phạm Cao cấp Paris.*

**Gợi ý:** Với mỗi hoán vị $$z$$ của $$M$$, chọn một hoán vị được thích $$x$$ sao cho $$\displaystyle\sum_{m \in M} x^{-1}(m) z^{-1}(m)$$ lớn nhất.

**Lời giải.** Gọi $$S$$ là tập tất cả $$n!$$ hoán vị của $$M$$, và gọi $$P$$ là tập các hoán vị được thích. Với mỗi hoán vị $$x \in S$$ và $$m \in M$$, ký hiệu $$x^{-1}(m)$$ là số duy nhất $$i \in \{1, 2, \ldots, n\}$$ sao cho $$x_i = m$$.

Với mỗi $$x \in P$$, định nghĩa

$$
\begin{gathered}
A(x) = \biggl\{ z \in S \,:\, \forall y \in P \\
\sum_{m \in M} x^{-1}(m) z^{-1}(m) \\
\geqslant \sum_{m \in M} y^{-1}(m) z^{-1}(m) \biggr\}.
\end{gathered}
$$

Với mỗi hoán vị $$z \in S$$, ta có thể chọn một hoán vị $$x \in P$$ sao cho $$\displaystyle\sum_{m \in M} x^{-1}(m) z^{-1}(m)$$ lớn nhất, và khi đó ta có $$z \in A(x)$$; do đó, mọi $$z \in S$$ đều thuộc ít nhất một tập $$A(x)$$.

Vậy, chỉ cần chứng minh rằng $$\lvert A(x) \rvert \leqslant \dfrac{n!}{k!}$$ với mọi hoán vị được thích $$x$$. Cố định $$x \in P$$, và xét một $$z \in A(x)$$ tùy ý. Gọi các chỉ số $$i_1 < \ldots < i_k$$ như trong đề bài, và đặt $$m_j = x_{i_j}$$ với $$j = 1, 2, \ldots, k$$.

Với $$s = 1, 2, \ldots, k - 1$$, xét hoán vị $$y$$ thu được từ $$x$$ bằng cách đổi chỗ $$m_s$$ và $$m_{s+1}$$. Vì $$y \in P$$, định nghĩa của $$A(x)$$ cho

$$
\begin{gathered}
i_s z^{-1}(m_s) + i_{s+1} z^{-1}(m_{s+1}) \\
\geqslant i_{s+1} z^{-1}(m_s) + i_s z^{-1}(m_{s+1}),
\end{gathered}
$$

$$
z^{-1}(m_{s+1}) \geqslant z^{-1}(m_s).
$$

Do đó, các phần tử $$m_1, m_2, \ldots, m_k$$ xuất hiện trong $$z$$ theo thứ tự này. Có đúng $$n!/k!$$ hoán vị có tính chất này, nên $$\lvert A(x) \rvert \leqslant \dfrac{n!}{k!}$$.
</details>

<p class="mp-credit">Nguồn: IMC 2023, First Day, August 2, 2023, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
