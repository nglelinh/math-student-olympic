---
layout: page
title: "IMC 2018, ngày thi thứ hai (25/7/2018)"
lang: vi
permalink: /de-thi/imc/imc-2018-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2018, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 25/7/2018 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 6 đến 10. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$k$$ là một số nguyên dương. Tìm số nguyên dương $$n$$ nhỏ nhất sao cho tồn tại $$k$$ vectơ khác không $$v_1, \ldots, v_k$$ trong $$\mathbb{R}^n$$ mà với mọi cặp chỉ số $$i, j$$ thỏa mãn $$\vert i - j\vert > 1$$, hai vectơ $$v_i$$ và $$v_j$$ trực giao.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Cho $$(a_n)_{n=0}^{\infty}$$ là một dãy số thực sao cho $$a_0 = 0$$ và

$$
a_{n+1}^3 = a_n^2 - 8 \quad \text{với } n = 0, 1, 2, \ldots
$$

Chứng minh rằng chuỗi sau hội tụ:

$$
\sum_{n=0}^{\infty} \vert a_{n+1} - a_n\vert. \tag{1}
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Đặt $$\Omega = \{(x, y, z) \in \mathbb{Z}^3 : y + 1 \geqslant x \geqslant y \geqslant z \geqslant 0\}$$. Một con ếch di chuyển giữa các điểm của $$\Omega$$ bằng các bước nhảy độ dài 1. Với mỗi số nguyên dương $$n$$, tính số đường đi con ếch có thể đi từ $$(0, 0, 0)$$ đến $$(n, n, n)$$ sau đúng $$3n$$ bước nhảy.
</div>

<div class="textbook-statement" markdown="1">
**Bài 9.** Tìm tất cả các cặp đa thức phức $$P(x), Q(x)$$ có hệ số cao nhất bằng 1 sao cho $$P(x)$$ chia hết $$Q(x)^2 + 1$$ và $$Q(x)$$ chia hết $$P(x)^2 + 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 10.** Với $$R > 1$$, đặt $$D_R = \{(a, b) \in \mathbb{Z}^2 : 0 < a^2 + b^2 < R\}$$. Tính

$$
\lim_{R \to \infty} \sum_{(a, b) \in D_R} \frac{(-1)^{a+b}}{a^2 + b^2}.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: Alexey Balitskiy, Viện Vật lý và Công nghệ Moskva & M.I.T.*

**Lời giải.** Trước hết ta chứng minh nếu $$2n + 1 \leqslant k$$ thì không có dãy vectơ $$v_1, \ldots, v_k$$ nào thỏa mãn điều kiện. Giả sử ngược lại rằng $$v_1, \ldots, v_k$$ thỏa mãn yêu cầu và xét các vectơ

$$
v_1, v_3, v_5, \ldots, v_{2n+1}.
$$

Theo giả thiết, $$n + 1$$ vectơ này phải đôi một trực giao, điều này không thể xảy ra trong $$\mathbb{R}^n$$.

Tiếp theo ta chỉ ra một cách xây dựng với mọi cặp số nguyên dương $$k, n$$ thỏa mãn $$2n \geqslant k$$. Lấy một cơ sở trực giao $$(e_1, \ldots, e_n)$$ của $$\mathbb{R}^n$$ và xét các vectơ

$$
v_1 = v_2 = e_1, \quad v_3 = v_4 = e_2, \quad \ldots, \quad v_{2n-1} = v_{2n} = e_n.
$$

Với mọi cặp chỉ số $$(i, j)$$ sao cho $$1 \leqslant i, j \leqslant 2n$$ và $$\vert i - j\vert > 1$$, các vectơ $$v_i$$ và $$v_j$$ là các vectơ cơ sở khác nhau nên trực giao. Rõ ràng dãy con $$v_1, v_2, \ldots, v_k$$ cũng thỏa mãn cùng tính chất.

Do đó, một dãy vectơ như vậy tồn tại khi và chỉ khi $$2n \geqslant k$$; tức là với $$k$$ cố định, giá trị $$n$$ nhỏ nhất phù hợp là $$\left\lceil \dfrac{k}{2} \right\rceil$$.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: Orif Ibrogimov, Đại học Quốc gia Uzbekistan.*

**Lời giải.** Ta sẽ đánh giá tỉ số giữa hai số hạng $$\vert a_{n+2} - a_{n+1}\vert$$ và $$\vert a_{n+1} - a_n\vert$$.

Trước hết, ta chặn các số $$a_n$$; ta chứng minh rằng

$$
-2 \leqslant a_n \leqslant -\sqrt[3]{4} \quad \text{với mọi } n \geqslant 1. \tag{2}
$$

