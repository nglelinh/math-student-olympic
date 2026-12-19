---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2017, Đại số Bảng A"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2017-dai-so-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2017, Đại số Bảng A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 25, Trường Đại học Phú Yên, Phú Yên, 10–16/4/2017 &middot; Đề thi chính thức &middot; Đại số, Bảng A &middot; 4 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Đại số Bảng A gồm 4 bài. Dưới đây là đề bài và hướng dẫn giải của cả 4 bài theo kỷ yếu.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho dãy số $$(x_n)$$ được xác định như sau: $$x_1 = 3$$, $$x_2 = 7$$ và $$x_n$$, $$n \geqslant 3$$, là định thức của ma trận vuông cấp $$n$$ như sau

$$
x_n = \begin{vmatrix}
3 & 2 & 0 & 0 & \ldots & 0 & 0 & 0 \\
1 & 3 & 2 & 0 & \ldots & 0 & 0 & 0 \\
0 & 1 & 3 & 2 & \ldots & 0 & 0 & 0 \\
0 & 0 & 1 & 3 & \ldots & 0 & 0 & 0 \\
\vdots & \vdots & \vdots & \vdots & \ddots & \vdots & \vdots & \vdots \\
0 & 0 & 0 & 0 & \ldots & 3 & 2 & 0 \\
0 & 0 & 0 & 0 & \ldots & 1 & 3 & 2 \\
0 & 0 & 0 & 0 & \ldots & 0 & 1 & 3
\end{vmatrix}.
$$

(a) *(2 điểm)* Tính $$x_5$$.

(b) *(3 điểm)* Chứng minh rằng $$x_n = 3x_{n-1} - 2x_{n-2}$$ với mọi $$n \geqslant 3$$.

(c) *(3 điểm)* Chứng minh rằng với mọi $$n > 0$$, $$x_n + 1$$ là một số tự nhiên và là lũy thừa của 2.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** *(8 điểm)* Trong một thành phố nọ có một hệ thống đường một chiều như trong Hình 1, trong đó $$A, B, C, D, E, F$$ là các giao lộ, $$A_0, B_0, C_0, D_0, D_1, E_0, F_0$$ là các lối vào hoặc ra khỏi hệ thống đó, mũi tên chỉ chiều của đường. Người ta đếm số lượng xe vào và ra khỏi hệ thống này trong một ngày và thấy: Có 800 xe vào lối $$A_0$$, 400 xe ra khỏi hệ thống qua lối $$B_0$$, 600 xe ra lối $$C_0$$, 1600 xe vào lối $$D_0$$ và 400 xe ra lối $$D_1$$, 400 xe ra lối $$E_0$$ và 600 xe ra lối $$F_0$$. Người ta cũng quan sát thấy số lượt xe đi trên đoạn đường $$AB$$ nhiều gấp đôi số lượt xe đi trên đoạn $$EF$$; số lượt xe đi trên đoạn đường $$DE$$ nhiều gấp rưỡi số lượt xe đi trên đoạn đường $$BC$$. Giả sử các xe vào hệ thống đều ra khỏi hệ thống trong thời gian đó. Hỏi trong ngày hôm đó đã có bao nhiêu lượt xe đi qua các đoạn đường $$AB, BC, CD, EB$$ và $$AF$$?

