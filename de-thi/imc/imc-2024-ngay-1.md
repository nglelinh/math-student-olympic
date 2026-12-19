---
layout: page
title: "IMC 2024, ngày thi thứ nhất (7/8/2024)"
lang: vi
permalink: /de-thi/imc/imc-2024-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2024, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 7/8/2024 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Xác định tất cả các cặp $$(a, b) \in \mathbb{C} \times \mathbb{C}$$ thỏa mãn

$$
\lvert a \rvert = \lvert b \rvert = 1 \quad \text{và} \quad a + b + a\overline{b} \in \mathbb{R}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Với $$n = 1, 2, \ldots$$ đặt

$$
S_n = \log\left(\sqrt[n^2]{1^1 \cdot 2^2 \cdot \ldots \cdot n^n}\right) - \log(\sqrt{n}),
$$

trong đó $$\log$$ là logarit tự nhiên. Tìm $$\displaystyle\lim_{n \to \infty} S_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Với những số nguyên dương $$n$$ nào thì tồn tại một ma trận $$A$$ cỡ $$n \times n$$ có tất cả các phần tử thuộc $$\{0, 1\}$$, sao cho $$A^2$$ là ma trận gồm toàn số 1?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$g$$ và $$h$$ là hai phần tử khác nhau của một nhóm $$G$$, và cho $$n$$ là một số nguyên dương. Xét một dãy $$w = (w_1, w_2, \ldots)$$ không tuần hoàn từ một lúc nào đó trở đi, trong đó mỗi $$w_i$$ là $$g$$ hoặc $$h$$. Gọi $$H$$ là nhóm con của $$G$$ sinh bởi tất cả các phần tử có dạng $$w_k w_{k+1} \ldots w_{k+n-1}$$ với $$k \geqslant 1$$. Chứng minh rằng $$H$$ không phụ thuộc vào cách chọn dãy $$w$$ (nhưng có thể phụ thuộc vào $$n$$).
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$n > d$$ là các số nguyên dương. Chọn $$n$$ điểm ngẫu nhiên độc lập, phân phối đều $$x_1, \ldots, x_n$$ trong hình cầu đơn vị $$B \subset \mathbb{R}^d$$ có tâm tại gốc tọa độ. Với một điểm $$p \in B$$, ký hiệu $$f(p)$$ là xác suất để bao lồi của $$x_1, \ldots, x_n$$ chứa $$p$$. Chứng minh rằng nếu $$p, q \in B$$ và khoảng cách từ $$p$$ đến gốc tọa độ nhỏ hơn khoảng cách từ $$q$$ đến gốc tọa độ, thì $$f(p) \geqslant f(q)$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Mike Daas, Đại học Leiden.*

**Gợi ý:** Viết $$a = e^{ix}$$ và $$b = e^{iy}$$ rồi biến đổi vế trái thành một tích.

**Lời giải 1.** Viết $$a = e^{ix}$$ và $$b = e^{iy}$$ với $$x, y \in [0, 2\pi)$$ nào đó. Dùng công thức Euler và các đẳng thức quen thuộc

$$
\sin x + \sin y = 2\sin\frac{x + y}{2}\cos\frac{x - y}{2} \quad \text{và} \quad \sin x = 2\sin\frac{x}{2}\cos\frac{x}{2},
$$

ta viết được vế trái dưới dạng tích như sau:

$$
\begin{aligned}
\operatorname{Im}\left(a + b + a\overline{b}\right) &= \big(\sin x + \sin y\big) + \sin(x - y) \\
&= 2\sin\frac{x + y}{2}\cos\frac{x - y}{2} + 2\sin\frac{x - y}{2}\cos\frac{x - y}{2} \\
&= 2\left(\sin\frac{x + y}{2} + \sin\frac{x - y}{2}\right)\cos\frac{x - y}{2} \\
&= 4\sin\frac{x}{2} \cdot \cos\frac{y}{2} \cdot \cos\frac{x - y}{2}.
\end{aligned}
$$

