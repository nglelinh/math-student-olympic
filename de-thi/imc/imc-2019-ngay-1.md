---
layout: page
title: "IMC 2019, ngày thi thứ nhất (30/7/2019)"
lang: vi
permalink: /de-thi/imc/imc-2019-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2019, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 30/7/2019 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Tính tích

$$
\prod_{n=3}^{\infty} \frac{(n^3 + 3n)^2}{n^6 - 64}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Một số có bốn chữ số $$\overline{YEAR}$$ được gọi là *rất tốt* nếu hệ phương trình tuyến tính

$$
\begin{aligned}
Yx + Ey + Az + Rw &= Y \\
Rx + Yy + Ez + Aw &= E \\
Ax + Ry + Yz + Ew &= A \\
Ex + Ay + Rz + Yw &= R
\end{aligned}
$$

với các ẩn $$x, y, z$$ và $$w$$ có ít nhất hai nghiệm. Tìm tất cả các năm (YEAR) rất tốt trong thế kỷ 21.

*(Thế kỷ 21 bắt đầu từ năm 2001 và kết thúc vào năm 2100.)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$f : (-1, 1) \to \mathbb{R}$$ là một hàm khả vi hai lần thỏa mãn

$$
2f'(x) + xf''(x) \geqslant 1 \quad \text{với mọi } x \in (-1, 1).
$$

Chứng minh rằng

$$
\int_{-1}^{1} xf(x)\,dx \geqslant \frac{1}{3}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Xác định dãy số $$a_0, a_1, \ldots$$ bởi hệ thức truy hồi sau:

$$
a_0 = 1, \quad a_1 = 2, \quad (n + 3)a_{n+2} = (6n + 9)a_{n+1} - na_n \quad \text{với mọi } n \geqslant 0.
$$

Chứng minh rằng tất cả các số hạng của dãy này đều là số nguyên.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Xác định xem có tồn tại một số nguyên dương lẻ $$n$$ và các ma trận $$A, B$$ cỡ $$n \times n$$ với các phần tử nguyên thỏa mãn các điều kiện sau hay không:

(1) $$\det(B) = 1$$;

(2) $$AB = BA$$;

(3) $$A^4 + 4A^2 B^2 + 16B^4 = 2019I$$.

*(Ở đây $$I$$ ký hiệu ma trận đơn vị cỡ $$n \times n$$.)*
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Orif Ibrogimov, ETH Zurich & Đại học Quốc gia Uzbekistan, và Karen Keryan, Đại học Tổng hợp Yerevan & Đại học Hoa Kỳ ở Armenia, Yerevan.*

*Gợi ý:* Tích rút gọn (telescoping product).

**Lời giải.** Đặt

$$
a_n = \frac{(n^3 + 3n)^2}{n^6 - 64}.
$$

Nhận xét rằng

$$
\begin{aligned}
a_n &= \frac{(n^3 + 3n)^2}{(n^3 - 8)(n^3 + 8)} = \frac{n^2 (n^2 + 3)^2}{(n - 2)(n^2 + 2n + 4) \cdot (n + 2)(n^2 - 2n + 4)} \\
&= \frac{n}{n - 2} \cdot \frac{n}{n + 2} \cdot \frac{n^2 + 3}{(n - 1)^2 + 3} \cdot \frac{n^2 + 3}{(n + 1)^2 + 3}.
\end{aligned}
$$

Do đó, với $$N \geqslant 3$$ ta có

$$
\begin{aligned}
\prod_{n=3}^{N} a_n &= \left(\prod_{n=3}^{N} \frac{n}{n - 2}\right) \left(\prod_{n=3}^{N} \frac{n}{n + 2}\right) \left(\prod_{n=3}^{N} \frac{n^2 + 3}{(n - 1)^2 + 3}\right) \left(\prod_{n=3}^{N} \frac{n^2 + 3}{(n + 1)^2 + 3}\right) \\
&= \frac{N(N - 1)}{1 \cdot 2} \cdot \frac{3 \cdot 4}{(N + 1)(N + 2)} \cdot \frac{N^2 + 3}{2^2 + 3} \cdot \frac{3^2 + 3}{(N + 1)^2 + 3} \\
&= \frac{72}{7} \cdot \frac{N(N - 1)(N^2 + 3)}{(N + 1)(N + 2)\bigl((N + 1)^2 + 3\bigr)} \\
&= \frac{72}{7} \cdot \frac{\bigl(1 - \frac{1}{N}\bigr)\bigl(1 + \frac{3}{N^2}\bigr)}{\bigl(1 + \frac{1}{N}\bigr)\bigl(1 + \frac{2}{N}\bigr)\bigl((1 + \frac{1}{N})^2 + \frac{3}{N^2}\bigr)},
\end{aligned}
$$