<div style="text-align:center;margin:1rem 0">
<svg viewBox="0 0 460 215" width="420" style="max-width:100%;height:auto" role="img" aria-label="Hình 1: Hệ thống đường một chiều">
  <defs>
    <marker id="arrA2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor"/>
    </marker>
  </defs>
  <g stroke="currentColor" stroke-width="1.3" fill="none">
    <!-- Top row: A0 -> A -> B -> C -> C0 -->
    <line x1="40" y1="75" x2="105" y2="75" marker-end="url(#arrA2)"/>
    <line x1="105" y1="75" x2="195" y2="75" marker-end="url(#arrA2)"/>
    <line x1="195" y1="75" x2="315" y2="75" marker-end="url(#arrA2)"/>
    <line x1="315" y1="75" x2="385" y2="75" marker-end="url(#arrA2)"/>
    <!-- Bottom row: F0 <- F <- E <- D <- D0 -->
    <line x1="105" y1="145" x2="40" y2="145" marker-end="url(#arrA2)"/>
    <line x1="195" y1="145" x2="105" y2="145" marker-end="url(#arrA2)"/>
    <line x1="315" y1="145" x2="195" y2="145" marker-end="url(#arrA2)"/>
    <line x1="385" y1="145" x2="315" y2="145" marker-end="url(#arrA2)"/>
    <!-- Vertical edges -->
    <line x1="105" y1="75" x2="105" y2="145" marker-end="url(#arrA2)"/>
    <line x1="195" y1="75" x2="195" y2="25" marker-end="url(#arrA2)"/>
    <line x1="195" y1="145" x2="195" y2="75" marker-end="url(#arrA2)"/>
    <line x1="195" y1="145" x2="195" y2="195" marker-end="url(#arrA2)"/>
    <line x1="315" y1="75" x2="315" y2="145" marker-end="url(#arrA2)"/>
    <line x1="315" y1="145" x2="315" y2="195" marker-end="url(#arrA2)"/>
  </g>
  <!-- Nodes -->
  <g fill="currentColor">
    <circle cx="105" cy="75" r="3"/>
    <circle cx="195" cy="75" r="3"/>
    <circle cx="315" cy="75" r="3"/>
    <circle cx="105" cy="145" r="3"/>
    <circle cx="195" cy="145" r="3"/>
    <circle cx="315" cy="145" r="3"/>
    <circle cx="40" cy="75" r="2"/>
    <circle cx="385" cy="75" r="2"/>
    <circle cx="40" cy="145" r="2"/>
    <circle cx="385" cy="145" r="2"/>
    <circle cx="195" cy="25" r="2"/>
    <circle cx="195" cy="195" r="2"/>
    <circle cx="315" cy="195" r="2"/>
  </g>
  <!-- Labels -->
  <g fill="currentColor" font-family="serif" font-size="13">
    <text x="10" y="79">800</text>
    <text x="48" y="92" font-style="italic">A₀</text>
    <text x="100" y="64" font-style="italic">A</text>
    <text x="183" y="18">400</text>
    <text x="202" y="34" font-style="italic">B₀</text>
    <text x="202" y="92" font-style="italic">B</text>
    <text x="310" y="64" font-style="italic">C</text>
    <text x="357" y="65" font-style="italic">C₀</text>
    <text x="394" y="79">600</text>
    <text x="10" y="149">600</text>
    <text x="48" y="162" font-style="italic">F₀</text>
    <text x="100" y="165" font-style="italic">F</text>
    <text x="202" y="137" font-style="italic">E</text>
    <text x="202" y="191" font-style="italic">E₀</text>
    <text x="183" y="210">400</text>
    <text x="300" y="137" font-style="italic">D</text>
    <text x="357" y="162" font-style="italic">D₀</text>
    <text x="394" y="149">1600</text>
    <text x="322" y="191" font-style="italic">D₁</text>
    <text x="303" y="210">400</text>
  </g>
</svg>
<div style="font-size:.9em;margin-top:.2rem">Hình 1</div>
</div>
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Ông $$V$$ trồng 30 cây xoan dọc theo rìa xung quanh một mảnh vườn $$20\,\text{m} \times 40\,\text{m}$$ (xem Hình 2, cạnh dài $$AD = BC = 40\,\text{m}$$), khoảng cách giữa hai cây cạnh nhau là $$4\,\text{m}$$. Đến khi cây đủ độ tuổi khai thác, ông $$V$$ muốn chặt một số cây để bán. Hỏi ông $$V$$ có bao nhiêu phương án chặt cây nếu:

(a) *(3 điểm)* Ông $$V$$ muốn chặt 2 cây không cạnh nhau trong số 11 cây trên cạnh $$BC$$?

(b) *(4 điểm)* Ông $$V$$ muốn chặt 4 cây trong số 30 cây mà không có 3 cây liên tiếp nào bị chặt?

(c) *(2 điểm)* Ông $$V$$ muốn chặt 5 cây trong số 30 cây mà giữa hai cây bị chặt bất kì (tính cả thuận và ngược chiều kim đồng hồ) luôn có ít nhất hai cây không bị chặt?

