---
layout: page
title: "IMC 2014, ngày thi thứ nhất (31/7/2014)"
lang: vi
permalink: /de-thi/imc/imc-2014-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2014, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 31/7/2014 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Xác định tất cả các cặp số thực $$(a, b)$$ sao cho tồn tại duy nhất một ma trận đối xứng thực $$M$$ cỡ $$2 \times 2$$ thỏa mãn $$\operatorname{trace}(M) = a$$ và $$\det(M) = b$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Xét dãy số sau:

$$
(a_n)_{n=1}^{\infty} = (1, 1, 2, 1, 2, 3, 1, 2, 3, 4, 1, 2, 3, 4, 5, 1, \ldots).
$$

Tìm tất cả các cặp số thực dương $$(\alpha, \beta)$$ sao cho

$$
\lim_{n \to \infty} \frac{\sum_{k=1}^{n} a_k}{n^\alpha} = \beta.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$n$$ là một số nguyên dương. Chứng minh rằng tồn tại các số thực dương $$a_0, a_1, \ldots, a_n$$ sao cho với mọi cách chọn dấu, đa thức

$$
\pm a_n x^n \pm a_{n-1} x^{n-1} \pm \cdots \pm a_1 x \pm a_0
$$

có $$n$$ nghiệm thực phân biệt.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$n > 6$$ là một số hoàn hảo, và $$n = p_1^{e_1} \cdots p_k^{e_k}$$ là phân tích ra thừa số nguyên tố của nó với $$1 < p_1 < \cdots < p_k$$. Chứng minh rằng $$e_1$$ là một số chẵn.

Một số $$n$$ được gọi là *hoàn hảo* nếu $$s(n) = 2n$$, trong đó $$s(n)$$ là tổng các ước dương của $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$A_1 A_2 \ldots A_{3n}$$ là một đường gấp khúc khép kín gồm $$3n$$ đoạn thẳng trong mặt phẳng Euclid. Giả sử không có ba đỉnh nào của nó thẳng hàng, và với mỗi chỉ số $$i = 1, 2, \ldots, 3n$$, tam giác $$A_i A_{i+1} A_{i+2}$$ được định hướng ngược chiều kim đồng hồ và $$\angle A_i A_{i+1} A_{i+2} = 60^\circ$$ (quy ước $$A_{3n+1} = A_1$$ và $$A_{3n+2} = A_2$$). Chứng minh rằng số tự giao điểm của đường gấp khúc không vượt quá $$\frac{3}{2} n^2 - 2n + 1$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Đề xuất bởi Stephan Wagner, Đại học Stellenbosch.*

**Đáp số:** $$a^2 = 4b$$ (với ma trận duy nhất $$M = \begin{bmatrix} a/2 & 0 \\ 0 & a/2 \end{bmatrix}$$).

**Lời giải 1.** Đặt ma trận có dạng

$$
M = \begin{bmatrix} x & z \\ z & y \end{bmatrix}.
$$

Hai điều kiện đã cho tương đương với $$x + y = a$$ và $$xy - z^2 = b$$. Do hệ đối xứng theo $$x$$ và $$y$$, ma trận chỉ có thể duy nhất nếu $$x = y$$. Khi đó $$2x = a$$ và $$x^2 - z^2 = b$$. Hơn nữa, nếu $$(x, y, z)$$ là nghiệm thì $$(x, y, -z)$$ cũng là nghiệm, nên $$M$$ chỉ có thể duy nhất nếu $$z = 0$$. Điều này kéo theo $$2x = a$$ và $$x^2 = b$$, do đó $$a^2 = 4b$$.

Ngược lại, nếu $$a^2 = 4b$$ thì $$M$$ thực sự duy nhất: nếu $$x + y = a$$ và $$xy - z^2 = b$$ thì

$$
(x - y)^2 + 4z^2 = (x + y)^2 + 4z^2 - 4xy = a^2 - 4b = 0,
$$

suy ra $$x = y$$ và $$z = 0$$, nghĩa là

$$
M = \begin{bmatrix} a/2 & 0 \\ 0 & a/2 \end{bmatrix}
$$

là nghiệm duy nhất.

