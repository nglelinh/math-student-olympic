---
layout: page
title: "IMC 2000, ngày thi thứ hai (London, 26–31/7/2000)"
lang: vi
permalink: /de-thi/imc/imc-2000-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2000, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, London, 26–31/7/2000 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** a) Chứng minh rằng hình vuông đơn vị có thể được phân hoạch thành $$n$$ hình vuông nhỏ hơn khi $$n$$ đủ lớn.

b) Cho $$d \ge 2$$. Chứng minh rằng tồn tại một hằng số $$N(d)$$ sao cho, bất cứ khi nào $$n \ge N(d)$$, hình lập phương đơn vị $$d$$ chiều có thể được phân hoạch thành $$n$$ hình lập phương nhỏ hơn.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$f$$ là một hàm liên tục và không đơn điệu ở bất kỳ đâu trên $$[0, 1]$$. Chứng minh rằng tập hợp các điểm mà tại đó $$f$$ đạt cực tiểu địa phương là trù mật trong $$[0, 1]$$.

*(Một hàm gọi là không đơn điệu ở bất kỳ đâu nếu không tồn tại khoảng nào mà hàm đơn điệu trên đó. Một tập hợp gọi là trù mật nếu mỗi khoảng mở khác rỗng đều chứa ít nhất một phần tử của tập đó.)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$p(z)$$ là một đa thức bậc $$n$$ với hệ số phức. Chứng minh rằng tồn tại ít nhất $$n + 1$$ số phức $$z$$ sao cho $$p(z)$$ bằng $$0$$ hoặc $$1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Giả sử đồ thị của một đa thức bậc $$6$$ tiếp xúc với một đường thẳng tại 3 điểm $$A_1, A_2, A_3$$, trong đó $$A_2$$ nằm giữa $$A_1$$ và $$A_3$$.

a) Chứng minh rằng nếu độ dài hai đoạn thẳng $$A_1A_2$$ và $$A_2A_3$$ bằng nhau, thì diện tích hai hình phẳng giới hạn bởi các đoạn thẳng này và đồ thị của đa thức cũng bằng nhau.

b) Đặt $$k = \frac{A_2A_3}{A_1A_2}$$, và gọi $$K$$ là tỉ số diện tích của hai hình phẳng tương ứng. Chứng minh rằng

$$
\frac{2}{7} k^5 < K < \frac{7}{2} k^5.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Ký hiệu $$\mathbb{R}^+$$ là tập hợp các số thực dương. Tìm tất cả các hàm $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ sao cho với mọi $$x, y \in \mathbb{R}^+$$

$$
f(x)f(yf(x)) = f(x + y).
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Với một ma trận thực $$A$$ cỡ $$m \times m$$, $$e^A$$ được định nghĩa là $$\sum_{n=0}^{\infty} \frac{1}{n!} A^n$$. *(Tổng này hội tụ với mọi ma trận.)* Chứng minh hoặc bác bỏ rằng, với mọi đa thức thực $$p$$ và mọi ma trận thực $$A, B$$ cỡ $$m \times m$$, $$p(e^{AB})$$ là lũy linh khi và chỉ khi $$p(e^{BA})$$ là lũy linh. *(Một ma trận $$A$$ là lũy linh nếu $$A^k = 0$$ với một số nguyên dương $$k$$ nào đó.)*
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Ta bắt đầu với bổ đề sau: Nếu $$a$$ và $$b$$ là hai số nguyên dương nguyên tố cùng nhau thì mọi số nguyên dương $$m$$ đủ lớn đều có thể biểu diễn dưới dạng $$ax + by$$ với $$x, y$$ là các số nguyên không âm.

*Chứng minh bổ đề.* Các số $$0, a, 2a, \ldots, (b - 1)a$$ tạo thành một hệ thặng dư đầy đủ theo môđun $$b$$. Do đó, với mọi $$m$$ tồn tại $$0 \le x \le b - 1$$ sao cho $$ax \equiv m \pmod{b}$$. Nếu $$m \ge (b - 1)a$$, thì $$y = (m - ax)/b$$, thỏa mãn $$ax + by = m$$, cũng là một số nguyên không âm.

