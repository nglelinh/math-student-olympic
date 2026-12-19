---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2024, Đại số Bảng B"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2024-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2024, Đại số Bảng B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 30, Trường Đại học Duy Tân, Đà Nẵng, 8–13/4/2024 &middot; Đề thi chính thức &middot; Đại số, Bảng B &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Đại số Bảng B gồm 5 bài. Dưới đây là đề bài và hướng dẫn giải của cả 5 bài theo kỷ yếu.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$a$$ là một số thực, $$A$$ là ma trận phụ thuộc vào $$a$$:

$$
A = \begin{pmatrix}
1 & a+1 & a+2 & 0 \\
a+3 & 1 & 0 & a+2 \\
a+2 & 0 & 1 & a+1 \\
0 & a+2 & a+3 & 1
\end{pmatrix}.
$$

(a) Tìm hạng của ma trận $$A$$ khi $$a = -1$$.

(b) Tìm tất cả các số thực $$a$$ sao cho $$A$$ có định thức dương.

(c) Biện luận số chiều của không gian nghiệm của hệ phương trình tuyến tính $$AX = 0$$ theo $$a$$. (Ở đây, $$X$$ là vectơ cột với các tọa độ lần lượt là $$x, y, z, t$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$A, B$$ là hai ma trận vuông sau:

$$
A = \begin{pmatrix} 0 & 2 \\ 1 & 0 \end{pmatrix}, \quad
B = \begin{pmatrix} 0 & -2 \\ -1 & 0 \end{pmatrix}.
$$

(a) Tìm một ma trận thực $$P$$ có cấp bằng 2, sao cho $$P^{-1}AP$$ là ma trận đường chéo.

(b) Tìm một ma trận thực $$R$$ có cấp bằng 2, định thức bằng 1, sao cho $$R^{-1}AR = B$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Có 200 con muỗi trong một căn hộ gồm 4 phòng với hệ thống cửa nối các phòng như hình vẽ.

<div style="text-align:center;margin:1rem 0;">
<svg width="260" height="190" viewBox="0 0 260 190" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Sơ đồ 4 phòng trong căn hộ">
  <rect x="10" y="10" width="240" height="170" fill="none" stroke="currentColor" stroke-width="2"/>
  <line x1="100" y1="10" x2="100" y2="25" stroke="currentColor" stroke-width="1.5"/>
  <line x1="92" y1="25" x2="108" y2="25" stroke="currentColor" stroke-width="1.5"/>
  <line x1="92" y1="45" x2="108" y2="45" stroke="currentColor" stroke-width="1.5"/>
  <line x1="100" y1="45" x2="100" y2="80" stroke="currentColor" stroke-width="1.5"/>
  <line x1="92" y1="80" x2="108" y2="80" stroke="currentColor" stroke-width="1.5"/>
  <line x1="92" y1="100" x2="108" y2="100" stroke="currentColor" stroke-width="1.5"/>
  <line x1="100" y1="100" x2="100" y2="140" stroke="currentColor" stroke-width="1.5"/>
  <line x1="92" y1="140" x2="108" y2="140" stroke="currentColor" stroke-width="1.5"/>
  <line x1="92" y1="160" x2="108" y2="160" stroke="currentColor" stroke-width="1.5"/>
  <line x1="100" y1="160" x2="100" y2="180" stroke="currentColor" stroke-width="1.5"/>
  <line x1="100" y1="62" x2="160" y2="62" stroke="currentColor" stroke-width="1.5"/>
  <line x1="160" y1="54" x2="160" y2="70" stroke="currentColor" stroke-width="1.5"/>
  <line x1="185" y1="54" x2="185" y2="70" stroke="currentColor" stroke-width="1.5"/>
  <line x1="185" y1="62" x2="250" y2="62" stroke="currentColor" stroke-width="1.5"/>
  <line x1="100" y1="125" x2="250" y2="125" stroke="currentColor" stroke-width="1.5"/>
  <text x="55" y="98" text-anchor="middle" font-size="14" fill="currentColor">Phòng 4</text>
  <text x="175" y="40" text-anchor="middle" font-size="14" fill="currentColor">Phòng 3</text>
  <text x="175" y="98" text-anchor="middle" font-size="14" fill="currentColor">Phòng 2</text>
  <text x="175" y="157" text-anchor="middle" font-size="14" fill="currentColor">Phòng 1</text>
</svg>
</div>

Biết rằng, mỗi phút, mỗi con muỗi chỉ ở lại trong phòng nó đang ở hoặc bay sang một phòng bên cạnh. Ngoài ra, người ta thống kê được rằng, với mỗi phòng, có 40% số muỗi ở lại phòng đó, còn trong số muỗi bay ra khỏi phòng thì số lượng muỗi bay sang mỗi phòng bên cạnh đó là bằng nhau. Chẳng hạn, trong số các con muỗi bay từ phòng 3 sang phòng khác, thì có một nửa sang phòng 2, một nửa sang phòng 4.

(a) Giả sử sau một phút số muỗi ở các phòng 1, phòng 2, phòng 3 và phòng 4 tương ứng là 24, 50, 52 và 74. Tìm số muỗi ở mỗi phòng tại thời điểm ban đầu.

(b) Gọi trạng thái *ổn định* là trạng thái mà kể từ đó trở đi số muỗi ở mỗi phòng đều không đổi. Tìm số lượng muỗi tương ứng của mỗi phòng tại trạng thái ổn định đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.**

(a) Có bao nhiêu cách chọn ra 3 viên gạch, mỗi viên từ một hàng trong hình sau đây, sao cho không có 2 viên gạch nào được lấy ra nằm kề nhau? (Hai viên gạch được gọi là kề nhau nếu có chung một phần của một cạnh.)

<div style="text-align:center;margin:1rem 0;">
<svg width="350" height="106" viewBox="0 0 350 106" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Bức tường gạch gồm 3 hàng, mỗi hàng 5 viên">
  <g fill="none" stroke="currentColor" stroke-width="1.2">
    <rect x="10" y="10" width="60" height="28"/><rect x="70" y="10" width="60" height="28"/><rect x="130" y="10" width="60" height="28"/><rect x="190" y="10" width="60" height="28"/><rect x="250" y="10" width="60" height="28"/>
    <rect x="40" y="38" width="60" height="28"/><rect x="100" y="38" width="60" height="28"/><rect x="160" y="38" width="60" height="28"/><rect x="220" y="38" width="60" height="28"/><rect x="280" y="38" width="60" height="28"/>
    <rect x="10" y="66" width="60" height="28"/><rect x="70" y="66" width="60" height="28"/><rect x="130" y="66" width="60" height="28"/><rect x="190" y="66" width="60" height="28"/><rect x="250" y="66" width="60" height="28"/>
  </g>
</svg>
</div>

(b) Có bao nhiêu cách chọn ra 4 viên gạch, mỗi viên từ một hàng trong hình sau đây, sao cho không có 2 viên gạch nào được lấy ra nằm kề nhau?

<div style="text-align:center;margin:1rem 0;">
<svg width="350" height="134" viewBox="0 0 350 134" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Bức tường gạch gồm 4 hàng, mỗi hàng 5 viên">
  <g fill="none" stroke="currentColor" stroke-width="1.2">
    <rect x="40" y="10" width="60" height="28"/><rect x="100" y="10" width="60" height="28"/><rect x="160" y="10" width="60" height="28"/><rect x="220" y="10" width="60" height="28"/><rect x="280" y="10" width="60" height="28"/>
    <rect x="10" y="38" width="60" height="28"/><rect x="70" y="38" width="60" height="28"/><rect x="130" y="38" width="60" height="28"/><rect x="190" y="38" width="60" height="28"/><rect x="250" y="38" width="60" height="28"/>
    <rect x="40" y="66" width="60" height="28"/><rect x="100" y="66" width="60" height="28"/><rect x="160" y="66" width="60" height="28"/><rect x="220" y="66" width="60" height="28"/><rect x="280" y="66" width="60" height="28"/>
    <rect x="10" y="94" width="60" height="28"/><rect x="70" y="94" width="60" height="28"/><rect x="130" y="94" width="60" height="28"/><rect x="190" y="94" width="60" height="28"/><rect x="250" y="94" width="60" height="28"/>
  </g>
</svg>
</div>
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Với $$x, y, z$$ là các số thực, đặt

$$
A(x, y, z) = \det \begin{pmatrix}
x & y & z \\
y & z & x \\
z & x & y
\end{pmatrix}.
$$

(a) Tìm một không gian con $$V$$ của $$\mathbb{R}^3$$ với $$\dim(V) = 2$$ thỏa mãn $$A(x, y, z) = 0$$ với mọi $$(x, y, z) \in V$$. Tìm một cơ sở của không gian $$V$$ vừa tìm được.

(b) Tồn tại hay không các số nguyên $$x, y, z$$ sao cho $$A(x, y, z) = 24$$?
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Hướng dẫn giải Bài 1</summary>

**(a)** Với $$a = -1$$ thì ma trận $$A$$ bằng

$$
A = \begin{pmatrix}
1 & 0 & 1 & 0 \\
2 & 1 & 0 & 1 \\
1 & 0 & 1 & 0 \\
0 & 1 & 2 & 1
\end{pmatrix}.
$$

Hạng của ma trận lúc này bằng 3.

**(b)** Dùng biến đổi sơ cấp hàng và khai triển Laplace ta có

$$
\begin{aligned}
\det(A) &= \det \begin{pmatrix}
1 & a+1 & a+2 & 0 \\
a+3 & 1 & 0 & a+2 \\
0 & a & a+3 & -1 \\
0 & a+2 & a+3 & 1
\end{pmatrix} \\
&= \det \begin{pmatrix}
1 & 0 & a+2 \\
a & a+3 & -1 \\
a+2 & a+3 & 1
\end{pmatrix} - (a+3)\det \begin{pmatrix}
a+1 & a+2 & 0 \\
a & a+3 & -1 \\
a+2 & a+3 & 1
\end{pmatrix} \\
&= 2(a+3) + (a+2)\bigl[a(a+3) - (a+2)(a+3)\bigr] \\
&\quad - (a+3)\bigl[2(a+3)(a+1) - (a+2)(2a+2)\bigr] \\
&= 2(a+3) - 2(a+2)(a+3) - (a+3)(2a+2) \\
&= -4(a+1)(a+3).
\end{aligned}
$$

Do đó định thức $$\det(A) > 0$$ khi và chỉ khi $$-3 < a < -1$$.

**(c)** Nếu $$a \ne -3, -1$$, thì $$\det(A) \ne 0$$. Do đó trong trường hợp này phương trình chỉ có nghiệm tầm thường, số chiều của không gian nghiệm tương ứng bằng 0.

Với $$a \in \{-1, -3\}$$, tính cụ thể được $$\operatorname{rank}(A) = 3$$. Số chiều của không gian nghiệm tương ứng bằng $$4 - \operatorname{rank}(A) = 1$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 2</summary>

**(a)** Hai ma trận $$A, B$$ cùng có đa thức đặc trưng là $$X^2 - 2$$, do đó cùng có giá trị riêng $$\pm\sqrt{2}$$.

Với $$\lambda_1 = \sqrt{2}$$, một vectơ riêng tương ứng của $$A$$ là $$\bigl(\sqrt{2}, 1\bigr)^T$$.

Với $$\lambda_2 = -\sqrt{2}$$, một vectơ riêng tương ứng của $$A$$ là $$\bigl(-\sqrt{2}, 1\bigr)^T$$.

Do đó với

$$
P = \begin{pmatrix} \sqrt{2} & -\sqrt{2} \\ 1 & 1 \end{pmatrix},
$$

ta có

$$
P^{-1}AP = \begin{pmatrix} \sqrt{2} & 0 \\ 0 & -\sqrt{2} \end{pmatrix}.
$$

**(b)** Điều kiện $$R^{-1}AR = B$$ tương đương $$AR = RB$$. Đặt

$$
R = \begin{pmatrix} a & b \\ c & d \end{pmatrix},
$$

suy ra điều kiện $$AR = RB$$ trở thành

$$
\begin{cases}
a = -d, \\
b = -2c.
\end{cases}
$$

Do đó tất cả các ma trận $$R$$ thỏa mãn đề bài là: $$R = \begin{pmatrix} a & -2c \\ c & -a \end{pmatrix}$$, với $$a, c \in \mathbb{R}$$ thỏa mãn $$-a^2 + 2c^2 = 1$$. Ví dụ về một ma trận như vậy cho bởi

$$
R = \begin{pmatrix} 1 & -2 \\ 1 & -1 \end{pmatrix}.
$$

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 3</summary>

**(a)** Gọi $$a_i$$ là số muỗi ban đầu tương ứng của phòng $$i \in \{1, 2, 3, 4\}$$. Từ giả thiết ta có hệ phương trình:

$$
\begin{cases}
0{,}4a_1 + 0{,}2a_4 = 24, \\
0{,}4a_2 + 0{,}3a_3 + 0{,}2a_4 = 50, \\
0{,}3a_2 + 0{,}4a_3 + 0{,}2a_4 = 52, \\
0{,}6a_1 + 0{,}3a_2 + 0{,}3a_3 + 0{,}4a_4 = 74.
\end{cases}
$$

Giải hệ phương trình này ta nhận được nghiệm $$(a_1, a_2, a_3, a_4)$$ với:

$$
a_1 = 20, \quad a_2 = 40, \quad a_3 = 60, \quad a_4 = 80.
$$

Vậy thời điểm ban đầu số muỗi của các phòng lần lượt là 20; 40; 60; 80.

**(b)** Gọi $$x_1, x_2, x_3, x_4$$ là số muỗi tương ứng của các phòng $$1, 2, 3, 4$$ ở trạng thái ổn định. Khi đó $$x_1 + x_2 + x_3 + x_4 = 200$$, và sau một phút số muỗi mỗi phòng tương ứng sẽ là $$x'_1, x'_2, x'_3, x'_4$$ trong đó

$$
\begin{cases}
x'_1 = 0{,}4x_1 + 0{,}2x_4, \\
x'_2 = 0{,}4x_2 + 0{,}3x_3 + 0{,}2x_4, \\
x'_3 = 0{,}3x_2 + 0{,}4x_3 + 0{,}2x_4, \\
x'_4 = 0{,}6x_1 + 0{,}3x_2 + 0{,}3x_3 + 0{,}4x_4.
\end{cases}
$$

Từ điều kiện trạng thái ổn định $$(x'_1, x'_2, x'_3, x'_4) = (x_1, x_2, x_3, x_4)$$ ta có

$$
(x_1, x_2, x_3, x_4) = \left(\frac{1}{3}a, \frac{2}{3}a, \frac{2}{3}a, a\right),
$$

với $$a$$ là một số nào đó. Kết hợp với điều kiện $$x_1 + x_2 + x_3 + x_4 = 200$$, suy ra số muỗi tương ứng của các phòng $$1, 2, 3, 4$$ ở trạng thái ổn định là 25; 50; 50; 75.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 4</summary>

**(a)** Ký hiệu các viên gạch ở hàng thứ 2 lần lượt là $$A, B, C, D, E$$.

<div style="text-align:center;margin:1rem 0;">
<svg width="350" height="106" viewBox="0 0 350 106" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Bức tường gạch 3 hàng có gắn nhãn A, B, C, D, E ở hàng 2">
  <g fill="none" stroke="currentColor" stroke-width="1.2">
    <rect x="10" y="10" width="60" height="28"/><rect x="70" y="10" width="60" height="28"/><rect x="130" y="10" width="60" height="28"/><rect x="190" y="10" width="60" height="28"/><rect x="250" y="10" width="60" height="28"/>
    <rect x="40" y="38" width="60" height="28"/><rect x="100" y="38" width="60" height="28"/><rect x="160" y="38" width="60" height="28"/><rect x="220" y="38" width="60" height="28"/><rect x="280" y="38" width="60" height="28"/>
    <rect x="10" y="66" width="60" height="28"/><rect x="70" y="66" width="60" height="28"/><rect x="130" y="66" width="60" height="28"/><rect x="190" y="66" width="60" height="28"/><rect x="250" y="66" width="60" height="28"/>
  </g>
  <g font-size="13" font-style="italic" text-anchor="middle" fill="currentColor">
    <text x="70" y="57">A</text><text x="130" y="57">B</text><text x="190" y="57">C</text><text x="250" y="57">D</text><text x="310" y="57">E</text>
  </g>
</svg>
</div>

Nhận thấy một trong các viên gạch $$A, B, C, D, E$$ phải được chọn.

Với viên gạch $$A$$, có 3 cách chọn một viên gạch ở hàng 1 không kề với $$A$$. Tương tự, có 3 cách chọn một viên gạch ở hàng 3 không kề với $$A$$. Suy ra có $$3 \times 3 = 9$$ cách chọn ra ba viên gạch không kề nhau, một từ mỗi hàng, trong đó viên ở hàng 2 là $$A$$.

Với viên gạch $$B$$, có 3 cách chọn một viên gạch ở hàng 1 không kề với $$B$$. Tương tự, có 3 cách chọn một viên gạch ở hàng 3 không kề với $$B$$. Suy ra có $$3 \times 3 = 9$$ cách chọn ra ba viên gạch không kề nhau, một từ mỗi hàng, trong đó viên ở hàng 2 là $$B$$.

Với các tính toán tương tự,

- Có $$3 \times 3 = 9$$ cách chọn ba viên gạch không kề nhau, một từ mỗi hàng, trong đó viên ở hàng 2 là $$C$$.
- Có $$3 \times 3 = 9$$ cách chọn ba viên gạch không kề nhau, một từ mỗi hàng, trong đó viên ở hàng 2 là $$D$$.
- Có $$4 \times 4 = 16$$ cách chọn ba viên gạch không kề nhau, một từ mỗi hàng, trong đó viên ở hàng 2 là $$E$$.

Vì thế tổng số các cách chọn là

$$
9 + 9 + 9 + 9 + 16 = 52.
$$

**(b)** Ký hiệu các viên gạch ở hàng 2 là $$K, H, L, M, N$$ và ở hàng 3 là $$X, Y, Z, T, U$$.

<div style="text-align:center;margin:1rem 0;">
<svg width="350" height="134" viewBox="0 0 350 134" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Bức tường gạch 4 hàng có gắn nhãn hàng 2 và hàng 3">
  <g fill="none" stroke="currentColor" stroke-width="1.2">
    <rect x="40" y="10" width="60" height="28"/><rect x="100" y="10" width="60" height="28"/><rect x="160" y="10" width="60" height="28"/><rect x="220" y="10" width="60" height="28"/><rect x="280" y="10" width="60" height="28"/>
    <rect x="10" y="38" width="60" height="28"/><rect x="70" y="38" width="60" height="28"/><rect x="130" y="38" width="60" height="28"/><rect x="190" y="38" width="60" height="28"/><rect x="250" y="38" width="60" height="28"/>
    <rect x="40" y="66" width="60" height="28"/><rect x="100" y="66" width="60" height="28"/><rect x="160" y="66" width="60" height="28"/><rect x="220" y="66" width="60" height="28"/><rect x="280" y="66" width="60" height="28"/>
    <rect x="10" y="94" width="60" height="28"/><rect x="70" y="94" width="60" height="28"/><rect x="130" y="94" width="60" height="28"/><rect x="190" y="94" width="60" height="28"/><rect x="250" y="94" width="60" height="28"/>
  </g>
  <g font-size="13" font-style="italic" text-anchor="middle" fill="currentColor">
    <text x="40" y="57">K</text><text x="100" y="57">H</text><text x="160" y="57">L</text><text x="220" y="57">M</text><text x="280" y="57">N</text>
    <text x="70" y="85">X</text><text x="130" y="85">Y</text><text x="190" y="85">Z</text><text x="250" y="85">T</text><text x="310" y="85">U</text>
  </g>
</svg>
</div>

Để lấy ra các viên gạch ở hàng 2 và hàng 3, ta có các cách sau: $$KY, KZ, KT, KU$$, $$HZ, HT, HU$$, $$LX, LT, LU$$, $$MX, MY, MU$$, $$NX, NY, NZ$$.

Gọi $$k$$ (tương ứng $$h, l, m, n$$) là số cách chọn ra một viên gạch ở hàng 1 không kề với $$K$$ (tương ứng $$H, L, M, N$$).

Tương tự, gọi $$x$$ (tương ứng $$y, z, t, u$$) là số cách chọn ra một viên gạch ở hàng 4 không kề với $$X$$ (tương ứng $$Y, Z, T, U$$).

Khi đó số cách chọn ra 4 viên gạch từ mỗi hàng, trong đó các viên ở hàng 2, 3 tương ứng là $$P, Q$$, với $$P \in \{K, H, L, M, N\}$$, $$Q \in \{X, Y, Z, T, U\}$$ bằng $$pq$$. (Ví dụ, $$P = K, Q = Y$$, thì số cách chọn là $$ky$$.)

Dễ thấy,

$$
k = u = 4, \quad h = l = m = n = x = y = z = t = 3.
$$

Vì thế số các cách chọn ra 4 viên gạch thỏa mãn bài toán bằng

$$
\begin{aligned}
& ky + kz + kt + ku + hz + ht + hu + lx + lt + lu + mx + my + mu + nx + ny + nz \\
&\quad = 4 \cdot 3 + 4 \cdot 3 + 4 \cdot 3 + 4 \cdot 4 + 3 \cdot 3 + 3 \cdot 3 + 3 \cdot 4 + 3 \cdot 3 + 3 \cdot 3 + 3 \cdot 4 + 3 \cdot 3 \\
&\qquad + 3 \cdot 3 + 3 \cdot 4 + 3 \cdot 3 + 3 \cdot 3 + 3 \cdot 3 \\
&\quad = 9 \cdot 3 \cdot 3 + 6 \cdot 4 \cdot 3 + 4 \cdot 4 = 81 + 72 + 16 = 169.
\end{aligned}
$$

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 5</summary>

**(a)** Dùng khai triển Laplace ta có

$$
\begin{aligned}
\det(A) &= -(x^3 + y^3 + z^3) + 3xyz \\
&= -(x + y + z)(x^2 + y^2 + z^2 - xy - yz - zx).
\end{aligned}
$$

Như vậy $$\det(A) = 0$$ khi và chỉ khi $$x + y + z = 0$$ hoặc $$x^2 + y^2 + z^2 - xy - yz - zx = 0$$. Điều kiện sau tương đương $$x = y = z$$. Do đó không gian con cần tìm $$V$$ với số chiều 2 là tập nghiệm của phương trình $$x + y + z = 0$$. Một cơ sở của nó là $$\bigl((-1, 1, 0); (-1, 0, 1)\bigr)$$.

**(b)** Giả sử $$x, y, z \in \mathbb{Z}$$ thỏa mãn $$A(x, y, z) = 24$$. Thế thì

$$
-(x + y + z)(x^2 + y^2 + z^2 - xy - yz - zx) = 24.
$$

Do đó một trong hai số $$x + y + z$$ và $$x^2 + y^2 + z^2 - xy - yz - zx$$ phải chia hết cho 3. Mặt khác

$$
x^2 + y^2 + z^2 - xy - yz - zx = (x + y + z)^2 - 3(xy + yz + zx).
$$

Thế thì $$x + y + z$$ và $$x^2 + y^2 + z^2 - xy - yz - zx$$ cùng chia hết cho 3. Lúc này tích của hai số sẽ chia hết cho 9. Tuy nhiên 24 không chia hết cho 9, nên điều này vô lý. Từ đó suy ra không tồn tại các số nguyên $$x, y, z$$ thỏa mãn đề bài.

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 30, Trường Đại học Duy Tân, Đà Nẵng, 8–13/4/2024, phần Đề thi chính thức và Hướng dẫn giải, Đại số Bảng B. Một vài lỗi in nhỏ trong hướng dẫn giải của kỷ yếu đã được sửa lại cho đúng.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