<div style="text-align:center;margin:1rem 0">
<svg viewBox="0 0 380 185" width="340" style="max-width:100%;height:auto" role="img" aria-label="Hình 2: Mảnh vườn 20m x 40m với 30 cây xoan">
  <rect x="40" y="25" width="300" height="120" fill="rgba(127,127,127,.08)" stroke="currentColor" stroke-width="1.2"/>
  <g fill="currentColor">
    <!-- Top edge AD: 11 dots -->
    <circle cx="40" cy="25" r="3"/><circle cx="70" cy="25" r="3"/><circle cx="100" cy="25" r="3"/><circle cx="130" cy="25" r="3"/><circle cx="160" cy="25" r="3"/><circle cx="190" cy="25" r="3"/><circle cx="220" cy="25" r="3"/><circle cx="250" cy="25" r="3"/><circle cx="280" cy="25" r="3"/><circle cx="310" cy="25" r="3"/><circle cx="340" cy="25" r="3"/>
    <!-- Bottom edge BC: 11 dots -->
    <circle cx="40" cy="145" r="3"/><circle cx="70" cy="145" r="3"/><circle cx="100" cy="145" r="3"/><circle cx="130" cy="145" r="3"/><circle cx="160" cy="145" r="3"/><circle cx="190" cy="145" r="3"/><circle cx="220" cy="145" r="3"/><circle cx="250" cy="145" r="3"/><circle cx="280" cy="145" r="3"/><circle cx="310" cy="145" r="3"/><circle cx="340" cy="145" r="3"/>
    <!-- Left edge AB inner: 4 dots -->
    <circle cx="40" cy="49" r="3"/><circle cx="40" cy="73" r="3"/><circle cx="40" cy="97" r="3"/><circle cx="40" cy="121" r="3"/>
    <!-- Right edge DC inner: 4 dots -->
    <circle cx="340" cy="49" r="3"/><circle cx="340" cy="73" r="3"/><circle cx="340" cy="97" r="3"/><circle cx="340" cy="121" r="3"/>
  </g>
  <g fill="currentColor" font-family="serif" font-size="14">
    <text x="20" y="29">A</text>
    <text x="350" y="29">D</text>
    <text x="20" y="150">B</text>
    <text x="350" y="150">C</text>
  </g>
</svg>
<div style="font-size:.9em;margin-top:.2rem">Hình 2</div>
</div>
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$n$$ là một số tự nhiên. Xét đa thức với hệ số thực $$P(x)$$ khác hằng và thỏa mãn: tồn tại các số thực $$x_1 < x_2 < \ldots < x_n$$ sao cho $$P(x_k) \leqslant 0$$ với $$k$$ lẻ và $$P(x_k) \geqslant 0$$ với $$k$$ chẵn, $$1 \leqslant k \leqslant n$$. Hỏi đa thức $$P(x)$$ có thể có bậc nhỏ nhất bằng bao nhiêu trong các trường hợp sau:

(a) *(2 điểm)* $$n = 3$$.

(b) *(3 điểm)* $$n = 2017$$.
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Hướng dẫn giải Bài 1</summary>

**(a)** Ta tính được $$x_3 = 15$$, $$x_4 = 31$$ và $$x_5 = 63$$.

**(b)** Bằng cách khai triển Laplace theo hàng đầu tiên ta thu được

$$
x_n = 3 \begin{vmatrix}
3 & 2 & 0 & \ldots & 0 & 0 & 0 \\
1 & 3 & 2 & \ldots & 0 & 0 & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots & \vdots & \vdots \\
0 & 0 & 0 & \ldots & 3 & 2 & 0 \\
0 & 0 & 0 & \ldots & 1 & 3 & 2 \\
0 & 0 & 0 & \ldots & 0 & 1 & 3
\end{vmatrix}
- 2 \begin{vmatrix}
1 & 2 & 0 & 0 & \ldots & 0 & 0 & 0 \\
0 & 3 & 2 & 0 & \ldots & 0 & 0 & 0 \\
0 & 1 & 3 & 2 & \ldots & 0 & 0 & 0 \\
\vdots & \vdots & \vdots & \vdots & \ddots & \vdots & \vdots & \vdots \\
0 & 0 & 0 & 0 & \ldots & 1 & 3 & 2 \\
0 & 0 & 0 & 0 & \ldots & 0 & 1 & 3
\end{vmatrix}.
$$

