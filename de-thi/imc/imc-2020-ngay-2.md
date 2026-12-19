---
layout: page
title: "IMC 2020, ngày thi thứ hai (27/7/2020)"
lang: vi
permalink: /de-thi/imc/imc-2020-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2020, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 27/7/2020 &middot; 4 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 4 bài, đánh số từ 5 đến 8. Dưới đây là đề bài và lời giải chính thức của cả 4 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 5.** Tìm tất cả các hàm $$f : \mathbb{R} \to (0, +\infty)$$ khả vi liên tục hai lần thỏa mãn

$$
f''(x) f(x) \geqslant 2(f'(x))^2
$$

với mọi $$x \in \mathbb{R}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Tìm tất cả các số nguyên tố $$p$$ sao cho tồn tại duy nhất một số $$a \in \{1, 2, \ldots, p\}$$ để $$a^3 - 3a + 1$$ chia hết cho $$p$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Cho $$G$$ là một nhóm và $$n \geqslant 2$$ là một số nguyên. Cho $$H_1$$ và $$H_2$$ là hai nhóm con của $$G$$ thỏa mãn

$$
\begin{gathered}
[G : H_1] = [G : H_2] = n \\
\text{và} \\
[G : (H_1 \cap H_2)] = n(n - 1).
\end{gathered}
$$

Chứng minh rằng $$H_1$$ và $$H_2$$ liên hợp với nhau trong $$G$$.

(Ở đây $$[G : H]$$ là *chỉ số* của nhóm con $$H$$, tức là số lớp ghép trái phân biệt $$xH$$ của $$H$$ trong $$G$$. Hai nhóm con $$H_1$$ và $$H_2$$ *liên hợp* nếu tồn tại một phần tử $$g \in G$$ sao cho $$g^{-1} H_1 g = H_2$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Tính

$$
\begin{gathered}
\lim_{n \to \infty} \frac{1}{\log \log n} \\
\cdot \sum_{k=1}^{n} (-1)^k \binom{n}{k} \log k.
\end{gathered}
$$

(Ở đây $$\log$$ là lôgarit tự nhiên.)
</div>

## Lời giải

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Karen Keryan, Đại học Tổng hợp Yerevan & Đại học Hoa Kỳ ở Armenia, Yerevan.*

**Lời giải.** Ta sẽ chỉ ra rằng chỉ các hàm hằng dương mới thỏa mãn điều kiện.

Đặt $$g(x) = \dfrac{1}{f(x)}$$. Chú ý rằng

$$
\begin{gathered}
g'' = \biggl(\frac{1}{f}\biggr)'' = \biggl(\frac{-f'}{f^2}\biggr)' \\
= \biggl(\frac{2(f')^2 - f'' f}{f^3}\biggr)' \leqslant 0,
\end{gathered}
$$

do đó hàm dương $$g(x)$$ là hàm lõm. Ta chỉ ra rằng $$g$$ phải là hàm hằng.

Lấy hai số thực tùy ý $$a < b$$. Do $$g$$ lõm, với mọi $$u < a$$ và $$v > b$$ ta có

$$
\begin{gathered}
\frac{g(a) - g(u)}{a - u} \geqslant \frac{g(b) - g(a)}{b - a} \\
\geqslant \frac{g(v) - g(b)}{v - b}.
\end{gathered}
$$

Kết hợp điều này với $$g(u), g(v) > 0$$, ta được

$$
\frac{g(a)}{a - u} > \frac{g(b) - g(a)}{b - a} > \frac{-g(b)}{v - b}.
$$

Bây giờ lấy giới hạn $$u \to -\infty$$ và $$v \to \infty$$, ta được

$$
0 \geqslant \frac{g(b) - g(a)}{b - a} \geqslant 0,
$$

do đó $$g(a) = g(b)$$. Điều này đúng với mọi cặp $$(a, b)$$, do đó $$g(x)$$ là hàm hằng và $$f(x) = 1/g(x)$$ cũng là hàm hằng.

Nếu $$f$$ là hàm hằng thì $$f' = f'' = 0$$, do đó điều kiện được thỏa mãn.

**Nhận xét.** Thay cho hàm $$1/f(x)$$, cùng ý tưởng đó cũng dùng được với $$\arctan f(x)$$:

$$
\begin{gathered}
(\arctan f(x))'' \\
\quad = \frac{f''(1 + f^2) - 2(f')^2}{(1 + f^2)^2} \\
\quad = \frac{f''(1 + f^2) - 2(f')^2(1 + f^2)}{(1 + f^2)^2} \\
\quad = \frac{f'' - 2(f')^2}{1 + f^2} \geqslant 0.
\end{gathered}
$$

Như có thể thấy, $$\arctan f(x)$$ là một hàm lồi bị chặn, do đó nó phải là hàm hằng.
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: Géza Kós, Đại học Loránd Eötvös, Budapest.*

**Lời giải 1.** Ta chỉ ra rằng $$p = 3$$ là số nguyên tố duy nhất thỏa mãn điều kiện.

Đặt $$f(x) = x^3 - 3x + 1$$. Để chuẩn bị, ta tính các nghiệm của $$f(x)$$. Theo công thức Cardano, có thể thấy các nghiệm là

$$
\begin{gathered}
2\operatorname{Re} \sqrt[3]{\frac{-1}{2} + \sqrt{\biggl(\frac{-1}{2}\biggr)^2 - \biggl(\frac{-3}{3}\biggr)^3}} \\
\quad = 2\operatorname{Re} \sqrt[3]{\cos \frac{2\pi}{3} + i \sin \frac{2\pi}{3}} \\
\quad = \biggl\{2\cos \frac{2\pi}{9},\ 2\cos \frac{4\pi}{9}, \\
\qquad\quad 2\cos \frac{8\pi}{9}\biggr\}
\end{gathered}
$$

trong đó cả ba giá trị của căn bậc ba phức đều được lấy.

Chú ý rằng, theo đồng nhất thức lượng giác $$2\cos 2t = (2\cos t)^2 - 2$$, ánh xạ $$\varphi(x) = x^2 - 2$$ hoán vị vòng quanh ba nghiệm. Ta sẽ dùng ánh xạ này để tìm một nghiệm khác của $$f$$, khi xét nó trên $$\mathbb{F}_p$$.

Giả sử $$f(a) = 0$$ với một $$a \in \mathbb{F}_p$$ nào đó và xét

$$
\begin{gathered}
g(x) = \frac{f(x)}{x - a} = \frac{f(x) - f(a)}{x - a} \\
= x^2 + ax + (a^2 - 3).
\end{gathered}
$$

Ta khẳng định rằng $$b = a^2 - 2$$ là một nghiệm của $$g(x)$$. Thật vậy,

$$
\begin{gathered}
g(b) = (a^2 - 2)^2 + a(a^2 - 2) \\
\quad {}+ (a^2 - 3) \\
\quad = (a + 1) \cdot f(a) = 0.
\end{gathered}
$$

Theo các công thức Vieta, nghiệm còn lại của $$g(x)$$ là $$c = -a - b = -a^2 - a + 2$$.

Nếu $$f$$ chỉ có một nghiệm thì ba nghiệm phải trùng nhau, do đó

$$
a = a^2 - 2 = -a^2 - a + 2.
$$

Ở đây phương trình bậc hai $$a = a^2 - 2$$, hay tương đương $$(a + 1)(a - 2) = 0$$, có hai nghiệm, $$a = -1$$ và $$a = 2$$. Vì $$f(-1) = f(2) = 3$$, trong cả hai trường hợp ta có $$0 = f(a) = 3$$, do đó lựa chọn duy nhất là $$p = 3$$.

Cuối cùng, với $$p = 3$$ ta có $$f(1) = -1$$, $$f(2) = 3$$ và $$f(3) = 19$$; trong các giá trị này chỉ $$f(2)$$ chia hết cho 3, do đó $$p = 3$$ thỏa mãn điều kiện.

**Lời giải 2 (phác thảo)** Định nghĩa $$f(x)$$ và $$g(x)$$ như trong Lời giải 1. Biệt thức của $$g(x)$$ là

$$
\Delta_g = a^2 - 4(a^2 - 3) = 12 - 3a^2.
$$

Ta chỉ ra rằng $$\Delta_g$$ có căn bậc hai trong $$\mathbb{F}_p$$.

Lấy hai số nguyên $$k, m$$ (sẽ được xác định sau) và xét

$$
\begin{gathered}
\Delta_g = \Delta_g + (ka + m) f(a) \\
= ka^4 + ma^3 - (3k + 1)a^2 \\
{}+ (k - 3m)a + (m + 12).
\end{gathered}
$$

Mục tiêu của ta là chọn $$k, m$$ sao cho biểu thức cuối là một bình phương đúng. Bằng tính toán trực tiếp hoặc bằng cách đoán, ta có thể thấy $$k = m = 4$$ là phù hợp:

$$
\begin{gathered}
\Delta_g = \Delta_g + (4a + 4) f(a) \\
= 4a^4 + 4a^3 - 15a^2 - 8a + 16 \\
= (2a^2 + a - 4)^2.
\end{gathered}
$$

Nếu $$p \neq 2$$ thì ta có thể kết luận rằng $$f(x)$$ hoặc không có nghiệm hoặc có ba nghiệm, do đó $$p$$ phù hợp khi và chỉ khi $$f(x)$$ là một lập phương đúng: $$x^3 - 3x + 1 = (x - a)^3$$. Từ các công thức Vieta, $$a^3 = 1$$, do đó $$a \neq 0$$ và $$3a = 0$$, điều này có thể xảy ra nếu $$p = 3$$.

Với $$p = 3$$ ta có $$f(x) = (x + 1)^3$$, do đó $$p = 3$$ phù hợp.

Trường hợp $$p = 2$$ phải được kiểm tra riêng vì công thức nghiệm bậc hai có phép chia cho 2. $$f(1) = -1$$ và $$f(2) = 3$$, do đó $$p = 2$$ không phù hợp.

**Lời giải 3 (phác thảo)** Giả sử $$p > 3$$; các trường hợp $$p = 2$$ và $$p = 3$$ sẽ được kiểm tra riêng.

Đặt $$f(x) = x^3 - 3x + 1$$ và giả sử $$a \in \mathbb{F}_p$$ là một nghiệm của $$f(x)$$, và gọi $$b, c \in \mathbb{F}_{p^2}$$ là hai nghiệm còn lại. Biệt thức $$\Delta_f$$ của $$f(x)$$ có thể được biểu diễn qua các đa thức đối xứng cơ bản của $$a, b, c$$; có thể tính được rằng

$$
\begin{gathered}
\Delta_f = (b - c)^2 (a - b)^2 (a - c)^2 \\
= 81 = 9^2,
\end{gathered}
$$

do đó

$$
(b - c)(a - b)(a - c) = \pm 9 \in \mathbb{F}_p.
$$

Chú ý rằng $$\Delta_f \neq 0$$, do đó ba nghiệm phân biệt.

Dù $$b, c \in \mathbb{F}_p$$ hay $$b, c$$ là các phần tử liên hợp trong $$\mathbb{F}_{p^2} \setminus \mathbb{F}_p$$, ta đều có $$(a - b)(a - c) \in \mathbb{F}_p$$, do đó $$b - c = \dfrac{(b - c)(a - b)(a - c)}{(a - b)(a - c)} \in \mathbb{F}_p$$. Từ các công thức Vieta, ta cũng có $$b + c \in \mathbb{F}_p$$; vì $$p \neq 2$$, suy ra $$b, c \in \mathbb{F}_p$$. Bây giờ $$f(x)$$ có ba nghiệm phân biệt trong $$\mathbb{F}_p$$, do đó $$p$$ không thể phù hợp.

$$p = 2$$ không thỏa mãn điều kiện vì cả $$f(1) = -1$$ và $$f(2) = 3$$ đều lẻ. $$p = 3$$ phù hợp, vì $$f(2) = 3$$ chia hết cho 3 trong khi $$f(1) = -1$$ và $$f(3) = 19$$ thì không.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: Ilya Bogdanov và Alexander Matushkin, MIPT, Moskva.*

**Lời giải 1.** Đặt $$K = H_1 \cap H_2$$. Vì

$$
\begin{gathered}
n(n - 1) = [G : K] \\
= [G : H_1][H_1 : K] = n[H_1 : K],
\end{gathered}
$$

ta được $$[H_1 : K] = n - 1$$. Do đó, nhóm con $$H_1$$ được phân hoạch thành $$n - 1$$ lớp ghép trái của $$K$$, chẳng hạn $$H_1 = \bigsqcup_{i=1}^{n-1} h_i K$$. Vì vậy, tập $$H_1 H_2 = \{ab : a \in H_1,\ b \in H_2\}$$ được phân hoạch như sau:

$$
\begin{gathered}
H_1 H_2 = \Biggl(\bigsqcup_{i=1}^{n-1} h_i K\Biggr) H_2 \\
= \bigsqcup_{i=1}^{n-1} h_i K H_2 = \bigsqcup_{i=1}^{n-1} h_i H_2.
\end{gathered}
$$

Đẳng thức cuối đúng vì $$K \subseteq H_2$$, nên $$KH_2 = H_2$$. Biểu thức cuối là một hợp rời nhau vì

$$
\begin{gathered}
h_i H_2 \cap h_j H_2 \neq \varnothing \\
\quad \iff h_i^{-1} h_j \in H_2 \\
\quad \iff h_i^{-1} h_j \in K \\
\quad \iff h_i = h_j.
\end{gathered}
$$

Do đó, $$H_1 H_2$$ là hợp rời nhau của $$n - 1$$ lớp ghép trái đối với $$H_2$$; vì vậy $$L = G \setminus (H_1 H_2)$$ là lớp ghép trái còn lại như vậy. Tương tự, $$L$$ là một lớp ghép phải đối với $$H_1$$. Do đó, với mỗi $$g \in L$$ ta có $$L = gH_2 = H_1 g$$, điều này cho $$H_2 = g^{-1} H_1 g$$.

**Lời giải 2.** Đặt $$G/H_1 = X$$ và $$G/H_2 = Y$$; đó là các tập $$n$$ phần tử được $$G$$ tác động từ bên trái. Cho $$G$$ tác động lên $$X \times Y$$ từ bên trái theo từng tọa độ, và xem tích này như một bảng, với các hàng là các bản sao của $$X$$ và các cột là các bản sao của $$Y$$.

Nhóm ổn định của một điểm $$(x, y)$$ trong $$X \times Y$$ là $$H_1 \cap H_2$$. Theo định lý quỹ đạo–nhóm ổn định, ta được quỹ đạo $$Z$$ của $$(x, y)$$ có số phần tử $$[G : H_1 \cap H_2] = n(n - 1)$$.

Nếu $$Z$$ chứa trọn một cột thì tồn tại một nhóm con $$G_1$$ của $$G$$ ổn định $$x$$ và tác động bắc cầu trên $$Y$$. Nếu ta liên hợp $$G_1$$ thành một nhóm $$G'_1$$, thì tác động của nó vẫn bắc cầu trên $$Y$$, do đó bằng phép liên hợp ta thu được các cột của bảng. Vì $$G$$ tác động bắc cầu trên $$X$$, ta phủ hết các cột. Suy ra $$Z = X \times Y$$, do đó

$$
n(n - 1) = \lvert Z \rvert = \lvert X \times Y \rvert = n^2,
$$

mâu thuẫn.

Vì vậy mỗi cột của $$X \times Y$$ có một phần tử không thuộc $$Z$$. Điều tương tự đúng với các hàng của $$X \times Y$$. Tổng cộng có $$n$$ phần tử không thuộc $$Z$$, và chúng tạo ra một song ánh giữa $$X$$ và $$Y$$, cho phép ta đồng nhất $$X = Y$$.

Sau khi đồng nhất này, mọi phần tử $$(x, x)$$ trên đường chéo của $$X \times X$$ (tức là thuộc $$(X \times X) \setminus Z$$) được mọi $$g \in G$$ chuyển thành một phần tử trên đường chéo, vì $$gx = gx$$. Trong công thức này, tác động của $$g$$ ở vế trái và tác động của $$g$$ ở vế phải lần lượt là tác động của $$g$$ trên $$X$$ và trên $$Y$$.

Do đó song ánh của ta giữa $$X$$ và $$Y$$ là một đẳng cấu của các tập có tác động trái của $$G$$. Vì $$H_1$$ và $$H_2$$ là các nhóm ổn định của các điểm trong cùng một tác động bắc cầu của $$G$$, ta kết luận rằng chúng liên hợp với nhau.

**Nhận xét.** Tình huống trong bài toán có thể xảy ra với mọi $$n \geqslant 2$$: cho $$G = S_n$$ và cho $$H_1$$ và $$H_2$$ là các nhóm con ổn định của hai phần tử.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải 1.** Đáp số: $$1$$.

Ý tưởng là nếu $$f(k) = \int g^k$$, thì

$$
\sum (-1)^k \binom{n}{k} f(k) = \int (1 - g)^n.
$$

Để liên hệ điều này với lôgarit, ta có thể dùng các tích phân Frullani

$$
\begin{gathered}
\int_0^{\infty} \frac{e^{-x} - e^{-kx}}{x}\, dx \\
\quad = \lim_{c \to +0} \int_c^{\infty} \frac{e^{-x}}{x}\, dx \\
\qquad {}- \int_c^{\infty} \frac{e^{-kx}}{x}\, dx \\
\quad = \lim_{c \to +0} \int_c^{\infty} \frac{e^{-x}}{x}\, dx \\
\qquad {}- \int_{kc}^{\infty} \frac{e^{-x}}{x}\, dx \\
\quad = \lim_{c \to +0} \int_c^{kc} \frac{e^{-x}}{x}\, dx \\
\quad = \log k + \lim_{c \to +0} \int_c^{kc} \frac{e^{-x} - 1}{x}\, dx \\
\quad = \log k.
\end{gathered}
$$

Điều này cho biểu diễn tích phân của tổng của ta:

$$
\begin{gathered}
A := \sum_{k=1}^{n} (-1)^k \binom{n}{k} \log k \\
= \int_0^{\infty} \frac{-e^{-x} + 1 - (1 - e^{-x})^n}{x}\, dx.
\end{gathered}
$$

Bây giờ bài toán được đưa về một bài toán tiệm cận tích phân khá chuẩn.

Ta có $$(1 - e^{-x})^n \geqslant 1 - n e^{-x}$$ theo bất đẳng thức Bernoulli, do đó $$0 \leqslant -e^{-x} + 1 - (1 - e^{-x})^n \leqslant n e^{-x}$$, và ta được

$$
\begin{gathered}
0 \leqslant \int_M^{\infty} \frac{-e^{-x} + 1 - (1 - e^{-x})^n}{x}\, dx \\
\quad \leqslant n \int_M^{\infty} \frac{e^{-x}}{x}\, dx \\
\quad \leqslant n M^{-1} \int_M^{\infty} e^{-x}\, dx \\
\quad = n M^{-1} e^{-M}.
\end{gathered}
$$

Vậy chọn $$M$$ sao cho $$M e^M = n$$ ($$M$$ như vậy tồn tại và tiến đến $$\infty$$ cùng với $$n$$), ta được

$$
\begin{gathered}
A = O(1) \\
\quad {}+ \int_0^M \frac{-e^{-x} + 1 - (1 - e^{-x})^n}{x} \\
\qquad\qquad \cdot\, dx.
\end{gathered}
$$

Chú ý rằng với $$0 \leqslant x \leqslant M$$, ta có $$e^{-x} \geqslant e^{-M} = M/n$$, và $$(1 - e^{-x})^{n-1} \leqslant e^{-e^{-x}(n-1)} \leqslant e^{-M(n-1)/n}$$ tiến đến $$0$$ đều theo $$x$$. Do đó

$$
\begin{gathered}
\int_0^M \frac{(1 - e^{-x})\bigl(1 - (1 - e^{-x})^{n-1}\bigr)}{x} \\
\qquad \cdot\, dx \\
\quad = (1 + o(1)) \int_0^M \frac{1 - e^{-x}}{x}\, dx.
\end{gathered}
$$

Cuối cùng

$$
\begin{gathered}
\int_0^M \frac{1 - e^{-x}}{x}\, dx = \int_0^1 \frac{1 - e^{-x}}{x}\, dx \\
\quad {}+ \int_1^M \frac{-e^{-x}}{x}\, dx + \int_1^M \frac{dx}{x} \\
\quad = \log M + O(1) \\
\quad = \log(M + \log M) + O(1) \\
\quad = \log \log n + O(1),
\end{gathered}
$$

và ta được $$A = (1 + o(1)) \log \log n$$.

**Lời giải 2.** Ta bắt đầu với một đồng nhất thức đã biết (một sai phân hữu hạn của $$1/x$$).

Khai triển hàm hữu tỷ

$$
f(x) = \frac{m!}{x(x + 1) \ldots (x + m)}
$$

thành tổ hợp tuyến tính của các phân thức đơn giản $$f(x) = \sum_{j=0}^{m} c_j/(x + j)$$. Để tìm $$c_j$$ ta dùng

$$
\begin{gathered}
c_j = \bigl((x + j) f(x)\bigr)\Bigr\vert_{x = -j} \\
= (-1)^j \binom{m}{j}.
\end{gathered}
$$

Vậy ta được

$$
\begin{gathered}
\sum_{k=0}^{m} (-1)^k \binom{m}{k} \frac{1}{x + k} \\
\quad = \frac{m!}{x(x + 1) \ldots (x + m)}. \qquad (1)
\end{gathered}
$$

Một đồng nhất thức đã biết khác mà ta dùng là

$$
\begin{gathered}
\sum_{k=j+1}^{n} (-1)^k \binom{n}{j} \\
\quad = \sum_{k=j+1}^{n} (-1)^k \biggl(\binom{n-1}{k} \\
\qquad\qquad {}+ \binom{n-1}{k-1}\biggr) \\
\quad = (-1)^{j+1} \binom{n-1}{j}. \qquad (2)
\end{gathered}
$$

Cuối cùng ta viết $$\log k = \int_1^k \frac{dx}{x} = \sum_{j=1}^{k-1} I_j$$, trong đó $$I_j = \int_0^1 \frac{dx}{x + j}$$.

Bây giờ ta có

$$
\begin{gathered}
S := \sum_{k=1}^{n} (-1)^k \binom{n}{k} \log k \\
\quad = \sum_{k=1}^{n} (-1)^k \binom{n}{k} \sum_{j=1}^{k-1} I_j \\
\quad = \sum_{j=1}^{n-1} I_j \sum_{k=j+1}^{n} (-1)^k \binom{n}{k} \\
\quad \stackrel{(2)}{=} \sum_{j=1}^{n-1} I_j (-1)^{j+1} \binom{n-1}{j} \\
\quad = \int_0^1 \sum_{j=1}^{n-1} (-1)^{j+1} \binom{n-1}{j} \\
\qquad\qquad \cdot \frac{dx}{x + j} \\
\quad = \int_0^1 \Biggl(\frac{1}{x} \\
\qquad {}- \sum_{j=0}^{n-1} (-1)^j \binom{n-1}{j} \frac{dx}{x + j} \\
\qquad\qquad \Biggr) dx \\
\quad \stackrel{(1)}{=} \int_0^1 \Biggl(\frac{1}{x} \\
\qquad {}- \frac{(n - 1)!}{x(x + 1) \ldots (x + (n - 1))} \\
\qquad\qquad \Biggr) dx \\
\quad = \int_0^1 \frac{dx}{x} \Biggl(1 \\
\qquad {}- \frac{1}{(1 + x)(1 + x/2)} \\
\qquad\qquad \cdot \frac{1}{\ldots (1 + x/(n - 1))} \\
\qquad\qquad \Biggr).
\end{gathered}
$$

Vậy $$S$$ lại được biểu diễn dưới dạng một tích phân, mà việc tìm tiệm cận của nó không khó.

Vì $$e^t \geqslant 1 + t$$ với mọi số thực $$t$$ (theo tính lồi hoặc bất kỳ lý do nào khác), ta có $$e^{y^2 - y} \geqslant 1 + y^2 - y = \frac{1 + y^3}{1 + y} \geqslant \frac{1}{1 + y}$$ và $$\frac{1}{1 + y} \geqslant e^{-y}$$ với $$y > 0$$. Do đó

$$
e^{y^2 - y} \geqslant \frac{1}{1 + y} \geqslant e^{-y},\ y > 0.
$$

Dùng bất đẳng thức kép này ta được

$$
\begin{gathered}
e^{x^2\bigl(1 + \frac{1}{2^2} + \cdots + \frac{1}{(n-1)^2}\bigr)} \\
\qquad \cdot\, e^{- x\bigl(1 + \frac{1}{2} + \cdots + \frac{1}{n-1}\bigr)} \\
\quad \geqslant \frac{1}{(1 + x)(1 + x/2)} \\
\qquad\qquad \cdot \frac{1}{\ldots (1 + x/(n - 1))} \\
\quad \geqslant e^{-x\bigl(1 + \frac{1}{2} + \cdots + \frac{1}{n-1}\bigr)}.
\end{gathered}
$$

Vì $$x^2(1 + 1/2^2 + \ldots) \leqslant 2x^2 \leqslant 2x$$, ta kết luận rằng

$$
\begin{gathered}
\frac{1}{(1 + x)(1 + x/2) \ldots} \\
\qquad \cdot \frac{1}{(1 + x/(n - 1))} \\
\quad = e^{-C_n x}, \\
\text{trong đó } -2 + \sum_{j=1}^{n-1} \frac{1}{j} \\
\qquad \leqslant C_n \leqslant \sum_{j=1}^{n-1} \frac{1}{j},
\end{gathered}
$$

tức là $$C_n = \log n + O(1)$$. Vậy

$$
\begin{gathered}
S = \int_0^1 \frac{dx}{x} \bigl(1 - e^{-C_n x}\bigr) \\
\quad = \int_0^{C_n} \frac{dt}{t}\bigl(1 - e^{-t}\bigr) \\
\quad = \int_1^{C_n} \frac{dt}{t} + \int_0^1 (1 - e^{-t}) \frac{dt}{t} \\
\qquad {}+ \int_1^{C_n} e^{-t} \frac{dt}{t} \\
\quad = \log C_n + O(1) = \log \log n + O(1).
\end{gathered}
$$
</details>

<p class="mp-credit">Nguồn: IMC 2020 Online, Day 2, July 27, 2020, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
