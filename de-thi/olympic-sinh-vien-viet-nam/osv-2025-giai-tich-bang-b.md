---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2025, Giải tích Bảng B"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2025-giai-tich-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2025, Giải tích Bảng B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 31, Trường Đại học Sài Gòn, TP. Hồ Chí Minh, 31/3–5/4/2025 &middot; Đề thi chính thức &middot; Giải tích, Bảng B &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Giải tích Bảng B (thời gian làm bài: 180 phút) gồm 5 bài. Dưới đây là đề bài và hướng dẫn giải của cả 5 bài theo kỷ yếu.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$(a_n)_{n=1}^{\infty}$$ là một dãy số thực được xác định bởi

$$
a_n = \prod_{k=1}^{n} \left(1 - \frac{\pi}{(k+1)^2}\right) = \left(1 - \frac{\pi}{2^2}\right) \cdots \left(1 - \frac{\pi}{(n+1)^2}\right) \quad \text{với } n \geqslant 1.
$$

(a) Chứng minh rằng dãy số $$(a_n)_{n=1}^{\infty}$$ hội tụ.

(b) Giới hạn của dãy số $$(a_n)_{n=1}^{\infty}$$ có bằng 0 được không? Vì sao?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$f : (0, +\infty) \to \mathbb{R}$$ là một hàm số được xác định bởi

$$
f(x) = \left(\frac{30^x + 4^x}{2}\right)^{\frac{1}{x}} \quad \text{với } x > 0.
$$

Khảo sát tính đơn điệu của hàm $$f$$ trên $$(0, +\infty)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Hình bên thể hiện một dãy các hình phẳng lồng nhau bắt đầu bởi đường tròn đơn vị được ký hiệu $$C_1$$. Dãy này được xây dựng như sau. Ở bước thứ nhất trước tiên ta dựng một tam giác đều ngoại tiếp đường tròn đơn vị $$C_1$$, sau đó ta dựng đường tròn $$C_2$$ ngoại tiếp tam giác đều này. Ở bước thứ hai ta lần lượt dựng một tứ giác đều ngoại tiếp đường tròn $$C_2$$ và dựng đường tròn $$C_3$$ ngoại tiếp tứ giác này. Ta lặp lại quá trình trên, tức là ở bước thứ $$n$$ ta lần lượt dựng $$(n+2)$$-giác đều ngoại tiếp đường tròn $$C_n$$ vừa dựng ở bước trước đó (là bước thứ $$n-1$$) và dựng đường tròn $$C_{n+1}$$ ngoại tiếp $$(n+2)$$-giác đều đó. Gọi $$r_n$$ là bán kính của đường tròn $$C_n$$.

<div style="text-align:center;margin:1rem 0;">
<svg viewBox="0 0 280 280" width="240" height="240" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Các đường tròn lồng nhau C1 đến C5 và các đa giác đều ngoại tiếp">
  <style>.g-ln{fill:none;stroke:currentColor;stroke-width:1.1}.g-tx{fill:currentColor;font-family:serif;font-style:italic;font-size:13px}.g-dsh{fill:none;stroke:currentColor;stroke-width:0.8;stroke-dasharray:3,2}</style>
  <circle cx="140.0" cy="140.0" r="27.25" class="g-ln"/>
  <circle cx="140.0" cy="140.0" r="54.50" class="g-ln"/>
  <circle cx="140.0" cy="140.0" r="77.07" class="g-ln"/>
  <circle cx="140.0" cy="140.0" r="95.26" class="g-ln"/>
  <circle cx="140.0" cy="140.0" r="110.00" class="g-ln"/>
  <polygon points="140.00,85.50 187.20,167.25 92.80,167.25" class="g-ln"/>
  <polygon points="140.00,62.93 217.07,140.00 140.00,217.07 62.93,140.00" class="g-ln"/>
  <polygon points="140.00,44.74 230.60,110.56 195.99,217.07 84.01,217.07 49.40,110.56" class="g-ln"/>
  <polygon points="140.00,30.00 235.26,85.00 235.26,195.00 140.00,250.00 44.74,195.00 44.74,85.00" class="g-ln"/>
  <line x1="122.3" y1="122.3" x2="135.1" y2="135.1" class="g-dsh"/>
  <text x="136.0" y="154.0" text-anchor="middle" class="g-tx">C<tspan dy="3" font-size="9" font-style="normal">1</tspan></text>
  <line x1="239.8" y1="40.2" x2="219.8" y2="60.2" class="g-dsh"/>
  <text x="242.8" y="38.2" class="g-tx">C<tspan dy="3" font-size="9" font-style="normal">5</tspan></text>