nên

$$
\prod_{n=3}^{\infty} a_n = \lim_{N \to \infty} \prod_{n=3}^{N} a_n = \lim_{N \to \infty} \frac{72}{7} \cdot \frac{\bigl(1 - \frac{1}{N}\bigr)\bigl(1 + \frac{3}{N^2}\bigr)}{\bigl(1 + \frac{1}{N}\bigr)\bigl(1 + \frac{2}{N}\bigr)\bigl((1 + \frac{1}{N})^2 + \frac{3}{N^2}\bigr)} = \frac{72}{7}.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Tomáš Bárta, Đại học Charles, Praha.*

*Gợi ý:* Nếu nghiệm của hệ không duy nhất thì

$$
\det \begin{pmatrix} Y & E & A & R \\ R & Y & E & A \\ A & R & Y & E \\ E & A & R & Y \end{pmatrix} = 0.
$$

**Lời giải.** Ta áp dụng các phép biến đổi sơ cấp theo hàng lên ma trận mở rộng của hệ để tìm hạng của nó. Trước hết cộng hàng thứ hai, thứ ba và thứ tư vào hàng thứ nhất rồi chia cho $$Y + E + A + R$$ để được

$$
\begin{pmatrix}
1 & 1 & 1 & 1 & 1 \\
R & Y & E & A & E \\
A & R & Y & E & A \\
E & A & R & Y & R
\end{pmatrix}
\sim
\begin{pmatrix}
1 & 1 & 1 & 1 & 1 \\
0 & Y - R & E - R & A - R & E - R \\
0 & R - A & Y - A & E - A & 0 \\
0 & A - E & R - E & Y - E & R - E
\end{pmatrix}
\sim
\begin{pmatrix}
1 & 1 & 1 & 1 & 1 \\
0 & Y - R & E - R & A - R & E - R \\
0 & R - A & Y - A & E - A & 0 \\
0 & A - E + Y - R & 0 & Y - E + A - R & 0
\end{pmatrix}.
$$

Trước hết ta bỏ cột cuối và xét ma trận $$4 \times 4$$ còn lại. Nếu $$E \neq R$$, hàng thứ nhất và hàng thứ hai độc lập tuyến tính nên hạng của ma trận ít nhất là 2, và hạng của ma trận mở rộng $$4 \times 5$$ không thể lớn hơn hạng của ma trận $$4 \times 4$$ do các số 0 ở cột cuối.

Nếu $$E = R$$, thì ta có ba số 0 ở cột cuối nên hạng của ma trận $$4 \times 5$$ cũng không thể lớn hơn hạng của ma trận $$4 \times 4$$. Do đó hệ ban đầu luôn có ít nhất một nghiệm.

Suy ra hệ có nhiều hơn một nghiệm khi và chỉ khi ma trận $$4 \times 4$$ (bỏ cột cuối) suy biến. Trước hết giả sử $$E \neq R$$. Ta thực hiện thêm một phép biến đổi hàng để được

$$
\sim
\begin{pmatrix}
1 & 1 & 1 & 1 \\
0 & Y - R & E - R & A - R \\
0 & (R - A)(E - R) - (Y - R)(Y - A) & 0 & (E - A)(E - R) - (A - R)(Y - A) \\
0 & A - E + Y - R & 0 & Y - E + A - R
\end{pmatrix}.
$$

Rõ ràng ma trận này suy biến khi và chỉ khi $$A - E + Y - R = 0$$ hoặc hai biểu thức ở hàng thứ ba bằng nhau, tức là

$$
RE - R^2 - AE + AR - Y^2 + RY + AY - AR = E^2 - AE - ER + AR - AY + RY + A^2 - AR,
$$

rút gọn thành

$$
0 = (E - R)^2 + (A - Y)^2,
$$

điều này không thể xảy ra khi $$E \neq R$$. Nếu $$E = R$$, ta có

$$
\sim
\begin{pmatrix}
1 & 1 & 1 & 1 \\
0 & Y - R & 0 & A - R \\
0 & R - A & Y - A & R - A \\
0 & A + Y - 2R & 0 & Y + A - 2R
\end{pmatrix}
\sim
\begin{pmatrix}
1 & 1 & 1 & 1 \\
0 & Y - R & 0 & A - R \\
0 & R - A & Y - A & R - A \\
0 & A - R & 0 & Y - R
\end{pmatrix}.
$$

Nếu $$A = Y$$, ma trận này suy biến. Nếu $$A \neq Y$$, ma trận khả nghịch khi và chỉ khi $$(Y - R)^2 \neq (A - R)^2$$; vì $$Y \neq A$$, điều đó tương đương với $$Y - R \neq -(A - R)$$, tức là $$Y + A \neq 2R$$. Ta kết luận rằng $$\overline{YEAR}$$ rất tốt khi và chỉ khi:

