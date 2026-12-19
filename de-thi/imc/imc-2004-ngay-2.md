---
layout: page
title: "IMC 2004, ngày thi thứ hai (25–26/7/2004)"
lang: vi
permalink: /de-thi/imc/imc-2004-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2004, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế lần thứ 11 (IMC) &middot; Skopje &middot; Ngày thi thứ hai, 25–26/7/2004 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 6 bài, đánh số từ 1 đến 6 (mỗi bài 20 điểm). Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$A$$ là ma trận thực cỡ $$4 \times 2$$ và $$B$$ là ma trận thực cỡ $$2 \times 4$$ sao cho

$$
AB = \begin{pmatrix} 1 & 0 & -1 & 0 \\ 0 & 1 & 0 & -1 \\ -1 & 0 & 1 & 0 \\ 0 & -1 & 0 & 1 \end{pmatrix}.
$$

Tìm $$BA$$. *[20 điểm]*
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$f, g : [a, b] \to [0, \infty)$$ là các hàm liên tục và không giảm sao cho với mọi $$x \in [a, b]$$ ta có

$$
\int_a^x \sqrt{f(t)}\,dt \le \int_a^x \sqrt{g(t)}\,dt
$$

và $$\int_a^b \sqrt{f(t)}\,dt = \int_a^b \sqrt{g(t)}\,dt$$.

Chứng minh rằng $$\int_a^b \sqrt{1 + f(t)}\,dt \ge \int_a^b \sqrt{1 + g(t)}\,dt$$. *[20 điểm]*
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$D$$ là hình tròn đơn vị đóng trong mặt phẳng, và cho $$p_1, p_2, \ldots, p_n$$ là các điểm cố định trong $$D$$. Chứng minh rằng tồn tại một điểm $$p$$ thuộc $$D$$ sao cho tổng khoảng cách từ $$p$$ đến mỗi điểm $$p_1, p_2, \ldots, p_n$$ lớn hơn hoặc bằng $$n$$ (lưu ý: PDF gốc in nhầm là "1", suy ra trực tiếp từ $$n \ge 1$$). *[20 điểm]*
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Với $$n \ge 1$$, cho $$M$$ là một ma trận phức cỡ $$n \times n$$ có các giá trị riêng phân biệt $$\lambda_1, \lambda_2, \ldots, \lambda_k$$ với bội tương ứng là $$m_1, m_2, \ldots, m_k$$. Xét toán tử tuyến tính $$L_M$$ xác định bởi $$L_M(X) = MX + XM^T$$ với mọi ma trận phức $$X$$ cỡ $$n \times n$$. Tìm các giá trị riêng của $$L_M$$ và bội của chúng. ($$M^T$$ ký hiệu ma trận chuyển vị của $$M$$; tức là nếu $$M = (m_{k,l})$$ thì $$M^T = (m_{l,k})$$.) *[20 điểm]*
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Chứng minh rằng

$$
\int_0^1 \int_0^1 \frac{dx\,dy}{x^{-1} + \vert\ln y\vert - 1} \le 1. \qquad [20\text{ điểm}]
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Với $$n \ge 0$$, định nghĩa các ma trận $$A_n$$ và $$B_n$$ như sau: $$A_0 = B_0 = (1)$$ và với mọi $$n > 0$$

$$
A_n = \begin{pmatrix} A_{n-1} & A_{n-1} \\ A_{n-1} & B_{n-1} \end{pmatrix} \qquad \text{và} \qquad B_n = \begin{pmatrix} A_{n-1} & A_{n-1} \\ A_{n-1} & 0 \end{pmatrix}.
$$

Ký hiệu tổng tất cả các phần tử của một ma trận $$M$$ là $$S(M)$$. Chứng minh rằng $$S(A_n^{k-1}) = S(A_k^{n-1})$$ với mọi $$n, k \ge 1$$. *[20 điểm]*
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Viết $$A = \begin{pmatrix} A_1 \\ A_2 \end{pmatrix}$$ và $$B = \begin{pmatrix} B_1 & B_2 \end{pmatrix}$$ với $$A_1, A_2, B_1, B_2$$ là các ma trận cỡ $$2 \times 2$$. Khi đó

$$
\begin{pmatrix} 1 & 0 & -1 & 0 \\ 0 & 1 & 0 & -1 \\ -1 & 0 & 1 & 0 \\ 0 & -1 & 0 & 1 \end{pmatrix} = \begin{pmatrix} A_1 \\ A_2 \end{pmatrix} \begin{pmatrix} B_1 & B_2 \end{pmatrix} = \begin{pmatrix} A_1 B_1 & A_1 B_2 \\ A_2 B_1 & A_2 B_2 \end{pmatrix}
$$