Định thức thứ nhất bằng $$x_{n-1}$$ còn định thức thứ hai (khai triển theo cột đầu tiên) bằng $$x_{n-2}$$. Vậy

$$
x_n = 3x_{n-1} - 2x_{n-2}.
$$

**(c)** Từ quan hệ $$x_n = 3x_{n-1} - 2x_{n-2}$$ ta suy ra $$x_n - x_{n-1} = 2(x_{n-1} - x_{n-2})$$. Như vậy,

$$
\begin{aligned}
x_n - x_{n-1} &= 2(x_{n-1} - x_{n-2}) \\
&= 4(x_{n-2} - x_{n-3}) \\
&= \cdots \\
&= 2^{n-2}(x_2 - x_1) \\
&= 2^{n-2}(7 - 3) = 2^n.
\end{aligned}
$$

Suy ra

$$
x_n - 3 = x_n - x_1 = (x_n - x_{n-1}) + \cdots + (x_2 - x_1) = 2^n + \cdots + 2^2
$$

và do đó $$x_n = 2^n + \cdots + 2^2 + 2 + 1 = 2^{n+1} - 1$$, hay

$$
x_n + 1 = 2^{n+1},
$$

với mọi $$n > 0$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 2</summary>

Gọi số lượt xe đã qua các đoạn đường $$AB, BC, CD, DE, EB, EF$$ và $$AF$$ lần lượt là $$x, y, z, t, u, w, v$$.

Phân tích tại từng giao lộ, ta có các phương trình sau:

$$
\begin{cases}
x + v = 800 & (\text{giao lộ } A) \\
x + u = y + 400 & (\text{giao lộ } B) \\
z + 600 = y & (\text{giao lộ } C) \\
t + 400 = z + 1600 & (\text{giao lộ } D) \\
u + w = t - 400 & (\text{giao lộ } E) \\
v + w = 600 & (\text{giao lộ } F)
\end{cases}
$$

Giải hệ phương trình này cho ta:

$$
\begin{cases}
x = w + 200 \\
v = -w + 600 \\
u = z - w + 800 \\
t = z + 1200 \\
y = z + 600
\end{cases}
$$

Kết hợp với các quan sát $$x = 2w$$ và $$t = 1{,}5\, y$$ ta được:

$$
\begin{cases}
x = 400 \\
y = 1200 \\
z = 600 \\
t = 1800 \\
u = 1200 \\
v = 400 \\
w = 200.
\end{cases}
$$

Vậy số lượt xe đi qua các đoạn đường $$AB, BC, CD, EB$$ và $$AF$$ lần lượt là $$400, 1200, 600, 1200$$ và $$400$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 3</summary>

**(a)** Có $$\binom{11}{2} = 55$$ cách chọn ra 2 cây trong số 11 cây. Dễ thấy có 10 cách chặt 2 cây liên tiếp trong số 11 cây đó. Như vậy, có tất cả $$55 - 10 = 45$$ cách chặt cây thỏa mãn yêu cầu.

**(b)** Có $$\binom{30}{4}$$ cách chặt 4 cây bất kì từ 30 cây. Rõ ràng có đúng 30 cách chặt đi 4 cây sao cho cả 4 cây là cạnh nhau. Ta đếm số các cách chặt đi 4 cây sao cho trong số 4 cây bị chặt có đúng 3 cây kề nhau. Có cả thảy 30 cách chặt đi 3 cây liên tiếp. Với mỗi cách chặt đi 3 cây như vậy có đúng 25 cách chặt đi cây thứ 4 sao cho cây này không kề với 3 cây đã bị chặt. Như vậy, có tổng cộng $$30 \times 25$$ cách chặt đi 4 cây trong đó có đúng 3 cây kề nhau. Suy ra số các cách chặt đi 4 cây cần tìm là

$$
\binom{30}{4} - 30 - 30 \times 25 = 27405 - 30 - 750 = 26625.
$$