Bây giờ nhận xét rằng mọi cách chia một hình lập phương thành $$n$$ hình lập phương nhỏ hơn đều có thể được làm mịn thành một cách chia thành $$n + (a^d - 1)$$ hình lập phương, với mọi $$a \ge 1$$. Việc làm mịn này đạt được bằng cách chọn một hình lập phương bất kỳ trong cách chia và cắt nó thành $$a^d$$ hình lập phương nhỏ hơn. Do đó, để chứng minh kết quả cần tìm, chỉ cần chỉ ra hai số nguyên tố cùng nhau có dạng $$a^d - 1$$. Trong trường hợp $$2$$ chiều, $$a_1 = 2$$ và $$a_2 = 3$$ cho hai số nguyên tố cùng nhau $$2^2 - 1 = 3$$ và $$3^2 - 1 = 8$$. Trong trường hợp tổng quát, hai số như vậy là $$2^d - 1$$ và $$(2^d - 1)^d - 1$$, điều này dễ kiểm tra.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Cho $$(x - \alpha, x + \alpha) \subset [0, 1]$$ là một khoảng mở khác rỗng tùy ý. Hàm $$f$$ không đơn điệu trên các khoảng $$[x - \alpha, x]$$ và $$[x, x + \alpha]$$, nên tồn tại các số thực $$x - \alpha \le p < q \le x$$, $$x \le r < s \le x + \alpha$$ sao cho $$f(p) > f(q)$$ và $$f(r) < f(s)$$.

Theo định lý Weierstrass, $$f$$ đạt giá trị nhỏ nhất toàn cục trên đoạn $$[p, s]$$. Các giá trị $$f(p)$$ và $$f(s)$$ không phải giá trị nhỏ nhất, vì chúng lần lượt lớn hơn $$f(q)$$ và $$f(r)$$. Do đó giá trị nhỏ nhất nằm ở phần trong của đoạn, tức là nó là một cực tiểu địa phương. Vậy mỗi khoảng mở khác rỗng $$(x - \alpha, x + \alpha) \subset [0, 1]$$ đều chứa ít nhất một điểm cực tiểu địa phương.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Phát biểu không đúng nếu $$p$$ là đa thức hằng. Ta chỉ chứng minh trong trường hợp $$n$$ dương.

Với một đa thức $$q(z)$$ tùy ý và một số phức $$c$$, ký hiệu $$\mu(q, c)$$ là số mũ $$\alpha$$ lớn nhất sao cho $$q(z)$$ chia hết cho $$(z - c)^\alpha$$. *(Nói cách khác, nếu $$c$$ là nghiệm của $$q$$ thì $$\mu(q, c)$$ là bội của nghiệm đó; ngược lại bằng $$0$$.)*

Ký hiệu $$S_0$$ và $$S_1$$ là các tập hợp số phức $$z$$ sao cho $$p(z)$$ lần lượt bằng $$0$$ hoặc $$1$$. Các tập này chứa mọi nghiệm của các đa thức $$p(z)$$ và $$p(z) - 1$$, do đó

$$
\sum_{c \in S_0} \mu(p, c) = \sum_{c \in S_1} \mu(p - 1, c) = n. \tag{1}
$$

Đa thức $$p'$$ có nhiều nhất $$n - 1$$ nghiệm (ở đây dùng $$n > 0$$). Điều này kéo theo

