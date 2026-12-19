---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2019, Giải tích Bảng A"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2019-giai-tich-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2019, Giải tích Bảng A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 27, Khánh Hòa, năm 2019 &middot; Đề thi chính thức &middot; Giải tích, Bảng A &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Giải tích Bảng A gồm 5 bài. Dưới đây là đề bài và hướng dẫn giải của cả 5 bài theo kỷ yếu.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$(x_n)_{n=1}^{\infty}$$ là dãy số được xác định bởi các điều kiện

$$
x_1 = 2019, \qquad x_{n+1} = \ln(1 + x_n) - \frac{2x_n}{2 + x_n} \qquad \forall n \geqslant 1.
$$

1. Chứng minh rằng $$(x_n)_{n=1}^{\infty}$$ là một dãy số không âm.

2. Chứng minh rằng tồn tại số thực $$c \in (0, 1)$$ sao cho

$$
\lvert x_{n+1} - x_n \rvert \leqslant c \lvert x_n - x_{n-1} \rvert \qquad \forall n \geqslant 2.
$$

3. Chứng minh rằng dãy $$(x_n)_{n=1}^{\infty}$$ có giới hạn hữu hạn. Tìm giới hạn đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Gọi $$\mathcal{D}$$ là tập hợp tất cả các hàm số $$f : \mathbb{R} \to [0, +\infty)$$ sao cho

$$
\lvert f(x) - f(y) \rvert \leqslant \lvert x - y \rvert \quad \text{với mọi } x, y \in \mathbb{R}.
$$

Với $$x_0$$, $$y_0$$ là hai số thực đã được cho trước, hãy tìm

$$
\max_{f \in \mathcal{D}} \lvert f(x_0) - f(y_0) \rvert.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Một doanh nghiệp sản xuất ô-tô có hàm sản xuất là hàm Cobb-Douglas:

$$
Q = K^{\frac{2}{3}} L^{\frac{1}{3}};
$$

trong đó, $$K$$ và $$L$$ lần lượt ký hiệu số đơn vị vốn tư bản và số đơn vị lao động mà doanh nghiệp thuê được, còn $$Q$$ ký hiệu số ô-tô sản xuất ra được.

Giả sử giá thuê một đơn vị vốn tư bản là $$w_k$$, giá thuê một đơn vị lao động là $$w_l$$ và, ngoài chi phí thuê lao động và vốn tư bản, doanh nghiệp còn phải chịu một chi phí cố định là $$C_0$$. Khi đó, hàm số

$$
C = w_k K + w_l L + C_0
$$

mô tả tổng chi phí mà doanh nghiệp phải bỏ ra, thường được gọi là hàm chi phí sản xuất.

Năm 2019 doanh nghiệp dự định sản xuất 2000 chiếc ô-tô. Nếu bạn là chủ doanh nghiệp, để chi phí sản xuất là thấp nhất, bạn sẽ thuê bao nhiêu đơn vị vốn tư bản và bao nhiêu đơn vị lao động trong năm 2019 biết rằng $$C_0 = 100$$, $$w_l = 4$$ và $$w_k = 8$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$f$$ là một hàm số khả vi liên tục trên $$[0, 1]$$ và có $$f(1) = 0$$.

1. Chứng minh rằng

$$
\int_0^1 \lvert f(x) \rvert\, dx \leqslant \int_0^1 x \lvert f'(x) \rvert\, dx.
$$

2. Tìm ví dụ về một hàm số $$f$$ khả vi liên tục trên $$[0, 1]$$, với $$f(1) = 0$$, sao cho

$$
\int_0^1 \lvert f(x) \rvert\, dx < \int_0^1 x \lvert f'(x) \rvert\, dx.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$f : [0, +\infty) \to [0, +\infty)$$ là một hàm số liên tục và đơn điệu không tăng.

1. Giả sử tồn tại giới hạn:

$$
\lim_{x \to +\infty} \left( f(x) + \int_0^x f(t)\, dt \right) < +\infty.
$$

Chứng minh rằng

$$
\lim_{x \to +\infty} x f(x) = 0.
$$

