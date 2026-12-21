---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2015, Giải tích Bảng B"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2015-giai-tich-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2015, Giải tích Bảng B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên toàn quốc lần thứ 23, Trường Đại học Kinh tế – Đại học Huế, 13–19/4/2015 &middot; Đề thi chính thức &middot; Giải tích, Bảng B &middot; 5 bài (180 phút)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Đề thi Giải tích Bảng B kỳ thi lần thứ 23 gồm 5 bài (thời gian làm bài 180 phút). Nguồn: [Kỷ yếu OTSV 2015 (Hội Toán học Việt Nam)](https://www.vms.org.vn/storage/attachments/OTSV2015_Ky_yeu.pdf).

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho dãy số $$(a_n)$$ được xác định bởi công thức truy hồi:
$$2 a_{n+1} - 2 a_n + a_n^2 = 0, \qquad n = 0, 1, 2, \dots$$
1. Chứng minh rằng $$(a_n)$$ là một dãy đơn điệu.
2. Biết $$a_0 = 1$$, hãy tìm $$\lim_{n \to \infty} a_n$$.
3. Tìm điều kiện của $$a_0$$ để dãy $$(a_n)$$ có giới hạn hữu hạn. Trong trường hợp này, hãy tìm $$\lim_{n \to \infty} n a_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Với mỗi số thực $$\alpha \neq \pm 1$$, tìm tất cả các hàm $$f : \mathbb{R} \to \mathbb{R}$$ liên tục tại $$0$$ sao cho
$$f(\alpha x) = f(x) + x^2 \qquad \forall x \in \mathbb{R}.$$
Có tồn tại hàm $$f$$ thỏa mãn các điều kiện nói trên không nếu $$\alpha = \pm 1$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$f : [0, 1] \to \mathbb{R}$$ là một hàm khả vi liên tục. Chứng minh rằng tồn tại các số $$x_1, x_2, x_3 \in (0, 1)$$ sao cho
$$\frac{f'(x_1)}{4 x_1} + \frac{f'(x_2)}{6 x_2^2} = f'(x_3).$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$f : [0, 1] \to (-\infty, 1]$$ là một hàm liên tục, thỏa mãn điều kiện $$\int_0^1 f(x)\,dx = 0$$. Chứng minh rằng
$$\int_0^1 (f(x))^3\,dx \leq \frac{1}{4}.$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$f : [0, +\infty) \to (0, +\infty)$$ là một hàm liên tục. Đặt
$$g(x) = \sqrt[3]{f(x)} \int_0^x \frac{1}{f(t)}\,dt \qquad \forall x \geq 0.$$
Chứng minh rằng hàm $$g$$ không thể bị chặn trên $$[0, +\infty)$$.
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Hướng dẫn giải Bài 1</summary>

Trùng với Bài 1 Giải tích Bảng A:
1. $$a_{n+1} - a_n = -\frac{a_n^2}{2} \leq 0$$ nên $$(a_n)$$ không tăng.
2. Khi $$a_0 = 1$$, $$0 < a_n \leq 1$$ và $$\lim_{n \to \infty} a_n = 0$$.
3. Dãy có giới hạn hữu hạn khi và chỉ khi $$0 \leq a_0 \leq 2$$ (giới hạn là $$0$$). Nếu $$a_0 \in \{0, 2\}$$ thì $$\lim n a_n = 0$$; nếu $$0 < a_0 < 2$$ thì $$\frac{1}{a_{n+1}} - \frac{1}{a_n} = \frac{1}{2 - a_n} \to \frac{1}{2}$$, theo Stolz–Cesàro suy ra $$\lim_{n \to \infty} n a_n = 2$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 2</summary>

Đặt $$g(x) = f(x) - \frac{x^2}{\alpha^2 - 1}$$, ta được $$g(\alpha x) = g(x)$$ và $$g$$ liên tục tại $$0$$.
- Nếu $$\lvert \alpha \rvert < 1$$: $$g(x) = g(\alpha^n x) \to g(0)$$.
- Nếu $$\lvert \alpha \rvert > 1$$: $$g(x) = g(\alpha^{-n} x) \to g(0)$$.
Vậy mọi nghiệm có dạng **$$f(x) = c + \frac{x^2}{\alpha^2 - 1}$$** ($$c \in \mathbb{R}$$). Khi $$\alpha = \pm 1$$ không tồn tại hàm thỏa mãn (với $$\alpha = 1$$ suy ra $$x^2 = 0$$; với $$\alpha = -1$$ thay $$x \mapsto -x$$ rồi cộng lại cho $$2x^2 = 0$$).

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 3</summary>

Áp dụng định lý Lagrange cho $$f$$ trên $$[0, 1]$$ tìm được $$x_3 \in (0, 1)$$ sao cho $$f(1) - f(0) = f'(x_3)$$. Áp dụng định lý giá trị trung bình Cauchy trên $$[0, 1]$$ cho cặp $$(f(x), x^2)$$ và $$(f(x), x^3)$$ lần lượt tìm được $$x_1, x_2 \in (0, 1)$$ sao cho $$f(1) - f(0) = \frac{f'(x_1)}{2 x_1} = \frac{f'(x_2)}{3 x_2^2}$$. Lấy trung bình cộng hai biểu thức này thu được $$\frac{f'(x_1)}{4 x_1} + \frac{f'(x_2)}{6 x_2^2} = f'(x_3)$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 4</summary>

Với mọi $$y \leq 1$$, ta có bất đẳng thức đại số
$$y^3 - \frac{3}{4} y - \frac{1}{4} = (y - 1)\left(y + \frac{1}{2}\right)^2 \leq 0 \implies y^3 \leq \frac{3}{4} y + \frac{1}{4}.$$
Thay $$y = f(x) \leq 1$$ rồi lấy tích phân trên $$[0, 1]$$ (kết hợp giả thiết $$\int_0^1 f(x)\,dx = 0$$) thu được
$$\int_0^1 (f(x))^3\,dx \leq \frac{3}{4} \int_0^1 f(x)\,dx + \int_0^1 \frac{1}{4}\,dx = \frac{1}{4}.$$

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 5</summary>

Giả sử phản chứng rằng tồn tại hằng số $$M > 0$$ sao cho $$(g(x))^3 < M$$ với mọi $$x \geq 0$$. Đặt $$F(x) = \int_0^x \frac{1}{f(t)}\,dt$$; vì $$f > 0$$ liên tục nên $$F(x) > 0$$ với mọi $$x > 0$$ và $$F'(x) = \frac{1}{f(x)}$$. Khi đó
$$(g(x))^3 = \frac{(F(x))^3}{F'(x)} < M \implies \frac{F'(x)}{(F(x))^3} > \frac{1}{M} \qquad \forall x > 0.$$
Lấy tích phân hai vế trên $$[1, t]$$ với $$t > 1$$:
$$\frac{t - 1}{M} < \int_1^t \frac{F'(x)}{(F(x))^3}\,dx = \frac{1}{2(F(1))^2} - \frac{1}{2(F(t))^2} < \frac{1}{2(F(1))^2}.$$
Cho $$t \to +\infty$$, vế trái tiến ra $$+\infty$$ trong khi vế phải là hằng số hữu hạn, mâu thuẫn! Vậy $$g$$ không bị chặn trên $$[0, +\infty)$$.

</details>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
</style>
