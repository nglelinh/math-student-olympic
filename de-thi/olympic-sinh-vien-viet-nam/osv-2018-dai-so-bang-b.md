---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2018, Đại số Bảng B"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2018-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2018, Đại số Bảng B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 26, Quảng Bình, năm 2018 &middot; Đề thi chính thức &middot; Đại số, Bảng B &middot; 5 bài &middot; 180 phút
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Đại số Bảng B gồm 5 bài. Dưới đây là đề bài và hướng dẫn giải của cả 5 bài theo kỷ yếu. Các bài 2 và 4 trùng với đề Đại số Bảng A; bài 5 có ý (a) trùng với Bảng A.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho một số thực $$a$$ và một số nguyên $$n > 0$$. Xét ma trận vuông cấp $$n$$ sau

$$
A = \begin{pmatrix}
a & 0 & \ldots & 0 & n - 1 \\
0 & a & \ldots & 0 & n - 2 \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
0 & 0 & \ldots & a & 1 \\
n - 1 & n - 2 & \ldots & 1 & a
\end{pmatrix}.
$$

Tính định thức của $$A$$ trong các trường hợp

(a) $$n = 4$$;

(b) $$n = 2018$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Người ta khảo sát một mô hình di cư dân số giữa hai vùng đô thị và nông thôn với quy luật như sau: hằng năm, có $$50\%$$ dân số vùng nông thôn chuyển về vùng đô thị và đồng thời có $$25\%$$ dân số vùng đô thị chuyển về vùng nông thôn sinh sống. Giả sử $$x$$, $$y$$ tương ứng là số dân vùng nông thôn và vùng đô thị ở thời điểm ban đầu ($$x, y > 0$$).

(a) Hỏi sau $$k$$ năm dân số của vùng nông thôn và vùng đô thị là bao nhiêu?

(b) Giả sử ban đầu số người sống ở nông thôn và đô thị là bằng nhau. Có thể đến lúc nào đó dân số của vùng đô thị vượt quá $$80\%$$ tổng dân số của cả hai vùng không? Giải thích câu trả lời.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho ma trận

$$
A = \begin{pmatrix} 2 & 2 & 2 & -3 \\ 6 & 1 & 1 & -4 \\ 1 & 6 & 1 & -4 \\ 1 & 1 & 6 & -4 \end{pmatrix}.
$$

(a) Tính $$A^4$$;

(b) Chứng minh rằng hai hệ phương trình sau có cùng tập hợp nghiệm trong $$\mathbb{R}^4$$,

$$
A x = 0, \tag{1}
$$

$$
(A + A^2 + A^3 + A^4) x = 0. \tag{2}
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Một ma trận vuông được gọi là dương nếu tất cả hệ số của nó là các số thực dương.

(a) Chứng minh rằng mỗi ma trận dương cấp 2 đều có hai giá trị riêng là các số thực khác nhau và giá trị riêng có giá trị tuyệt đối lớn nhất là một số dương;

(b) Cho $$A$$ là một ma trận dương cấp 2. Giả sử $$v \in \mathbb{R}^2$$ là một véc tơ riêng ứng với giá trị riêng lớn nhất của $$A$$. Chứng minh rằng hai thành phần của véc tơ $$v$$ có cùng dấu;

(c) Cho $$A$$ là một ma trận dương cấp 3. Xét tập các giá trị riêng của $$A$$ (kể cả các giá trị phức), chứng minh rằng giá trị riêng có mô đun lớn nhất của $$A$$ là một số thực dương.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho trước 6 điểm phân biệt trên một đường tròn.

(a) Chia 6 điểm đó thành ba cặp và nối hai điểm trong mỗi cặp bởi một dây cung. Hỏi có bao nhiêu cách chia sao cho không có hai dây cung nào cắt nhau?

(b) Đánh số các điểm đó lần lượt từ $$1, 2, \ldots, 6$$. Mỗi dây cung nối hai điểm bất kỳ được gán với giá trị tuyệt đối của hiệu các số ở hai đầu mút. Chọn ra 3 dây cung, đôi một không có đầu mút chung, rồi lấy tổng của các số gán với các dây cung đó. Hỏi giá trị lớn nhất của tổng nhận được bằng bao nhiêu?
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Bài 1</summary>

