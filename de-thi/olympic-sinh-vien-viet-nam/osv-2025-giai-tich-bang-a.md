---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2025, Giải tích Bảng A"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2025-giai-tich-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2025, Giải tích Bảng A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 31, Trường Đại học Sài Gòn, TP. Hồ Chí Minh, 31/3–5/4/2025 &middot; Đề thi chính thức &middot; Giải tích, Bảng A &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Giải tích Bảng A (thời gian làm bài: 180 phút) gồm 5 bài. Dưới đây là đề bài và hướng dẫn giải của cả 5 bài theo kỷ yếu.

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
f(x) = \left(\frac{30^x + 4^x + 2025^x}{3}\right)^{\frac{1}{x}} \quad \text{với } x > 0.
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

(a) Lập công thức liên hệ giữa $$r_{n+1}$$ và $$r_n$$ với $$n \geqslant 1$$.

(b) Chứng minh rằng dãy $$(r_n)_{n=1}^{\infty}$$ có giới hạn hữu hạn. Kết quả này nói lên điều gì?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là hàm số có đạo hàm tại mọi điểm và $$(a_n)_{n=1}^{\infty}$$ là dãy các số tự nhiên tăng ngặt.

(a) Cho ví dụ về một hàm $$f$$ mà $$f'(x) = 0$$ khi và chỉ khi $$x \in \{a_1, a_2, \ldots\}$$.

(b) Chứng minh rằng nếu hàm $$f$$ có tính chất $$f'(x) = 0$$ khi $$x \notin \{a_1, a_2, \ldots\}$$ thì $$f$$ là hàm hằng.

(c) Có tồn tại hay không hàm $$f$$ mà $$f'(x) = 0$$ khi và chỉ khi $$x \in \mathbb{Q}$$? (Nếu câu trả lời là “không”, hãy chứng minh; nếu câu trả lời là “có”, hãy chỉ ra một ví dụ về một hàm $$f$$ thỏa mãn yêu cầu.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$f : [0, 1] \to \mathbb{R}$$ là hàm số liên tục trên $$[0, 1]$$.

(a) Chứng minh rằng tồn tại một điểm $$c \in (0, 1)$$ sao cho

$$
\int_0^1 f\,dx = f(c).
$$

(b) Chứng minh rằng tồn tại hai điểm phân biệt $$a, b \in (0, 1)$$ sao cho

$$
\left(\int_0^1 f\,dx\right)^2 = f(a)f(b).
$$

(c) Cho trước số tự nhiên $$n \geqslant 3$$, có tồn tại hay không $$n$$ điểm phân biệt $$a_i \in (0, 1)$$ với $$1 \leqslant i \leqslant n$$ sao cho

$$
\left(\int_0^1 f\,dx\right)^n = f(a_1)f(a_2)\cdots f(a_n)?
$$

(Nếu câu trả lời là “có”, hãy chứng minh; nếu câu trả lời là “không”, hãy chỉ ra một ví dụ về một hàm $$f$$ và một giá trị $$n$$ nhưng không thỏa mãn yêu cầu.)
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
g(x) = \ln f(x) = \frac{1}{x} \ln\left(\frac{30^x + 4^x + 2025^x}{3}\right) \quad \text{với } x > 0
$$

là đơn điệu tăng ngặt. Nếu chứng minh được điều này thì ta suy ra hàm $$f$$ đang xét cũng đơn điệu tăng ngặt. Dễ thấy

$$
g(x) = \frac{1}{x} \ln\left(\frac{2025^x\left(1 + \left(\frac{30}{2025}\right)^x + \left(\frac{4}{2025}\right)^x\right)}{3}\right)
= \ln 2025 + \frac{1}{x} \ln\left(\frac{1 + a^x + b^x}{3}\right),
$$

với $$a = \frac{2}{135}$$ và $$b = \frac{4}{2025}$$. Khi đó $$a, b \in (0, 1)$$ và

$$
g(x) = \ln 2025 + \frac{1}{x} \ln\left(\frac{1 + a^x + b^x}{3}\right) \quad \text{với } x > 0.
$$

Ta có