Do đó, $$a + b + a\overline{b}$$ là số thực khi và chỉ khi $$\sin\frac{x}{2} = 0$$, $$\cos\frac{y}{2} = 0$$ hoặc $$\cos\frac{x - y}{2} = 0$$, lần lượt ứng với $$x = 2k\pi$$, $$y = (2k + 1)\pi$$ và $$x = y + (2k + 1)\pi$$.

Vì vậy, các nghiệm là

$$
(1, b), \quad (a, -1) \quad \text{và} \quad (a, -a) \quad \text{với } \lvert a \rvert = 1, \, \lvert b \rvert = 1.
$$

**Lời giải 2.** Nhận xét rằng

$$
a + b + a\overline{b} \in \mathbb{R} \iff 1 + a + b + a\overline{b} \in \mathbb{R}.
$$

Gọi $$c \in \mathbb{C}$$ là số sao cho $$a = c^2$$. Bây giờ nhận xét rằng

$$
\begin{aligned}
\overline{c}(1 + a + b + a\overline{b}) &= \overline{c} + \overline{c}c^2 + \overline{c}b + \overline{c}c^2\overline{b} \\
&= \overline{c} + c + \overline{c}b + c\overline{b} \in \mathbb{R},
\end{aligned}
$$

trong đó ta dùng $$\overline{c}c = 1$$ và $$z + \overline{z} \in \mathbb{R}$$ với mọi $$z \in \mathbb{C}$$. Ta kết luận rằng hoặc $$c \in \mathbb{R}$$, hoặc $$1 + a + b + a\overline{b} = 0$$. Trong trường hợp thứ nhất, $$c = \pm 1$$ nên $$a = 1$$. Trong trường hợp thứ hai, ta phân tích phương trình thành

$$
(a + b)(1 + \overline{b}) = 1 + a + \lvert b \rvert + a\overline{b} = 0, \quad \text{do đó} \quad a = -b \quad \text{hoặc} \quad b = -1.
$$

Ta tìm được đúng ba họ cặp $$(a, b)$$: các cặp $$(1, b)$$ với $$b$$ nằm trên đường tròn đơn vị; các cặp $$(a, -1)$$ với $$a$$ nằm trên đường tròn đơn vị; và các cặp $$(a, -a)$$ với $$a$$ nằm trên đường tròn đơn vị.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Sergey Chernov, Đại học Tổng hợp Belarus, Minsk.*

**Gợi ý:** $$S_n$$ (gần) là một tổng Riemann của một tích phân nào đó.

**Lời giải.** Biến đổi $$S_n$$ như sau:

$$
\begin{aligned}
S_n &= \frac{1}{n^2}\sum_{k=1}^{n} k\log k - \frac{1}{2}\log n \\
&= \frac{1}{n}\sum_{k=1}^{n}\left(\frac{k}{n}\left(\log\frac{k}{n} + \log n\right)\right) - \frac{1}{2}\log n \\
&= \frac{1}{n}\sum_{k=1}^{n}\frac{k}{n}\log\frac{k}{n} + \frac{\log n}{n^2}\sum_{k=1}^{n} k - \frac{1}{2}\log n \\
&= \frac{1}{n}\sum_{k=1}^{n}\frac{k}{n}\log\frac{k}{n} + \frac{\log n}{n} \cdot \frac{1}{2n}.
\end{aligned}
$$

Ở đây số hạng cuối $$\dfrac{\log n}{2n}$$ tiến tới 0. Tổng $$\dfrac{1}{n}\sum_{k=1}^{n}\dfrac{k}{n}\log\dfrac{k}{n}$$ là một tổng Riemann của hàm khả tích $$f(x) = x\log x$$ trên đoạn $$[0, 1]$$ với phân hoạch đều $$\left\{\dfrac{1}{n}, \dfrac{2}{n}, \ldots, \dfrac{n-1}{n}, \dfrac{n}{n}\right\}$$. Do đó

$$
\lim \frac{1}{n}\sum_{k=1}^{n}\frac{k}{n}\log\frac{k}{n} = \lim \frac{1}{n}\sum_{k=1}^{n} f\left(\frac{k}{n}\right) = \int_0^1 x\log x \, dx = \left[\frac{x^2}{2}\log x - \frac{x^2}{4}\right]_0^1 = -\frac{1}{4}.
$$