Ký hiệu ma trận cần tính định thức là

$$
A_n = \begin{pmatrix}
a & 0 & \ldots & 0 & n - 1 \\
0 & a & \ldots & 0 & n - 2 \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
0 & 0 & \ldots & a & 1 \\
n - 1 & n - 2 & \ldots & 1 & a
\end{pmatrix}.
$$

**(a)** Tính trực tiếp ta được $$\lvert A_4 \rvert = a^4 - 14 a^2$$.

**(b)** Khai triển theo cột thứ nhất, ta được

$$
\lvert A_n \rvert = a \lvert A_{n-1} \rvert + (-1)^{n-1} (n - 1) \lvert B \rvert,
$$

với

$$
\lvert B \rvert = \begin{vmatrix}
0 & \ldots & 0 & n - 1 \\
a & \ldots & 0 & n - 2 \\
\vdots & \ddots & \vdots & \vdots \\
0 & \ldots & a & 1
\end{vmatrix}_{(n-1) \times (n-1)} = (-1)^{n-2} (n - 1) a^{n-2}.
$$

Do đó

$$
\begin{aligned}
\lvert A_n \rvert
&= a \lvert A_{n-1} \rvert - (n - 1)^2 a^{n-2}
= a^n - a^{n-2} \sum_{i=1}^{n-1} i^2 \\
&= a^n - \frac{1}{6} a^{n-2} (n - 1) n (2n - 1).
\end{aligned}
$$

Vậy $$\lvert A_{2018} \rvert = a^{2018} - 1009 \cdot 1345 \cdot 2017 \, a^{2016} = a^{2018} - 2\,737\,280\,785 \, a^{2016}$$.

</details>

<details markdown="1">
<summary>Bài 2</summary>

**(a) Cách 1.**

- Gọi $$x_k$$, $$y_k$$ tương ứng là số dân tại các vùng nông thôn và vùng đô thị sau $$k$$ năm. Ví dụ, $$x_0 = x$$, $$y_0 = y$$. Ta có $$x_{k+1} = \frac{1}{2} x_k + \frac{1}{4} y_k$$, $$y_{k+1} = \frac{3}{4} y_k + \frac{1}{2} x_k$$. Nói cách khác

$$
\begin{pmatrix} x_{k+1} \\ y_{k+1} \end{pmatrix} = \begin{pmatrix} \frac{1}{2} & \frac{1}{4} \\ \frac{1}{2} & \frac{3}{4} \end{pmatrix} \begin{pmatrix} x_k \\ y_k \end{pmatrix}.
$$

- Từ đó suy ra

$$
\begin{pmatrix} x_k \\ y_k \end{pmatrix} = A^k \begin{pmatrix} x_0 \\ y_0 \end{pmatrix}, \qquad \text{trong đó } A = \begin{pmatrix} \frac{1}{2} & \frac{1}{4} \\ \frac{1}{2} & \frac{3}{4} \end{pmatrix}.
$$

- Đa thức đặc trưng của $$A$$ là $$x^2 - \frac{5}{4} x + \frac{1}{4} = (x - 1)\left(x - \frac{1}{4}\right)$$. Từ đây, ta suy ra $$A$$ có các véc tơ riêng $$\begin{pmatrix} 1 \\ 2 \end{pmatrix}$$, $$\begin{pmatrix} 1 \\ -1 \end{pmatrix}$$ tương ứng với các giá trị riêng $$1$$, $$1/4$$. Vậy, nếu ta đặt $$P = \begin{pmatrix} 1 & 1 \\ 2 & -1 \end{pmatrix}$$, thì $$P^{-1} A P = D$$, trong đó $$D$$ là ma trận đường chéo với các hệ số trên đường chéo lần lượt là $$1$$ và $$1/4$$. Ta dễ dàng tính được

$$
P^{-1} = \begin{pmatrix} \frac{1}{3} & \frac{1}{3} \\ \frac{2}{3} & -\frac{1}{3} \end{pmatrix}.
$$

- Suy ra $$A = P D P^{-1}$$ và