1. $$E \neq R$$ và $$A + Y = E + R$$, hoặc
2. $$E = R$$ và $$Y = A$$, hoặc
3. $$E = R$$, $$A \neq Y$$ và $$Y + A = 2R$$.

Với $$Y = 2, E = 0$$, các năm rất tốt thỏa mãn điều kiện 1 là $$A + 2 = R \neq 0$$, tức là **2002, 2013, 2024, 2035, 2046, 2057, 2068, 2079**; điều kiện 2 thỏa mãn với **2020**; và điều kiện 3 không bao giờ thỏa mãn (với năm 2100 thì $$Y = 2, E = 1, A = 0, R = 0$$ không thỏa mãn điều kiện nào trong ba điều kiện).
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Orif Ibrogimov, ETH Zurich & Đại học Quốc gia Uzbekistan, và Karim Rakhimov, Scuola Normale Superiore & Đại học Quốc gia Uzbekistan.*

*Gợi ý:* $$2f'(x) + xf''(x)$$ là đạo hàm cấp hai của một hàm số nào đó.

**Lời giải.** Đặt

$$
g(x) = xf(x) - \frac{x^2}{2}.
$$

Chú ý rằng

$$
g''(x) = 2f'(x) + xf''(x) - 1 \geqslant 0,
$$

nên $$g$$ là hàm lồi. Đánh giá $$g$$ bằng tiếp tuyến của nó tại $$0$$: đặt $$g'(0) = a$$, khi đó

$$
g(x) \geqslant g(0) + g'(0)x = ax
$$

và do đó

$$
\int_{-1}^{1} xf(x)\,dx = \int_{-1}^{1} \left(g(x) + \frac{x^2}{2}\right) dx \geqslant \int_{-1}^{1} \left(ax + \frac{x^2}{2}\right) dx = \frac{1}{3}.
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Khakimboy Egamberganov, ICTP, Ý.*

*Gợi ý:* Xác định hàm sinh $$\sum a_n x^n$$.

**Lời giải.** Xét hàm sinh của dãy số này:

$$
f(x) = \sum_{n=0}^{\infty} a_n x^n.
$$

Dễ thấy dãy là dãy tăng và

$$
\frac{a_{n+1}}{a_n} = \frac{(6n + 3)a_n - (n - 1)a_{n-1}}{(n + 2)a_n} < \frac{6n + 3}{n + 2} \implies \limsup_{n \to \infty} \frac{a_{n+1}}{a_n} \leqslant 6.
$$

Do đó hàm sinh hội tụ trong một lân cận nào đó của $$0$$. Khi đó ta có

$$
f(x) = 1 + 2x + \sum_{n=2}^{\infty} a_n x^n = 1 + 2x + \sum_{n=0}^{\infty} a_{n+2} x^{n+2} = 1 + 2x + \sum_{n=0}^{\infty} \frac{6n + 9}{n + 3} a_{n+1} x^{n+2} - \sum_{n=0}^{\infty} \frac{n}{n + 3} a_n x^{n+2}.
$$

Đặt

$$
f_1(x) = \sum_{n=0}^{\infty} \frac{6n + 9}{n + 3} a_{n+1} x^{n+2} \quad \text{và} \quad f_2(x) = \sum_{n=0}^{\infty} \frac{n}{n + 3} a_n x^{n+2}.
$$

Khi đó

$$
(xf_1(x))' = \sum_{n=0}^{\infty} (6n + 9) a_{n+1} x^{n+2} = 6x^2 \sum_{n=0}^{\infty} (n + 1) a_{n+1} x^n + 3x \sum_{n=0}^{\infty} a_{n+1} x^{n+1} = 6x^2 f'(x) + 3x(f(x) - 1)
$$

và

$$
(xf_2(x))' = \sum_{n=0}^{\infty} n a_n x^{n+2} = x^2 \sum_{n=0}^{\infty} (n + 1) a_n x^n - x^2 \sum_{n=0}^{\infty} a_n x^n = x^2 (xf(x))' - x^2 f(x) = x^3 f'(x).
$$

Sử dụng các hệ thức này, ta thu được phương trình vi phân cho $$f$$:

$$
(xf(x))' = 1 + 4x + (xf_1(x))' - (xf_2(x))' = 1 + x + (6x^2 - x^3)f'(x) + 3xf(x)
$$

hay tương đương với

$$
(x^3 - 6x^2 + x)f'(x) + (1 - 3x)f(x) - 1 - x = 0.
$$

Ta cần giải phương trình vi phân này trong một lân cận đủ nhỏ của $$0$$. Ta biết $$f(0) = 1$$ và chọn lân cận của $$0$$ sao cho $$x^2 - 6x + 1 > 0$$. Khi đó