Vậy $$\lim S_n$$ tồn tại, và $$\displaystyle\lim_{n \to \infty} S_n = -\frac{1}{4}$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Alex Avdiushenko, Đại học Neapolis Paphos, Síp.*

**Gợi ý:** Gọi $$J$$ là ma trận cỡ $$n \times n$$ gồm toàn số 1. Xét $$A^3 = AJ = JA$$.

**Lời giải. Đáp số:** Ma trận $$A$$ như vậy tồn tại khi và chỉ khi $$n$$ là số chính phương.

Gọi $$J_n$$ là ma trận cỡ $$n \times n$$ gồm toàn số 1, khi đó $$A^2 = J_n$$. Xét đẳng thức

$$
A^3 = AJ_n = J_n A.
$$

Trong ma trận $$AJ_n$$, mọi cột đều bằng tổng các cột của $$A$$, tức là phần tử ở hàng $$i$$, cột $$j$$ của $$AJ_n$$ bằng số số 1 trên hàng thứ $$i$$ của $$A$$. Tương tự, phần tử ở hàng $$i$$, cột $$j$$ của $$J_n A$$ bằng số số 1 trên cột thứ $$j$$ của $$A$$. Các số này phải bằng nhau, nên $$A$$ có cùng một số số 1 trên mỗi hàng và mỗi cột. Gọi số chung đó là $$k$$; khi đó $$AJ_n = J_n A = kJ_n$$.

Bây giờ từ

$$
nJ_n = J_n^2 = (A^2)^2 = A(AJ_n) = A(kJ_n) = k(AJ_n) = k^2 J_n
$$

ta đọc được $$n = k^2$$, nên $$n$$ phải là số chính phương.

Còn lại phải chỉ ra một ví dụ về ma trận $$A$$ cấp $$n = k^2$$. Với $$l = 0, 1, \ldots, k-1$$, gọi $$B_l$$ là ma trận cỡ $$k \times k$$ có phần tử ở hàng $$i$$, cột $$j$$ bằng 1 nếu $$j - i \equiv l \pmod{k}$$ và bằng 0 nếu ngược lại, tức là $$B_l$$ thu được từ ma trận đơn vị bằng cách dịch vòng các cột $$l$$ lần, và đặt

$$
A = \begin{pmatrix}
B_0 & B_1 & B_2 & \ldots & B_{k-1} \\
B_0 & B_1 & B_2 & \ldots & B_{k-1} \\
\vdots & \vdots & \vdots & & \vdots \\
B_0 & B_1 & B_2 & \ldots & B_{k-1}
\end{pmatrix}.
$$

Khối ở hàng $$i$$, cột $$j$$ của $$A^2$$ là

$$
\begin{pmatrix} B_0 & B_1 & \ldots & B_{k-1} \end{pmatrix}
\begin{pmatrix} B_{j-1} \\ \vdots \\ B_{j-1} \end{pmatrix}
= (B_0 + B_1 + \ldots + B_{k-1})B_{j-1} = J_k B_{j-1} = J_k,
$$

nên ma trận này thật sự thỏa mãn $$A^2 = J_{k^2}$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Ivan Mitrofanov, Đại học Saarland.*

**Lời giải.** Gọi $$X_m$$ là tập con của $$G$$ gồm các tích có dạng $$g_1 \ldots g_m$$, trong đó mỗi $$g_i$$ là $$g$$ hoặc $$h$$.

**Bổ đề.** Với mọi $$j = 1, 2, \ldots, n$$ và mọi $$a, b \in X_j$$, tỉ số $$a^{-1}b$$ thuộc $$H$$.

*Chứng minh.* Quy nạp theo $$j$$.

