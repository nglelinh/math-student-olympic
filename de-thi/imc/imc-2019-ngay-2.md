---
layout: page
title: "IMC 2019, ngày thi thứ hai (31/7/2019)"
lang: vi
permalink: /de-thi/imc/imc-2019-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2019, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 31/7/2019 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 6 đến 10. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$f, g : \mathbb{R} \longrightarrow \mathbb{R}$$ là các hàm liên tục sao cho $$g$$ khả vi. Giả sử rằng $$\bigl(f(0) - g'(0)\bigr)\bigl(g'(1) - f(1)\bigr) > 0$$. Chứng minh rằng tồn tại một điểm $$c \in (0, 1)$$ sao cho $$f(c) = g'(c)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Gọi $$C = \{4, 6, 8, 9, 10, \ldots\}$$ là tập hợp các hợp số dương. Với mỗi $$n \in C$$, gọi $$a_n$$ là số nguyên dương nhỏ nhất $$k$$ sao cho $$k!$$ chia hết cho $$n$$. Xác định xem chuỗi sau có hội tụ hay không:

$$
\sum_{n \in C} \left(\frac{a_n}{n}\right)^n. \tag{1}
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Cho $$x_1, \ldots, x_n$$ là các số thực. Với mỗi tập $$I \subset \{1, 2, \ldots, n\}$$, đặt $$s(I) = \sum_{i \in I} x_i$$. Giả sử rằng hàm $$I \mapsto s(I)$$ nhận ít nhất $$1.8^n$$ giá trị phân biệt khi $$I$$ chạy qua tất cả $$2^n$$ tập con của $$\{1, 2, \ldots, n\}$$. Chứng minh rằng số tập con $$I \subset \{1, 2, \ldots, n\}$$ thỏa mãn $$s(I) = 2019$$ không vượt quá $$1.7^n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 9.** Tìm tất cả các số nguyên dương $$n$$ sao cho tồn tại các ma trận thực khả nghịch $$A$$ và $$B$$ cỡ $$n \times n$$ thỏa mãn $$AB - BA = B^2 A$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 10.** Chọn ngẫu nhiên, độc lập và phân bố đều 2019 điểm trong hình tròn đơn vị $$\{(x, y) \in \mathbb{R}^2 : x^2 + y^2 \leqslant 1\}$$. Gọi $$C$$ là bao lồi của các điểm đã chọn. Xác suất nào lớn hơn: $$C$$ là một đa giác có ba đỉnh, hay một đa giác có bốn đỉnh?
</div>

## Lời giải

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: Fereshteh Malek, Đại học Công nghệ K. N. Toosi.*

**Lời giải.** Định nghĩa $$F(x) = \int_0^x f(t)\,dt$$ và đặt $$h(x) = F(x) - g(x)$$. Do $$f$$ liên tục nên $$F' = f$$, suy ra $$h' = f - g'$$.

Giả thiết có thể viết lại thành $$h'(0)\bigl(-h'(1)\bigr) > 0$$, nên $$h'(0)$$ và $$h'(1)$$ trái dấu. Theo định lý giá trị trung bình cho đạo hàm (tính chất Darboux của đạo hàm), tồn tại một điểm $$c$$ nằm giữa $$0$$ và $$1$$ sao cho $$h'(c) = 0$$, tức là $$f(c) = g'(c)$$.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: Orif Ibrogimov, ETH Zurich & Đại học Quốc gia Uzbekistan.*

**Lời giải.** Chuỗi (1) hội tụ. Ta sẽ chứng minh rằng $$\dfrac{a_n}{n} \leqslant \dfrac{2}{3}$$ với mọi $$n > 4$$; khi đó chuỗi cấp số nhân $$\sum \bigl(\frac{2}{3}\bigr)^n$$ trội hơn (1).

**Trường hợp 1:** $$n$$ có ít nhất hai ước nguyên tố phân biệt. Khi đó $$n$$ có thể phân tích thành $$n = qr$$ với hai số nguyên dương nguyên tố cùng nhau $$q, r \geqslant 2$$; không mất tính tổng quát giả sử $$q > r$$. Chú ý rằng $$q \mid q!$$ và $$r \mid r! \mid q!$$, nên $$n = qr \mid q!$$; suy ra $$a_n \leqslant q$$ và do đó

