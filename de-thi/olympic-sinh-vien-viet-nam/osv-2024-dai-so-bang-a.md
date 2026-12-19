---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2024, Đại số Bảng A"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2024-dai-so-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2024, Đại số Bảng A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 30, Trường Đại học Duy Tân, Đà Nẵng, 8–13/4/2024 &middot; Đề thi chính thức &middot; Đại số, Bảng A &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Đại số Bảng A gồm 5 bài. Dưới đây là đề bài và hướng dẫn giải của cả 5 bài theo kỷ yếu.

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
**Bài 2.** Có 200 con muỗi trong một căn hộ gồm 4 phòng với hệ thống cửa nối các phòng như hình vẽ.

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
**Bài 3.** Cho $$P(x)$$ là một đa thức với hệ số thực thỏa mãn $$(x - 1)P(x + 1) = (x + 2)P(x)$$.

(a) Chứng minh rằng $$P(x)$$ có ít nhất 3 nghiệm thực phân biệt.

(b) Tìm tất cả các đa thức $$P(x)$$ với hệ số thực thỏa mãn điều kiện trên.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Với $$x, y, z$$ là các số thực, đặt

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

<div class="textbook-statement" markdown="1">
**Bài 5.** Cặp ma trận thực, vuông cùng cấp $$(A, B)$$, được gọi là *tốt* nếu cả hai đều khả nghịch, và thỏa mãn $$AB - BA = B^2 A$$.

(a) Chứng minh rằng nếu $$(A, B)$$ là một cặp ma trận tốt, thì

$$
B = A^{-1}\bigl(B^2 + B\bigr)A.
$$

(b) Tìm một cặp ma trận tốt $$(A, B)$$ với cấp của mỗi ma trận đều bằng 2.

(c) Tìm tất cả các số nguyên dương $$n$$ sao cho tồn tại ít nhất một cặp ma trận tốt $$(A, B)$$ với cấp của mỗi ma trận đều bằng $$n$$.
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
<summary>Hướng dẫn giải Bài 3</summary>

**(a)** Thay $$x = 1$$ vào giả thiết ta có $$0 \cdot P(1) = 3 \cdot P(1)$$. Do đó $$P(1) = 0$$. Lại thay $$x = 0$$ ta có $$2 \cdot P(0) = (-1) \cdot P(1)$$. Kết hợp với $$P(1) = 0$$, suy ra $$P(0) = 0$$. Lại thay $$x = -1$$ và kết hợp với $$P(0) = 0$$, suy ra $$P(-1) = 0$$. Do đó đa thức $$P(x)$$ có ít nhất ba nghiệm thực là $$1, 0, -1$$.

**(b)** Từ phần (a) suy ra $$P(x) = x(x - 1)(x + 1)G(x)$$, với $$G(x)$$ là một đa thức nào đó với hệ số thực. Thay vào đẳng thức ban đầu ta được:

$$
x(x - 1)(x + 1)(x + 2)G(x + 1) = (x + 2)x(x - 1)(x + 1)G(x).
$$

Từ đó suy ra $$G(x) = G(x + 1)$$ với mọi $$x \notin \{0, \pm 1, -2\}$$. Do đó $$G(x) = c$$ là một đa thức hằng số. Từ đó suy ra

$$
P(x) = cx(x - 1)(x + 1),
$$

với $$c$$ là một số thực bất kỳ. Thử lại suy ra tất cả các đa thức thỏa mãn đề bài là $$P(x) = cx(x - 1)(x + 1)$$ với $$c \in \mathbb{R}$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 4</summary>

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

<details markdown="1">
<summary>Hướng dẫn giải Bài 5</summary>

**(a)** Từ giả thiết $$AB - BA = B^2 A$$, ta có

$$
A^{-1}\bigl(B^2 + B\bigr)A = A^{-1}B^2 A + A^{-1}BA = A^{-1}(AB - BA) + A^{-1}BA = A^{-1}AB = B.
$$

Do đó $$B = A^{-1}\bigl(B^2 + B\bigr)A$$.

**(b)** Ví dụ về một cặp ma trận tốt là