2. Tìm ví dụ về một hàm số $$f : [0, +\infty) \to [0, +\infty)$$ liên tục, đơn điệu không tăng, sao cho

$$
\lim_{x \to +\infty} \left( f(x) + \int_0^x f(t)\, dt \right) = +\infty \quad \text{và} \quad \lim_{x \to +\infty} x f(x) = 0.
$$
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Bài 1</summary>

**1.** Đặt

$$
f(x) = \ln(1 + x) - \frac{2x}{2 + x},
$$

ta có

$$
f'(x) = \frac{x^2}{(1 + x)(2 + x)^2} \geqslant 0 \qquad \forall x \geqslant 0.
$$

Vậy $$f$$ đơn điệu không giảm trên $$[0, +\infty)$$. Do đó $$f(x) \geqslant f(0) = 0$$ với mọi $$x \geqslant 0$$. Mà $$x_1 \geqslant 0$$ nên (bằng quy nạp) $$x_{n+1} = f(x_n)$$ xác định và không âm với mọi $$n \geqslant 1$$.

**2.** Ta có $$(1 + x) \cdot (2 + x)^2 > x \cdot 4x = 4x^2$$ nên

$$
f'(x) = \frac{x^2}{(1 + x)(2 + x)^2} < \frac{1}{4} \qquad \forall x \geqslant 0.
$$

Vì thế, áp dụng định lý số gia giới nội (định lý giá trị trung bình) của Lagrange, ta có

$$
\lvert f(b) - f(a) \rvert = \lvert f'(c) \rvert \cdot \lvert b - a \rvert \leqslant \frac{1}{4} \lvert b - a \rvert \tag{1}
$$

với mọi $$a, b \in [0, +\infty)$$ ($$c$$ ở giữa và phụ thuộc vào $$a$$ và $$b$$).

Từ (1), suy ra

$$
\lvert x_{n+1} - x_n \rvert = \lvert f(x_n) - f(x_{n-1}) \rvert \leqslant \frac{1}{4} \lvert x_n - x_{n-1} \rvert \qquad \forall n \geqslant 2.
$$

Vậy $$c = \dfrac{1}{4}$$ thỏa mãn yêu cầu.

**3. Cách 1.** Ta sẽ chứng minh bằng quy nạp theo $$n \geqslant 1$$ rằng

$$
\lvert x_n \rvert \leqslant \frac{2019}{4^{n-1}}. \tag{2}
$$

Hiển nhiên, (2) đúng khi $$n = 1$$.

Giả sử $$n \geqslant 2$$ và (2) đã đúng đến $$n - 1$$. Khi đó, theo (1) và giả thiết quy nạp,

$$
\lvert x_n - 0 \rvert = \lvert f(x_{n-1}) - f(0) \rvert \leqslant \frac{1}{4} \lvert x_{n-1} - 0 \rvert \leqslant \frac{2019}{4^{n-1}};
$$

vậy (2) đúng với mọi $$n \geqslant 1$$.

Từ (2), ta có $$\lim_{n \to +\infty} x_n = 0$$.

**3. Cách 2.** Từ ý 2., ta thấy

$$
\lvert x_{n+1} - x_n \rvert \leqslant \frac{1}{4} \lvert x_n - x_{n-1} \rvert \leqslant \cdots \leqslant \frac{1}{4^{n-1}} \lvert x_2 - x_1 \rvert.
$$

Vì thế, với mọi $$n, p \in \mathbb{N}^{*}$$ ta có:

$$
\begin{aligned}
\lvert x_{n+p} - x_n \rvert
&\leqslant \sum_{k=1}^{p} \lvert x_{n+k} - x_{n+k-1} \rvert \leqslant \sum_{k=1}^{p} \frac{1}{4^{n+k-2}} \lvert x_2 - x_1 \rvert \\
&= \frac{1}{4^{n-1}} \lvert x_2 - x_1 \rvert \cdot \sum_{k=1}^{p} \frac{1}{4^{k-1}}
\leqslant \frac{1}{4^{n-1}} \lvert x_2 - x_1 \rvert \cdot \frac{1}{1 - \frac{1}{4}} \to 0 \quad \text{khi } n \to +\infty.
\end{aligned}
$$