$$
\frac{a_n}{n} \leqslant \frac{q}{n} = \frac{1}{r} \leqslant \frac{1}{2}.
$$

**Trường hợp 2:** $$n$$ là bình phương của một số nguyên tố, $$n = p^2$$ với số nguyên tố $$p \geqslant 3$$. Từ $$p^2 \mid p \cdot 2p \mid (2p)!$$ ta được $$a_n = 2p$$, nên

$$
\frac{a_n}{n} = \frac{2p}{p^2} = \frac{2}{p} \leqslant \frac{2}{3}.
$$

**Trường hợp 3:** $$n$$ là lũy thừa của một số nguyên tố, $$n = p^k$$ với số nguyên tố $$p$$ và $$k \geqslant 3$$. Nhận xét rằng $$n = p^k \mid p \cdot p^2 \cdots p^{k-1}$$, nên $$a_n \leqslant p^{k-1}$$ và do đó

$$
\frac{a_n}{n} \leqslant \frac{p^{k-1}}{p^k} = \frac{1}{p} \leqslant \frac{1}{2}.
$$
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: Fedor Part và Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải.** Chọn các tập con phân biệt $$I_1, \ldots, I_A \subset \{1, 2, \ldots, n\}$$ với $$A \geqslant 1.8^n$$ (có các giá trị $$s(I_a)$$ đôi một phân biệt), và gọi $$J_1, \ldots, J_B \subset \{1, 2, \ldots, n\}$$ là tất cả các tập sao cho $$s(J_i) = 2019$$; giả sử phản chứng rằng $$B \geqslant 1.7^n$$.

Mỗi tập $$I \subset \{1, 2, \ldots, n\}$$ có thể đồng nhất với một vectơ $$0$$–$$1$$ độ dài $$n$$: tọa độ thứ $$k$$ bằng $$1$$ nếu $$k \in I$$. Khi đó $$s(I) = \langle I, X \rangle$$, trong đó $$X = (x_1, \ldots, x_n)$$ và $$\langle \cdot, \cdot \rangle$$ ký hiệu tích vô hướng thông thường.

Với mọi cặp có thứ tự $$(a, b) \in \{1, \ldots, A\} \times \{1, \ldots, B\}$$, xét vectơ $$I_a - J_b \in \{-1, 0, 1\}^n$$. Theo nguyên lý Dirichlet, vì $$AB \geqslant (1.8 \cdot 1.7)^n = 3.06^n > 3^n$$, tồn tại hai cặp phân biệt $$(a, b)$$ và $$(c, d)$$ sao cho $$I_a - J_b = I_c - J_d$$. Nhân vô hướng hai vế với $$X$$ ta được $$s(I_a) - 2019 = s(I_c) - 2019$$; suy ra $$a = c$$. Nhưng khi đó $$J_b = J_d$$, tức là $$b = d$$, và hai cặp trùng nhau. Mâu thuẫn.
</details>

<details markdown="1">
<summary>Bài 9</summary>

*Người đề xuất: Karen Keryan, Đại học Tổng hợp Yerevan & Đại học Hoa Kỳ ở Armenia, Yerevan.*

**Lời giải.** Ta chứng minh tồn tại các ma trận $$A$$ và $$B$$ như vậy khi và chỉ khi $$n$$ chẵn.

**I.** Giả sử $$n$$ lẻ và tồn tại các ma trận khả nghịch $$A, B$$ cỡ $$n \times n$$ thỏa mãn $$AB - BA = B^2 A$$. Suy ra $$B = A^{-1}(B^2 + B)A$$, nên hai ma trận $$B$$ và $$B^2 + B$$ đồng dạng và do đó có cùng các giá trị riêng. Vì $$n$$ lẻ, ma trận $$B$$ có một giá trị riêng thực; ký hiệu nó là $$\lambda_1$$. Khi đó $$\lambda_2 := \lambda_1^2 + \lambda_1$$ là một giá trị riêng của $$B^2 + B$$, do đó cũng là một giá trị riêng của $$B$$. Tương tự, $$\lambda_3 := \lambda_2^2 + \lambda_2$$ là một giá trị riêng của $$B$$. Lặp lại quá trình này và chú ý rằng số giá trị riêng của $$B$$ hữu hạn, tồn tại $$k \leqslant l$$ sao cho $$\lambda_{l+1} = \lambda_k$$. Khi đó

