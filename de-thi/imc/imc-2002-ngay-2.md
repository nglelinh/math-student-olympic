---
layout: page
title: "IMC 2002, ngày thi thứ hai (Warsaw, 19–25/7/2002)"
lang: vi
permalink: /de-thi/imc/imc-2002-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2002, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 19&ndash;25/7/2002 (Warsaw) &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Tính định thức của ma trận $$n \times n$$ $$A = [a_{ij}]$$ với

$$
a_{ij} = \begin{cases} (-1)^{\lvert i - j \rvert}, & \text{nếu } i \neq j, \\ 2, & \text{nếu } i = j. \end{cases}
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Có $$200$$ sinh viên tham gia một kỳ thi toán gồm $$6$$ bài. Biết rằng mỗi bài được giải đúng bởi ít nhất $$120$$ thí sinh. Chứng minh rằng tồn tại hai sinh viên sao cho mỗi bài đều được giải đúng bởi ít nhất một trong hai sinh viên đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Với mỗi $$n \ge 1$$, đặt

$$
a_n = \sum_{k=0}^\infty \frac{k^n}{k!}, \qquad b_n = \sum_{k=0}^\infty (-1)^k \frac{k^n}{k!}.
$$

Chứng minh rằng $$a_n \cdot b_n$$ là một số nguyên.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Trong tứ diện $$OABC$$, đặt $$\angle BOC = \alpha$$, $$\angle COA = \beta$$ và $$\angle AOB = \gamma$$. Gọi $$\sigma$$ là góc giữa hai mặt phẳng $$(OAB)$$ và $$(OAC)$$, và $$\tau$$ là góc giữa hai mặt phẳng $$(OBA)$$ và $$(OBC)$$. Chứng minh rằng

$$
\gamma > \beta \cdot \cos \sigma + \alpha \cdot \cos \tau.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$A$$ là ma trận phức cỡ $$n \times n$$ với $$n > 1$$. Chứng minh rằng

$$
A\overline{A} = I_n \iff \exists\, S \in GL_n(\mathbb{C}) \quad \text{sao cho} \quad A = S\overline{S}^{-1}.
$$

