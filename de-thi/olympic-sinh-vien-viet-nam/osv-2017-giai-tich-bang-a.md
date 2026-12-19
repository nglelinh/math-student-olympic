---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2017, Giải tích Bảng A"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2017-giai-tich-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2017, Giải tích Bảng A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 25, Trường Đại học Phú Yên, Phú Yên, 10–16/4/2017 &middot; Đề thi chính thức &middot; Giải tích, Bảng A &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Giải tích Bảng A gồm 5 bài. Dưới đây là đề bài và hướng dẫn giải của cả 5 bài theo kỷ yếu.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** *(6 điểm)* Cho $$(u_n)_{n=1}^{\infty}$$ là dãy số được xác định bởi các điều kiện

$$
u_1 = 1, \quad u_{n+1} = \frac{1}{2} u_n^2 - 1 \quad \forall n \geqslant 1.
$$

Chứng minh rằng dãy số $$(u_n)_{n=1}^{\infty}$$ hội tụ và tìm giới hạn của nó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** *(6 điểm)* Cho $$f : (0, \infty) \to (0, \infty)$$ là một hàm số khả vi liên tục. Chứng minh rằng

$$
\liminf_{x \to \infty} \frac{f'(x)}{(f(x))^{2017}} \leqslant 0.
$$

Kết luận trên còn đúng hay không nếu ta thay số $$2017$$ bởi số $$1$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Giả sử $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số liên tục thỏa mãn đồng thời hai điều kiện

$$
\int_0^1 f(x)\,\mathrm{d}x = 0, \quad \int_0^1 x^2 f(x)\,\mathrm{d}x = 1.
$$

1. *(2 điểm)* Tìm một ví dụ về hàm số liên tục $$f$$ thỏa mãn cả hai điều kiện trên.

2. *(4 điểm)* Chứng minh rằng tồn tại một khoảng mở $$(a, b) \subset (0, 1)$$, không rỗng, sao cho

$$
|f(x)| > 4 \quad \forall x \in (a, b).
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Theo các nhà điểu cầm học, khi bay ngang qua mặt nước chim phải tiêu tốn nhiều năng lượng hơn so với khi bay ngang qua đất liền và, theo bản năng, chim luôn chọn đường bay ít tiêu tốn năng lượng nhất.

Một con chim cất cánh từ đảo $$A$$ cách bờ biển $$4\,\text{km}$$. Hãy xem $$A$$ như là một điểm, bờ biển là một đường thẳng; và gọi $$B$$ là hình chiếu vuông góc của $$A$$ lên bờ biển. Quan sát cho thấy: trước tiên chim bay đến một điểm $$C$$ trên bờ biển, sau đó mới bay dọc theo bờ biển để đến tổ $$D$$ của nó. Giả sử $$B$$ và $$D$$ cách nhau $$12\,\text{km}$$. Đặt

$$
r = W/L;
$$

trong đó, $$W$$ và $$L$$ lần lượt là năng lượng tiêu tốn mỗi kilômét bay khi chim bay ngang qua mặt nước và khi chim bay ngang qua đất liền.

<div style="text-align:center;margin:1rem 0">
<svg viewBox="0 0 360 155" width="320" style="max-width:100%;height:auto" role="img" aria-label="Hình minh họa đường bay của chim từ đảo A đến tổ D">
  <!-- Shore land -->
  <rect x="30" y="102" width="300" height="32" fill="rgba(76,175,80,.28)" stroke="none"/>
  <line x1="30" y1="102" x2="330" y2="102" stroke="currentColor" stroke-width="1.2"/>
  <!-- Island -->
  <path d="M 38 42 Q 25 22 48 16 Q 68 12 68 35 Q 72 52 50 55 Q 40 54 38 42 Z" fill="rgba(76,175,80,.35)" stroke="currentColor" stroke-width="1"/>
  <!-- Nest -->
  <ellipse cx="305" cy="108" rx="9" ry="12" fill="rgba(205,92,92,.45)" stroke="currentColor" stroke-width="1"/>
  <!-- Dashed vertical AB -->
  <line x1="55" y1="45" x2="55" y2="102" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3"/>
  <!-- Flight path AC -->
  <line x1="55" y1="45" x2="155" y2="102" stroke="currentColor" stroke-width="1.4"/>
  <!-- Horizontal 12 km -->
  <line x1="55" y1="126" x2="305" y2="126" stroke="currentColor" stroke-width="0.9" stroke-dasharray="2,2"/>
  <line x1="55" y1="121" x2="55" y2="131" stroke="currentColor" stroke-width="0.9"/>
  <line x1="305" y1="121" x2="305" y2="131" stroke="currentColor" stroke-width="0.9"/>
  <!-- Points -->
  <g fill="currentColor">
    <circle cx="55" cy="45" r="2.5"/>
    <circle cx="55" cy="102" r="2.5"/>
    <circle cx="155" cy="102" r="2.5"/>
    <circle cx="305" cy="102" r="2.5"/>
  </g>
  <!-- Labels -->
  <g fill="currentColor" font-family="serif" font-size="13">
    <text x="41" y="30" font-size="11">Đảo</text>
    <text x="43" y="42" font-style="italic">A</text>
    <text x="48" y="83" font-size="10" transform="rotate(-90 48 83)">4 km</text>
    <text x="40" y="99" font-style="italic">B</text>
    <text x="150" y="97" font-style="italic">C</text>
    <text x="300" y="94" font-style="italic">D</text>
    <text x="299" y="112" font-size="9">Tổ</text>
    <text x="160" y="118" font-size="12">Bờ biển</text>
    <text x="165" y="139" font-size="10">12 km</text>
  </g>
</svg>
</div>

1. *(2 điểm)* Hãy xác định vị trí của $$C$$ nếu $$r = \sqrt{2}$$.

2. *(1 điểm)* Giả sử $$BC = 3\,\text{km}$$. Tính $$r$$.

3. *(3 điểm)* Vị trí của $$C$$ thay đổi như thế nào khi $$r$$ biến thiên trong khoảng $$(1, \infty)$$?

4. *(1 điểm)* Với những giá trị nào của $$r$$ thì chim bay thẳng (từ $$A$$) đến tổ $$D$$? Có khả năng nào để chim bay đến $$B$$ trước rồi mới bay về tổ $$D$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** *(5 điểm)* Cho trước số thực $$\alpha \geqslant 1$$. Chứng minh rằng tồn tại số thực $$C > 0$$ sao cho với mọi cặp số thực $$x > 0, y > 0$$, ta đều có

$$
\bigl|(x + y)^\alpha - \alpha x^{\alpha - 1}y - x^\alpha\bigr| \leqslant C x^{\max\{0, \alpha - 2\}} y^{\min\{2, \alpha\}} + C y^\alpha.
$$

Kết luận trên còn đúng hay không nếu $$0 < \alpha < 1$$?
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Hướng dẫn giải Bài 1</summary>

**Bước 1.** Chứng minh tính chất $$-1 \leqslant u_n \leqslant 0$$ khi $$n \geqslant 2$$.

Do $$u_1 = 1$$ ta tính được $$u_2 = -1/2 \in (-1, 0)$$. Giả sử ta đã có $$-1 \leqslant u_n \leqslant 0$$ với $$n \geqslant 2$$ nào đó. Lúc này,

$$
-1 \leqslant \frac{u_n^2}{2} - 1 \leqslant \frac{1}{2} - 1 = -\frac{1}{2} < 0,
$$

tức là $$-1 \leqslant u_{n+1} < 0$$.

Kết luận: $$-1 \leqslant u_n \leqslant 0$$ với mọi $$n \geqslant 2$$ (từ đó, nếu dãy $$(u_n)$$ có giới hạn hữu hạn thì giới hạn không dương).

**Bước 2.** Chứng minh $$\bigl\vert u_n - (1 - \sqrt{3})\bigr\vert \leqslant (\sqrt{3}/2)^{n-2}\bigl\vert u_2 - (1 - \sqrt{3})\bigr\vert$$ khi $$n \geqslant 2$$.

Ký hiệu $$a = 1 - \sqrt{3}$$. Khi đó $$a$$ là nghiệm âm của phương trình $$a = a^2/2 - 1$$. Ta có

$$
|u_{n+1} - a| = \left|\frac{u_n^2}{2} - 1 - \left(\frac{a^2}{2} - 1\right)\right| = \frac{1}{2}|u_n - a||u_n + a|
$$

với mọi $$n \geqslant 1$$.

Do $$-1 \leqslant u_n \leqslant 0$$ với mọi $$n \geqslant 2$$, ta có

$$
-\sqrt{3} = -1 + (1 - \sqrt{3}) \leqslant u_n + a \leqslant a < 0 \implies \frac{1}{2}|u_n + a| \leqslant \frac{\sqrt{3}}{2}
$$

với mọi $$n \geqslant 2$$. Vậy ta có đánh giá

$$
|u_{n+1} - a| \leqslant \frac{\sqrt{3}}{2}|u_n - a| \leqslant \cdots \leqslant \left(\frac{\sqrt{3}}{2}\right)^{n-1}|u_2 - a|
$$

với mọi $$n \geqslant 2$$.

**Bước 3.** Kết luận.

Do $$\sqrt{3}/2 < 1$$ nên $$\left(\dfrac{\sqrt{3}}{2}\right)^{n-1} \to 0$$ khi $$n \to \infty$$. Suy ra $$\vert u_{n+1} - a\vert \to 0$$ khi $$n \to \infty$$; tức là, dãy $$(u_n)$$ hội tụ về $$a = 1 - \sqrt{3}$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 2</summary>

**1.** Chứng minh bất đẳng thức bằng phương pháp phản chứng.

Giả sử phản chứng: tồn tại $$\delta > 0$$ và $$x_0 > 0$$ sao cho

$$
\frac{f'(x)}{(f(x))^{2017}} > \delta
$$

với mọi $$x \geqslant x_0$$. Tích phân hai vế bất đẳng thức trên đoạn $$[x_0, x]$$ ta được

$$
\delta(x - x_0) < \int_{x_0}^{x} \frac{f'(s)}{(f(s))^{2017}}\,\mathrm{d}s = \frac{1}{2016}\left(\frac{1}{f(x_0)^{2016}} - \frac{1}{f(x)^{2016}}\right)
$$

với mọi $$x \geqslant x_0$$. Từ đó ta thu được đánh giá

$$
\frac{1}{f(x_0)^{2016}} > 2016\,\delta(x - x_0)
$$

với mọi $$x \geqslant x_0$$. Cho $$x \to \infty$$ ta gặp mâu thuẫn; suy ra bất đẳng thức cần chứng minh.

**2.** Chỉ ra phản ví dụ khi thay $$2017$$ bởi $$1$$.

Kết luận trên không còn đúng nếu thay số $$2017$$ bởi $$1$$. Chẳng hạn có thể lấy ví dụ với hàm $$f(x) = \exp(x^2)$$. Thật vậy trong trường hợp này

$$
\frac{f'(x)}{f(x)} = \frac{2x\exp(x^2)}{\exp(x^2)} = 2x.
$$

Vậy

$$
\liminf_{x \to \infty} \frac{f'(x)}{f(x)} = \infty.
$$

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 3</summary>

**1.** Tìm một hàm liên tục $$f$$ thỏa mãn cả hai điều kiện tích phân.

Ta sẽ tìm hàm $$f$$ dưới dạng $$f(x) = cx + d$$. Ta có

$$
\int_0^1 f(x)\,\mathrm{d}x = 0 \iff \frac{c}{2} + d = 0
$$

và

$$
\int_0^1 x^2 f(x)\,\mathrm{d}x = 1 \iff \frac{c}{4} + \frac{d}{3} = 1.
$$

Giải hệ (theo $$c$$ và $$d$$) thu được $$c = 12$$, $$d = -6$$. Vậy, một ví dụ về hàm liên tục $$f$$ thỏa mãn các điều kiện là $$f(x) = 12x - 6$$.

**2.** Chỉ ra sự tồn tại của $$\emptyset \ne (a, b) \subset [0, 1]$$.

Vì $$f$$ liên tục nên giả sử phản chứng sẽ đưa đến bất đẳng thức $$\vert f(x)\vert \leqslant 4$$ với mọi $$x \in [0, 1]$$. Khi đó

$$
\begin{aligned}
1 &= \int_0^1 f(x)\left(x^2 - \frac{1}{4}\right)\mathrm{d}x \\
&= \int_0^{1/2} f(x)\left(x^2 - \frac{1}{4}\right)\mathrm{d}x + \int_{1/2}^1 f(x)\left(x^2 - \frac{1}{4}\right)\mathrm{d}x \\
&\leqslant 4\int_0^{1/2}\left(\frac{1}{4} - x^2\right)\mathrm{d}x + 4\int_{1/2}^1\left(x^2 - \frac{1}{4}\right)\mathrm{d}x \\
&= 4 \cdot \frac{1}{12} + 4 \cdot \frac{1}{6} = 1.
\end{aligned}
$$

Vậy, dấu bằng trong bất đẳng thức trên xảy ra. Do $$f$$ liên tục trên $$[0, 1]$$, nên

$$
f(x) = \begin{cases}
-4 & \text{nếu } 0 < x < \frac{1}{2}, \\
4 & \text{nếu } \frac{1}{2} < x < 1.
\end{cases}
$$

Tuy nhiên trong trường hợp này hàm $$f$$ không liên tục tại $$1/2$$, mâu thuẫn.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 4</summary>

**1.** Xác định vị trí của $$C$$ nếu $$r = \sqrt{2}$$.

Để tiện cho các tính toán về sau, ta giả sử $$BC = x\,\text{km}$$ với $$x \in [0, 12]$$. Khi đó năng lượng tiêu tốn suốt hành trình bay của chim (theo quan sát) là

$$
\sqrt{16 + x^2}\,W + (12 - x)L = Lf(x),
$$

với

$$
f(x) := r\sqrt{16 + x^2} + 12 - x
$$

khả vi liên tục trên $$[0, 12]$$ (và $$r = \sqrt{2}$$). Khảo sát hàm $$f$$ ta có:

$$
f'(x) = \frac{rx}{\sqrt{16 + x^2}} - 1;
$$

nên $$f'(x) = 0 \iff x = x_0 := \dfrac{4}{\sqrt{r^2 - 1}} = 4$$ (vì $$r = \sqrt{2}$$).

- $$f' < 0$$ trên $$(0, 4)$$ nên $$f$$ giảm ngặt trên $$[0, 4]$$;
- $$f' > 0$$ trên $$(4, 12)$$ nên $$f$$ tăng ngặt trên $$[4, 12]$$.

Vậy, $$\min_{x \in [0, 12]} f(x)$$ chỉ đạt tại $$x = 4$$; tức là, $$BC = 4\,\text{km}$$.

**2.** Giả sử $$BC = 3\,\text{km}$$. Tính $$r$$.

Theo giả thiết ở đầu bài, đường bay chim chọn làm cho

$$
f(3) = \min_{x \in [0, 12]} f(x)
$$

nên $$f'(3) = 0$$. Trong lời giải Ý 1, ta đã thấy: điểm tới hạn duy nhất của $$f$$ là $$x_0 := \dfrac{4}{\sqrt{r^2 - 1}}$$; nên

$$
\frac{4}{\sqrt{r^2 - 1}} = 3 \iff r = 5/3.
$$

**3.** Vị trí của $$C$$ thay đổi như thế nào khi $$r$$ biến thiên trong khoảng $$(1, \infty)$$?

- *Trường hợp $$x_0 \in (0, 12)$$.* Dễ thấy:

$$
x_0 := \frac{4}{\sqrt{r^2 - 1}} \in (0, 12) \iff r > \frac{\sqrt{10}}{3}.
$$

Với $$r > \dfrac{\sqrt{10}}{3}$$ thì $$f' < 0$$ trên $$(0, x_0)$$ nên $$f$$ giảm ngặt trên $$[0, x_0]$$ và $$f' > 0$$ trên $$(x_0, 12)$$ nên $$f$$ tăng ngặt trên $$[x_0, 12]$$; vậy, $$\min_{x \in [0, 12]} f(x)$$ chỉ đạt tại $$x_0$$; tức là, $$BC = \dfrac{4}{\sqrt{r^2 - 1}} \in (0, 12)$$. Lúc này, ta thấy:

- $$BC = \dfrac{4}{\sqrt{r^2 - 1}} \downarrow 0$$ (nên $$C \to B$$) khi $$r \uparrow \infty$$;
- $$BC \uparrow 12$$ (nên $$C \to D$$) khi $$r \downarrow \dfrac{\sqrt{10}}{3}$$.

- *Trường hợp $$x_0 \notin (0, 12)$$.* Với $$1 < r \leqslant \dfrac{\sqrt{10}}{3}$$ thì $$f' < 0$$ trên $$(0, 12)$$ nên $$f$$ giảm ngặt trên $$[0, 12]$$; vậy, $$\min_{x \in [0, 12]} f(x)$$ chỉ đạt tại $$x = 12$$; tức là, $$BC = 12$$ (nói cách khác, $$C \equiv D$$).

**4.** Với những giá trị nào của $$r$$ thì chim bay thẳng đến tổ? Có khả năng nào để chim bay đến $$B$$ trước rồi mới bay về tổ không?

- *Chim bay thẳng đến tổ:* Chim bay thẳng về tổ khi và chỉ khi $$C \equiv D$$. Theo khảo sát ở Ý 3, điều này xảy ra nếu và chỉ nếu $$1 < r \leqslant \dfrac{\sqrt{10}}{3}$$.

- *Chim bay đến $$B$$ rồi mới về tổ:* Luôn có $$BC = x_0 > 0 \implies C \ne B$$. Vậy, chim không bao giờ bay đến $$B$$ trước rồi mới bay về tổ.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 5</summary>

**1.** Xét trường hợp $$\alpha \geqslant 2$$.

Bất đẳng thức ta cần có trở thành

$$
\bigl|(x + y)^\alpha - \alpha x^{\alpha - 1}y - x^\alpha\bigr| \leqslant C x^{\alpha - 2}y^2 + C y^\alpha.
$$

Dùng công thức khai triển Taylor, ta thấy

$$
(1 + t)^\alpha = 1 + \alpha t + O(1)t^2 \quad \forall t \in [0, 1],
$$

trong đó $$O(1)$$ chỉ một đại lượng bị chặn bởi một hằng số không phụ thuộc vào $$t$$ trên $$[0, 1]$$.

*(Ghi chú: Công thức trên đúng cho $$\alpha$$ bất kỳ. Cũng có thể thu được công thức này nhờ tính liên tục của $$[(1 + t)^\alpha - 1 - \alpha t]/t^2$$ theo $$t \in (0, 1]$$ và sự tồn tại giới hạn hữu hạn của $$[(1 + t)^\alpha - 1 - \alpha t]/t^2$$ khi $$t \to 0^+$$ theo quy tắc l'Hôpital.)*

Sử dụng công thức trên ta thu được

$$
(x + y)^\alpha = x^\alpha\left(1 + \frac{y}{x}\right)^\alpha = x^\alpha + \alpha x^{\alpha - 1}y + O(1)x^\alpha\left(\frac{y}{x}\right)^2
$$

nếu $$y/x \leqslant 1$$. Vậy

$$
\bigl|(x + y)^\alpha - \alpha x^{\alpha - 1}y - x^\alpha\bigr| \leqslant C x^{\alpha - 2}y^2
$$

nếu $$y/x \leqslant 1$$.

Trong trường hợp $$y/x \geqslant 1$$ ta dễ dàng ước lượng

$$
\bigl|(x + y)^\alpha - \alpha x^{\alpha - 1}y - x^\alpha\bigr| \leqslant \max\{2^\alpha y^\alpha,\, \alpha y^\alpha + y^\alpha\} = \max\{2^\alpha,\, \alpha + 1\}y^\alpha.
$$

Thật ra, ước lượng này đúng khi $$y/x \geqslant 1$$ với $$\alpha \geqslant 1$$ nói chung. Vậy tồn tại $$C$$ đủ lớn để bất đẳng thức cần có là đúng với mọi $$x, y > 0$$.

**2.** Xét trường hợp $$1 \leqslant \alpha < 2$$.

Bất đẳng thức cần có trở thành

$$
\bigl|(x + y)^\alpha - \alpha x^{\alpha - 1}y - x^\alpha\bigr| \leqslant C y^\alpha.
$$

Ta vẫn có đánh giá

$$
(1 + t)^\alpha = 1 + \alpha t + O(1)t^2 \quad \forall t \in [0, 1],
$$

trong đó $$O(1)$$ chỉ một đại lượng bị chặn bởi một hằng số không phụ thuộc vào $$t$$ trên $$[0, 1]$$.

Với trường hợp $$y/x \leqslant 1$$ ta tiếp tục sử dụng đánh giá trên, với chú ý $$x^\alpha(y/x)^2 = (y/x)^{2 - \alpha}y^\alpha$$, để có đánh giá

$$
\begin{aligned}
(x + y)^\alpha &= x^\alpha\left(1 + \alpha\frac{y}{x} + O(1)\left(\frac{y}{x}\right)^2\right) \\
&= x^\alpha + \alpha x^{\alpha - 1}y + O(1)x^\alpha\left(\frac{y}{x}\right)^2 \\
&= x^\alpha + \alpha x^{\alpha - 1}y + O(1)\left(\frac{y}{x}\right)^{2 - \alpha}y^\alpha.
\end{aligned}
$$

Nhưng nếu $$y/x \leqslant 1$$ thì $$(y/x)^{2 - \alpha} \leqslant 1$$ nên từ đây ta có đpcm.

Trong trường hợp $$y/x \geqslant 1$$ ta dễ dàng ước lượng

$$
\bigl|(x + y)^\alpha - \alpha x^{\alpha - 1}y - x^\alpha\bigr| \leqslant \max\{2^\alpha y^\alpha,\, \alpha y^{\alpha - 1}y + y^\alpha\} = \max\{2^\alpha,\, \alpha + 1\}y^\alpha.
$$

*(Ghi chú: Để thu được ước lượng trên thì điều kiện $$\alpha \geqslant 1$$ là quan trọng, do ta muốn có $$x^{\alpha - 1} \leqslant y^{\alpha - 1}$$ khi đã có $$0 < x \leqslant y$$.)*

**3.** Xét trường hợp $$0 < \alpha < 1$$.

Trong trường hợp này không thể tồn tại số thực $$C > 0$$ để bất đẳng thức

$$
\bigl|(x + y)^\alpha - \alpha x^{\alpha - 1}y - x^\alpha\bigr| \leqslant C y^\alpha
$$

đúng với mọi $$x > 0, y > 0$$. Thật vậy bằng phản chứng giả sử tồn tại một hằng số $$C > 0$$ có tính chất như trên. Xét $$y = kx$$ trong đó $$k > 0$$. Thay vào bất đẳng thức ta thu được

$$
\bigl|(1 + k)^\alpha x^\alpha - \alpha k x^\alpha - x^\alpha\bigr| \leqslant C k^\alpha x^\alpha.
$$

Chia hai vế cho số dương $$k^\alpha x^\alpha$$ ta đi đến

$$
\left|\left(1 + \frac{1}{k}\right)^\alpha - \alpha k^{1 - \alpha} - \frac{1}{k^\alpha}\right| \leqslant C.
$$

Lấy giới hạn khi $$k \to \infty$$ ta có ngay điều vô lý do vế trái tiến ra vô cùng.

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 25, Trường Đại học Phú Yên, Phú Yên, 10–16/4/2017, phần Đề thi chính thức và Đáp án, Giải tích Bảng A.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