$$
\sum_{c \in S_0 \cup S_1} \mu(p', c) \le n - 1. \tag{2}
$$

Nếu $$p(c) = 0$$ hoặc $$p(c) - 1 = 0$$, thì tương ứng

$$
\mu(p, c) - \mu(p', c) = 1 \quad \text{hoặc} \quad \mu(p - 1, c) - \mu(p', c) = 1. \tag{3}
$$

Kết hợp (1), (2) và (3), ta thu được

$$
\begin{aligned}
\vert S_0\vert + \vert S_1\vert &= \sum_{c \in S_0} (\mu(p, c) - \mu(p', c)) + \sum_{c \in S_1} (\mu(p - 1, c) - \mu(p', c)) \\
&= \sum_{c \in S_0} \mu(p, c) + \sum_{c \in S_1} \mu(p - 1, c) - \sum_{c \in S_0 \cup S_1} \mu(p', c) \ge n + n - (n - 1) = n + 1.
\end{aligned}
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** a) Không mất tính tổng quát, ta có thể giả sử điểm $$A_2$$ là gốc của hệ trục tọa độ. Khi đó đa thức có thể được biểu diễn dưới dạng

$$
y = (a_0 x^4 + a_1 x^3 + a_2 x^2 + a_3 x + a_4) x^2 + a_5 x,
$$

trong đó phương trình $$y = a_5 x$$ xác định đường thẳng $$A_1 A_3$$. Hoành độ của các điểm $$A_1$$ và $$A_3$$ lần lượt là $$-a$$ và $$a$$, với $$a > 0$$. Vì $$-a$$ và $$a$$ là các điểm tiếp xúc, các số $$-a$$ và $$a$$ phải là nghiệm kép của đa thức $$a_0 x^4 + a_1 x^3 + a_2 x^2 + a_3 x + a_4$$. Suy ra đa thức có dạng

$$
y = a_0 (x^2 - a^2)^2 x^2 + a_5 x.
$$

Đẳng thức diện tích suy ra từ đẳng thức của hai tích phân

$$
\int_{-a}^{0} a_0 (x^2 - a^2)^2 x^2\,dx = \int_{0}^{a} a_0 (x^2 - a^2)^2 x^2\,dx
$$

do hàm số $$y = a_0 (x^2 - a^2)^2 x^2$$ là hàm chẵn.

b) Không mất tính tổng quát, ta có thể giả sử $$a_0 = 1$$. Khi đó hàm số có dạng

$$
y = (x + a)^2 (x - b)^2 x^2 + a_5 x,
$$

trong đó $$a$$ và $$b$$ là các số dương và $$b = ka$$, $$0 < k < \infty$$. Diện tích của các hình phẳng ứng với hai đoạn thẳng $$A_1 A_2$$ và $$A_2 A_3$$ lần lượt bằng

$$
\int_{-a}^{0} (x + a)^2 (x - b)^2 x^2\,dx = \frac{a^7}{210}(7k^2 + 7k + 2)
$$

và

$$
\int_{0}^{b} (x + a)^2 (x - b)^2 x^2\,dx = \frac{a^7}{210}(2k^2 + 7k + 7).
$$

Khi đó

$$
K = k^5 \frac{2k^2 + 7k + 7}{7k^2 + 7k + 2}.
$$

Đạo hàm của hàm số $$f(k) = \frac{2k^2 + 7k + 7}{7k^2 + 7k + 2}$$ âm với $$0 < k < \infty$$. Do đó $$f(k)$$ giảm từ $$\frac{7}{2}$$ xuống $$\frac{2}{7}$$ khi $$k$$ tăng từ $$0$$ đến $$\infty$$. Các bất đẳng thức $$\frac{2}{7} < \frac{2k^2 + 7k + 7}{7k^2 + 7k + 2} < \frac{7}{2}$$ suy ra bất đẳng thức cần chứng minh.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải thứ nhất.** Trước hết, nếu giả sử $$f(x) > 1$$ với một số $$x \in \mathbb{R}^+$$ nào đó, thì đặt $$y = \frac{x}{f(x) - 1}$$ cho ta mâu thuẫn $$f(x) = 1$$. Do đó $$f(x) \le 1$$ với mọi $$x \in \mathbb{R}^+$$, kéo theo $$f$$ là hàm giảm.

Nếu $$f(x) = 1$$ với một số $$x \in \mathbb{R}^+$$ nào đó, thì $$f(x + y) = f(y)$$ với mọi $$y \in \mathbb{R}^+$$, và theo tính đơn điệu của $$f$$ ta suy ra $$f \equiv 1$$.