Ta bắt đầu với trường hợp cơ sở $$j = 1$$. Theo nguyên lý Dirichlet, tồn tại $$k < \ell$$ sao cho các dãy $$(w_{k+1}, \ldots, w_{k+n-1})$$ và $$(w_{\ell+1}, \ldots, w_{\ell+n-1})$$ trùng nhau. Nếu $$w_{k+m} = w_{\ell+m}$$ với mọi số nguyên dương $$m$$, thì dãy $$w$$ tuần hoàn từ một lúc nào đó trở đi với chu kỳ $$\ell - k$$. Vậy tồn tại $$m > 0$$ sao cho $$w_{k+m} \neq w_{\ell+m}$$. Ta có $$m \geqslant n$$, nên $$w_{k+m-i} = w_{\ell+m-i}$$ với $$i = 1, 2, \ldots, n-1$$. Do đó, vì các tích $$x = w_{k+m-n+1} \ldots w_{k+m}$$ và $$y = w_{\ell+m-n+1} \ldots w_{\ell+m}$$ đều là phần tử của $$H$$, nhóm con $$H$$ chứa các tỉ số $$x^{-1}y$$ và $$y^{-1}x$$ của chúng. Các tỉ số này bằng $$g^{-1}h$$ và $$h^{-1}g$$ (theo một thứ tự nào đó), điều này kết thúc chứng minh cho $$j = 1$$.

Bước quy nạp từ $$j-1$$ lên $$j$$, $$2 \leqslant j \leqslant n$$. Ta nói một phần tử $$a \in X_j$$ là một $$g$$-phần tử, tương ứng là một $$h$$-phần tử, nếu nó biểu diễn được dưới dạng $$a = ga_1$$, tương ứng $$a = ha_1$$, với $$a_1 \in X_{j-1}$$. Tỉ số của hai $$g$$-phần tử, hoặc của hai $$h$$-phần tử, là tỉ số của hai phần tử của $$X_{j-1}$$, nên thuộc $$H$$ theo giả thiết quy nạp. Vì tính chất $$a^{-1}b \in H$$ là một quan hệ tương đương trên các cặp $$(a, b)$$, chỉ cần tìm một $$g$$-phần tử và một $$h$$-phần tử có tỉ số thuộc $$H$$.

Định nghĩa $$k, \ell, m$$ như trong trường hợp cơ sở. Nhóm con $$H$$ chứa các tích

$$
\begin{aligned}
v &= w_{k+m-n+j} \ldots w_{k+m} w_{k+m+1} \ldots w_{k+m+j-1}, \\
u &= w_{\ell+m-n+j} \ldots w_{\ell+m} w_{\ell+m+1} \ldots w_{\ell+m+j-1}.
\end{aligned}
$$

Tỉ số $$u^{-1}v$$ của chúng là tỉ số của một $$g$$-phần tử và một $$h$$-phần tử trong $$X_j$$, vì $$\{w_{k+m}, w_{\ell+m}\} = \{g, h\}$$ và $$w_{k+m-i} = w_{\ell+m-i}$$ với mọi $$i = 1, 2, \ldots, n-j$$.

Bổ đề với $$j = n$$ cho thấy $$H$$ là nhóm con của $$G$$ sinh bởi $$X_n$$, và cách mô tả này không phụ thuộc vào $$n$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp Saint Petersburg.*

**Lời giải.** Theo tính đối xứng xuyên tâm của phân phối, $$f(p)$$ chỉ phụ thuộc vào $$\lvert op \rvert$$ (khoảng cách giữa $$o$$ và $$p$$), nên ta có thể giả sử $$p$$ nằm trên đoạn thẳng nối $$o$$ và $$q$$. Với các điểm $$x_1, \ldots, x_n$$ và $$x \in B$$, ký hiệu $$f_x(x_1, \ldots, x_n)$$ là hàm chỉ báo của biến cố "$$x$$ nằm trong bao lồi của $$x_1, \ldots, x_n$$". Khẳng định suy ra từ bất đẳng thức tất định sau

$$
\sum f_p(\pm x_1, \ldots, \pm x_n) \geqslant \sum f_q(\pm x_1, \ldots, \pm x_n), \tag{1}
$$