**Lời giải 2.** Chú ý rằng $$\operatorname{trace}(M) = a$$ và $$\det(M) = b$$ khi và chỉ khi hai giá trị riêng $$\lambda_1, \lambda_2$$ của $$M$$ là nghiệm của phương trình $$x^2 - ax + b = 0$$. Nếu $$\lambda_1 \ne \lambda_2$$ thì

$$
M_1 = \begin{bmatrix} \lambda_1 & 0 \\ 0 & \lambda_2 \end{bmatrix} \qquad \text{và} \qquad M_2 = \begin{bmatrix} \lambda_2 & 0 \\ 0 & \lambda_1 \end{bmatrix}
$$

là hai nghiệm phân biệt, trái với tính duy nhất. Do đó $$\lambda_1 = \lambda_2 = \lambda = a/2$$, kéo theo $$a^2 = 4b$$. Ngược lại, trong trường hợp này $$M$$ chéo hóa được vì là ma trận đối xứng thực. Do đó tồn tại ma trận khả nghịch $$T$$ sao cho

$$
M = T^{-1} \cdot \begin{bmatrix} \lambda & 0 \\ 0 & \lambda \end{bmatrix} \cdot T = \lambda(T^{-1} \cdot I \cdot T) = \lambda I,
$$

chứng tỏ $$M$$ là duy nhất.

</details>

<details markdown="1">
<summary>Bài 2</summary>

*Đề xuất bởi Tomas Barta, Đại học Charles, Praha.*

**Đáp số:** $$(\alpha, \beta) = \left(\frac{3}{2}, \frac{\sqrt{2}}{3}\right)$$.

Đặt $$N_n = \binom{n+1}{2}$$ (khi đó $$a_{N_n}$$ là lần xuất hiện đầu tiên của số $$n$$ trong dãy — chính xác hơn, kết thúc của khối $$1, 2, \ldots, n$$) và xét giới hạn của dãy con

$$
b_{N_n} := \frac{\sum_{k=1}^{N_n} a_k}{N_n^\alpha} = \frac{\sum_{k=1}^{n} (1 + \cdots + k)}{\binom{n+1}{2}^\alpha} = \frac{\sum_{k=1}^{n} \binom{k+1}{2}}{\binom{n+1}{2}^\alpha} = \frac{\binom{n+2}{3}}{\binom{n+1}{2}^\alpha} = \frac{\frac{1}{6} n^3 (1 + 2/n)(1 + 1/n)}{(1/2)^\alpha n^{2\alpha} (1 + 1/n)^\alpha}.
$$

Ta thấy $$\lim_{n \to \infty} b_{N_n}$$ dương và hữu hạn khi và chỉ khi $$\alpha = 3/2$$. Trong trường hợp đó, giới hạn bằng $$\beta = \frac{\sqrt{2}}{3}$$. Vậy cặp $$(\alpha, \beta) = \left(\frac{3}{2}, \frac{\sqrt{2}}{3}\right)$$ là ứng viên duy nhất. Ta sẽ chứng minh dãy ban đầu hội tụ về $$\beta$$ với giá trị $$\alpha, \beta$$ này.

Cho $$N$$ là một số nguyên dương thuộc đoạn $$[N_n + 1, N_{n+1}]$$, tức là $$N = N_n + m$$ với $$1 \le m \le n + 1$$. Khi đó

$$
b_N = \frac{\binom{n+2}{3} + \binom{m+1}{2}}{\left(\binom{n+1}{2} + m\right)^{3/2}},
$$

và có thể đánh giá bởi

$$
\frac{\binom{n+2}{3}}{\left(\binom{n+1}{2} + n\right)^{3/2}} \le b_N \le \frac{\binom{n+2}{3} + \binom{n+1}{2}}{\binom{n+1}{2}^{3/2}}.
$$

Vì cả hai cận đều hội tụ về $$\frac{\sqrt{2}}{3}$$, dãy $$b_N$$ cũng có cùng giới hạn, ta có điều phải chứng minh.

</details>

<details markdown="1">
<summary>Bài 3</summary>

*Đề xuất bởi Stephan Neupert, Đại học Kỹ thuật München (TUM).*

Ta chứng minh bằng quy nạp theo $$n$$. Mệnh đề hiển nhiên đúng với $$n = 1$$. Giả sử đã có các số dương $$a_n, \ldots, a_0$$ thỏa mãn yêu cầu với $$n$$. Xét các đa thức