$$
A_2 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad
B_2 = \begin{pmatrix} -1 & 1 \\ -1 & -1 \end{pmatrix}.
$$

**(c)** Ta chỉ ra tồn tại cặp hai ma trận $$(A, B)$$ là tốt khi và chỉ khi $$n$$ là một số chẵn. Đầu tiên giả sử tồn tại hai ma trận $$A, B$$ có cùng cấp $$n$$ thỏa mãn đề bài với $$n$$ là một số lẻ. Theo phần (a), $$B$$ và $$B^2 + B$$ đồng dạng, suy ra chúng có cùng tập các giá trị riêng. Vì cấp của $$B$$ lẻ, nên đa thức đặc trưng của $$B$$ là đa thức bậc lẻ với hệ số thực, suy ra $$B$$ có ít nhất một giá trị riêng thực $$\lambda_1$$. Do đó $$B^2 + B$$ có giá trị riêng thực $$\lambda_2 = \lambda_1^2 + \lambda_1$$. Thật vậy

$$
\bigl\lvert (B^2 + B) - (\lambda_1^2 + \lambda_1)I_n \bigr\rvert = \lvert B - \lambda_1 I_n \rvert \cdot \lvert (B + \lambda_1 I_n) + I_n \rvert = 0.
$$

Theo điều trên $$B$$ và $$B^2 + B$$ có cùng tập giá trị riêng, nên $$B$$ cũng nhận $$\lambda_2 = \lambda_1^2 + \lambda_1$$ là một giá trị riêng thực. Lặp lại lập luận trên, $$B$$ cũng nhận $$\lambda_3 = \lambda_2^2 + \lambda_2$$, $$\lambda_4 = \lambda_3^2 + \lambda_3$$, $$\ldots$$ làm các giá trị riêng. Vì tập giá trị riêng của một ma trận chỉ là hữu hạn, nên dãy $$\{\lambda_1, \lambda_2, \ldots\}$$ tuần hoàn, nghĩa là tồn tại $$k \ne l \in \mathbb{Z}^+$$ sao cho

$$
\begin{cases}
\lambda_{k+1} = \lambda_k^2 + \lambda_k, \\
\lambda_{k+2} = \lambda_{k+1}^2 + \lambda_{k+1}, \\
\ldots, \\
\lambda_l = \lambda_{l-1}^2 + \lambda_{l-1}, \\
\lambda_k = \lambda_l^2 + \lambda_l.
\end{cases}
$$

Thế thì $$\lambda_k^2 + \cdots + \lambda_l^2 = 0$$, với $$\lambda_k, \ldots, \lambda_l \in \mathbb{R}$$. Do đó

$$
\lambda_k = \cdots = \lambda_l = 0.
$$

Từ đó suy ra $$B$$ nhận $$\lambda = 0$$ là một giá trị riêng, suy ra $$B$$ không khả nghịch, suy ra vô lý. Vậy cặp ma trận cùng cấp lẻ không thể là tốt.

Bây giờ ta chứng minh với mọi $$n$$ chẵn, luôn tồn tại $$A, B$$ cấp $$n$$ thỏa mãn đề bài. Như phần (b), với $$n = 2$$ ta đã chọn được cặp ma trận tốt

$$
A_2 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad
B_2 = \begin{pmatrix} -1 & 1 \\ -1 & -1 \end{pmatrix}.
$$

Với $$n = 2k$$ là một số chẵn bất kỳ, ta chọn ma trận khối:

$$
A = A_2 \oplus \cdots \oplus A_2, \qquad B = B_2 \oplus \cdots \oplus B_2,
$$

với số khối bằng $$k$$. Khi đó cặp $$(A, B)$$ là tốt với cấp của $$A, B$$ bằng $$n$$. Vậy tập các số $$n$$ thỏa mãn đề bài là $$n$$ chẵn.

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 30, Trường Đại học Duy Tân, Đà Nẵng, 8–13/4/2024, phần Đề thi chính thức và Hướng dẫn giải, Đại số Bảng A. Một vài lỗi in nhỏ trong hướng dẫn giải của kỷ yếu đã được sửa lại cho đúng.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