Vậy $$(x_n)$$ là một dãy Cauchy nên nó hội tụ.

Đặt $$\alpha = \lim_{n \to +\infty} x_n \geqslant 0$$. Chuyển công thức truy hồi qua giới hạn ta được

$$
\alpha = \ln(1 + \alpha) - \frac{2\alpha}{2 + \alpha} \Leftrightarrow g(\alpha) = 0, \tag{3}
$$

trong đó $$g(x) = x - \ln(1 + x) + \dfrac{2x}{2 + x} = x - f(x)$$ với mọi $$x \geqslant 0$$. Dễ thấy $$\alpha = 0$$ thỏa (3). Mặt khác,

$$
g'(x) = 1 - f'(x) = 1 - \frac{x^2}{(1 + x)(2 + x)^2} > 0 \qquad \forall x \geqslant 0.
$$

Từ đó $$g$$ tăng ngặt trên $$[0, +\infty)$$. Vậy $$\alpha = 0$$ là nghiệm (không âm) duy nhất của (3); suy ra $$\lim_{n \to +\infty} x_n = 0$$.

</details>

<details markdown="1">
<summary>Bài 2</summary>

Theo định nghĩa của $$\mathcal{D}$$, ta có $$\lvert f(x_0) - f(y_0) \rvert \leqslant \lvert x_0 - y_0 \rvert$$ với mọi $$f \in \mathcal{D}$$.

Suy ra

$$
\sup_{f \in \mathcal{D}} \lvert f(x_0) - f(y_0) \rvert \leqslant \lvert x_0 - y_0 \rvert. \tag{1}
$$

**Cách 1.** Đặt $$g(x) = \lvert x - x_0 \rvert \geqslant 0$$ với mọi $$x \in \mathbb{R}$$.

Theo bất đẳng thức tam giác, ta có

$$
\lvert g(x) - g(y) \rvert = \bigl\lvert \lvert x - x_0 \rvert - \lvert y - x_0 \rvert \bigr\rvert \leqslant \lvert (x - x_0) - (y - x_0) \rvert = \lvert x - y \rvert
$$

với mọi $$x, y \in \mathbb{R}$$. Do đó $$g \in \mathcal{D}$$.

Suy ra $$\sup_{f \in \mathcal{D}} \lvert f(x_0) - f(y_0) \rvert \geqslant \lvert g(x_0) - g(y_0) \rvert = \lvert x_0 - y_0 \rvert$$. Kết hợp với (1) ta có

$$
\max_{f \in \mathcal{D}} \lvert f(x_0) - f(y_0) \rvert = \lvert x_0 - y_0 \rvert.
$$

**Cách 2.** Đặt $$g(x) = \max\{x - y_0, 0\} \geqslant 0$$ với mọi $$x \in \mathbb{R}$$.

Xét tùy ý $$x, y \in \mathbb{R}$$. Ta sẽ chứng minh rằng

$$
\lvert g(x) - g(y) \rvert \leqslant \lvert x - y \rvert. \tag{2}
$$

Thật vậy, nếu $$x$$ và $$y$$ cùng lớn hơn $$y_0$$ thì (2) trở thành đẳng thức. Nếu $$x$$ và $$y$$ cùng bé hơn $$y_0$$ thì vế trái bằng 0 nên (2) hiển nhiên đúng.

Trong trường hợp còn lại, không mất tính tổng quát, xem $$x \leqslant y_0 \leqslant y$$. Khi đó $$\lvert g(x) - g(y) \rvert = \lvert 0 - (y - y_0) \rvert = \lvert y_0 - y \rvert \leqslant \lvert x - y \rvert$$ nên (2) luôn đúng. Do đó $$g \in \mathcal{D}$$.

Tương tự, nếu đặt $$h(x) = \max\{x - x_0, 0\}$$ với mọi $$x \in \mathbb{R}$$, ta cũng có $$h \in \mathcal{D}$$.

Suy ra

