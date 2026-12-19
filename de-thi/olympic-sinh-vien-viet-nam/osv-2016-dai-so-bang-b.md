---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2016, Đại số Bảng B"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2016-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2016, Đại số Bảng B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 24, Trường Đại học Quy Nhơn, Quy Nhơn, 11–17/4/2016 &middot; Đề thi chính thức &middot; Đại số, Bảng B &middot; 2 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Trong kỷ yếu OSV 2016, phần đề thi chính thức môn Đại số Bảng B gồm 2 bài (Bài 2.5–2.6). Dưới đây là đề bài và hướng dẫn giải của cả 2 bài theo kỷ yếu.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Ký hiệu $$D$$ là phép đạo hàm trên tập các đa thức hệ số thực $$\mathbb{R}[x]$$ và $$T$$ là ánh xạ từ $$\mathbb{R}[x]$$ vào chính nó, cho bởi $$T\bigl(p(x)\bigr) = xp(x)$$.

(i) Chứng minh rằng ánh xạ $$D$$ không là đơn ánh và ánh xạ $$T$$ không là toàn ánh.

(ii) Chứng minh rằng ánh xạ $$D \circ T - T \circ D : \mathbb{R}[x] \to \mathbb{R}[x]$$ là song ánh.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Ký hiệu $$V$$ là không gian véc tơ các đa thức có bậc nhỏ hơn hoặc bằng $$n$$ với hệ số thực. Xét ánh xạ tuyến tính

$$
\Phi : V \to V, \qquad \text{cho bởi} \qquad \Phi\bigl(p(x)\bigr) = p(x + 1) - p(x).
$$

(i) Tìm ma trận biểu diễn của $$\Phi$$ theo cơ sở $$\{1, x, x^2, \ldots, x^n\}$$ của $$V$$.

(ii) Chứng minh rằng $$\Phi^{n+1} = 0$$.

(iii) Tìm một cơ sở để theo đó ma trận của $$\Phi$$ có dạng dưới đây:

$$
\begin{pmatrix}
0 & 1 & 0 & \cdots & 0 \\
0 & 0 & 1 & \cdots & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
0 & 0 & 0 & \cdots & 1 \\
0 & 0 & 0 & \cdots & 0
\end{pmatrix}.
$$

(iv) Xác định tất cả các đa thức $$p$$ thỏa mãn: $$p(a + 1) + p(a - 1) = 2p(a)$$ với mọi số nguyên $$a$$.
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Hướng dẫn giải Bài 1</summary>

**(i)** Dễ thấy ánh xạ $$D$$ biến mọi đa thức hằng thành $$0$$ (chẳng hạn $$D(1) = D(2) = 0$$), nên $$D$$ không là đơn ánh.

Ánh xạ $$T$$ biến mỗi đa thức bất kỳ thành đa thức có nghiệm tại $$x = 0$$ (vì $$T(p)(0) = 0$$), do đó không tồn tại $$p \in \mathbb{R}[x]$$ sao cho $$T(p) = 1$$. Vậy $$T$$ không là toàn ánh.

**(ii)** Với mọi đa thức $$p(x) \in \mathbb{R}[x]$$, ta có

$$
(D \circ T - T \circ D)\bigl(p(x)\bigr) = D\bigl(xp(x)\bigr) - xD\bigl(p(x)\bigr) = p(x) + xp'(x) - xp'(x) = p(x).
$$

Như vậy $$D \circ T - T \circ D = \operatorname{Id}_{\mathbb{R}[x]}$$ là ánh xạ đồng nhất, nên là song ánh.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 2</summary>

**(i)** Với mỗi $$k \in \{0, 1, \ldots, n\}$$, ta có

$$
\Phi(x^k) = (x + 1)^k - x^k = \sum_{j=0}^{k-1} C_k^j x^j.
$$

Do đó ma trận biểu diễn của $$\Phi$$ theo cơ sở $$\{1, x, x^2, \ldots, x^n\}$$ là

$$
\begin{bmatrix}
0 & 1 & 1 & \cdots & C_n^0 \\
0 & 0 & 2 & \cdots & C_n^1 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
0 & 0 & 0 & \cdots & C_n^{n-1} \\
0 & 0 & 0 & \cdots & 0
\end{bmatrix}.
$$