**(c)** Đánh dấu 2 cây liên tiếp bất kì. Có 2 khả năng:

- *Một trong hai cây được đánh dấu bị chặt.* Trong trường hợp này, ta không được phép chặt đi cây nào trong 2 cây bên cạnh cây đã chặt đi này cũng như 2 cây kế tiếp chúng. Như vậy, ông $$V$$ cần chặt đi 4 cây trong số 25 cây còn lại sao cho giữa 2 cây bất kì có ít nhất 2 cây không bị chặt. Đánh số các cây này từ 1 đến 25. Thế thì số các cách cần tìm chính bằng số các bộ số nguyên dương $$1 \leqslant a < b < c < d \leqslant 25$$ sao cho $$b - a > 2$$, $$c - b > 2$$, $$d - c > 2$$. Số các bộ như vậy tương ứng 1–1 với số các bộ số nguyên $$1 \leqslant a' < b' < c' < d' \leqslant 19$$ qua các song ánh $$(a, b, c, d) \mapsto (a, b - 2, c - 4, d - 6)$$ và $$(a', b', c', d') \mapsto (a', b' + 2, c' + 4, d' + 6)$$. Có $$\binom{19}{4}$$ bộ $$(a', b', c', d')$$ như vậy. Do các cách chặt cây này khác nhau, số cách chặt cây trong trường hợp này là $$2 \times \binom{19}{4}$$, trong đó 2 tương ứng với hai cách chặt đi cây đầu tiên trong số hai cây đánh dấu.

- *Cả 2 cây được đánh dấu không bị chặt.* Trong trường hợp này, ông $$V$$ cần chặt đi 5 cây trong số 28 cây còn lại sao cho giữa 2 cây bị chặt bất kì còn ít nhất 2 cây nữa. Tương tự như trên, số các cách chặt cây như vậy bằng số các bộ số nguyên $$1 \leqslant a < b < c < d < e \leqslant 28$$ sao cho $$b - a > 2$$, $$c - b > 2$$, $$d - c > 2$$, $$e - d > 2$$, và bằng số các bộ số nguyên $$1 \leqslant a' < b' < c' < d' < e' \leqslant 20$$ (qua song ánh $$(a, b, c, d, e) \mapsto (a, b - 2, c - 4, d - 6, e - 8)$$), do đó bằng $$\binom{20}{5}$$.

Như vậy, số cách chặt cây cần tìm bằng

$$
2 \times \binom{19}{4} + \binom{20}{5} = 7752 + 15504 = 23256.
$$

*(Ghi chú biên tập: Trong kỷ yếu gốc có lỗi in nhầm ở trường hợp thứ hai khi viết chặn trên là $$17$$ thay vì $$20$$, dẫn đến đáp số in sai là $$\binom{17}{5} = 6188$$ và tổng $$13940$$. Ngoài ra ở trường hợp thứ nhất kỷ yếu in nhầm $$c - a > 2$$ thay cho $$c - b > 2$$. Đáp số đúng là $$2\binom{19}{4} + \binom{20}{5} = \frac{30}{5}\binom{19}{4} = 23256$$.)*

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 4</summary>

**(a)** $$n = 3$$: Dễ tìm được đa thức bậc 2 thỏa mãn điều kiện của bài toán, ví dụ $$P(x) = -(x - 1)(x - 2)$$, với $$x_1 = 1$$, $$x_3 = 2$$ và $$x_2 = \dfrac{3}{2}$$. Do đó nếu $$P(x)$$ là đa thức có bậc nhỏ nhất thỏa mãn các điều kiện thì $$\deg P(x) \leqslant 2$$. Nếu $$\deg P(x) = 1$$ thì hiển nhiên không tồn tại $$x_1, x_2, x_3$$ như vậy. Vậy $$\deg P(x) = 2$$.

**(b)** Đáp số: $$2016$$. Ta sẽ giải bài toán tổng quát với 2017 được thay bởi $$n \geqslant 2$$. Việc tồn tại đa thức bậc $$n - 1$$ thỏa mãn giả thiết là hiển nhiên, ví dụ xét đa thức

$$
H(x) = -(x - 1)(x - 2)\ldots(x - 2017).
$$