$$
f'(x) + \frac{1 - 3x}{x(x^2 - 6x + 1)} f(x) = \frac{1 + x}{x(x^2 - 6x + 1)}
$$

với $$x \neq 0$$. Thừa số tích phân là $$\mu(x) = \dfrac{x}{\sqrt{x^2 - 6x + 1}}$$ và

$$
(f(x)\mu(x))' = \frac{x + x^2}{(x^2 - 6x + 1)^{3/2}},
$$

nên

$$
f(x) = \left(\frac{1 - x}{2\sqrt{x^2 - 6x + 1}} - \frac{1}{2}\right) \frac{\sqrt{x^2 - 6x + 1}}{x} = \frac{1 - x - \sqrt{x^2 - 6x + 1}}{2x}.
$$

Ta đã tìm được hàm sinh của $$(a_n)$$ trong một lân cận của $$0$$ nơi $$x^2 - 6x + 1 > 0$$. Do đó chuỗi hội tụ đều về

$$
f(x) = \frac{1 - x - \sqrt{x^2 - 6x + 1}}{2x}
$$

trên $$\vert x\vert < 3 - 2\sqrt{2}$$.

Thay vì tính trực tiếp các hệ số khai triển Taylor của $$f(x)$$, ta tìm một hệ thức truy hồi khác cho $$(a_n)$$. Dễ thấy $$f(x)$$ thỏa mãn phương trình bậc hai $$xt^2 - (1 - x)t + 1 = 0$$. Do đó

$$
xf(x)^2 - (1 - x)f(x) + 1 = 0.
$$

Suy ra

$$
x\left(\sum_{n=0}^{\infty} a_n x^n\right)^2 + 1 = \sum_{n=0}^{\infty} a_n x^n - \sum_{n=0}^{\infty} a_n x^{n+1} \implies \sum_{n=0}^{\infty} \left(\sum_{k=0}^{n} a_k a_{n-k}\right) x^{n+1} = \sum_{n=0}^{\infty} (a_{n+1} - a_n) x^{n+1}
$$

và từ đó ta được

$$
a_{n+1} = a_n + \sum_{k=0}^{n} a_k a_{n-k}.
$$

Nếu $$a_0, a_1, \ldots, a_n$$ là số nguyên thì $$a_{n+1}$$ cũng là số nguyên. Ta biết $$a_0 = 1, a_1 = 2$$ là các số nguyên, nên theo quy nạp tất cả các số hạng của dãy $$(a_n)$$ đều là số nguyên.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Orif Ibrogimov, ETH Zurich & Đại học Quốc gia Uzbekistan.*

*Gợi ý:* Xét định thức theo môđun $$4$$.

*Nhận xét.* Lời giải đề xuất ban đầu phức tạp hơn; trong kỳ thi đã xuất hiện một lời giải đơn giản hơn nhiều — chúng tôi trình bày dưới đây.

**Lời giải 1.** Ta chứng minh không tồn tại các ma trận như vậy.

Nhận xét rằng $$A^4 + 4A^2 B^2 + 16B^4$$ có thể phân tích thành

$$
A^4 + 4A^2 B^2 + 16B^4 = (A^2 + 2AB + 4B^2)(A^2 - 2AB + 4B^2).
$$

Đặt $$C = A^2 + 2AB + 4B^2$$ và $$D = A^2 - 2AB + 4B^2$$. Khi đó

$$
\det C \cdot \det D = \det(CD) = \det(A^4 + 4A^2 B^2 + 16B^4) = \det(2019I) = 2019^n.
$$

Các ma trận $$C, D$$ có các phần tử nguyên nên định thức của chúng là số nguyên. Hơn nữa, từ $$C \equiv D \pmod{4}$$ suy ra

$$
\det C \equiv \det D \pmod{4}.
$$

Điều này kéo theo $$\det C \cdot \det D \equiv (\det C)^2 \pmod{4}$$, nhưng điều này mâu thuẫn vì $$2019^n \equiv 3 \pmod{4}$$ không phải là số chính phương theo môđun $$4$$.

**Lời giải 2.** Nhận xét rằng

$$
A^4 \equiv A^4 + 4A^2 B^2 + 16B^4 = 2019I \pmod{4},
$$

nên

$$
(\det A)^4 = \det A^4 \equiv \det(2019I) = 2019^n \pmod{4}.
$$

Nhưng $$2019^n \equiv 3 \pmod{4}$$ không phải là số chính phương theo môđun $$4$$, mâu thuẫn.
</details>

<p class="mp-credit">Nguồn: IMC 2019, Blagoevgrad, Bulgaria, Day 1, July 30, 2019, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