(Nếu $$A = [a_{ij}]$$ thì $$\overline{A} = [\overline{a_{ij}}]$$, trong đó $$\overline{a_{ij}}$$ là số phức liên hợp của $$a_{ij}$$; $$GL_n(\mathbb{C})$$ là tập các ma trận phức khả nghịch cỡ $$n \times n$$, và $$I_n$$ là ma trận đơn vị.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$f : \mathbb{R}^n \to \mathbb{R}$$ là một hàm lồi có gradient $$\nabla f = \left(\frac{\partial f}{\partial x_1}, \ldots, \frac{\partial f}{\partial x_n}\right)$$ tồn tại tại mọi điểm của $$\mathbb{R}^n$$ và thỏa mãn

$$
\exists L > 0 \quad \forall x_1, x_2 \in \mathbb{R}^n \quad \lVert \nabla f(x_1) - \nabla f(x_2) \rVert \le L \lVert x_1 - x_2 \rVert.
$$

Chứng minh rằng

$$
\forall x_1, x_2 \in \mathbb{R}^n \quad \lVert \nabla f(x_1) - \nabla f(x_2) \rVert^2 \le L \langle \nabla f(x_1) - \nabla f(x_2),\, x_1 - x_2 \rangle. \tag{1}
$$

Trong công thức này, $$\langle a, b \rangle$$ là tích vô hướng của hai vectơ $$a$$ và $$b$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Cộng hàng thứ hai vào hàng thứ nhất, cộng hàng thứ ba vào hàng thứ hai, $$\ldots$$, cộng hàng thứ $$n$$ vào hàng thứ $$(n-1)$$; định thức không đổi và ta thu được

$$
\det(A) = \begin{vmatrix}
2 & -1 & +1 & \ldots & \pm 1 & \mp 1 \\
-1 & 2 & -1 & \ldots & \mp 1 & \pm 1 \\
+1 & -1 & 2 & \ldots & \pm 1 & \mp 1 \\
\vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\
\mp 1 & \pm 1 & \mp 1 & \ldots & 2 & -1 \\
\pm 1 & \mp 1 & \pm 1 & \ldots & -1 & 2
\end{vmatrix}
= \begin{vmatrix}
1 & 1 & 0 & 0 & \ldots & 0 & 0 \\
0 & 1 & 1 & 0 & \ldots & 0 & 0 \\
0 & 0 & 1 & 1 & \ldots & 0 & 0 \\
\vdots & \vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\
0 & 0 & 0 & 0 & \ldots & 1 & 1 \\
\pm 1 & \mp 1 & \pm 1 & \mp 1 & \ldots & -1 & 2
\end{vmatrix}.
$$

Tiếp theo trừ cột thứ nhất khỏi cột thứ hai, trừ cột thứ hai mới khỏi cột thứ ba, $$\ldots$$, và cuối cùng trừ cột thứ $$(n-1)$$ khỏi cột thứ $$n$$. Ta thu được

$$
\det(A) = \begin{vmatrix}
1 & 0 & 0 & \ldots & 0 & 0 \\
0 & 1 & 0 & \ldots & 0 & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\
0 & 0 & 0 & \ldots & 1 & 0 \\
0 & 0 & 0 & \ldots & 0 & n+1
\end{vmatrix} = n + 1.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Với mỗi cặp sinh viên, xét tập hợp các bài toán mà cả hai đều không giải được. Có $$\binom{200}{2} = 19900$$ tập như vậy; ta cần chứng minh có ít nhất một tập rỗng.

Với mỗi bài toán, có nhiều nhất $$80$$ sinh viên không giải được. Từ các sinh viên này có nhiều nhất $$\binom{80}{2} = 3160$$ cặp, nên bài toán đó thuộc nhiều nhất $$3160$$ tập. Cả $$6$$ bài toán gộp lại thuộc nhiều nhất $$6 \cdot 3160 = 18960$$ tập.

Do đó, ít nhất $$19900 - 18960 = 940$$ tập phải rỗng.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Ta chứng minh bằng quy nạp theo $$n$$ rằng $$a_n / e$$ và $$b_n e$$ là các số nguyên; ta xét luôn cả $$n = 0$$ (quy ước $$0^0 = 1$$).

Từ khai triển chuỗi lũy thừa của $$e^x$$, ta có $$a_0 = e^1 = e$$ và $$b_0 = e^{-1} = 1/e$$.

Giả sử với một số $$n \ge 0$$, tất cả $$a_0, a_1, \ldots, a_n$$ và $$b_0, b_1, \ldots, b_n$$ lần lượt là bội nguyên của $$e$$ và $$1/e$$. Theo định lý nhị thức,

$$
a_{n+1} = \sum_{k=0}^\infty \frac{(k+1)^{n+1}}{(k+1)!} = \sum_{k=0}^\infty \frac{(k+1)^n}{k!} = \sum_{k=0}^\infty \sum_{m=0}^n \binom{n}{m} \frac{k^m}{k!} = \sum_{m=0}^n \binom{n}{m} \sum_{k=0}^\infty \frac{k^m}{k!} = \sum_{m=0}^n \binom{n}{m} a_m,
$$

và tương tự

$$
b_{n+1} = \sum_{k=0}^\infty (-1)^{k+1} \frac{(k+1)^{n+1}}{(k+1)!} = -\sum_{k=0}^\infty (-1)^k \frac{(k+1)^n}{k!} = -\sum_{m=0}^n \binom{n}{m} \sum_{k=0}^\infty (-1)^k \frac{k^m}{k!} = -\sum_{m=0}^n \binom{n}{m} b_m.
$$

Vậy $$a_{n+1}$$ và $$b_{n+1}$$ là tổ hợp tuyến tính với hệ số nguyên của các số hạng trước đó, hoàn tất phép chứng minh.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Không mất tính tổng quát, giả sử $$OA = OB = OC = 1$$. Giao của mặt cầu đơn vị tâm $$O$$ với các góc $$AOB, BOC, COA$$ là ba hình quạt tròn có diện tích lần lượt bằng $$\frac{1}{2}\gamma$$, $$\frac{1}{2}\alpha$$ và $$\frac{1}{2}\beta$$.

Chiếu vuông góc hai hình quạt $$AOC$$ và $$COB$$ xuống mặt phẳng $$(OAB)$$. Gọi $$C'$$ là hình chiếu của $$C$$, còn $$A', B'$$ lần lượt là điểm đối xứng của $$A, B$$ qua $$O$$. Do tính chất hình chiếu, $$OC' < 1$$.

Hình chiếu của các cung $$AC$$ và $$BC$$ là các cung elip có trục lớn lần lượt là $$AA'$$ và $$BB'$$ (elip có thể suy biến khi $$\sigma$$ hoặc $$\tau$$ là góc vuông). Hai elip cắt nhau tại $$4$$ điểm; mỗi nửa elip nối $$A$$ với $$A'$$ cắt mỗi nửa elip nối $$B$$ với $$B'$$. Không thể có nhiều giao điểm hơn vì hai đường cônic phân biệt có tối đa $$4$$ điểm chung.

Diện tích đại số (có dấu) của hình chiếu hai hình quạt $$AOC$$ và $$COB$$ lần lượt là $$\frac{1}{2}\beta \cdot \cos \sigma$$ và $$\frac{1}{2}\alpha \cdot \cos \tau$$. Bất đẳng thức cần chứng minh nói rằng tổng hai diện tích có dấu này nhỏ hơn diện tích hình quạt $$BOA$$.

Xét ba trường hợp theo dấu của $$\cos \sigma$$ và $$\cos \tau$$. Nếu cả hai đều dương (trường hợp (a)), hình chiếu của $$OAC$$ và $$OBC$$ nằm bên trong hình quạt $$OAB$$, không có điểm trong chung và không phủ kín $$OAB$$, suy ra điều phải chứng minh. Trong hai trường hợp (b) và (c) có ít nhất một dấu âm, hình chiếu mang dấu dương nằm gọn trong hình quạt $$OAB$$, nên bất đẳng thức hiển nhiên đúng.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Chiều $$\Leftarrow$$ hiển nhiên: nếu $$A = S\overline{S}^{-1}$$ thì $$A\overline{A} = S\overline{S}^{-1} \cdot \overline{S}S^{-1} = I_n$$.

Với chiều $$\Rightarrow$$, ta cần chứng minh tồn tại ma trận khả nghịch $$S$$ sao cho $$A\overline{S} = S$$.

Lấy một số phức khác không $$w$$ bất kỳ và đặt $$S = wA + \overline{w}I_n$$. Khi đó $$A\overline{S} = A(\overline{w}\overline{A} + wI_n) = \overline{w}I_n + wA = S$$. Nếu $$S$$ suy biến thì $$\frac{1}{w}S = A - (\overline{w}/w)I_n$$ cũng suy biến, do đó $$\overline{w}/w$$ là một giá trị riêng của $$A$$. Vì $$A$$ chỉ có hữu hạn giá trị riêng còn $$\overline{w}/w$$ có thể nhận mọi giá trị trên đường tròn đơn vị, tồn tại $$w$$ sao cho $$S$$ khả nghịch.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Đặt $$g(x) = f(x) - f(x_1) - \langle \nabla f(x_1),\, x - x_1 \rangle$$. Rõ ràng $$g$$ có cùng các tính chất như $$f$$. Hơn nữa $$g(x_1) = 0$$, $$\nabla g(x_1) = 0$$ và do tính lồi, $$g$$ đạt cực tiểu toàn cục bằng $$0$$ tại $$x_1$$. Ta chứng minh

$$
g(x_2) \ge \frac{1}{2L} \lVert \nabla g(x_2) \rVert^2. \tag{2}
$$

Đặt $$y_0 = x_2 - \frac{1}{L}\nabla g(x_2)$$ *(bản PDF gốc in nhầm có dấu chuẩn $$\lVert \nabla g(x_2) \rVert$$)* và $$y(t) = y_0 + t(x_2 - y_0)$$. Khi đó

$$
\begin{aligned}
g(x_2) &= g(y_0) + \int_0^1 \langle \nabla g(y(t)),\, x_2 - y_0 \rangle\,dt \\
&= g(y_0) + \langle \nabla g(x_2),\, x_2 - y_0 \rangle - \int_0^1 \langle \nabla g(x_2) - \nabla g(y(t)),\, x_2 - y_0 \rangle\,dt \\
&\ge 0 + \frac{1}{L} \lVert \nabla g(x_2) \rVert^2 - \int_0^1 \lVert \nabla g(x_2) - \nabla g(y(t)) \rVert \cdot \lVert x_2 - y_0 \rVert\,dt \\
&\ge \frac{1}{L} \lVert \nabla g(x_2) \rVert^2 - \lVert x_2 - y_0 \rVert \int_0^1 L \lVert x_2 - y(t) \rVert\,dt \\
&= \frac{1}{L} \lVert \nabla g(x_2) \rVert^2 - L \lVert x_2 - y_0 \rVert^2 \int_0^1 (1 - t)\,dt = \frac{1}{2L} \lVert \nabla g(x_2) \rVert^2.
\end{aligned}
$$

*(Ghi chú: trong bản PDF gốc, dòng thứ tư in nhầm $$L\lVert x_2 - g(y) \rVert$$ thay vì $$L\lVert x_2 - y(t) \rVert$$, và dòng cuối in $$\int_0^1 t\,dt$$ cùng giá trị với $$\int_0^1 (1 - t)\,dt = \frac{1}{2}$$.)*

Thay định nghĩa của $$g$$ vào (2), ta được

$$
f(x_2) - f(x_1) - \langle \nabla f(x_1),\, x_2 - x_1 \rangle \ge \frac{1}{2L} \lVert \nabla f(x_2) - \nabla f(x_1) \rVert^2,
$$

$$
\lVert \nabla f(x_2) - \nabla f(x_1) \rVert^2 \le 2L \langle \nabla f(x_1),\, x_1 - x_2 \rangle + 2L(f(x_2) - f(x_1)). \tag{3}
$$

Đổi vai trò $$x_1$$ và $$x_2$$, ta có

$$
\lVert \nabla f(x_2) - \nabla f(x_1) \rVert^2 \le 2L \langle \nabla f(x_2),\, x_2 - x_1 \rangle + 2L(f(x_1) - f(x_2)). \tag{4}
$$

Lấy trung bình cộng của (3) và (4) ta thu được (1).
</details>

<p class="mp-credit">Nguồn: 9th IMC 2002, Warsaw, 19&ndash;25/7/2002, Second Day, Problems và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