Ta sẽ chỉ ra rằng nếu $$P(x)$$ thỏa mãn điều kiện bài ra thì $$\deg(P) \geqslant n - 1$$.

*Cách 1.* Với $$n = 2$$ khẳng định là hiển nhiên ($$P(x)$$ khác hằng). Giả định $$n \geqslant 3$$. Ta có quan sát sau đây:

*Sự kiện.* Cho đa thức $$Q(x) \not\equiv 0$$ sao cho $$Q(a) \leqslant 0 \leqslant Q(b)$$ với $$a < b$$ nào đó. Khi đó tồn tại $$c \in (a, b)$$ sao cho $$Q'(c) > 0$$.

Thật vậy, nếu $$Q'(x) \leqslant 0$$ trên khoảng $$(a, b)$$ thì hàm $$Q(x)$$ nghịch biến trên khoảng này, do đó $$Q(a) \geqslant Q(b)$$. Theo giả thiết ta phải có $$Q(x)$$ đồng nhất bằng 0 trên $$[a, b]$$, vô lý. Vậy tồn tại $$c$$ sao cho $$Q'(c) > 0$$.

Ứng dụng vào bài toán: theo giả thiết và quan sát trên, tồn tại các số $$c_i \in (x_i, x_{i+1})$$, $$i = 1, 2, \ldots, n - 1$$ sao cho $$P'(c_1) > 0$$, $$P'(c_2) < 0$$, $$\ldots$$ Từ đó, giữa các số $$c_i$$ và $$c_{i+1}$$ tồn tại số $$d_i$$ sao cho $$P'(d_i) = 0$$, với $$i = 1, 2, \ldots, n - 2$$. Vậy $$P'(x)$$ có ít nhất $$n - 2$$ nghiệm. Từ đó $$P(x)$$ có bậc lớn hơn hoặc bằng $$n - 1$$.

*Cách 2.* Chứng minh bằng quy nạp theo $$n$$. Với $$n = 2$$ khẳng định là hiển nhiên. Giả sử khẳng định đúng tới $$n - 1 \geqslant 2$$. Ta chứng minh khẳng định đúng với $$n$$.

- *Trường hợp 1:* $$P(x_1) = 0$$. Xét đa thức $$Q(x) = -P(x)/(x - x_1)$$. Khi đó $$Q(x)$$ thỏa mãn giả thiết quy nạp cho $$n - 1$$ ($$Q(x)$$ không thể là hằng số vì khi đó $$P(x)$$ có bậc 1 không thỏa mãn giả thiết quy nạp cho $$n \geqslant 3$$). Từ đó $$Q(x)$$ có bậc ít nhất $$n - 2$$, ta có đpcm.

- *Trường hợp 2:* $$P(x_1) < 0$$ và $$P(x_2) > 0$$. Khi đó tồn tại $$c \in (x_1, x_2)$$ sao cho $$P(c) = 0$$, vậy ta có thể thay $$x_1$$ bởi $$c$$ và bài toán quy về trường hợp 1.

- *Trường hợp 3:* $$P(x_1) < 0$$ và $$P(x_2) = 0$$. Nếu tồn tại $$c < x_2$$ để $$P(x) = 0$$ thì ta có thể thay $$x_1$$ bởi $$c$$ và quy về trường hợp 1. Nếu tồn tại $$x_1 < c < x_2$$ để $$P(c) > 0$$ thì ta thay $$x_2$$ bởi $$c$$ và quy về trường hợp 2. Vậy ta có thể giả thiết $$P(x) \leqslant 0$$ trong lân cận của $$x_2$$. Từ đó $$x_2$$ là nghiệm bội. Xét $$Q(x) = -P(x)/(x - x_2)$$. Đa thức này thỏa mãn giả thiết quy nạp với các điểm $$x_2, \ldots, x_n$$. Từ đó ta có đpcm.

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 25, Trường Đại học Phú Yên, Phú Yên, 10–16/4/2017, phần Đề thi chính thức và Đáp án, Đại số Bảng A. Một vài lỗi in trong hướng dẫn giải của kỷ yếu (đặc biệt ở Bài 3c) đã được sửa lại cho đúng.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