$$
\tilde{P}(x) = \pm a_n x^{n+1} \pm a_{n-1} x^n \pm \cdots \pm a_1 x^2 \pm a_0 x.
$$

Theo giả thiết quy nạp và $$a_0 \ne 0$$, mỗi đa thức này có $$n + 1$$ nghiệm thực phân biệt, gồm $$n$$ nghiệm khác $$0$$ của $$\pm a_n x^n \pm a_{n-1} x^{n-1} \pm \cdots \pm a_1 x \pm a_0$$ và nghiệm $$0$$. Đặc biệt, không đa thức nào có nghiệm trùng với một điểm cực trị địa phương. Do đó ta có thể chọn một số $$\varepsilon > 0$$ sao cho với mỗi đa thức $$\tilde{P}(x)$$ như trên và mỗi điểm cực trị địa phương $$s$$ của nó, ta có $$\vert\tilde{P}(s)\vert > \varepsilon$$. Ta khẳng định rằng khi đó mọi đa thức

$$
P(x) = \pm a_n x^{n+1} \pm a_{n-1} x^n \pm \cdots \pm a_1 x^2 \pm a_0 x \pm \varepsilon
$$

cũng có đúng $$n + 1$$ nghiệm thực phân biệt. Vì $$\tilde{P}(x)$$ có $$n + 1$$ nghiệm phân biệt, nó có đúng $$n$$ điểm cực trị địa phương. Gọi các điểm này là $$-\infty = s_0 < s_1 < s_2 < \cdots < s_n < s_{n+1} = \infty$$. Với mỗi $$i \in \{0, 1, \ldots, n\}$$, hai giá trị $$\tilde{P}(s_i)$$ và $$\tilde{P}(s_{i+1})$$ trái dấu (với quy ước tự nhiên tại vô cực). Theo cách chọn $$\varepsilon$$, điều tương tự cũng đúng cho $$P(s_i)$$ và $$P(s_{i+1})$$. Do đó $$P(x)$$ có ít nhất một nghiệm thực trong mỗi khoảng $$(s_i, s_{i+1})$$, tức là $$P(x)$$ có ít nhất (và vì vậy đúng) $$n + 1$$ nghiệm thực phân biệt. Như vậy bộ số thực dương $$a'_{n+1} = a_n, a'_n = a_{n-1}, \ldots, a'_1 = a_0, a'_0 = \varepsilon$$ thỏa mãn yêu cầu.

</details>

<details markdown="1">
<summary>Bài 4</summary>

*Đề xuất bởi Javier Rodrigo, Đại học Giáo hoàng Comillas.*

Giả sử phản chứng rằng $$e_1$$ lẻ.

Ta biết rằng

$$
s(n) = \prod_{i=1}^{k} (1 + p_i + p_i^2 + \cdots + p_i^{e_i}) = 2n = 2 p_1^{e_1} \cdots p_k^{e_k}.
$$

Vì $$e_1$$ lẻ, $$p_1 + 1$$ chia hết thừa số đầu tiên $$1 + p_1 + p_1^2 + \cdots + p_1^{e_1}$$, do đó $$p_1 + 1$$ chia hết $$2n$$. Vì $$p_1 + 1 > 2$$, ít nhất một trong các số nguyên tố $$p_1, \ldots, p_k$$ chia hết $$p_1 + 1$$. Các số nguyên tố $$p_3, \ldots, p_k$$ đều lớn hơn $$p_1 + 1$$ và $$p_1$$ không thể chia hết $$p_1 + 1$$, nên $$p_2$$ phải chia hết $$p_1 + 1$$. Vì $$p_1 + 1 < 2p_2$$, điều này chỉ xảy ra khi $$p_2 = p_1 + 1$$, do đó $$p_1 = 2$$ và $$p_2 = 3$$. Suy ra $$6 \mid n$$.

Khi đó $$n, \frac{n}{2}, \frac{n}{3}, \frac{n}{6}$$ và $$1$$ là các ước dương phân biệt của $$n$$ (vì $$n > 6$$), nên

$$
s(n) \ge n + \frac{n}{2} + \frac{n}{3} + \frac{n}{6} + 1 = 2n + 1 > 2n,
$$

mâu thuẫn.