Cận dưới suy trực tiếp từ hệ thức truy hồi: $$a_n = \sqrt[3]{a_{n-1}^2 - 8} \geqslant \sqrt[3]{-8} = -2$$. Cận trên được chứng minh bằng quy nạp: ta có $$a_1 = -2 < -\sqrt[3]{4}$$, và mỗi khi $$-2 \leqslant a_n < 0$$, ta suy ra $$a_{n+1} = \sqrt[3]{a_n^2 - 8} \leqslant \sqrt[3]{2^2 - 8} = -\sqrt[3]{4}$$.

Bây giờ so sánh $$\vert a_{n+2} - a_{n+1}\vert$$ với $$\vert a_{n+1} - a_n\vert$$. Áp dụng $$x^3 - y^3 = (x - y)(x^2 + xy + y^2)$$, $$x^2 - y^2 = (x - y)(x + y)$$ và hệ thức truy hồi:

$$
(a_{n+2}^2 + a_{n+2} a_{n+1} + a_{n+1}^2) \cdot \vert a_{n+2} - a_{n+1}\vert = \vert a_{n+2}^3 - a_{n+1}^3\vert = \vert(a_{n+1}^2 - 8) - (a_n^2 - 8)\vert = \vert a_{n+1} + a_n\vert \cdot \vert a_{n+1} - a_n\vert.
$$

Ở vế trái ta có

$$
a_{n+2}^2 + a_{n+2} a_{n+1} + a_{n+1}^2 \geqslant 3 \cdot 4^{2/3};
$$

ở vế phải

$$
\vert a_{n+1} + a_n\vert \leqslant 4.
$$

Do đó,

$$
\vert a_{n+2} - a_{n+1}\vert \leqslant \frac{4}{3 \cdot 4^{2/3}} \vert a_{n+1} - a_n\vert = \frac{\sqrt[3]{4}}{3} \vert a_{n+1} - a_n\vert.
$$

Bằng quy nạp đơn giản suy ra

$$
\vert a_{n+1} - a_n\vert < \left(\frac{\sqrt[3]{4}}{3}\right)^{n-1} \vert a_2 - a_1\vert.
$$

Vì vậy chuỗi $$\sum_{n=0}^{\infty} \vert a_{n+1} - a_n\vert$$ bị chặn trên bởi một chuỗi cấp số nhân có công bội $$\dfrac{\sqrt[3]{4}}{3} < 1$$; do đó chuỗi hội tụ.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: Fedor Petrov và Anatoly Vershik, Đại học Tổng hợp St. Petersburg.*

**Lời giải.** Đặt $$\Psi = \{(u, v) \in \mathbb{Z}^2 : v \geqslant 0,\; u \geqslant 2v\}$$ *(lỗi đánh máy nhỏ trong PDF gốc: ghi $$\mathbb{Z}^3$$)*. Chú ý rằng ánh xạ $$\pi : \Omega \to \Psi$$, $$\pi(x, y, z) = (x + y, z)$$ là một song ánh giữa hai tập hợp; hơn nữa $$\pi$$ chiếu mọi đường đi hợp lệ của con ếch thành các đường đi bên trong tập $$\Psi$$ chỉ dùng các bước nhảy đơn vị. Do đó, ta cần tính số đường đi từ $$\pi(0, 0, 0) = (0, 0)$$ đến $$\pi(n, n, n) = (2n, n)$$ trong tập $$\Psi$$, chỉ dùng các bước nhảy $$(1, 0)$$ và $$(0, 1)$$.

Với mỗi điểm nguyên $$(u, v) \in \Psi$$, gọi $$f(u, v)$$ là số đường đi từ $$(0, 0)$$ đến $$(u, v)$$ trong $$\Psi$$ với $$u + v$$ bước nhảy. Rõ ràng $$f(0, 0) = 1$$. Mở rộng định nghĩa này cho các điểm có $$v = -1$$ và $$2v = u + 1$$ bằng cách đặt

$$
f(u, -1) = 0, \qquad f(2v - 1, v) = 0. \tag{3}
$$

Để đi đến bất kỳ điểm $$(u, v) \in \Psi$$ nào khác gốc tọa độ, con ếch phải đến từ $$(u - 1, v)$$ hoặc $$(u, v - 1)$$, nên

$$
f(u, v) = f(u - 1, v) + f(u, v - 1) \quad \text{với } (u, v) \in \Psi \setminus \{(0, 0)\}. \tag{4}
$$

Nếu bỏ qua điều kiện biên (3), có một họ rộng các hàm thỏa mãn (4); cụ thể với mỗi số nguyên $$c$$, hàm $$(u, v) \mapsto \binom{u + v}{v + c}$$ thỏa mãn (4), với quy ước hệ số nhị thức bằng $$0$$ nếu $$v + c < 0$$ hoặc $$v + c > u + v$$.

