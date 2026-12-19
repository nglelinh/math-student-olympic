---
layout: page
title: "IMC 2011, ngày thi thứ nhất (30/7/2011)"
lang: vi
permalink: /de-thi/imc/imc-2011-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2011, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 30/7/2011 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số liên tục. Một điểm $$x$$ được gọi là *điểm bóng râm* (shadow point) nếu tồn tại $$y \in \mathbb{R}$$ với $$y > x$$ sao cho $$f(y) > f(x)$$. Cho các số thực $$a < b$$ và giả sử:

- mọi điểm của khoảng mở $$I = (a, b)$$ đều là điểm bóng râm;
- $$a$$ và $$b$$ không phải là điểm bóng râm.

Chứng minh rằng:

(a) $$f(x) \le f(b)$$ với mọi $$a < x < b$$;

(b) $$f(a) = f(b)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Có tồn tại hay không một ma trận thực cỡ $$3 \times 3$$ là $$A$$ sao cho $$\operatorname{tr}(A) = 0$$ và $$A^2 + A^t = I$$? (Ở đây $$\operatorname{tr}(A)$$ ký hiệu vết của $$A$$, $$A^t$$ là ma trận chuyển vị của $$A$$, và $$I$$ là ma trận đơn vị.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$p$$ là một số nguyên tố. Một số nguyên dương $$n$$ được gọi là *thú vị* nếu

$$
x^n - 1 = (x^p - x + 1)f(x) + pg(x)
$$

với hai đa thức $$f$$ và $$g$$ có hệ số nguyên.

(a) Chứng minh rằng số $$p^p - 1$$ là thú vị.

(b) Với những số nguyên tố $$p$$ nào thì $$p^p - 1$$ là số thú vị nhỏ nhất?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$A_1, A_2, \ldots, A_n$$ là các tập hữu hạn, khác rỗng. Xét hàm số

$$
f(t) = \sum_{k=1}^n \sum_{1 \le i_1 < i_2 < \cdots < i_k \le n} (-1)^{k-1} t^{\lvert A_{i_1} \cup A_{i_2} \cup \cdots \cup A_{i_k} \rvert}.
$$

Chứng minh rằng $$f$$ không giảm trên $$[0, 1]$$. ($$\lvert A \rvert$$ ký hiệu số phần tử của $$A$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$n$$ là một số nguyên dương và $$V$$ là một không gian vectơ chiều $$2n - 1$$ trên trường hai phần tử $$\mathbb{F}_2$$. Chứng minh rằng với mọi vectơ $$v_1, \ldots, v_{4n-1} \in V$$, tồn tại dãy chỉ số $$1 \le i_1 < \cdots < i_{2n} \le 4n - 1$$ sao cho $$v_{i_1} + \cdots + v_{i_{2n}} = 0$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: José Luis Díaz-Barrero, Barcelona.*

**Lời giải.** (a) Ta chứng minh bằng phản chứng. Giả sử tồn tại $$c \in (a, b)$$ sao cho $$f(c) > f(b)$$.

Theo định lý Weierstrass, $$f$$ đạt giá trị lớn nhất $$m$$ trên $$[c, b]$$ tại một điểm $$d \in [c, b]$$. Vì $$f(d) = \max_{[c,b]} f \ge f(c) > f(b)$$, ta có $$d \ne b$$, nên $$d \in [c, b) \subset (a, b)$$. Điểm $$d$$ nằm trong $$(a, b)$$ nên là điểm bóng râm; do đó tồn tại $$y > d$$ sao cho $$f(y) > f(d)$$. Kết hợp các bất đẳng thức ta được $$f(y) > f(d) > f(b)$$.

- *Trường hợp 1:* $$y > b$$. Khi đó $$f(y) > f(b)$$ mâu thuẫn với giả thiết $$b$$ không phải là điểm bóng râm.
- *Trường hợp 2:* $$y \le b$$. Khi đó $$y \in (d, b] \subset [c, b]$$, nên $$f(y) > f(d) = m = \max_{[c,b]} f \ge f(y)$$, mâu thuẫn.

(b) Vì $$a < b$$ và $$a$$ không phải là điểm bóng râm, ta có $$f(a) \ge f(b)$$.

Theo phần (a), ta đã có $$f(x) \le f(b)$$ với mọi $$x \in (a, b)$$. Nhờ tính liên tục của $$f$$ tại $$a$$,

$$
f(a) = \lim_{x \to a + 0} f(x) \le \lim_{x \to a + 0} f(b) = f(b).
$$

Vậy ta có cả $$f(a) \ge f(b)$$ và $$f(a) \le f(b)$$, suy ra $$f(a) = f(b)$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Moubinool Omarjee, Paris.*

**Lời giải.** Câu trả lời là **KHÔNG**.

Giả sử $$\operatorname{tr}(A) = 0$$ và $$A^2 + A^t = I$$. Lấy chuyển vị ta có

$$
A = I - (A^2)^t = I - (A^t)^2 = I - (I - A^2)^2 = 2A^2 - A^4,
$$

tức là

$$
A^4 - 2A^2 + A = 0.
$$

Nghiệm của đa thức $$x^4 - 2x^2 + x = x(x - 1)(x^2 + x - 1)$$ là $$0, 1, \frac{-1 \pm \sqrt{5}}{2}$$, nên đây là các giá trị riêng có thể có của $$A$$; các giá trị riêng của $$A^2$$ có thể là $$0, 1, \frac{1 \pm \sqrt{5}}{2}$$.

Vì $$\operatorname{tr}(A) = 0$$, tổng ba giá trị riêng của $$A$$ bằng $$0$$, và vì $$\operatorname{tr}(A^2) = \operatorname{tr}(I - A^t) = 3$$, tổng bình phương ba giá trị riêng của $$A$$ bằng $$3$$. Dễ dàng kiểm tra hai điều kiện này không thể đồng thời thỏa mãn với ba số lấy từ tập $$\left\{0, 1, \frac{-1 + \sqrt{5}}{2}, \frac{-1 - \sqrt{5}}{2}\right\}$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Eugene Goryachko và Fedor Petrov, St. Petersburg.*

**Lời giải.** (a) Ta phát biểu lại tính chất thú vị: $$n$$ là thú vị nếu $$x^n - 1$$ chia hết cho $$x^p - x + 1$$ trong vành đa thức trên $$\mathbb{F}_p$$ (trường các lớp thặng dư môđun $$p$$). Mọi đồng dư dưới đây đều xét theo môđun $$x^p - x + 1$$ trong vành này.

Ta có $$x^p \equiv x - 1$$, tiếp theo

$$
x^{p^2} = (x^p)^p \equiv (x - 1)^p \equiv x^p - 1 \equiv x - 2,
$$

$$
x^{p^3} = (x^{p^2})^p \equiv (x - 2)^p \equiv x^p - 2^p \equiv x - 2^p - 1 \equiv x - 3,
$$

và cứ thế theo định lý Fermat nhỏ, cuối cùng ta được $$x^{p^p} \equiv x - p \equiv x$$, tức là

$$
x(x^{p^p - 1} - 1) \equiv 0.
$$

Vì hai đa thức $$x^p - x + 1$$ và $$x$$ nguyên tố cùng nhau, suy ra $$x^{p^p - 1} - 1 \equiv 0$$.

(b) Ta viết

$$
x^{1 + p + p^2 + \cdots + p^{p-1}} = x \cdot x^p \cdot x^{p^2} \cdots x^{p^{p-1}} \equiv x(x - 1)(x - 2) \cdots (x - (p - 1)) = x^p - x \equiv -1,
$$

do đó $$x^{2(1 + p + p^2 + \cdots + p^{p-1})} \equiv 1$$ và $$a = 2(1 + p + p^2 + \cdots + p^{p-1})$$ là một số thú vị.

Nếu $$p > 3$$, thì $$a = \frac{2}{p - 1}(p^p - 1) < p^p - 1$$, nên tồn tại số thú vị nhỏ hơn $$p^p - 1$$. Ngược lại, ta chứng minh $$p = 2$$ và $$p = 3$$ thỏa mãn. Trước hết nhận xét rằng do $$\gcd(x^m - 1, x^k - 1) = x^{\gcd(m, k)} - 1$$, với mỗi $$p$$ cố định, ước chung lớn nhất của các số thú vị cũng là một số thú vị. Do đó số thú vị nhỏ nhất chia hết mọi số thú vị, và đặc biệt là ước của $$p^p - 1$$.

- Với $$p = 2$$ ta có $$p^p - 1 = 3$$, nên số thú vị nhỏ nhất là $$1$$ hoặc $$3$$. Nhưng $$x^2 - x + 1$$ không chia hết $$x - 1$$, nên $$1$$ không thú vị. Vậy số thú vị nhỏ nhất là $$3$$.
- Với $$p = 3$$ ta có $$p^p - 1 = 26$$, các ước là $$1, 2, 13, 26$$. Hai số $$1$$ và $$2$$ quá nhỏ, còn $$x^{13} \equiv -1 \not\equiv 1$$ như đã chứng minh ở trên, nên không số nào trong $$1, 2, 13$$ thú vị. Vậy $$26$$ là số thú vị nhỏ nhất.

Tóm lại, $$p^p - 1$$ là số thú vị nhỏ nhất khi và chỉ khi $$p = 2$$ hoặc $$p = 3$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Levon Nurbekyan và Vardan Voskanyan, Yerevan.*

**Lời giải.** Đặt $$\Omega = \bigcup_{i=1}^n A_i$$. Xét một tập con ngẫu nhiên $$X \subset \Omega$$ được chọn như sau: mỗi phần tử $$x \in \Omega$$ được đưa vào $$X$$ với xác suất $$t$$, độc lập với các phần tử khác.

Khi đó với mọi tập $$C \subset \Omega$$, ta có

$$
\mathbb{P}(C \subset X) = t^{\lvert C \rvert}.
$$

Theo nguyên lý bao hàm – loại trừ,

$$
\begin{aligned}
\mathbb{P}\bigl((A_1 \subset X) \text{ hoặc } (A_2 \subset X) \text{ hoặc } \cdots \text{ hoặc } (A_n \subset X)\bigr) &= \sum_{k=1}^n \sum_{1 \le i_1 < i_2 < \cdots < i_k \le n} (-1)^{k-1} \mathbb{P}\bigl(A_{i_1} \cup A_{i_2} \cup \cdots \cup A_{i_k} \subset X\bigr) \\
&= \sum_{k=1}^n \sum_{1 \le i_1 < i_2 < \cdots < i_k \le n} (-1)^{k-1} t^{\lvert A_{i_1} \cup A_{i_2} \cup \cdots \cup A_{i_k} \rvert} = f(t).
\end{aligned}
$$

Rõ ràng xác suất $$\mathbb{P}\bigl((A_1 \subset X) \text{ hoặc } \cdots \text{ hoặc } (A_n \subset X)\bigr)$$ là một hàm không giảm theo xác suất $$t$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Ilya Bogdanov, Moscow và Géza Kós, Budapest.*

**Lời giải.** Đặt $$V_0 = \operatorname{aff}\{v_1, \ldots, v_{4n-1}\}$$. Khẳng định $$v_{i_1} + \cdots + v_{i_{2n}} = 0$$ bất biến qua phép tịnh tiến (tức là thay các vectơ bởi $$v_1 - a, \ldots, v_{4n-1} - a$$ vì $$2n = 0$$ trong $$\mathbb{F}_2$$), nên ta có thể giả sử $$0 \in V_0$$. Đặt $$d = \dim V_0$$.

**Bổ đề.** Có thể hoán vị các vectơ sao cho $$v_1 + v_2, v_3 + v_4, \ldots, v_{2d-1} + v_{2d}$$ lập thành một cơ sở của $$V_0$$.

*Chứng minh.* Quy nạp theo $$d$$. Nếu $$d = 0$$ hoặc $$d = 1$$ thì hiển nhiên.

Với $$d > 1$$, trước hết chọn vectơ $$v_1$$ sao cho $$\operatorname{aff}(v_2, v_3, \ldots, v_{4n-1}) = V_0$$; điều này thực hiện được vì $$V_0$$ được sinh afin bởi một số $$d + 1$$ vectơ nào đó và $$d + 1 \le 2n < 4n - 1$$. Tiếp theo, chọn $$v_2$$ sao cho $$v_2 \ne v_1$$ (vì $$d > 0$$ nên không phải mọi vectơ đều bằng nhau).

Bây giờ đặt $$\ell = \{0, v_1 + v_2\}$$ và $$V' = V_0 / \ell$$. Với mỗi $$w \in V_0$$, ký hiệu $$\tilde{w} = \ell + w = \{w, w + v_1 + v_2\}$$ là lớp của $$w$$ trong không gian thương $$V'$$. Áp dụng giả thiết quy nạp cho các vectơ $$\tilde{v}_3, \ldots, \tilde{v}_{4n-1}$$. Vì $$\dim V' = d - 1$$, có thể hoán vị các vectơ sao cho $$\tilde{v}_3 + \tilde{v}_4, \ldots, \tilde{v}_{2d-1} + \tilde{v}_{2d}$$ là một cơ sở của $$V'$$. Khi đó $$v_1 + v_2, v_3 + v_4, \ldots, v_{2d-1} + v_{2d}$$ là một cơ sở của $$V_0$$.

Bây giờ ta có thể giả sử $$v_1 + v_2, v_3 + v_4, \ldots, v_{2d-1} + v_{2d}$$ là một cơ sở của $$V_0$$. Vectơ

$$
w = (v_1 + v_3 + \cdots + v_{2d-1}) + (v_{2d+1} + v_{2d+2} + \cdots + v_{2n+d})
$$

là tổng của $$2n$$ vectơ và thuộc $$V_0$$. Do đó tồn tại $$\varepsilon_1, \ldots, \varepsilon_d \in \mathbb{F}_2$$ sao cho $$w + \varepsilon_1(v_1 + v_2) + \cdots + \varepsilon_d(v_{2d-1} + v_{2d}) = 0$$, tức là

$$
\sum_{i=1}^d \bigl((1 - \varepsilon_i)v_{2i-1} + \varepsilon_i v_{2i}\bigr) + \sum_{i=2d+1}^{2n+d} v_i = 0.
$$

Vế trái chính là tổng của đúng $$2n$$ vectơ trong số $$v_1, \ldots, v_{4n-1}$$.
</details>

<p class="mp-credit">Nguồn: IMC 2011, Blagoevgrad, Bulgaria, Day 1, July 30, 2011, imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