*Nhận xét.* Người ta biết rằng mọi số hoàn hảo chẵn đều có dạng $$n = 2^{p-1}(2^p - 1)$$ với $$p$$ và $$2^p - 1$$ là các số nguyên tố. Nếu $$e_1$$ lẻ thì $$k = 2, p_1 = 2, p_2 = 2^p - 1, e_1 = p - 1$$ và $$e_2 = 1$$. Nếu $$n > 6$$ thì $$p > 2$$ nên $$p$$ lẻ và $$e_1 = p - 1$$ phải chẵn.

</details>

<details markdown="1">
<summary>Bài 5</summary>

*Đề xuất bởi Martin Langer.*

Đặt đường gấp khúc vào bên trong một tam giác đều $$T$$ sao cho các cạnh của $$T$$ song song với các đoạn thẳng của đường gấp khúc. Với mỗi $$i = 1, 2, \ldots, 3n$$, ký hiệu $$x_i$$ là khoảng cách từ đoạn thẳng $$A_i A_{i+1}$$ đến cạnh của $$T$$ song song với nó. Ta xét mọi chỉ số theo mô-đun $$3n$$.

Dễ thấy rằng nếu $$i \equiv j \pmod 3$$ thì hai đường gấp khúc $$A_i A_{i+1} A_{i+2}$$ và $$A_j A_{j+1} A_{j+2}$$ cắt nhau nhiều nhất một lần, và điều này chỉ xảy ra khi hoặc $$(x_i < x_{i+1} \text{ và } x_j > x_{j+1})$$, hoặc $$(x_i > x_{i+1} \text{ và } x_j < x_{j+1})$$. Hơn nữa, các trường hợp này bao gồm mọi tự giao điểm. Vì vậy, số tự giao điểm không thể vượt quá số cặp $$(i, j)$$ có tính chất

$$
(*) \quad i \equiv j \pmod 3, \quad \text{và} \quad (x_i < x_{i+1} \text{ và } x_j > x_{j+1}) \quad \text{hoặc} \quad (x_i > x_{i+1} \text{ và } x_j < x_{j+1}).
$$

Nhóm các chỉ số $$1, 2, \ldots, 3n$$ theo số dư khi chia cho $$3$$, ta có $$n$$ chỉ số trong mỗi lớp đồng dư. Tổng cộng có $$3\binom{n}{2}$$ cặp chỉ số $$(i, j)$$ với $$i \equiv j \pmod 3$$. Ta sẽ chứng minh rằng với mỗi số nguyên $$k$$ thỏa mãn $$1 \le k < \frac{n}{2}$$, tồn tại một chỉ số $$i$$ sao cho cặp $$(i, i + 6k)$$ không thỏa mãn $$(*)$$. Riêng điều này đã cho $$\left[\frac{n-1}{2}\right]$$ cặp không thỏa mãn; do đó số tự giao điểm nhiều nhất là

$$
3\binom{n}{2} - \left[\frac{n-1}{2}\right] = \left[\frac{3}{2} n^2 - 2n + 1\right] \le \frac{3}{2} n^2 - 2n + 1.
$$

Không mất tính tổng quát, giả sử $$x_{3n} = x_0$$ là số nhỏ nhất trong $$x_1, \ldots, x_{3n}$$. Giả sử tất cả các cặp

$$
(-6k, 0), \quad (-6k+1, 1), \quad (-6k+2, 2), \quad \ldots, \quad (-1, 6k-1), \quad (0, 6k) \tag{**}
$$

đều thỏa mãn $$(*)$$. Vì $$x_0$$ nhỏ nhất nên $$x_{-6k} > x_0$$. Cặp $$(-6k, 0)$$ thỏa mãn $$(*)$$, suy ra $$x_{-6k+1} < x_1$$. Tiếp tục lập luận, ta được $$x_{-6k+2} > x_2$$, và cứ thế cho đến cuối cùng ta thu được $$x_0 > x_{6k}$$, mâu thuẫn với tính nhỏ nhất của $$x_0$$. Vì vậy tồn tại ít nhất một cặp trong $$(**)$$ không thỏa mãn $$(*)$$.

*Nhận xét.* Cận $$3\binom{n}{2} - \left[\frac{n-1}{2}\right] = \left[\frac{3}{2} n^2 - 2n + 1\right]$$ là chặt.

</details>

<p class="mp-credit">Nguồn: IMC 2014, Blagoevgrad, Bulgaria, Day 1, July 31, 2014, đề bài và lời giải chính thức, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