$$
A^k = P D^k P^{-1} = \begin{pmatrix} 1 & 1 \\ 2 & -1 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & \frac{1}{4^k} \end{pmatrix} \begin{pmatrix} \frac{1}{3} & \frac{1}{3} \\ \frac{2}{3} & -\frac{1}{3} \end{pmatrix} = \begin{pmatrix} \frac{1}{3} + \frac{2}{3 \cdot 4^k} & \frac{1}{3} - \frac{1}{3 \cdot 4^k} \\ \frac{2}{3} - \frac{2}{3 \cdot 4^k} & \frac{2}{3} + \frac{1}{3 \cdot 4^k} \end{pmatrix}.
$$

- Từ đó,

$$
\begin{aligned}
x_k &= \left( \frac{1}{3} + \frac{2}{3 \cdot 4^k} \right) x + \left( \frac{1}{3} - \frac{1}{3 \cdot 4^k} \right) y, \\
y_k &= \left( \frac{2}{3} - \frac{2}{3 \cdot 4^k} \right) x + \left( \frac{2}{3} + \frac{1}{3 \cdot 4^k} \right) y.
\end{aligned}
$$

*Lưu ý:* để tính $$A^k$$ cũng có thể dùng quy nạp theo $$k$$.

**(a) Cách 2.** Lập luận tương tự trên, ta có $$x_{k+1} = \frac{1}{2} x_k + \frac{1}{4} y_k$$, $$y_{k+1} = \frac{3}{4} y_k + \frac{1}{2} x_k$$. Thay $$y_k = 4 x_{k+1} - 2 x_k$$ vào phương trình thứ hai, ta được

$$
4 x_k - 5 x_{k-1} + x_{k-2} = 0.
$$

Từ đó dẫn đến $$x_k - x_{k-1} = \frac{1}{4^k} y - 2 \frac{1}{4^k} x$$. Vậy

$$
x_k = x_0 + \sum_{i=1}^{k} \frac{1}{4^i} y - 2 \sum_{i=1}^{k} \frac{1}{4^i} x.
$$

Từ đó suy ra

$$
x_k = \left( \frac{1}{3} + \frac{2}{3 \cdot 4^k} \right) x + \left( \frac{1}{3} - \frac{1}{3 \cdot 4^k} \right) y.
$$

Tương tự

$$
y_k = \left( \frac{2}{3} - \frac{2}{3 \cdot 4^k} \right) x + \left( \frac{2}{3} + \frac{1}{3 \cdot 4^k} \right) y.
$$

**(b)** Câu trả lời là không. Dân số vùng đô thị vượt quá $$80\%$$ tổng dân số khi và chỉ khi $$y_k > 4 x_k$$. Nếu $$y_k = 4 x_k$$ thì thay vào công thức ở ý (a) ta được

$$
\left( 2 + \frac{10}{4^k} \right) x + \left( 2 - \frac{5}{4^k} \right) y = 0.
$$

Vì $$x, y > 0$$ nên điều này chỉ có thể xảy ra khi $$k = 0$$ và $$y = 4x$$, trái với giả thiết $$x = y$$.

Để loại cả trường hợp vượt quá, ta dùng công thức ở ý (a). Khi $$x = y$$,

$$
y_k - 4 x_k = -\frac{4 \cdot 4^k + 5}{3 \cdot 4^k}\, x < 0 \qquad \forall k \geqslant 0,
$$

nên $$y_k < 4 x_k$$ với mọi $$k$$. Vậy dân số vùng đô thị không bao giờ vượt quá $$80\%$$ tổng dân số.

</details>

<details markdown="1">
<summary>Bài 3</summary>

**(a)** Ta có

$$
A^2 = \begin{pmatrix} 15 & 15 & -10 & -10 \\ 15 & 15 & -10 & -10 \\ 35 & 10 & -15 & -15 \\ 10 & 35 & -15 & -15 \end{pmatrix}, \qquad
A^3 = \begin{pmatrix} 100 & -25 & -25 & -25 \\ 100 & -25 & -25 & -25 \\ 100 & -25 & -25 & -25 \\ 200 & -50 & -50 & -50 \end{pmatrix}.
$$

Từ đó tính được $$A^4 = 0$$.

**(b) Cách 1.**

- Dễ thấy nghiệm của hệ $$A x = 0$$ cũng là nghiệm của hệ còn lại.
- Ngược lại, giả sử véc tơ $$x$$ là một nghiệm của hệ phương trình (2). Vì $$A^4 = 0$$, ta có