$$
\begin{aligned}
\lambda_{k+1} &= \lambda_k^2 + \lambda_k \\
\lambda_{k+2} &= \lambda_{k+1}^2 + \lambda_{k+1} \\
&\;\;\vdots \\
\lambda_l &= \lambda_{l-1}^2 + \lambda_{l-1} \\
\lambda_k &= \lambda_l^2 + \lambda_l.
\end{aligned}
$$

Cộng các phương trình này lại ta được $$\lambda_k^2 + \lambda_{k+1}^2 + \cdots + \lambda_l^2 = 0$$. Vì tất cả các $$\lambda_i$$ đều thực (do $$\lambda_1$$ thực), suy ra $$\lambda_k = \cdots = \lambda_l = 0$$, mâu thuẫn với việc $$B$$ khả nghịch.

**II.** Bây giờ ta xây dựng các ma trận $$A, B$$ như vậy với $$n$$ chẵn. Đặt

$$
A_2 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \quad \text{và} \quad B_2 = \begin{pmatrix} -1 & 1 \\ -1 & -1 \end{pmatrix}.
$$

Dễ kiểm tra $$A_2, B_2$$ khả nghịch và thỏa mãn điều kiện bài toán. Với $$n = 2k$$, các ma trận khối cỡ $$n \times n$$

$$
A = \begin{pmatrix}
A_2 & 0 & \cdots & 0 \\
0 & A_2 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & A_2
\end{pmatrix}, \qquad
B = \begin{pmatrix}
B_2 & 0 & \cdots & 0 \\
0 & B_2 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & B_2
\end{pmatrix}
$$

cũng khả nghịch và thỏa mãn điều kiện.
</details>

<details markdown="1">
<summary>Bài 10</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải.** Ta sẽ chỉ ra rằng xác suất để bao lồi là tứ giác lớn hơn.

Đặt $$\mathcal{D} = \{(x, y) \in \mathbb{R}^2 : x^2 + y^2 \leqslant 1\}$$. Ký hiệu các điểm ngẫu nhiên là $$X_1, \ldots, X_{2019}$$ và đặt

$$
\begin{aligned}
p &= P(C \text{ là tam giác với các đỉnh } X_1, X_2, X_3), \\
q &= P(C \text{ là tứ giác lồi với các đỉnh } X_1, X_2, X_3, X_4).
\end{aligned}
$$

Theo tính đối xứng ta có $$P(C \text{ là tam giác}) = \binom{2019}{3} p$$, $$P(C \text{ là tứ giác}) = \binom{2019}{4} q$$, và ta cần chứng minh $$\binom{2019}{4} q > \binom{2019}{3} p$$, tương đương với $$p < \frac{2016}{4} q = 504q$$.

Chú ý rằng $$p$$ là trung bình theo $$X_1, X_2, X_3$$ của biểu thức

$$
u(X_1, X_2, X_3) = P(X_4 \in \triangle X_1 X_2 X_3) \cdot P(X_5, X_6, \ldots, X_{2019} \in \triangle X_1 X_2 X_3),
$$

và $$q$$ không nhỏ hơn trung bình theo $$X_1, X_2, X_3$$ của

$$
v(X_1, X_2, X_3) = P(X_1, X_2, X_3, X_4 \text{ tạo thành tứ giác lồi}) \cdot P(X_5, X_6, \ldots, X_{2019} \in \triangle X_1 X_2 X_3).
$$