$$
\begin{aligned}
g'(x) &= -\frac{1}{x^2} \ln\left(\frac{1 + a^x + b^x}{3}\right) + \frac{1}{x} \cdot \frac{a^x \ln a + b^x \ln b}{1 + a^x + b^x} \\
&= \frac{1}{x^2}\left(\frac{x(a^x \ln a + b^x \ln b)}{1 + a^x + b^x} - \ln\left(\frac{1 + a^x + b^x}{3}\right)\right).
\end{aligned}
$$

Ta sẽ chứng minh $$g' > 0$$ trên $$(0, +\infty)$$. Thật vậy xét hàm $$h : [0, +\infty) \to \mathbb{R}$$ được cho bởi

$$
h(x) = \frac{x(a^x \ln a + b^x \ln b)}{1 + a^x + b^x} - \ln\left(\frac{1 + a^x + b^x}{3}\right).
$$

Ta có

$$
h'(x) = \frac{x\left[a^x (\ln a)^2 + a^x b^x (\ln a - \ln b)^2 + b^x (\ln b)^2\right]}{(1 + a^x + b^x)^2} > 0
$$

với $$x > 0$$. Để ý $$h(0) = 0$$. Do đó theo định lý Lagrange với mỗi $$x > 0$$ tồn tại $$\theta_x \in (0, x)$$ sao cho

$$
h(x) = h(0) + xh'(\theta_x) = xh'(\theta_x) > 0.
$$

Vậy $$h(x) > 0$$ khi $$x > 0$$, suy ra $$g'(x) > 0$$ khi $$x > 0$$. Vậy $$g$$, và do đó $$f$$, là hàm đơn điệu tăng ngặt trên $$(0, +\infty)$$.

*Nhận xét.* Ta có thể chứng minh $$h > 0$$ trên $$(0, +\infty)$$ bằng cách sử dụng bất đẳng thức cho hàm lồi. Thật vậy, đặt

$$
\alpha = \frac{a^x}{1 + a^x + b^x}, \qquad \beta = \frac{b^x}{1 + a^x + b^x}, \qquad \gamma = \frac{1}{1 + a^x + b^x}.
$$

Khi đó $$0 < \alpha, \beta, \gamma < 1$$ và $$\alpha + \beta + \gamma = 1$$. Hàm $$\phi : t \mapsto t \ln t$$ là lồi ngặt trên $$(0, +\infty)$$ nên

$$
\phi(\alpha) + \phi(\beta) + \phi(\gamma) \geqslant 3\phi\left(\frac{\alpha + \beta + \gamma}{3}\right) = \ln\frac{1}{3}.
$$

Dễ thấy

$$
h(x) = \alpha \ln a^x + \beta \ln b^x - \ln(1 + a^x + b^x) + \ln 3 = \phi(\alpha) + \phi(\beta) + \phi(\gamma) - \ln\frac{1}{3} \geqslant 0.
$$

Dấu đẳng thức không xảy ra vì $$x > 0$$ (nên $$\alpha, \beta, \gamma$$ không bằng nhau).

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

**(a)** Từ giả thiết ta có $$0 \leqslant a_1 < a_2 < \cdots$$. Xét hàm $$\varphi : \mathbb{R} \to \mathbb{R}$$ được cho bởi

$$
\varphi(x) = \begin{cases}
x^2 & \text{nếu } x \geqslant 0, \\
0 & \text{nếu } x < 0.
\end{cases}
$$

Rõ ràng $$\varphi$$ là hàm khả vi trên $$\mathbb{R}$$. Cuối cùng ta định nghĩa hàm $$f : \mathbb{R} \to \mathbb{R}$$ bởi

$$
f(x) = \varphi(a_1 - x) + \sum_{n=0}^{+\infty} \frac{\varphi(x - a_{3n+1})}{\varphi(x - a_{3n+1}) + \varphi(a_{3n+2} - x)} \cdot \frac{\varphi(a_{3n+3} - x)}{\varphi(x - a_{3n+2}) + \varphi(a_{3n+3} - x)}.
$$