$$
(A + A^2 + A^3 + A^4) x = (A + A^2 + A^3) x = (E + A + A^2) A x = 0,
$$

trong đó $$E$$ là ma trận đơn vị.
- Chứng minh $$E + A + A^2$$ là ma trận khả nghịch. Vì $$A^4 = 0$$ nên

$$
(E - A)(E + A + A^2 + A^3) = E - A^4 = E,
$$

do đó $$(E - A)^{-1} = E + A + A^2 + A^3$$. Mặt khác $$A + A^2$$ lũy linh (vì $$(A + A^2)^2 = A^2 + 2A^3$$ và $$(A + A^2)^4 = 0$$), nên $$E + A + A^2$$ khả nghịch.
- Vì vậy $$A x = 0$$.

**(b) Cách 2.**

- Tính trực tiếp ma trận

$$
A + A^2 + A^3 = \begin{pmatrix} 117 & -8 & -33 & -38 \\ 121 & -9 & -34 & -39 \\ 136 & -9 & -39 & -44 \\ 211 & -14 & -59 & -69 \end{pmatrix}.
$$

- Giải hệ phương trình ta được nghiệm $$\left( \frac{1}{2} x_4,\, \frac{1}{2} x_4,\, \frac{1}{2} x_4,\, x_4 \right)$$.
- Mặt khác, giải hệ $$A x = 0$$ ta cũng được nghiệm $$\left( \frac{1}{2} x_4,\, \frac{1}{2} x_4,\, \frac{1}{2} x_4,\, x_4 \right)$$.

</details>

<details markdown="1">
<summary>Bài 4</summary>

**(a)** Đặt $$A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$$ với $$a, b, c, d > 0$$. Đa thức đặc trưng của $$A$$ có dạng $$x^2 - (a + d) x + (ad - bc)$$. Biệt thức của đa thức này $$\Delta = (a - d)^2 + 4bc > 0$$. Vậy $$A$$ có 2 giá trị riêng phân biệt và đều là số thực.

Vì tổng hai nghiệm bằng $$a + d > 0$$ nên trị riêng có giá trị tuyệt đối lớn nhất phải là số dương.

**(b)** Gọi $$t$$ là trị riêng lớn nhất và $$v = (x, y)$$ là véc tơ riêng ứng với $$t$$. Ta có

$$
(a - t) x + b y = c x + (d - t) y = 0.
$$

Nếu $$x$$ và $$y$$ không cùng dấu thì $$a - t$$ và $$b$$ cùng dấu, $$d - t$$ và $$c$$ cùng dấu. Do đó $$a - t$$ và $$d - t$$ đều $$ > 0$$. Hay $$t < \frac{1}{2}(a + d)$$. Điều này mâu thuẫn với việc $$t$$ là giá trị riêng lớn nhất (vì tổng các trị riêng bằng $$a + d$$).

**(c)** $$A$$ có ít nhất một giá trị riêng khác 0. Thật vậy, nếu tất cả các trị riêng của $$A$$ đều bằng 0 thì theo định lý Cayley-Hamilton, $$A^3 = 0$$. Điều này mâu thuẫn với việc $$A$$ là ma trận dương.

Đặt $$t$$ là trị riêng của $$A$$ mà có mô đun lớn nhất ($$t$$ có thể là số phức). Sau đây ta ký hiệu $$\lvert x \rvert$$ là véc tơ mà thành phần là mô đun của các thành phần của véc tơ $$x$$. Ta viết $$x \geqslant y$$ nếu các tọa độ của $$x$$ đều $$\geqslant$$ tọa độ tương ứng của $$y$$.

Giả sử $$x$$ là véc tơ riêng của $$A$$ ứng với $$t$$. Ta có (theo bất đẳng thức tam giác $$\lvert a + b \rvert \leqslant \lvert a \rvert + \lvert b \rvert$$)

$$
\lvert A x \rvert \leqslant A \lvert x \rvert.
$$

Từ đó

$$
\lvert t \rvert \, \lvert x \rvert = \lvert t x \rvert \leqslant A \lvert x \rvert.
$$