do đó $$A_1 B_1 = A_2 B_2 = I_2$$ và $$A_1 B_2 = A_2 B_1 = -I_2$$. Suy ra $$B_1 = A_1^{-1}$$, $$B_2 = -A_1^{-1}$$ và $$A_2 = B_2^{-1} = -A_1$$. Cuối cùng,

$$
BA = \begin{pmatrix} B_1 & B_2 \end{pmatrix} \begin{pmatrix} A_1 \\ A_2 \end{pmatrix} = B_1 A_1 + B_2 A_2 = 2I_2 = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix}.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Đặt $$F(x) = \int_a^x \sqrt{f(t)}\,dt$$ và $$G(x) = \int_a^x \sqrt{g(t)}\,dt$$. Các hàm $$F, G$$ đều lồi, $$F(a) = 0 = G(a)$$ và $$F(b) = G(b)$$ theo giả thiết. Ta cần chứng minh

$$
\int_a^b \sqrt{1 + (F'(t))^2}\,dt \ge \int_a^b \sqrt{1 + (G'(t))^2}\,dt
$$

tức là độ dài đồ thị của $$F$$ lớn hơn hoặc bằng độ dài đồ thị của $$G$$. Điều này hiển nhiên vì cả hai hàm đều lồi, đồ thị của chúng có chung hai đầu mút và đồ thị của $$F$$ nằm dưới đồ thị của $$G$$ — độ dài đồ thị của $$F$$ là cận trên đúng của độ dài các đường gấp khúc nội tiếp đồ thị của $$F$$, và nếu một đa giác lồi $$P_1$$ nằm trong đa giác lồi $$P_2$$ thì chu vi của $$P_1$$ không vượt quá chu vi của $$P_2$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Xem các điểm là vectơ, chọn $$p$$ là vectơ đơn vị ngược hướng với $$\sum_{i=1}^n p_i$$. Theo bất đẳng thức tam giác,

$$
\sum_{i=1}^n \vert p - p_i\vert \ge \left\vert np - \sum_{i=1}^n p_i\right\vert = n + \left\vert\sum_{i=1}^n p_i\right\vert \ge n.
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Trước hết ta giải bài toán trong trường hợp đặc biệt khi các giá trị riêng của $$M$$ đều phân biệt và mọi tổng $$\lambda_r + \lambda_s$$ đều khác nhau. Gọi $$\lambda_r$$ và $$\lambda_s$$ là hai giá trị riêng của $$M$$ với vectơ riêng tương ứng $$\vec{v}_r, \vec{v}_s$$, tức $$M\vec{v}_j = \lambda_j \vec{v}_j$$ với $$j = r, s$$. Ta có

$$
M\vec{v}_r (\vec{v}_s)^T + \vec{v}_r (\vec{v}_s)^T M^T = (M\vec{v}_r)(\vec{v}_s)^T + \vec{v}_r (M\vec{v}_s)^T = \lambda_r \vec{v}_r (\vec{v}_s)^T + \lambda_s \vec{v}_r (\vec{v}_s)^T,
$$

nên $$\vec{v}_r (\vec{v}_s)^T$$ là một ma trận riêng của $$L_M$$ ứng với giá trị riêng $$\lambda_r + \lambda_s$$.

Lưu ý rằng nếu $$\lambda_r \neq \lambda_s$$ thì hai vectơ $$\vec{u}, \vec{w}$$ độc lập tuyến tính và hai ma trận $$\vec{u}(\vec{w})^T$$, $$\vec{w}(\vec{u})^T$$ cũng độc lập tuyến tính. Suy ra giá trị riêng $$\lambda_r + \lambda_s$$ có bội hai khi $$r \neq s$$.

Ánh xạ $$L_M$$ tác động trên không gian tuyến tính $$n^2$$ chiều nên có nhiều nhất $$n^2$$ giá trị riêng. Ta đã tìm đủ $$n^2$$ giá trị riêng nên không còn giá trị riêng nào khác trong trường hợp đặc biệt.

Trong trường hợp tổng quát, ma trận $$M$$ là giới hạn của một dãy ma trận $$M_1, M_2, \ldots$$ thuộc trường hợp đặc biệt nói trên. Theo tính liên tục của các giá trị riêng, ta thu được các giá trị riêng của $$L_M$$ là

- $$2\lambda_r$$ với bội $$m_r^2$$ ($$r = 1, \ldots, k$$);
- $$\lambda_r + \lambda_s$$ với bội $$2m_r m_s$$ ($$1 \le r < s \le k$$).

(Có thể xảy ra trường hợp các tổng $$\lambda_r + \lambda_s$$ không đôi một phân biệt; với các giá trị trùng nhau đó, ta cộng các bội tương ứng lại.)
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải 1.** Trước hết ta dùng bất đẳng thức

$$
x^{-1} - 1 \ge \vert\ln x\vert, \qquad x \in (0, 1],
$$

đúng vì