Trên đường thẳng $$2v = u + 1$$ ta có $$\binom{u + v}{v} = \binom{3v - 1}{v} = 2\binom{3v - 1}{v - 1} = 2\binom{u + v}{v - 1}$$. Do đó hàm

$$
f^*(u, v) = \binom{u + v}{v} - 2\binom{u + v}{v - 1}
$$

thỏa mãn (3), (4) và $$f^*(0, 0) = 1$$. Các tính chất này xác định duy nhất hàm $$f$$, nên $$f = f^*$$.

Đặc biệt, số đường đi của con ếch từ $$(0, 0, 0)$$ đến $$(n, n, n)$$ là

$$
f(\pi(n, n, n)) = f(2n, n) = \binom{3n}{n} - 2\binom{3n}{n - 1} = \frac{\binom{3n}{n}}{2n + 1}.
$$

*Nhận xét.* Tồn tại các chứng minh trực tiếp cho công thức $$\binom{3n}{n}/(2n + 1)$$. Chẳng hạn, ta có thể mô phỏng chứng minh nổi tiếng của công thức số Catalan bằng Bổ đề Chu trình (Cycle Lemma) của Dvoretzky và Motzkin. Xem [Wikipedia: Catalan number (Sixth proof)](https://en.wikipedia.org/wiki/Catalan_number#Sixth_proof).
</details>

<details markdown="1">
<summary>Bài 9</summary>

*Người đề xuất: Rodrigo Angelo, Đại học Princeton, và Matheus Secco, PUC, Rio de Janeiro.*

**Lời giải.** Đáp số là tất cả các cặp $$(1, 1)$$ và $$(P, P + i)$$, $$(P, P - i)$$, trong đó $$P$$ là một đa thức monic khác hằng trong $$\mathbb{C}[x]$$ và $$i$$ là đơn vị ảo.

Nhận xét rằng nếu $$P \mid Q^2 + 1$$ và $$Q \mid P^2 + 1$$ thì $$P$$ và $$Q$$ nguyên tố cùng nhau và điều kiện tương đương với $$PQ \mid P^2 + Q^2 + 1$$.

**Bổ đề.** Nếu $$P, Q \in \mathbb{C}[x]$$ là các đa thức monic sao cho $$P^2 + Q^2 + 1$$ chia hết cho $$PQ$$ thì $$\deg P = \deg Q$$.

*Chứng minh.* Giả sử phản chứng rằng tồn tại một cặp $$(P, Q)$$ với $$\deg P \neq \deg Q$$. Trong tất cả các cặp như vậy, chọn cặp $$(P, Q)$$ có tổng bậc $$\deg P + \deg Q$$ nhỏ nhất. Không mất tính tổng quát, giả sử $$\deg P > \deg Q$$. Gọi $$S$$ là đa thức sao cho

$$
\frac{P^2 + Q^2 + 1}{PQ} = S.
$$

Chú ý rằng $$P$$ là nghiệm của phương trình đa thức $$X^2 - QSX + Q^2 + 1 = 0$$ theo biến $$X$$. Theo định lý Viète, nghiệm còn lại là $$R = QS - P = \dfrac{Q^2 + 1}{P}$$. Từ $$R = QS - P$$ suy ra $$R$$ là một đa thức, và vì $$P, Q$$ monic nên $$R = \dfrac{Q^2 + 1}{P}$$ cũng monic. Do đó cặp $$(R, Q)$$ thỏa mãn giả thiết Bổ đề. Chú ý rằng $$\deg R = 2\deg Q - \deg P < \deg P$$, mâu thuẫn với tính tối tiểu của $$\deg P + \deg Q$$. Bổ đề được chứng minh.

Theo Bổ đề, ta có $$\deg(PQ) = \deg(P^2 + Q^2 + 1)$$ và do đó $$\dfrac{P^2 + Q^2 + 1}{PQ}$$ là một đa thức hằng. Nếu $$P, Q$$ là hằng số thì $$P = Q = 1$$. Nếu $$\deg P = \deg Q \geqslant 1$$, do $$P, Q$$ monic nên hệ số cao nhất của $$P^2 + Q^2 + 1$$ là $$2$$ và của $$PQ$$ là $$1$$, suy ra $$\dfrac{P^2 + Q^2 + 1}{PQ} = 2$$. Cuối cùng ta có $$P^2 + Q^2 + 1 = 2PQ$$, tức là $$(P - Q)^2 = -1$$, hay $$Q = P + i$$ hoặc $$Q = P - i$$. Dễ kiểm tra các cặp này đều thỏa mãn bài toán.
</details>

<details markdown="1">
<summary>Bài 10</summary>

*Người đề xuất: Rodrigo Angelo, Đại học Princeton, và Matheus Secco, PUC, Rio de Janeiro.*

**Lời giải.** Đặt $$E_R = \{(a, b) \in \mathbb{Z}^2 \setminus \{(0, 0)\} : a^2 + b^2 < R \text{ và } a + b \text{ chẵn}\}$$. Khi đó

$$
\sum_{(a, b) \in D_R} \frac{(-1)^{a+b}}{a^2 + b^2} = 2 \sum_{(a, b) \in E_R} \frac{1}{a^2 + b^2} - \sum_{(a, b) \in D_R} \frac{1}{a^2 + b^2}. \tag{5}
$$

Nhưng $$a + b$$ chẵn khi và chỉ khi có thể viết $$(a, b) = (m - n, m + n)$$ với $$m, n$$ duy nhất. Chú ý rằng $$a^2 + b^2 = (m - n)^2 + (m + n)^2 = 2m^2 + 2n^2$$, nên $$a^2 + b^2 < R$$ tương đương với $$m^2 + n^2 < R/2$$. Do đó:

$$
2 \sum_{(a, b) \in E_R} \frac{1}{a^2 + b^2} = 2 \sum_{(m, n) \in D_{R/2}} \frac{1}{(m - n)^2 + (m + n)^2} = \sum_{(m, n) \in D_{R/2}} \frac{1}{m^2 + n^2}. \tag{6}
$$

Thay (6) vào (5), ta được

$$
\sum_{(a, b) \in D_R} \frac{(-1)^{a+b}}{a^2 + b^2} = - \sum_{R/2 \leqslant a^2 + b^2 < R} \frac{1}{a^2 + b^2},
$$

trong đó tổng thứ hai lấy theo các số nguyên $$a, b$$.

Ký hiệu $$N(r)$$ là số điểm nguyên nằm trong hình tròn mở $$x^2 + y^2 < r^2$$. Trên đường tròn bán kính $$r$$ với $$\sqrt{R/2} \leqslant r < \sqrt{R}$$, có $$N(r + 0) - N(r - 0)$$ điểm nguyên; mỗi điểm đóng góp $$\dfrac{1}{r^2}$$ vào tổng. Vì vậy ta viết lại tổng dưới dạng tích phân Stieltjes:

$$
\sum_{R/2 \leqslant a^2 + b^2 < R} \frac{1}{a^2 + b^2} = \int_{\sqrt{R/2}}^{\sqrt{R}} \frac{1}{r^2}\,dN(r).
$$

Đã biết rằng $$N(r) = \pi r^2 + O(r)$$. (Đặt một hình vuông đơn vị quanh mỗi điểm nguyên, các hình vuông này phủ hình tròn bán kính $$r - 1$$ và nằm trong hình tròn bán kính $$r + 1$$, nên tổng diện tích của chúng nằm giữa $$\pi(r - 1)^2$$ và $$\pi(r + 1)^2$$.) Tích phân từng phần:

$$
\begin{aligned}
\int_{\sqrt{R/2}}^{\sqrt{R}} \frac{1}{r^2}\,dN(r) &= \left[\frac{1}{r^2} N(r)\right]_{\sqrt{R/2}}^{\sqrt{R}} + \int_{\sqrt{R/2}}^{\sqrt{R}} \frac{2}{r^3} N(r)\,dr \\
&= \left[\frac{\pi r^2 + O(r)}{r^2}\right]_{\sqrt{R/2}}^{\sqrt{R}} + 2 \int_{\sqrt{R/2}}^{\sqrt{R}} \frac{\pi r^2 + O(r)}{r^3}\,dr \\
&= 2\pi \int_{\sqrt{R/2}}^{\sqrt{R}} \frac{dr}{r} + O\bigl(1/\sqrt{R}\bigr) = \pi \log 2 + O\bigl(1/\sqrt{R}\bigr).
\end{aligned}
$$

Do đó,

$$
\lim_{R \to \infty} \sum_{(a, b) \in D_R} \frac{(-1)^{a+b}}{a^2 + b^2} = -\lim_{R \to \infty} \sum_{R/2 \leqslant a^2 + b^2 < R} \frac{1}{a^2 + b^2} = -\lim_{R \to \infty} \int_{\sqrt{R/2}}^{\sqrt{R}} \frac{1}{r^2}\,dN(r) = -\pi \log 2.
$$
</details>

<p class="mp-credit">Nguồn: IMC 2018, Blagoevgrad, Bulgaria, Day 2, July 25, 2018, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
