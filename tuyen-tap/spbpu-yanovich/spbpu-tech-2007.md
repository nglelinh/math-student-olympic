---
layout: page
title: "Olympic Toán sinh viên các trường kỹ thuật Saint Petersburg năm 2007"
lang: vi
permalink: /tuyen-tap/spbpu-yanovich/spbpu-tech-2007/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>Liên trường KT 2007</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Mục 2.4 &middot; 12 bài, kèm lời giải
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề Olympic Toán sinh viên thành phố Saint Petersburg dành cho các trường đại học kỹ thuật năm 2007 (Phần 2, Mục 2.4) gồm 12 bài toán (từ 3 đến 9 điểm) bao phủ tổng sai phân giai thừa, phương trình chuỗi lũy thừa, hệ PTVP, đặc trưng hàm bậc hai, dãy truy hồi hai chỉ số, định thức $$a_i a_j + k\delta_{ij}$$, phân tích đa thức thành hiệu hai đa thức tăng, phương trình hàm bậc ba, diện tích tam giác tiếp tuyến parabol, bất đẳng thức Grönwall, hệ nghiệm cơ bản của PTVP cấp 2 và vị trí nghiệm đa thức bậc ba trên đường tròn đơn vị.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1** *(3 điểm)*. Tính giới hạn

$$
\lim_{n \to \infty} \frac{1}{(n + 1)!}\sum_{k=1}^{n} k \cdot k!.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2** *(3 điểm)*. Giải phương trình

$$
\sum_{n=0}^{\infty} \frac{2n + 1}{n!} x^{2n} = e^{x^2}(5x + 1).
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3** *(3 điểm)*. Giải hệ phương trình vi phân (với $$x = x(t)$$, $$y = y(t)$$)