$$
\begin{aligned}
\sup_{f \in \mathcal{D}} \lvert f(x_0) - f(y_0) \rvert
&\geqslant \max\bigl\{ \lvert g(x_0) - g(y_0) \rvert,\, \lvert h(y_0) - h(x_0) \rvert \bigr\} = \max\bigl\{ g(x_0),\, h(y_0) \bigr\} \\
&\geqslant \max\{ x_0 - y_0,\, y_0 - x_0 \} = \lvert x_0 - y_0 \rvert.
\end{aligned}
$$

Kết hợp với (1) ta có

$$
\max_{f \in \mathcal{D}} \lvert f(x_0) - f(y_0) \rvert = \lvert x_0 - y_0 \rvert.
$$

</details>

<details markdown="1">
<summary>Bài 3</summary>

Theo đề bài, ta có hàm chi phí sản xuất $$C = 8K + 4L + 100$$. Và ta cần tìm $$K, L$$ sao cho $$C$$ đạt cực tiểu với điều kiện ràng buộc

$$
K^{\frac{2}{3}} L^{\frac{1}{3}} = 2000.
$$

**Cách 1.** Theo điều kiện ràng buộc, $$L = \dfrac{(2000)^3}{K^2}$$, nên ta biểu diễn được

$$
C = 8K + 4 \cdot \frac{(2000)^3}{K^2} + 100
$$

như là hàm của một biến số $$K \in (0, +\infty)$$.

Ta có $$C'(K) = 8 - 8 \cdot \dfrac{(2000)^3}{K^3}$$, $$C''(K) = 24 \cdot \dfrac{(2000)^3}{K^4}$$ với mọi $$K \in (0, +\infty)$$.

Phương trình $$C' = 0$$ có nghiệm duy nhất $$K = 2000$$. Để ý $$C''(K) > 0$$ với mọi $$K$$. Do đó $$C$$ đạt cực tiểu (tuyệt đối) tại $$K = 2000$$.

Vậy, để chi phí sản xuất là thấp nhất, năm 2019 doanh nghiệp cần thuê $$K = 2000$$ đơn vị vốn tư bản và $$L = 2000$$ đơn vị lao động.

**Cách 2.** Áp dụng bất đẳng thức TBC-TBN cho 3 số dương và sử dụng điều kiện ràng buộc ta có

$$
C = 8K + 4L + 100 = 4 \cdot (2K + L) + 100 \geqslant 4 \cdot 3 K^{\frac{2}{3}} L^{\frac{1}{3}} + 100 = 24100;
$$

dấu $$=$$ xảy ra khi và chỉ khi $$K = L = 2000$$.

Vậy, để chi phí sản xuất là thấp nhất, năm 2019 doanh nghiệp cần thuê $$K = 2000$$ đơn vị vốn tư bản và $$L = 2000$$ đơn vị lao động.

</details>

<details markdown="1">
<summary>Bài 4</summary>

**1.** Đặt $$F(x) = \displaystyle\int_x^1 \lvert f'(t) \rvert\, dt$$, ta có $$F(1) = 0$$ và $$F'(x) = -\lvert f'(x) \rvert$$ với mọi $$x \in [0, 1]$$.

Hơn nữa,

$$
F(x) = \int_x^1 \lvert f'(t) \rvert\, dt \geqslant \left\lvert \int_x^1 f'(t)\, dt \right\rvert = \lvert f(1) - f(x) \rvert = \lvert f(x) \rvert \qquad (\forall x \in [0, 1]). \tag{1}
$$

Lại có

$$
\int_0^1 F(x)\, dx = \bigl[ x F(x) \bigr]_0^1 - \int_0^1 x F'(x)\, dx = \int_0^1 x \lvert f'(x) \rvert\, dx. \tag{2}
$$

Từ (1) và (2) suy ra bất đẳng thức cần chứng minh.

**2.** Đặt $$f(x) = x(1 - x)$$, ta có một hàm $$f$$ khả vi liên tục trên $$[0, 1]$$, với $$f(1) = 0$$ và