$$
(x^{-1} - 1)\big\vert_{x=1} = \vert\ln x\vert\big\vert_{x=1} = 0,
$$

$$
(x^{-1} - 1)' = -\frac{1}{x^2} \le -\frac{1}{x} = \vert\ln x\vert', \qquad x \in (0, 1].
$$

Do đó

$$
\int_0^1 \int_0^1 \frac{dx\,dy}{x^{-1} + \vert\ln y\vert - 1} \le \int_0^1 \int_0^1 \frac{dx\,dy}{\vert\ln x\vert + \vert\ln y\vert} = \int_0^1 \int_0^1 \frac{dx\,dy}{\vert\ln(x \cdot y)\vert}.
$$

Đổi biến $$y = u/x$$, ta thu được

$$
\int_0^1 \int_0^1 \frac{dx\,dy}{\vert\ln(x \cdot y)\vert} = \int_0^1 \left(\int_u^1 \frac{dx}{x}\right) \frac{du}{\vert\ln u\vert} = \int_0^1 \vert\ln u\vert \cdot \frac{du}{\vert\ln u\vert} = 1.
$$

**Lời giải 2.** Đổi biến $$s = x^{-1} - 1$$ và $$u = s - \ln y$$, ta có

$$
\int_0^1 \int_0^1 \frac{dx\,dy}{x^{-1} + \vert\ln y\vert - 1} = \int_0^\infty \int_s^\infty \frac{e^{s-u}}{(s + 1)^2 u}\,du\,ds = \int_0^\infty \left(\int_0^u \frac{e^s}{(s + 1)^2}\,ds\right) \frac{e^{-u}}{u}\,du.
$$

Vì hàm $$\frac{e^s}{(s + 1)^2}$$ lồi nên

$$
\int_0^u \frac{e^s}{(s + 1)^2}\,ds \le \frac{u}{2}\left(\frac{e^u}{(u + 1)^2} + 1\right)
$$

suy ra

$$
\int_0^1 \int_0^1 \frac{dx\,dy}{x^{-1} + \vert\ln y\vert - 1} \le \int_0^\infty \frac{u}{2}\left(\frac{e^u}{(u + 1)^2} + 1\right) \frac{e^{-u}}{u}\,du = \frac{1}{2}\left(\int_0^\infty \frac{du}{(u + 1)^2} + \int_0^\infty e^{-u}\,du\right) = 1.
$$
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Đại lượng $$S(A_n^{k-1})$$ có một ý nghĩa tổ hợp đặc biệt. Xét một bảng $$n \times k$$ điền các số $$0$$ và $$1$$ sao cho không có hình vuông $$2 \times 2$$ nào gồm toàn số $$1$$. Ký hiệu số cách điền như vậy là $$F_{nk}$$. Mỗi hàng của bảng tương ứng với biểu diễn nhị phân của một số nguyên từ $$0$$ đến $$2^n - 1$$. $$F_{nk}$$ bằng số bộ $$k$$ số nguyên sao cho mỗi hai số liên tiếp tương ứng với một cách điền bảng $$n \times 2$$ không chứa hình vuông $$2 \times 2$$ gồm toàn số $$1$$.

Xét biểu diễn nhị phân của hai số nguyên $$i$$ và $$j$$: $$i_n i_{n-1} \ldots i_1$$ và $$j_n j_{n-1} \ldots j_1$$. Có hai trường hợp:

1. Nếu $$i_n j_n = 0$$ thì $$i$$ và $$j$$ có thể đứng liên tiếp khi và chỉ khi $$i_{n-1} \ldots i_1$$ và $$j_{n-1} \ldots j_1$$ có thể đứng liên tiếp.
2. Nếu $$i_n = j_n = 1$$ thì $$i$$ và $$j$$ có thể đứng liên tiếp khi và chỉ khi $$i_{n-1} j_{n-1} = 0$$ và $$i_{n-2} \ldots i_1$$ và $$j_{n-2} \ldots j_1$$ có thể đứng liên tiếp.

Do đó $$i$$ và $$j$$ có thể đứng liên tiếp khi và chỉ khi phần tử ở hàng $$i + 1$$, cột $$j + 1$$ của $$A_n$$ bằng $$1$$. Ký hiệu phần tử này là $$a_{i,j}$$, tổng

$$
S(A_n^{k-1}) = \sum_{i_1=0}^{2^n - 1} \cdots \sum_{i_k=0}^{2^n - 1} a_{i_1 i_2} a_{i_2 i_3} \cdots a_{i_{k-1} i_k}
$$

đếm đúng số cách điền thỏa mãn. Vì vậy $$F_{nk} = S(A_n^{k-1})$$.

Từ đẳng thức hiển nhiên $$F_{nk} = F_{kn}$$, ta có điều phải chứng minh.
</details>

<p class="mp-credit">Nguồn: 11th IMC, Skopje, 25–26 July 2004, Day 2, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