*(Nhận xét: Mỗi số hạng trong tổng là tích của hai hàm chuyển tiếp trơn, bằng 0 ngoài khoảng $$(a_{3n+1}, a_{3n+3})$$, tăng từ 0 lên 1 trên $$[a_{3n+1}, a_{3n+2}]$$ và giảm từ 1 về 0 trên $$[a_{3n+2}, a_{3n+3}]$$. Do đó đạo hàm của mỗi số hạng bằng 0 tại các điểm $$a_{3n+1}, a_{3n+2}, a_{3n+3}$$ và khác 0 trên phần còn lại của $$(a_{3n+1}, a_{3n+3})$$. Số hạng $$\varphi(a_1 - x)$$ có đạo hàm âm trên $$(-\infty, a_1)$$ và bằng 0 trên $$[a_1, +\infty)$$. Kết quả là $$f'(x) = 0 \iff x \in \{a_1, a_2, \ldots\}$$.)*

**(b)** Từ giả thiết ta có $$0 \leqslant a_1 < a_2 < \cdots$$. Hơn nữa, không khó để thấy $$f$$ là hàm hằng trên $$(-\infty, a_1)$$. Bằng cách sử dụng định lý Lagrange trên khoảng $$[a_1 - 1, a_1]$$ ta biết rằng

$$
f(a_1) = f(a_1 - 1) + f'(\xi) = f(a_1 - 1)
$$

với $$\xi \in (a_1 - 1, a_1)$$ nào đó. Vậy $$f$$ là hàm hằng trên $$(-\infty, a_1]$$. Lặp lại lý luận trên cho mọi khoảng $$[a_1, a]$$ với $$a \in (a_1, a_2]$$ ta suy ra $$f$$ là hàm hằng trên $$[a_1, a_2]$$, và do đó $$f$$ là hàm hằng trên $$(-\infty, a_2]$$. Lý luận tương tự (bằng quy nạp) ta chứng minh được $$f$$ là hàm hằng trên $$(-\infty, a_n]$$ với mọi $$n \geqslant 1$$. Vì $$a_n \to +\infty$$ nên $$f$$ là hàm hằng trên $$\mathbb{R}$$.

*Nhận xét.* Ở chứng minh trên ta không thực sự cần tính tăng ngặt của dãy $$(a_n)_n$$. Thật vậy, nếu $$f'(a_n) \ne 0$$ với $$n$$ nào đó, thì theo định lý Darboux về giá trị trung gian của đạo hàm trên $$[a_n - 1, a_n + 1]$$, hàm $$f'$$ nhận mọi giá trị nằm giữa $$0$$ và $$f'(a_n)$$. Tuy nhiên, đây là điều vô lý vì trên khoảng $$[a_n - 1, a_n + 1]$$ hàm $$f'$$ chỉ nhận nhiều nhất là đếm được các giá trị khác nhau thuộc tập hợp $$\{0\} \cup \{f'(a_m) : m \geqslant 1\}$$.

**(c)** Ta chứng minh không tồn tại hàm khả vi $$f$$ như vậy. Thật vậy, với mỗi số nguyên $$n, m \geqslant 1$$ ta ký hiệu

$$
L(n, m) = \bigcap_{k \geqslant n} \left\{x : k\left(f\left(x + \frac{1}{k}\right) - f(x)\right) \geqslant \frac{1}{m}\right\}
$$

và

$$
U(n, m) = \bigcap_{k \geqslant n} \left\{x : k\left(f\left(x + \frac{1}{k}\right) - f(x)\right) \leqslant -\frac{1}{m}\right\}.
$$

Do $$f$$ là hàm khả vi (nên liên tục), $$L(n, m)$$ và $$U(n, m)$$ là các tập đóng. Đặt

$$
B(n, m) = \mathbb{R} \setminus \bigl(L(n, m) \cup U(n, m)\bigr).
$$

Khi đó $$B(n, m)$$ là một tập mở. Ta chứng minh

$$
\{x : f'(x) = 0\} = \bigcap_{n, m \geqslant 1} B(n, m).
$$

Thật vậy, tại $$x$$ mà $$f'(x) = 0$$, từ định nghĩa đạo hàm, với mỗi $$m \geqslant 1$$ phải tồn tại $$n \geqslant 1$$ sao cho $$x \notin L(n, m) \cup U(n, m)$$. Do đó

$$
\{x : f'(x) = 0\} \subset \bigcap_{m \geqslant 1} \bigcup_{n \geqslant 1} B(n, m).
$$

Ngược lại, nếu $$x \in \bigcup_{n \geqslant 1} B(n, m)$$ với mọi $$m \geqslant 1$$, thì... *(Ghi chú: trong chứng minh gốc của kỷ yếu có một vài sai sót ký hiệu nhỏ ở cách lấy giao/hợp $$\bigcap_{n,m}$$ thay vì $$\bigcap_m \bigcup_n$$; bản chất là định lý phạm trù Baire: tập $$Z = \{x : f'(x) = 0\} = \bigcap_{m=1}^{\infty} \bigcup_{n=1}^{\infty} B(n, m)$$ là một tập $$G_\delta$$ chứa $$\mathbb{Q}$$. Nếu $$Z = \mathbb{Q}$$ thì $$\mathbb{R} = \mathbb{Q} \cup (\mathbb{R} \setminus \mathbb{Q})$$, trong đó $$\mathbb{R} \setminus Z$$ là hợp đếm được các tập đóng không đâu trù mật, còn $$\mathbb{Q}$$ là hợp đếm được các điểm đơn lẻ, mâu thuẫn với định lý Baire.)*

Cụ thể theo lập luận trong kỷ yếu: với mỗi $$p \in \mathbb{Q}$$ đặt $$R_p = \mathbb{R} \setminus \{p\}$$. Khi đó $$R_p$$ là một tập mở và trù mật trong $$\mathbb{R}$$. Giả sử $$Z = \{x : f'(x) = 0\} = \mathbb{Q}$$, thì

$$
\left(\bigcap_{p \in \mathbb{Q}} R_p\right) \cap \left(\bigcap_{m \geqslant 1} G_m\right) = (\mathbb{R} \setminus \mathbb{Q}) \cap \mathbb{Q} = \varnothing,
$$

trong đó $$G_m = \bigcup_{n \geqslant 1} B(n, m)$$ là tập mở chứa $$\mathbb{Q}$$ nên trù mật trong $$\mathbb{R}$$.

Đánh số lại tất cả các tập mở trù mật $$R_p$$ ($$p \in \mathbb{Q}$$) và $$G_m$$ ($$m \geqslant 1$$) thành $$O_k$$ ($$k \geqslant 1$$). Do $$O_1 \ne \varnothing$$ là tập mở nên ta tìm được $$x_1$$ và $$r_1 \in (0, 2^{-1})$$ sao cho

$$
[x_1 - r_1, x_1 + r_1] \subset O_1.
$$

Vì khoảng mở $$(x_1 - r_1, x_1 + r_1)$$ chứa vô số số hữu tỉ (và $$O_2$$ trù mật) nên $$(x_1 - r_1, x_1 + r_1) \cap O_2 \ne \varnothing$$. Do $$O_2$$ là tập mở nên ta tìm được $$x_2$$ và $$r_2 \in (0, 2^{-2})$$ sao cho

$$
[x_2 - r_2, x_2 + r_2] \subset O_2 \cap (x_1 - r_1, x_1 + r_1).
$$

Lặp lại lý luận trên cho $$O_3, O_4, \ldots$$, ta thu được dãy các khoảng đóng lồng nhau $$[x_n - r_n, x_n + r_n]$$ với $$r_n \in (0, 2^{-n})$$. Với mọi $$m \geqslant n \geqslant 1$$ ta có $$\vert x_n - x_m\vert \leqslant r_n < 2^{-n}$$, nên $$(x_n)_n$$ là dãy Cauchy và hội tụ đến một điểm $$x_\infty \in \bigcap_{n \geqslant 1} [x_n - r_n, x_n + r_n] \subset \bigcap_{n \geqslant 1} O_n$$. Do đó $$\bigcap_{n \geqslant 1} O_n \ne \varnothing$$, mâu thuẫn!

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 5</summary>

**(a)** Do $$f$$ là hàm số liên tục trên $$[0, 1]$$ nên hàm $$F$$ được cho bởi tích phân

$$
F(x) = \int_0^x f(t)\,dt
$$

là xác định và liên tục trên $$[0, 1]$$. Ngoài ra do $$f$$ liên tục trong $$(0, 1)$$ nên $$F$$ khả vi trong $$(0, 1)$$ với $$F'(x) = f(x)$$. Vậy theo định lý Lagrange, tồn tại $$c \in (0, 1)$$ sao cho

$$
F(1) - F(0) = F'(c),
$$

tức là $$\int_0^1 f\,dx = f(c)$$.

**(b)** Bằng cách sử dụng hàm $$F$$ như ý trên, đẳng thức cần chứng minh trở thành

$$
\bigl(F'(c)\bigr)^2 = F'(a)F'(b),
$$

trong đó $$a, b$$ là các số thực phân biệt trong $$(0, 1)$$ cần phải xác định. Xét 2 trường hợp.

*Trường hợp 1.* Nếu $$c$$ là điểm cực trị (toàn cục) của $$F'$$. Không mất tính tổng quát giả sử đây là điểm cực đại, tức là

$$
F'(x) \leqslant F'(c) = F(1) - F(0) \quad \text{với mọi } x \in (0, 1).
$$

Khi đó hàm $$g : [0, 1] \to \mathbb{R}$$ được cho bởi $$g(x) = F(x) - F(0) - (F(1) - F(0))x$$ có $$g'(x) \leqslant 0$$ trên $$(0, 1)$$ và $$g(0) = g(1) = 0$$, nên $$g$$ là hàm hằng. Từ đây ta suy ra $$F'(x) = F(1) - F(0)$$ trên $$[0, 1]$$ và do đó khẳng định là tầm thường do $$F'$$ là hàm hằng.

*Trường hợp 2.* Ở trường hợp còn lại tồn tại $$p, q \in (0, 1)$$ sao cho

$$
F'(p) < F'(c) < F'(q).
$$

Nếu $$F'(c) = 0$$ thì khẳng định là tầm thường (chọn $$a = c$$ và $$b \ne c$$ bất kỳ trong $$(0, 1)$$). Ngược lại, không mất tính tổng quát giả sử $$F'(c) > 0$$ (nếu $$F'(c) < 0$$ thay $$f$$ bởi $$-f$$). Khi đó ta có thể chọn $$\varepsilon > 1$$ đủ gần 1 sao cho

$$
F'(p) < \frac{F'(c)}{\varepsilon} < F'(c) < \varepsilon F'(c) < F'(q).
$$

Sử dụng định lý giá trị trung gian (hoặc Darboux) ta tìm được $$a$$ nằm giữa $$p$$ và $$c$$, $$b$$ nằm giữa $$q$$ và $$c$$ sao cho

$$
F'(a) = \frac{F'(c)}{\varepsilon}, \qquad F'(b) = \varepsilon F'(c).
$$

Khi đó các điểm $$a, b$$ và $$c$$ thuộc $$(0, 1)$$ và đôi một phân biệt vì $$\varepsilon > 1$$ và $$F'(c) \ne 0$$. Ngoài ra

$$
\left(\int_0^1 f\,dx\right)^2 = (f(c))^2 = (F'(c))^2 = F'(a)F'(b) = f(a)f(b).
$$

**(c)** Câu trả lời là “có”. Thật vậy, trong Trường hợp 2 ta có thể chọn vô số giá trị $$\varepsilon_1, \varepsilon_2, \ldots > 1$$ khác nhau để tạo ra các cặp điểm phân biệt $$(a_i, b_i)$$ sao cho $$f(a_i)f(b_i) = (f(c))^2$$ và các điểm đó đều đôi một phân biệt (và khác $$c$$). Nếu $$n \geqslant 3$$ là số chẵn thì ta chọn $$n/2$$ cặp như vậy. Nếu $$n \geqslant 3$$ là số lẻ thì ta chọn $$(n-1)/2$$ cặp như vậy và bổ sung thêm điểm $$c$$ từ ý (a). Trường hợp 1 ($$f$$ hằng) là tầm thường.

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 31, Trường Đại học Sài Gòn, TP. Hồ Chí Minh, 31/3–5/4/2025, phần Đề thi chính thức và Hướng dẫn giải, Giải tích Bảng A. Một vài lỗi in và thiếu sót nhỏ trong hướng dẫn giải của kỷ yếu đã được chỉnh lý lại cho chính xác.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