$$
\int_0^1 \lvert f(x) \rvert\, dx = \frac{1}{6}, \qquad \int_0^1 x \lvert f'(x) \rvert\, dx = \frac{1}{4}.
$$

Vậy $$f$$ thỏa yêu cầu đề bài.

</details>

<details markdown="1">
<summary>Bài 5</summary>

**1.** Hàm $$f$$ liên tục, đơn điệu không tăng và bị chặn dưới bởi 0 nên tồn tại giới hạn hữu hạn $$\lim_{x \to +\infty} f(x)$$.

Từ giả thiết suy ra sự hội tụ của tích phân suy rộng

$$
\int_0^{+\infty} f(t)\, dt = \lim_{x \to +\infty} \int_0^x f(t)\, dt.
$$

Với $$F(x) = \displaystyle\int_0^x f(t)\, dt$$, tồn tại giới hạn hữu hạn $$\lim_{x \to +\infty} F(x)$$. Do đó $$\lim_{x \to +\infty} \bigl( F(2x) - F(x) \bigr) = 0$$.

Từ tính đơn điệu không tăng của $$f \geqslant 0$$, ta có

$$
F(2x) - F(x) = \int_x^{2x} f(t)\, dt \geqslant x f(2x) \geqslant 0 \qquad \forall x \geqslant 0,
$$

nên $$\lim_{x \to +\infty} x f(2x) = 0$$. Suy ra $$\lim_{x \to +\infty} x f(x) = 0$$ (điều phải chứng minh).

**2. Cách 1.** Đặt $$f(x) = \dfrac{1}{(x + 2) \ln(x + 2)}$$ với mọi $$x \geqslant 0$$. Dễ thấy $$f$$ là một hàm dương, liên tục và giảm trên $$[0, +\infty)$$, với $$\lim_{x \to +\infty} x f(x) = 0$$. Hơn nữa:

$$
\int_0^{+\infty} f(x)\, dx = \int_0^{+\infty} \frac{dx}{(x + 2) \ln(x + 2)} = \bigl[ \ln \ln(x + 2) \bigr]_{x=0}^{x=+\infty} = +\infty.
$$

Do $$f(x) \geqslant 0$$ nên $$f(x) + \displaystyle\int_0^x f(t)\, dt \to +\infty$$ khi $$x \to +\infty$$.

**2. Cách 2.** Đặt

$$
f(x) = \frac{2(x + 1)}{\bigl[(x + 1)^2 + 1\bigr] \ln\bigl[(x + 1)^2 + 1\bigr]}
$$

với mọi $$x \geqslant 0$$. Dễ thấy $$f$$ là một hàm dương, liên tục trên $$[0, +\infty)$$, và $$\lim_{x \to +\infty} x f(x) = 0$$ nên $$\lim_{x \to +\infty} f(x) = 0$$. Hơn nữa:

$$
\begin{aligned}
\int_0^{+\infty} f(x)\, dx
&= \int_0^{+\infty} \frac{2(x + 1)}{\bigl[(x + 1)^2 + 1\bigr] \ln\bigl[(x + 1)^2 + 1\bigr]}\, dx = \int_{\ln 2}^{+\infty} \frac{1}{u}\, du \\
&= \bigl[ \ln u \bigr]_{u = \ln 2}^{u = +\infty} = +\infty,
\end{aligned}
$$

trong đó $$u = \ln\bigl[(x + 1)^2 + 1\bigr]$$. Vậy $$\lim_{x \to +\infty} \left( f(x) + \displaystyle\int_0^x f(t)\, dt \right) = +\infty$$.

Cuối cùng, trên $$[0, +\infty)$$, các hàm $$g(x) = \dfrac{x + 1}{(x + 1)^2 + 1}$$ và $$h(x) = \dfrac{2}{\ln\bigl[(x + 1)^2 + 1\bigr]}$$ dương và giảm nên $$f(x) = g(x) h(x)$$ cũng giảm.

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 27, Khánh Hòa, năm 2019, phần Đề thi chính thức và Hướng dẫn giải, Giải tích Bảng A. Một số bước lập luận trong hướng dẫn giải của kỷ yếu đã được viết rõ hơn.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