trong đó $$x_1, \ldots, x_n \in B$$ là các điểm bất kỳ ở vị trí tổng quát và các tổng lấy trên tất cả $$2^n$$ cách chọn dấu (ở đây $$o$$ được đồng nhất với gốc tọa độ, tức là $$x$$ và $$-x$$ đối xứng với nhau qua $$o$$). Thật vậy, lấy kỳ vọng trong (1) theo các điểm $$x_1, \ldots, x_n$$ ngẫu nhiên, độc lập, phân phối đều, ta được $$2^n f(p) \geqslant 2^n f(q)$$. (Để chính xác, ở đây "vị trí tổng quát" có nghĩa là mọi tập điểm $$A \subset \{\pm x_1, \ldots, \pm x_n, p, q\}$$ không chứa đồng thời $$x_i$$ và $$-x_i$$ đều không nằm trong một mặt phẳng (afin) $$(\lvert A \rvert - 2)$$ chiều. Điều này đúng với xác suất 1.)

Để chứng minh (1), ta dùng công thức sau cho hàm đặc trưng $$\chi_P$$ của đa diện lồi $$P \subset \mathbb{R}^d$$: nếu $$P_1, \ldots, P_k$$ là tất cả các mặt của $$P$$, và $$Q_i$$ là bao lồi của $$o$$ và $$P_i$$, thì $$\chi_P = \sum \pm \chi_{Q_i}$$, trong đó dấu là cộng nếu $$o$$ và $$P$$ nằm cùng phía đối với $$P_i$$, và là trừ nếu ngược lại. Thật vậy, với mỗi điểm $$p$$ ở vị trí tổng quát, xét cách tia $$op$$ cắt biên của $$P$$ và nhận thấy rằng có nhiều nhất hai số hạng mà đóng góp của vế phải tại điểm $$p$$ khác 0, và tổng đóng góp bằng 1 khi $$p$$ nằm trong $$P$$ và bằng 0 (có thể dưới dạng $$0 = 1 - 1$$) trong trường hợp ngược lại. Dùng công thức này cho mỗi đa diện $$P$$ có $$n$$ đỉnh $$y_1, \ldots, y_n$$, trong đó mỗi $$y_i$$ là $$\pm x_i$$. Các đa diện này là đa diện đơn hình (mọi mặt đều là đơn hình) nhờ điều kiện vị trí tổng quát. Lấy tổng trên tất cả $$2^n$$ đa diện $$P$$ như vậy, ta được biểu diễn của $$\sum \chi_P$$ dưới dạng tổ hợp tuyến tính của các $$\chi_S$$, trong đó $$S$$ là các đơn hình tạo bởi $$o$$ và $$d$$ điểm nào đó trong $$\{\pm x_1, \ldots, \pm x_n\}$$ (không chứa đồng thời $$x_i$$ và $$-x_i$$).

Để chứng minh (1), chỉ cần kiểm tra rằng mọi hệ số của $$\chi_S$$ trong tổ hợp tuyến tính này đều dương (vì hai vế của (1) là giá trị của tổng $$\sum \chi_P$$ tại $$p$$ và $$q$$). Tìm hệ số của $$\chi_S$$, trong đó chẳng hạn $$S$$ là đơn hình có các đỉnh $$o, x_1, \ldots, x_d$$. Mặt phẳng $$\alpha$$ đi qua $$x_1, \ldots, x_d$$ chia $$\mathbb{R}^d$$ thành hai phần $$H^+$$ (chứa $$o$$) và $$H^-$$ (không chứa $$o$$). Với mỗi cặp $$\{x_i, -x_i\}$$ có $$i > d$$, hoặc cả hai điểm thuộc $$H^+$$, hoặc một điểm thuộc $$H^-$$ và điểm kia thuộc $$H^+$$. $$\chi_S$$ đi kèm dấu cộng đối với các $$P$$ có các đỉnh $$x_1, \ldots, x_d$$ và các đỉnh còn lại thuộc $$H^+$$, và đi kèm dấu trừ đối với các $$P$$ có các đỉnh $$x_1, \ldots, x_d$$ và các đỉnh còn lại thuộc $$H^-$$. Dễ thấy số dấu cộng ít nhất bằng số dấu trừ.
</details>


<p class="mp-credit">Nguồn: IMC 2024, First Day, August 7, 2024, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