Ta cần chứng minh dấu bằng xảy ra. Giả sử trái lại, khi đó $$B \lvert x \rvert - \lvert x \rvert \geqslant 0$$ và khác véc tơ không, với $$B = A / \lvert t \rvert$$. Đặt $$y = B \lvert x \rvert - \lvert x \rvert$$. Nghĩa là véc tơ $$y$$ khác 0 và có các thành phần không âm. Từ đó $$B y$$ có tất cả các thành phần $$ > 0$$. Đặt $$z := B \lvert x \rvert$$ thì ta có

$$
B z - z = B y.
$$

Từ tính chất của $$B y$$ nói trên, tồn tại $$\lambda > 1$$ sao cho

$$
B z > \lambda z.
$$

Theo trên thì $$z$$ là véc tơ có các thành phần đều dương, $$B$$ có các trị riêng đều có mô đun $$\leqslant 1$$. Tác động $$B$$ nhiều lần vào bất đẳng thức cuối cùng ta suy ra vô lý.

Vậy dấu bằng xảy ra: $$\lvert t \rvert \, \lvert x \rvert = A \lvert x \rvert$$, nên $$\lvert x \rvert$$ là véc tơ riêng của $$A$$ ứng với $$\lvert t \rvert$$. Do đó $$\lvert t \rvert$$ là giá trị riêng thực của $$A$$. Vì $$t$$ có mô đun lớn nhất nên $$\lvert t \rvert$$ cũng có mô đun lớn nhất, và $$\lvert t \rvert > 0$$ (vì $$A$$ có ít nhất một giá trị riêng khác 0).

</details>

<details markdown="1">
<summary>Bài 5</summary>

**(a)** Ký hiệu các điểm được đánh dấu, theo chiều kim đồng hồ, lần lượt là $$A_1, A_2, \ldots, A_6$$. Dễ thấy rằng $$A_1$$ phải được nối với $$A_2$$, $$A_6$$ hoặc $$A_4$$.

- Nếu $$A_1$$ nối với $$A_4$$ thì ta phải nối $$A_2$$ với $$A_3$$ và $$A_5$$ với $$A_6$$.
- Nếu $$A_1$$ nối với $$A_2$$ thì hoặc là $$A_6$$ nối với $$A_5$$ còn $$A_3$$ nối với $$A_4$$, hoặc là $$A_6$$ nối với $$A_3$$ và $$A_5$$ nối với $$A_4$$.
- Tương tự, nếu $$A_1$$ nối với $$A_6$$ thì hoặc là $$A_2$$ nối với $$A_3$$ và $$A_4$$ với $$A_5$$, hoặc là $$A_2$$ nối với $$A_5$$ và $$A_3$$ với $$A_4$$.

Như vậy, có cả thảy 5 cách nối.

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2018-ds-bai5-nam-cach.svg' | relative_url }}" alt="Hình bổ sung: năm cách nối sáu điểm trên đường tròn bằng ba dây cung đôi một không cắt nhau">
  <figcaption>Hình bổ sung: năm cách chia 6 điểm thành ba cặp sao cho ba dây cung không cắt nhau.</figcaption>
</figure>

**(b)** Ba dây cung đôi một không có đầu mút chung dùng hết cả 6 điểm, nên các số ở sáu đầu mút là $$1, 2, \ldots, 6$$. Tổng của các số gán cho các dây cung là

$$
S = \lvert a - x \rvert + \lvert b - y \rvert + \lvert c - z \rvert,
$$

với $$a, b, c, x, y, z$$ là các số từ $$1, 2, \ldots, 6$$. Tổng này lớn nhất khi $$a, b, c$$ lớn nhất và $$x, y, z$$ nhỏ nhất.

Kết luận: $$\max S = 9$$, đạt được nếu $$x = 1$$, $$y = 2$$, $$z = 3$$, $$a = 4$$, $$b = 5$$, $$c = 6$$, chẳng hạn với ba dây cung nối $$1$$ với $$6$$, $$2$$ với $$5$$ và $$3$$ với $$4$$.

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 26, Quảng Bình, năm 2018, phần Đề thi chính thức và Hướng dẫn giải, Đại số Bảng B. Một số chỗ in nhầm trong hướng dẫn giải của kỷ yếu đã được sửa, và một số bước lập luận đã được viết rõ hơn.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
.mp-article figure.thtt-fig img{max-width:100%;height:auto}
</style>