Bây giờ giả sử $$f(x) < 1$$ với mọi $$x \in \mathbb{R}^+$$. Khi đó $$f$$ là hàm giảm ngặt, đặc biệt là đơn ánh. Từ các đẳng thức

$$
\begin{aligned}
f(x)f(yf(x)) &= f(x + y) = f(yf(x) + x + y(1 - f(x))) \\
&= f(yf(x)) f\Big((x + y(1 - f(x))) f(yf(x))\Big),
\end{aligned}
$$

ta thu được $$x = (x + y(1 - f(x))) f(yf(x))$$. Đặt $$x = 1$$, $$z = yf(1)$$ và $$a = \frac{1 - f(1)}{f(1)}$$, ta được $$f(z) = \frac{1}{1 + az}$$.

Kết hợp hai trường hợp, ta kết luận $$f(x) = \frac{1}{1 + ax}$$ với mọi $$x \in \mathbb{R}^+$$, trong đó $$a \ge 0$$. Ngược lại, kiểm tra trực tiếp cho thấy các hàm dạng này thỏa mãn đẳng thức ban đầu.

**Lời giải thứ hai.** Như trong lời giải thứ nhất, ta có $$f$$ là hàm giảm, đặc biệt khả vi hầu khắp nơi. Viết đẳng thức ban đầu dưới dạng

$$
\frac{f(x + y) - f(x)}{y} = f^2(x) \frac{f(yf(x)) - 1}{yf(x)}.
$$

Suy ra rằng nếu $$f$$ khả vi tại điểm $$x \in \mathbb{R}^+$$, thì tồn tại giới hạn

$$
\lim_{z \to 0^+} \frac{f(z) - 1}{z} =: -a.
$$

Do đó $$f'(x) = -a f^2(x)$$ với mọi $$x \in \mathbb{R}^+$$, tức là $$\left(\frac{1}{f(x)}\right)' = a$$, nghĩa là $$f(x) = \frac{1}{ax + b}$$. Thay vào hệ thức ban đầu, ta tìm được $$b = 1$$ và $$a \ge 0$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Trước hết ta chứng minh rằng với mọi đa thức $$q$$ và mọi ma trận $$A, B$$ cỡ $$m \times m$$, đa thức đặc trưng của $$q(e^{AB})$$ và $$q(e^{BA})$$ là như nhau. Dễ dàng kiểm tra rằng với mọi ma trận $$X$$, $$q(e^X) = \sum_{n=0}^{\infty} c_n X^n$$ với các số thực $$c_n$$ nào đó phụ thuộc vào $$q$$. Đặt

$$
C = \sum_{n=1}^{\infty} c_n \cdot (BA)^{n-1} B = \sum_{n=1}^{\infty} c_n \cdot B (AB)^{n-1}.
$$

Khi đó $$q(e^{AB}) = c_0 I + AC$$ và $$q(e^{BA}) = c_0 I + CA$$. Đã biết rằng đa thức đặc trưng của $$AC$$ và $$CA$$ bằng nhau; gọi đa thức này là $$f(x)$$. Khi đó đa thức đặc trưng của hai ma trận $$q(e^{AB})$$ và $$q(e^{BA})$$ đều là $$f(x - c_0)$$.

Bây giờ giả sử ma trận $$p(e^{AB})$$ lũy linh, tức là $$(p(e^{AB}))^k = 0$$ với một số nguyên dương $$k$$ nào đó. Chọn $$q = p^k$$. Đa thức đặc trưng của ma trận $$q(e^{AB}) = 0$$ là $$x^m$$, nên điều tương tự cũng đúng với ma trận $$q(e^{BA})$$. Theo định lý Cayley–Hamilton, điều này suy ra $$(q(e^{BA}))^m = (p(e^{BA}))^{km} = 0$$. Vậy ma trận $$p(e^{BA})$$ cũng lũy linh.
</details>

<p class="mp-credit">Nguồn: IMC 2000, London, Day 2, July 26–31, 2000, Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