**(ii)** Có thể suy ra trực tiếp từ ý (i) (ma trận nhận được là ma trận tam giác trên chặt cấp $$n + 1$$, nên lũy thừa bậc $$n + 1$$ của nó bằng $$0$$). Cũng có thể sử dụng nhận xét: ánh xạ $$\Phi$$ làm giảm bậc của mỗi đa thức khác hằng đi đúng 1 đơn vị và biến đa thức hằng thành $$0$$, từ đó $$\Phi^{n+1} = 0$$.

**(iii)** Nhận xét rằng toán tử $$\Phi$$ làm giảm bậc của mỗi đa thức khác hằng đi 1 đơn vị. Chọn một đa thức tùy ý $$p(x)$$ bậc $$n$$ (chẳng hạn $$p(x) = x^n$$) và đặt

$$
e_{n+1} = p(x), \quad e_n = \Phi(p), \quad e_{n-1} = \Phi^2(p), \quad \ldots, \quad e_1 = \Phi^n(p).
$$

Vì $$\deg e_k = k - 1$$ với mọi $$k = 1, 2, \ldots, n + 1$$ nên $$\{e_1, e_2, \ldots, e_{n+1}\}$$ là một cơ sở của $$V$$. Hơn nữa,

$$
\Phi(e_1) = \Phi^{n+1}(p) = 0, \qquad \Phi(e_k) = e_{k-1} \quad (\forall k = 2, \ldots, n + 1).
$$

Do đó ma trận của $$\Phi$$ trong cơ sở $$\{e_1, e_2, \ldots, e_{n+1}\}$$ có đúng dạng đã cho.

**(iv)** Do $$p$$ là một đa thức, điều kiện $$p(a + 1) + p(a - 1) = 2p(a)$$ đúng với mọi $$a$$ nguyên tương đương với đẳng thức đa thức $$p(x + 1) + p(x - 1) = 2p(x)$$, hay

$$
\bigl(p(x + 1) - p(x)\bigr) - \bigl(p(x) - p(x - 1)\bigr) = 0 \iff \Phi^2\bigl(p(x - 1)\bigr) = 0.
$$

Điều này tương đương với $$p(x) \in \ker \Phi^2$$ (do thay $$x$$ bởi $$x + 1$$). Sử dụng cơ sở đã cho ở câu (iii), ma trận của $$\Phi^2$$ có hạng bằng $$n - 1$$ nên $$\dim \ker \Phi^2 = (n + 1) - (n - 1) = 2$$, và $$\ker \Phi^2$$ chính là không gian sinh bởi hai vectơ đầu tiên $$\{e_1, e_2\}$$, tức là các đa thức có bậc $$\leqslant 1$$ (có dạng $$p(x) = \alpha x + \beta$$ với $$\alpha, \beta \in \mathbb{R}$$).

*Cách khác (giải tích):* Bởi vì $$p$$ là đa thức, điều kiện $$p(a) = \dfrac{1}{2}\bigl(p(a + 1) + p(a - 1)\bigr)$$ đúng với mọi $$a \in \mathbb{Z}$$ tương đương với $$p(\alpha) = \dfrac{1}{2}\bigl(p(\alpha + \beta) + p(\alpha - \beta)\bigr)$$ với mọi $$\alpha, \beta \in \mathbb{R}$$. Như vậy $$p$$ vừa lồi vừa lõm trên $$\mathbb{R}$$, nên đồ thị của $$p$$ là một đường thẳng, tức là $$p$$ là đa thức có bậc $$\leqslant 1$$.

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 24, Trường Đại học Quy Nhơn, Quy Nhơn, 11–17/4/2016, phần Đề thi chính thức và Hướng dẫn giải, Đại số Bảng B (Bài 2.5–2.6). Một vài lỗi in trong hướng dẫn giải của kỷ yếu đã được sửa lại (thứ tự cơ sở ở Bài 2(iii) và hạng của $$\Phi^2$$ ở Bài 2(iv)).</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