Do đó chỉ cần chứng minh $$u(X_1, X_2, X_3) \leqslant 500v(X_1, X_2, X_3)$$ với mọi $$X_1, X_2, X_3$$. Điều này tương đương với $$\operatorname{area}(\triangle X_1 X_2 X_3) \leqslant 500\operatorname{area}(\Omega)$$, trong đó $$\Omega = \{Y \in \mathcal{D} : X_1, X_2, X_3, Y \text{ tạo thành tứ giác lồi}\}$$.

Giả sử ngược lại rằng $$\operatorname{area}(\triangle X_1 X_2 X_3) > 500\operatorname{area}(\Omega)$$.

Cho các đường thẳng $$X_1 X_2, X_1 X_3, X_2 X_3$$ cắt biên của $$\mathcal{D}$$ tại $$A_1, A_2, A_3, B_1, B_2, B_3$$; các đường thẳng này chia $$\mathcal{D}$$ thành 7 miền: tam giác trung tâm $$\mathcal{D}_0 = \triangle X_1 X_2 X_3$$, ba miền góc $$\mathcal{D}_1, \mathcal{D}_2, \mathcal{D}_3$$ lần lượt đối diện các đỉnh $$X_1, X_2, X_3$$, và ba miền cạnh $$\mathcal{D}_4, \mathcal{D}_5, \mathcal{D}_6$$ lần lượt kề các cạnh $$X_2 X_3, X_1 X_2, X_1 X_3$$, sao cho $$\Omega = \mathcal{D}_4 \cup \mathcal{D}_5 \cup \mathcal{D}_6$$. *(Bản PDF gốc có hình minh họa ở trang 3 biểu diễn cách phân hoạch hình tròn đơn vị $$\mathcal{D}$$ với các giao điểm biên $$A_1, B_1, A_2, B_2, A_3, B_3$$.)*

Theo giả thiết phản chứng,

$$
\operatorname{area}(\mathcal{D}_4) + \operatorname{area}(\mathcal{D}_5) + \operatorname{area}(\mathcal{D}_6) = \operatorname{area}(\Omega) < \frac{1}{500}\operatorname{area}(\mathcal{D}_0) < \frac{1}{500}\operatorname{area}(\mathcal{D}) = \frac{\pi}{500}.
$$

Từ $$\triangle X_1 X_3 B_3 \subset \Omega$$ ta được $$X_3 B_3 / X_3 X_2 = \operatorname{area}(\triangle X_1 X_3 B_3) / \operatorname{area}(\triangle X_1 X_2 X_3) < 1/500$$, nên $$X_3 B_3 < \frac{1}{500} X_2 X_3 < \frac{1}{250}$$. Tương tự, độ dài các đoạn $$A_1 X_1, B_1 X_1, A_2 X_2, B_2 X_2, A_3 X_3$$ đều nhỏ hơn $$\frac{1}{250}$$ *(chú ý: bản PDF gốc ghi nhầm $$A_3 X_2$$ thay cho $$A_3 X_3$$)*.

Các miền $$\mathcal{D}_1, \mathcal{D}_2, \mathcal{D}_3$$ có thể được phủ bởi các hình tròn bán kính $$\frac{1}{250}$$, nên

$$
\operatorname{area}(\mathcal{D}_1) + \operatorname{area}(\mathcal{D}_2) + \operatorname{area}(\mathcal{D}_3) < 3 \cdot \frac{\pi}{250^2}.
$$

Cuối cùng, đã biết rằng diện tích của mọi tam giác nằm trong hình tròn đơn vị không vượt quá $$\frac{3\sqrt{3}}{4}$$, nên

$$
\operatorname{area}(\mathcal{D}_0) \leqslant \frac{3\sqrt{3}}{4}.
$$

Nhưng khi đó

$$
\sum_{i=0}^{6} \operatorname{area}(\mathcal{D}_i) < \frac{3\sqrt{3}}{4} + 3 \cdot \frac{\pi}{250^2} + \frac{\pi}{500} < \operatorname{area}(\mathcal{D}),
$$

mâu thuẫn.
</details>

<p class="mp-credit">Nguồn: IMC 2019, Blagoevgrad, Bulgaria, Day 2, July 31, 2019, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