</svg>
</div>

(a) Lập biểu thức liên hệ giữa $$r_{n+1}$$ và $$r_n$$ với $$n \geqslant 1$$.

(b) Chứng tỏ rằng dãy $$(r_n)_{n=1}^{\infty}$$ có giới hạn hữu hạn. Kết quả này nói lên điều gì?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là hàm số liên tục tại mọi điểm và $$(a_n)_{n=1}^{\infty}$$ là dãy các số tự nhiên đơn điệu tăng ngặt.

(a) Cho ví dụ về một hàm $$f$$ có tính chất $$f(x) = 0$$ khi và chỉ khi $$x \in \{a_1, a_2, \ldots\}$$.

(b) Chứng tỏ rằng nếu hàm $$f$$ có tính chất $$f(x) = 0$$ khi $$x \notin \{a_1, a_2, \ldots\}$$ thì $$f$$ là hàm hằng.

(c) Nếu $$f(x) = 0$$ với mọi $$x \notin \mathbb{Q}$$ thì $$f$$ có là hàm hằng không? (Nếu câu trả lời là “có”, hãy chứng minh; nếu câu trả lời là “không”, hãy chỉ ra một ví dụ về một hàm $$f$$ khác hằng thỏa mãn yêu cầu.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$f : [0, 1] \to \mathbb{R}$$ là hàm số liên tục trên $$[0, 1]$$.

(a) Chứng tỏ rằng tồn tại một điểm $$c \in [0, 1]$$ sao cho

$$
\int_0^1 f\,dx = f(c).
$$

(b) Trong trường hợp hàm $$f$$ được xác định bởi

$$
f(x) = \frac{e^x}{\sqrt{e} + e^x} \quad \text{với } x \in [0, 1]
$$

và $$e$$ là cơ số của lôgarit tự nhiên, hãy xác định một giá trị của $$c$$ thỏa mãn yêu cầu như trong ý (a).

(c) Hàm $$f$$ cần thỏa mãn điều kiện gì để luôn tồn tại $$c \in [0, 1]$$ thỏa mãn đồng thời

$$
\int_0^1 f\,dx = f(c) \quad \text{và} \quad \int_0^1 f^2\,dx = f^2(c)?
$$
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Hướng dẫn giải Bài 1</summary>

**(a)** Dễ thấy $$(a_n)_n$$ là một dãy số dương (vì $$\pi < 4 \leqslant (k+1)^2$$ với mọi $$k \geqslant 1$$) và có

$$
a_{n+1} = a_n \left(1 - \frac{\pi}{(n+2)^2}\right) < a_n.
$$

Do đó $$(a_n)_n$$ là dãy đơn điệu giảm (ngặt) và bị chặn dưới bởi 0. Vậy $$(a_n)_n$$ là dãy hội tụ.

**(b)** Để ý rằng

$$
1 - \frac{\pi}{k^2} > 1 - \frac{4}{k^2} \quad \text{với } k > 0.
$$

Vậy với $$n \geqslant 2$$ ta có đánh giá

$$
\begin{aligned}
a_n &= \prod_{k=1}^{n} \left(1 - \frac{\pi}{(k+1)^2}\right)
= \left(1 - \frac{\pi}{4}\right)\left(1 - \frac{\pi}{9}\right) \prod_{k=3}^{n} \left(1 - \frac{\pi}{(k+1)^2}\right) \\
&> \left(1 - \frac{\pi}{4}\right)\left(1 - \frac{\pi}{9}\right) \prod_{k=3}^{n} \left(1 - \frac{4}{(k+1)^2}\right) \\
&= \left(1 - \frac{\pi}{4}\right)\left(1 - \frac{\pi}{9}\right) \prod_{k=3}^{n} \frac{(k-1)(k+3)}{(k+1)^2} \\
&= \left(1 - \frac{\pi}{4}\right)\left(1 - \frac{\pi}{9}\right) \frac{3(n+2)(n+3)}{10n(n+1)} \\
&> \frac{3}{10}\left(1 - \frac{\pi}{4}\right)\left(1 - \frac{\pi}{9}\right) > 0.
\end{aligned}
$$

Vậy giới hạn của dãy $$(a_n)_n$$ là một số dương (khác 0).

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 2</summary>

Ta sẽ chứng minh hàm $$g : (0, +\infty) \to \mathbb{R}$$ được cho bởi

$$
g(x) = \ln f(x) = \frac{1}{x} \ln\left(\frac{30^x + 4^x}{2}\right) \quad \text{với } x > 0
$$

là đơn điệu tăng ngặt. Nếu chứng minh được điều này thì ta suy ra hàm $$f$$ đang xét cũng đơn điệu tăng ngặt. Dễ thấy

$$
g(x) = \frac{1}{x} \ln\left(\frac{30^x\left(1 + \left(\frac{2}{15}\right)^x\right)}{2}\right)
= \ln 30 + \frac{1}{x} \ln\left(\frac{1 + (2/15)^x}{2}\right).
$$

Đặt $$a = 2/15$$. Khi đó $$a \in (0, 1)$$ và

$$
g(x) = \ln 30 + \frac{1}{x} \ln\left(\frac{1 + a^x}{2}\right) \quad \text{với } x > 0.
$$

Ta có

$$
g'(x) = -\frac{1}{x^2} \ln\left(\frac{1 + a^x}{2}\right) + \frac{1}{x} \cdot \frac{a^x \ln a}{1 + a^x}
= \frac{1}{x^2}\left(\frac{x a^x \ln a}{1 + a^x} - \ln\left(\frac{1 + a^x}{2}\right)\right).
$$

Ta sẽ chứng minh $$g' > 0$$ trên $$(0, +\infty)$$. Thật vậy xét hàm $$h : [0, +\infty) \to \mathbb{R}$$ được cho bởi

$$
h(x) = \frac{x a^x \ln a}{1 + a^x} - \ln\left(\frac{1 + a^x}{2}\right).
$$

Ta có $$h$$ là hàm liên tục trên $$[0, +\infty)$$ và khả vi trong $$(0, +\infty)$$. Ngoài ra

$$
h'(x) = \frac{x a^x (\ln a)^2}{(1 + a^x)^2} > 0 \quad \text{với } x > 0.
$$

Để ý rằng $$h(0) = 0$$. Do đó theo định lý Lagrange với mỗi $$x > 0$$ tồn tại $$\theta_x \in (0, x)$$ sao cho

$$
h(x) = h(0) + xh'(\theta_x) = xh'(\theta_x) > 0.
$$

Vậy $$h(x) > 0$$ khi $$x > 0$$, suy ra $$g'(x) > 0$$ khi $$x > 0$$. Vậy $$g$$, và do đó $$f$$, là hàm đơn điệu tăng ngặt trên $$(0, +\infty)$$.

*Nhận xét.* Ta có thể chứng minh $$h > 0$$ trên $$(0, +\infty)$$ bằng cách sử dụng bất đẳng thức cho hàm lồi (tương tự Bảng A).

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 3</summary>

**(a)** Gọi $$A$$ và $$B$$ lần lượt là hai đỉnh liên tiếp của $$(n+2)$$-giác đều nội tiếp đường tròn $$C_{n+1}$$ và ngoại tiếp đường tròn $$C_n$$ với $$n \geqslant 1$$. Gọi $$O$$ là gốc tọa độ $$(0, 0)$$. Khi đó góc $$AOB$$ có số đo là

$$
\widehat{AOB} = \frac{2\pi}{n+2}.
$$

<div style="text-align:center;margin:1rem 0;">
<svg viewBox="0 0 280 180" width="240" height="154" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Tam giác vuông OAC giữa hai đường tròn Cn và Cn+1">
  <style>.g-ln{fill:none;stroke:currentColor;stroke-width:1.1}.g-tx{fill:currentColor;font-family:serif;font-style:italic;font-size:13px}.g-dsh{fill:none;stroke:currentColor;stroke-width:0.9;stroke-dasharray:4,3}</style>
  <path d="M 38.5,98.0 A 115.0,115.0 0 0,1 241.5,98.0" class="g-ln"/>
  <path d="M 56.1,107.4 A 95.0,95.0 0 0,1 223.9,107.4" class="g-ln"/>
  <line x1="75.2" y1="57.0" x2="204.8" y2="57.0" class="g-ln"/>
  <line x1="140.0" y1="152.0" x2="75.2" y2="57.0" class="g-dsh"/>
  <line x1="140.0" y1="152.0" x2="140.0" y2="57.0" class="g-dsh"/>
  <line x1="140.0" y1="152.0" x2="204.8" y2="57.0" class="g-dsh"/>
  <text x="140.0" y="168.0" text-anchor="middle" class="g-tx">O</text>
  <text x="67.2" y="51.0" text-anchor="middle" class="g-tx">B</text>
  <text x="212.8" y="51.0" text-anchor="middle" class="g-tx">A</text>
  <text x="131.0" y="71.0" text-anchor="middle" class="g-tx">C</text>
  <text x="235.0" y="70.0" class="g-tx">C<tspan dy="3" font-size="9" font-style="normal">n+1</tspan></text>
  <text x="188.0" y="96.0" class="g-tx">C<tspan dy="3" font-size="9" font-style="normal">n</tspan></text>
</svg>
</div>

Gọi $$C$$ là trung điểm của đoạn thẳng $$AB$$. Không khó để thấy đường tròn $$C_n$$ tiếp xúc với đoạn thẳng $$AB$$ tại điểm $$C$$. Do đó các góc $$AOC$$ và $$BOC$$ có số đo là

$$
\widehat{AOC} = \widehat{BOC} = \frac{\pi}{n+2}.
$$

Xét tam giác $$AOC$$ vuông tại $$C$$. Ta thấy

$$
\cos \widehat{AOC} = \frac{OC}{OA}.
$$

Vậy

$$
r_{n+1} = \frac{r_n}{\cos\frac{\pi}{n+2}} \quad \text{với } n \geqslant 1.
$$

**(b)** Từ công thức liên hệ giữa $$r_{n+1}$$ và $$r_n$$ và do $$r_1 = 1$$ ta thu được

$$
r_n = \frac{1}{\cos\frac{\pi}{3} \cdots \cos\frac{\pi}{n+1}} \quad \text{với } n \geqslant 2.
$$

Để ý rằng

$$
\cos x \geqslant 1 - \frac{x^2}{2} \quad \text{với } x \geqslant 0.
$$

Do đó

$$
\cos\frac{\pi}{k} \geqslant 1 - \frac{\pi^2}{2k^2} \geqslant 1 - \frac{9}{k^2} \quad \text{với } k > 0.
$$

Vậy với $$n \geqslant 2$$ ta có đánh giá

$$
\begin{aligned}
\cos\frac{\pi}{3} \prod_{k=4}^{n+1} \cos\frac{\pi}{k}
&\geqslant \cos\frac{\pi}{3} \prod_{k=4}^{n+1} \left(1 - \frac{9}{k^2}\right)
= \cos\frac{\pi}{3} \prod_{k=4}^{n+1} \frac{(k-3)(k+3)}{k^2} \\
&= \cos\frac{\pi}{3} \cdot \frac{(n+2)(n+3)(n+4)}{20(n-1)n(n+1)} \\
&> \frac{1}{20}\cos\frac{\pi}{3} = \frac{1}{40}.
\end{aligned}
$$

Vậy $$r_n < 40$$ với mọi $$n \geqslant 2$$. Để ý rằng dãy $$(r_n)_n$$ là đơn điệu tăng nên nó có giới hạn hữu hạn. Kết quả này cho ta biết toàn bộ dãy hình phẳng được tạo ra đều nằm trong hình tròn tâm $$(0, 0)$$ và bán kính $$40$$.

*(Chú thích của kỷ yếu: Giới hạn của dãy $$(r_n)_n$$ liên quan đến hằng số Kepler–Bouwkamp được đặt tên theo Johannes Kepler và Christoffel Bouwkamp, và cũng có liên quan đến hàm zeta Riemann; giá trị chính xác của hằng số này hiện vẫn chưa được biết. Lưu ý: nghịch đảo $$1/\lim r_n = \prod_{k=3}^\infty \cos(\pi/k) \approx 0{,}114942\ldots$$ là hằng số Kepler–Bouwkamp, nên $$\lim r_n \approx 8{,}700037$$.)*

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 4</summary>

**(a)** Từ giả thiết ta có $$0 \leqslant a_1 < a_2 < \cdots$$. Với $$x < a_1$$ ta chọn $$f(x) = a_1 - x$$. Trên các khoảng $$[a_n, a_{n+1}]$$ với $$n \geqslant 1$$ (kỷ yếu viết chỉ số $$a_{2n+1}, a_{2n+2}$$, thực tế cần phủ toàn bộ các khoảng $$[a_n, a_{n+1}]$$ cho mọi $$n \geqslant 1$$), ta chọn hàm kiểu “sóng tam giác” (*triangle wave*):

$$
f(x) = \begin{cases}
x - a_n & \text{nếu } a_n \leqslant x \leqslant \frac{a_n + a_{n+1}}{2}, \\
a_{n+1} - x & \text{nếu } \frac{a_n + a_{n+1}}{2} < x \leqslant a_{n+1}.
\end{cases}
$$

Với cách xây dựng trên ta thu được một hàm liên tục trên $$\mathbb{R}$$ thỏa mãn $$f(x) = 0 \iff x \in \{a_1, a_2, \ldots\}$$.

**(b)** Ta chỉ cần chứng minh $$f$$ là hàm hằng trên tất cả các khoảng $$I_n$$ có dạng

$$
I_n := \left(a_{n-1} + \frac{1}{4},\, a_{n+1} - \frac{1}{4}\right) \quad \text{với } n \geqslant 1
$$

(quy ước $$a_0 = -\infty$$). Tuy nhiên, điều này là hiển nhiên vì $$f(x) = 0$$ với mọi $$x \in I_n \setminus \{a_n\}$$ và $$f$$ liên tục tại $$a_n$$, nên $$f(a_n) = \lim_{x \to a_n} f(x) = 0$$. Vậy $$f(x) = 0$$ với mọi $$x \in \mathbb{R}$$, tức là $$f$$ là hàm hằng.

**(c)** Với $$p \in \mathbb{Q}$$ bất kỳ, tồn tại một dãy các số vô tỉ $$r_n \notin \mathbb{Q}$$ sao cho $$r_n \to p$$ khi $$n \to +\infty$$. Từ tính liên tục của hàm $$f$$ ta suy ra

$$
f(p) = \lim_{n \to +\infty} f(r_n) = 0.
$$

Vậy $$f \equiv 0$$ là hàm hằng trên $$\mathbb{R}$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 5</summary>

**(a)** Do $$f$$ liên tục trên $$[0, 1]$$ nên nó đạt được giá trị lớn nhất và giá trị nhỏ nhất trên $$[0, 1]$$. Ngoài ra tích phân $$\int_0^1 f\,dx$$ tồn tại. Khi đó

$$
\min_{[0,1]} f \leqslant \int_0^1 f\,dx \leqslant \max_{[0,1]} f.
$$

Theo định lý giá trị trung gian, $$f$$ nhận mọi giá trị giữa $$\min_{[0,1]} f$$ và $$\max_{[0,1]} f$$. Vậy tồn tại một điểm $$c \in [0, 1]$$ sao cho

$$
\int_0^1 f\,dx = f(c).
$$

*Nhận xét.* Thực tế ta có khẳng định mạnh hơn là $$c \in (0, 1)$$.

**(b)** Trong trường hợp hàm $$f$$ được cho bởi

$$
f(x) = \frac{e^x}{\sqrt{e} + e^x}
$$

(hàm kiểu Sigmoid), ta có $$f(x) + f(1 - x) = 1$$ với mọi $$x \in [0, 1]$$, nên

$$
\int_0^1 f\,dx = \int_0^1 \frac{e^x}{\sqrt{e} + e^x}\,dx = \frac{1}{2} = f\left(\frac{1}{2}\right).
$$

Vậy giá trị của $$c \in (0, 1)$$ như trong ý (a) là $$1/2$$. Do $$f$$ là hàm đơn điệu tăng ngặt trên $$[0, 1]$$ nên giá trị $$c$$ là duy nhất.

**(c)** Xét $$f$$ là hàm liên tục thỏa mãn

$$
\int_0^1 f\,dx = f(c), \qquad \int_0^1 f^2\,dx = f^2(c)
$$

với $$c \in [0, 1]$$ nào đó. Khi đó

$$
\int_0^1 \left(f - \int_0^1 f\,dx\right)^2 dx = \int_0^1 f^2\,dx - \left(\int_0^1 f\,dx\right)^2 = f^2(c) - f^2(c) = 0.
$$

Từ tính liên tục (và không âm) của hàm dưới dấu tích phân, ta phải có

$$
f(x) - \int_0^1 f\,dx = 0 \quad \text{với mọi } x \in [0, 1].
$$

Vậy $$f$$ phải là hàm hằng. Kiểm tra lại ta thấy khi $$f$$ là hàm hằng thì mọi điểm $$c \in [0, 1]$$ đều thỏa mãn yêu cầu.

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 31, Trường Đại học Sài Gòn, TP. Hồ Chí Minh, 31/3–5/4/2025, phần Đề thi chính thức và Hướng dẫn giải, Giải tích Bảng B. Một vài lỗi in và thiếu sót nhỏ trong hướng dẫn giải của kỷ yếu đã được chỉnh lý lại cho chính xác.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