$$
\begin{cases}
y'' + \dfrac{(y')^2}{y} = x' + \dfrac{xy'}{y}, \\[6pt]
x'y + xy' = 1.
\end{cases}
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4** *(4 điểm)*. Cho hàm số $$f(x)$$ liên tục, khả vi hai lần trên $$\mathbb{R}$$ và thỏa mãn

$$
f(x + h) - f(x) = h f'\!\left(x + \frac{h}{2}\right), \qquad \forall x, h \in \mathbb{R}.
$$

Chứng minh rằng $$f(x) = ax^2 + bx + c$$ với $$a, b, c$$ là các hằng số.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5** *(4 điểm)*. Cho số thực $$x$$. Xác định dãy số hai chỉ số bởi $$a_{i,0} = \dfrac{x}{2^i}$$ và $$a_{i,j+1} = a_{i,j}^2 + 2a_{i,j}$$. Tính

$$
\lim_{n \to \infty} a_{n,n}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 6** *(4 điểm)*. Ma trận $$M = [m_{ij}]_{i,j=1}^{n}$$ được xác định bởi $$m_{ij} = a_i a_j$$ khi $$i \neq j$$ và $$m_{ii} = a_i^2 + k$$. Tính $$\det M$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7** *(5 điểm)*. Chứng minh rằng mọi đa thức đều có thể biểu diễn dưới dạng hiệu của hai đa thức đồng biến (tăng ngặt) trên $$\mathbb{R}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 8** *(5 điểm)*. Hàm số không giảm $$f : \mathbb{R} \to \mathbb{R}$$ khả vi ba lần và thỏa mãn đồng nhất thức

$$
f(f(t)) = 3t + \sin t, \qquad \forall t \in \mathbb{R}.
$$

Tính $$f'''(0)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 9** *(5 điểm)*. Các tiếp tuyến với parabol $$y^2 = 2px$$ tại ba điểm phân biệt $$A, B, C$$ tạo thành tam giác $$KLM$$. Biết diện tích tam giác $$ABC$$ bằng $$S$$. Tính diện tích tam giác $$KLM$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 10** *(6 điểm)*. Cho $$f, g, h \in C[a, b]$$ với $$h(x) > 0$$ trên $$[a, b]$$. Giả sử với mọi $$x \in [a, b]$$,

$$
f(x) \leqslant g(x) + \int_{a}^{x} h(t)f(t)\,dt.
$$

Chứng minh rằng trên $$[a, b]$$:

$$
f(x) \leqslant g(x) + \int_{a}^{x} h(t)g(t)\exp\!\left(\int_{t}^{x} h(u)\,du\right) dt.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 11** *(8 điểm)*. Trên khoảng $$X$$, các hàm số $$a(x), b(x)$$ thỏa mãn: $$b(x) < 0$$, $$b$$ khả vi, $$a$$ liên tục và $$b'(x) + 2a(x)b(x) = 0$$. Chứng minh rằng trên $$X$$ tồn tại một hệ nghiệm cơ bản $$\{\varphi_1(x), \varphi_2(x)\}$$ của phương trình vi phân $$y'' + a(x)y' + b(x)y = 0$$ sao cho $$\varphi_1(x)\varphi_2(x) = 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 12** *(9 điểm)*. Cho các số phức $$a, b, c$$ sao cho mọi nghiệm của phương trình $$z^3 + az^2 + bz + c = 0$$ đều nằm trên đường tròn $$\lvert z \rvert = 1$$. Có thể khẳng định gì về vị trí các nghiệm của phương trình $$z^3 + \lvert a \rvert z^2 + \lvert b \rvert z + \lvert c \rvert = 0$$ trên mặt phẳng phức?
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

Viết lại tổng dưới dạng rút gọn:

$$
\sum_{k=1}^{n} k \cdot k! = \sum_{k=1}^{n} \big((k + 1)! - k!\big) = (n + 1)! - 1.
$$

Do đó

$$
\lim_{n \to \infty} \frac{(n + 1)! - 1}{(n + 1)!} = 1.
$$

*(Nhận xét: cũng có thể áp dụng trực tiếp định lý Stolz–Cesàro.)*
</details>

<details markdown="1">
<summary>Bài 2</summary>

Biến đổi vế trái:

$$
\sum_{n=0}^{\infty} \frac{2n + 1}{n!} x^{2n} = 2x^2 \sum_{n=1}^{\infty} \frac{(x^2)^{n-1}}{(n - 1)!} + \sum_{n=0}^{\infty} \frac{(x^2)^n}{n!} = e^{x^2}(2x^2 + 1).
$$

Vì $$e^{x^2} > 0$$ với mọi $$x \in \mathbb{R}$$, phương trình tương đương với

$$
2x^2 + 1 = 5x + 1 \iff x(2x - 5) = 0 \iff x_1 = 0, \quad x_2 = \frac{5}{2}.
$$

*(Ghi chú đối chiếu: đề in trong bản PDF gốc là $$e^{x^2}(5x + 1)$$, còn phần lời giải gốc in nhầm thành $$e^{x^2}(5x + 4)$$ nên ra nghiệm $$x_1 = 3, x_2 = -\frac{1}{2}$$. Nghiệm khớp với đề bài gốc là $$x_1 = 0, x_2 = \frac{5}{2}$$.)*
</details>

<details markdown="1">
<summary>Bài 3</summary>

Nhân phương trình thứ nhất với $$y$$:

$$
\begin{cases}
yy'' + (y')^2 = x'y + xy', \\
x'y + xy' = 1.
\end{cases}
$$

Nhận thấy $$yy'' + (y')^2 = (yy')'$$ và $$x'y + xy' = (xy)'$$, suy ra $$(yy')' = 1$$ và $$(xy)' = 1$$. Tích phân hai phương trình:

$$
yy' = t + C_1 \implies y^2 = (t + C_1)^2 + C_2 \implies y = \pm\sqrt{(t + C_1)^2 + C_2},
$$

và

$$
xy = t + C_3 \implies x = \pm\frac{t + C_3}{\sqrt{(t + C_1)^2 + C_2}}.
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

Lấy đạo hàm hai vế theo biến $$h$$:

$$
f'(x + h) = f'\!\left(x + \frac{h}{2}\right) + \frac{h}{2}f''\!\left(x + \frac{h}{2}\right).
$$

Chọn $$x = -\dfrac{h}{2}$$, ta thu được

$$
f'\!\left(\frac{h}{2}\right) = f'(0) + \frac{h}{2}f''(0), \qquad \forall h \in \mathbb{R}.
$$

Đặt $$u = \dfrac{h}{2}$$, suy ra $$f'(u) = f'(0) + f''(0)u$$ là hàm bậc nhất. Lấy nguyên hàm, ta được $$f(x) = ax^2 + bx + c$$. Thử lại thấy thỏa mãn đồng nhất thức đã cho.
</details>

<details markdown="1">
<summary>Bài 5</summary>

Cộng $$1$$ vào hai vế hệ thức truy hồi và đặt $$b_{i,j} = a_{i,j} + 1$$:

$$
b_{i,j+1} = a_{i,j}^2 + 2a_{i,j} + 1 = (a_{i,j} + 1)^2 = b_{i,j}^2.
$$

Suy ra $$b_{i,n} = (b_{i,0})^{2^n}$$. Với $$i = n$$, ta có

$$
\lim_{n \to \infty} a_{n,n} = \lim_{n \to \infty} (b_{n,n} - 1) = \lim_{n \to \infty} \left[\left(1 + \frac{x}{2^n}\right)^{2^n} - 1\right] = e^x - 1.
$$
</details>

<details markdown="1">
<summary>Bài 6</summary>

Đặt $$D_n = \det M$$. Tách cột cuối thành tổng của hai cột $$(0, \ldots, 0, k)^T$$ và $$a_n(a_1, a_2, \ldots, a_n)^T$$:

$$
D_n = k D_{n-1} + a_n \det \begin{pmatrix}
a_1^2 + k & a_1 a_2 & \cdots & a_1 \\
a_1 a_2 & a_2^2 + k & \cdots & a_2 \\
\vdots & \vdots & \ddots & \vdots \\
a_1 a_n & a_2 a_n & \cdots & a_n
\end{pmatrix}.
$$

Ở định thức thứ hai, lấy cột $$j$$ trừ đi $$a_j$$ lần cột cuối (với mọi $$j = 1, \ldots, n - 1$$), ta được ma trận tam giác trên với đường chéo $$(k, k, \ldots, k, a_n)$$. Do đó

$$
D_n = k D_{n-1} + k^{n-1} a_n^2.
$$

Lặp lại hệ thức truy hồi (với $$D_1 = k + a_1^2$$), thu được

$$
\det M = k^{n-1}\big(k + a_1^2 + a_2^2 + \cdots + a_n^2\big).
$$
</details>

<details markdown="1">
<summary>Bài 7</summary>

Với đa thức $$P(x)$$ bất kỳ, xét hai đa thức luôn dương trên $$\mathbb{R}$$:

$$
q_+(x) = \big(P'(x)\big)^2 + P'(x) + 1 > 0, \qquad q_-(x) = \big(P'(x)\big)^2 - P'(x) + 1 > 0.
$$

Gọi $$Q_+(x)$$ và $$Q_-(x)$$ lần lượt là nguyên hàm của $$q_+(x)$$ và $$q_-(x)$$. Vì đạo hàm của chúng dương ngặt nên $$Q_+, Q_-$$ đều là các đa thức tăng ngặt trên $$\mathbb{R}$$.

Mặt khác, $$P'(x) = \dfrac{q_+(x) - q_-(x)}{2}$$, nên

$$
P(x) = \frac{1}{2}Q_+(x) - \frac{1}{2}Q_-(x) + C = \left(\frac{1}{2}Q_+(x) + C\right) - \frac{1}{2}Q_-(x).
$$
</details>

<details markdown="1">
<summary>Bài 8</summary>

Trước hết chứng minh $$f(0) = 0$$. Nếu $$f(0) < 0$$ thì do $$f$$ không giảm, $$0 = 3\cdot 0 + \sin 0 = f(f(0)) \leqslant f(0) < 0$$, mâu thuẫn. Tương tự nếu $$f(0) > 0$$ thì $$0 = f(f(0)) \geqslant f(0) > 0$$, mâu thuẫn. Vậy $$f(0) = 0$$.

Đạo hàm đồng nhất thức $$f(f(t)) = 3t + \sin t$$ ba lần liên tiếp:

$$
f'(f(t))f'(t) = 3 + \cos t,
$$

$$
f''(f(t))\big(f'(t)\big)^2 + f'(f(t))f''(t) = -\sin t,
$$

$$
f'''(f(t))\big(f'(t)\big)^3 + 3f''(f(t))f'(t)f''(t) + f'(f(t))f'''(t) = -\cos t.
$$

Thay $$t = 0$$ và $$f(0) = 0$$:
- $$(f'(0))^2 = 4 \implies f'(0) = 2$$ (vì $$f$$ không giảm nên $$f'(0) \geqslant 0$$).
- $$6f''(0) = 0 \implies f''(0) = 0$$.
- $$10f'''(0) = -1 \implies f'''(0) = -\dfrac{1}{10}$$.
</details>

<details markdown="1">
<summary>Bài 9</summary>

Giả sử $$A\left(\dfrac{y_1^2}{2p}, y_1\right)$$, $$B\left(\dfrac{y_2^2}{2p}, y_2\right)$$, $$C\left(\dfrac{y_3^2}{2p}, y_3\right)$$. Diện tích tam giác $$ABC$$ là

$$
S = S_{ABC} = \frac{1}{2}\left\vert\det\begin{pmatrix} 1 & y_1 & y_1^2/(2p) \\ 1 & y_2 & y_2^2/(2p) \\ 1 & y_3 & y_3^2/(2p) \end{pmatrix}\right\vert = \frac{\lvert (y_1 - y_2)(y_2 - y_3)(y_3 - y_1) \rvert}{4p}.
$$

Phương trình tiếp tuyến tại điểm thứ $$i$$ là $$px - y_i y + \dfrac{y_i^2}{2} = 0$$. Theo công thức tính diện tích tam giác tạo bởi ba đường thẳng $$a_i x + b_i y + c_i = 0$$:

$$
S_{KLM} = \frac{\Delta^2}{2\lvert \Delta_1 \Delta_2 \Delta_3 \rvert}, \qquad \Delta = \det\begin{pmatrix} p & -y_1 & y_1^2/2 \\ p & -y_2 & y_2^2/2 \\ p & -y_3 & y_3^2/2 \end{pmatrix},
$$

với $$\Delta_i$$ là phần bù đại số tương ứng của cột cuối. Tính trực tiếp:

$$
\lvert \Delta \rvert = \frac{p}{2}\lvert (y_1 - y_2)(y_2 - y_3)(y_3 - y_1) \rvert = 2p^2 S,
$$

và $$\lvert \Delta_1 \Delta_2 \Delta_3 \rvert = p^3 \lvert (y_1 - y_2)(y_2 - y_3)(y_3 - y_1) \rvert = 4p^4 S$$. Thay vào công thức:

$$
S_{KLM} = \frac{(2p^2 S)^2}{2 \cdot 4p^4 S} = \frac{S}{2}.
$$
</details>

<details markdown="1">
<summary>Bài 10</summary>

Đặt $$R(x) = \displaystyle\int_{a}^{x} h(t)f(t)\,dt$$, khi đó $$R(a) = 0$$ và $$R'(x) = h(x)f(x)$$. Nhân bất đẳng thức đã cho với $$h(x) > 0$$:

$$
R'(x) - h(x)R(x) \leqslant h(x)g(x).
$$

Nhân hai vế với nhân tử tích phân $$\exp\!\left(-\displaystyle\int_{a}^{x} h(t)\,dt\right) > 0$$:

$$
\left[R(x)\exp\!\left(-\int_{a}^{x} h(t)\,dt\right)\right]' \leqslant h(x)g(x)\exp\!\left(-\int_{a}^{x} h(t)\,dt\right).
$$

Lấy tích phân từ $$a$$ đến $$x$$ (với $$R(a) = 0$$) rồi nhân hai vế với $$\exp\!\left(\displaystyle\int_{a}^{x} h(t)\,dt\right)$$:

$$
R(x) \leqslant \int_{a}^{x} h(t)g(t)\exp\!\left(\int_{t}^{x} h(u)\,du\right) dt.
$$

Thay đánh giá này trở lại bất đẳng thức $$f(x) \leqslant g(x) + R(x)$$, ta có điều phải chứng minh.
</details>

<details markdown="1">
<summary>Bài 11</summary>

Ta tìm hàm $$c(x)$$ sao cho $$\varphi_1(x) = e^{c(x)}$$ và $$\varphi_2(x) = e^{-c(x)}$$ đều là nghiệm của phương trình $$y'' + a(x)y' + b(x)y = 0$$. Khi đó rõ ràng $$\varphi_1(x)\varphi_2(x) = 1$$.

Thay $$y = e^{\pm c(x)}$$ vào phương trình:

$$
\pm c'' + (c')^2 \pm ac' + b = 0.
$$

Vì $$b'(x) + 2a(x)b(x) = 0$$ và $$b(x) < 0$$, ta có $$a = -\dfrac{b'}{2b}$$. Chọn $$c(x)$$ là một nguyên hàm của $$\sqrt{-b(x)}$$ trên $$X$$, tức $$c' = \sqrt{-b} > 0$$. Khi đó:
- $$(c')^2 + b = -b + b = 0$$,
- $$c'' = \dfrac{-b'}{2\sqrt{-b}} = \dfrac{b'}{2b}\sqrt{-b} = -ac' \implies c'' + ac' = 0$$.

Do đó cả $$\varphi_1 = e^{c(x)}$$ và $$\varphi_2 = e^{-c(x)}$$ đều thỏa mãn phương trình vi phân. Định thức Wronski của chúng là

$$
W(\varphi_1, \varphi_2) = e^{c}(-c'e^{-c}) - (c'e^c)e^{-c} = -2c' = -2\sqrt{-b} \neq 0,
$$

nên $$\{\varphi_1, \varphi_2\}$$ lập thành một hệ nghiệm cơ bản trên $$X$$.
</details>

<details markdown="1">
<summary>Bài 12</summary>

**Khẳng định:** mọi nghiệm của phương trình $$z^3 + \lvert a \rvert z^2 + \lvert b \rvert z + \lvert c \rvert = 0$$ cũng nằm trên đường tròn đơn vị $$\lvert z \rvert = 1$$.

**Chứng minh:** gọi $$z_1, z_2, z_3$$ là ba nghiệm của $$z^3 + az^2 + bz + c = 0$$ (với $$\lvert z_1 \rvert = \lvert z_2 \rvert = \lvert z_3 \rvert = 1$$). Theo định lý Viète:

$$
\lvert c \rvert = \lvert z_1 z_2 z_3 \rvert = 1,
$$

$$
b = z_1 z_2 + z_2 z_3 + z_1 z_3 = z_1 z_2 z_3\left(\frac{1}{z_1} + \frac{1}{z_2} + \frac{1}{z_3}\right) = (-c)\big(\overline{z_1} + \overline{z_2} + \overline{z_3}\big) = c\overline{a}.
$$

Do $$\lvert c \rvert = 1$$, ta suy ra $$\lvert b \rvert = \lvert a \rvert$$. Mặt khác, $$\lvert a \rvert = \lvert z_1 + z_2 + z_3 \rvert \leqslant \lvert z_1 \rvert + \lvert z_2 \rvert + \lvert z_3 \rvert = 3$$.

Phương trình thứ hai trở thành

$$
z^3 + \lvert a \rvert z^2 + \lvert a \rvert z + 1 = 0 \iff (z + 1)\big(z^2 + (\lvert a \rvert - 1)z + 1\big) = 0.
$$

Phương trình có một nghiệm $$z = -1$$ nằm trên $$\lvert z \rvert = 1$$. Đối với nhân tử bậc hai, vì $$0 \leqslant \lvert a \rvert \leqslant 3$$ nên $$-1 \leqslant \lvert a \rvert - 1 \leqslant 2$$, suy ra biệt thức

$$
\Delta = (\lvert a \rvert - 1)^2 - 4 \leqslant 0.
$$

Do đó hai nghiệm còn lại là cặp số phức liên hợp (hoặc nghiệm kép thực $$z = -1$$ khi $$\lvert a \rvert = 3$$) có tích bằng $$1$$, nên $$\lvert z \rvert^2 = z\overline{z} = 1 \implies \lvert z \rvert = 1$$.
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-tech-2006/' | relative_url }}">&larr; Liên trường KT 2006</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-tech-2008/' | relative_url }}">Liên trường KT 2008 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Nguồn: Э. А. Янович, <em>Задачи студенческих математических олимпиад</em>, СПбГПУ, 2009, Mục 2.4 (tr. 57–63). Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
