---
layout: page
title: "IMC 2003, ngày thi thứ nhất (Cluj-Napoca, tháng 7/2003)"
lang: vi
permalink: /de-thi/imc/imc-2003-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2003, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, tháng 7/2003 (Cluj-Napoca) &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** (a) Cho $$a_1, a_2, \ldots$$ là một dãy số thực sao cho $$a_1 = 1$$ và $$a_{n+1} > \frac{3}{2} a_n$$ với mọi $$n$$. Chứng minh rằng dãy

$$
\frac{a_n}{\left(\frac{3}{2}\right)^{n-1}}
$$

có giới hạn hữu hạn hoặc tiến ra vô cùng. *(10 điểm)*

(b) Chứng minh rằng với mọi $$\alpha > 1$$, tồn tại một dãy $$a_1, a_2, \ldots$$ có cùng các tính chất đó sao cho

$$
\lim_{n \to \infty} \frac{a_n}{\left(\frac{3}{2}\right)^{n-1}} = \alpha.
$$

*(10 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$a_1, a_2, \ldots, a_{51}$$ là các phần tử khác không của một trường. Ta đồng thời thay mỗi phần tử bằng tổng của 50 phần tử còn lại. Bằng cách này ta thu được dãy $$b_1, \ldots, b_{51}$$. Nếu dãy mới này là một hoán vị của dãy ban đầu thì đặc số của trường có thể là bao nhiêu? (Đặc số của một trường là $$p$$ nếu $$p$$ là số nguyên dương nhỏ nhất sao cho $$\underbrace{x + x + \cdots + x}_{p} = 0$$ với mọi phần tử $$x$$ của trường. Nếu không tồn tại số $$p$$ như vậy, đặc số bằng $$0$$.) *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$A$$ là một ma trận thực cỡ $$n \times n$$ sao cho $$3A^3 = A^2 + A + I$$ ($$I$$ là ma trận đơn vị). Chứng minh rằng dãy $$A^k$$ hội tụ về một ma trận lũy đẳng. (Một ma trận $$B$$ được gọi là lũy đẳng nếu $$B^2 = B$$.) *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Xác định tập hợp tất cả các cặp số nguyên dương $$(a, b)$$ sao cho tập hợp các số nguyên dương có thể phân hoạch thành hai tập $$A$$ và $$B$$ thỏa mãn $$a \cdot A = b \cdot B$$. *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$g : [0, 1] \to \mathbb{R}$$ là một hàm số liên tục và $$f_n : [0, 1] \to \mathbb{R}$$ là dãy hàm được xác định bởi $$f_0(x) = g(x)$$ và

$$
f_{n+1}(x) = \frac{1}{x} \int_0^x f_n(t)\,dt \qquad (x \in (0, 1],\; n = 0, 1, 2, \ldots).
$$

Tìm $$\lim_{n \to \infty} f_n(x)$$ với mọi $$x \in (0, 1]$$. *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$f(z) = a_n z^n + a_{n-1} z^{n-1} + \cdots + a_1 z + a_0$$ là một đa thức với hệ số thực. Chứng minh rằng nếu mọi nghiệm của $$f$$ đều nằm trong nửa mặt phẳng trái $$\{z \in \mathbb{C} : \operatorname{Re} z < 0\}$$ thì

$$
a_k a_{k+3} < a_{k+1} a_{k+2}
$$

đúng với mọi $$k = 0, 1, \ldots, n - 3$$. *(20 điểm)*
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** (a) Đặt $$b_n = \dfrac{a_n}{\left(\frac{3}{2}\right)^{n-1}}$$. Khi đó điều kiện $$a_{n+1} > \frac{3}{2} a_n$$ tương đương với $$b_{n+1} > b_n$$, do đó dãy $$(b_n)$$ tăng ngặt. Mọi dãy tăng đều có giới hạn hữu hạn hoặc tiến ra vô cùng.

(b) Với mọi $$\alpha > 1$$, tồn tại một dãy $$1 = b_1 < b_2 < \cdots$$ hội tụ về $$\alpha$$. Chọn $$a_n = \left(\frac{3}{2}\right)^{n-1} b_n$$, ta thu được dãy $$(a_n)$$ thỏa mãn yêu cầu.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Đặt $$S = a_1 + a_2 + \cdots + a_{51}$$. Khi đó $$b_1 + b_2 + \cdots + b_{51} = 50S$$. Vì $$b_1, b_2, \ldots, b_{51}$$ là một hoán vị của $$a_1, a_2, \ldots, a_{51}$$, ta có $$50S = S$$, suy ra $$49S = 0$$. Giả sử đặc số của trường khác $$7$$. Khi đó $$49S = 0$$ kéo theo $$S = 0$$. Do đó $$b_i = -a_i$$ với mọi $$i = 1, 2, \ldots, 51$$. Mặt khác, $$b_i = a_{\phi(i)}$$ với một hoán vị $$\phi \in S_{51}$$. Vì vậy, nếu đặc số khác $$2$$, dãy $$a_1, a_2, \ldots, a_{51}$$ có thể được phân hoạch thành các cặp $$\{a_i, a_{\phi(i)}\}$$ gồm hai phần tử đối nhau. Điều này là không thể vì $$51$$ là số lẻ. Suy ra đặc số của trường phải là $$7$$ hoặc $$2$$.

Cả hai giá trị $$2$$ và $$7$$ đều có thể xảy ra. Với đặc số $$7$$, ta có thể chọn $$a_1 = \cdots = a_{51} = 1$$. Với đặc số $$2$$, ta có thể chọn các phần tử khác không bất kỳ sao cho $$S = 0$$, vì khi đó $$b_i = -a_i = a_i$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Đa thức tối tiểu của $$A$$ là ước của $$3x^3 - x^2 - x - 1$$. Đa thức này có ba nghiệm phân biệt, suy ra $$A$$ chéo hóa được: $$A = C^{-1} D C$$ với $$D$$ là ma trận đường chéo. Các giá trị riêng của $$A$$ và $$D$$ đều là nghiệm của $$3x^3 - x^2 - x - 1$$. Một trong ba nghiệm là $$1$$, hai nghiệm còn lại có môđun nhỏ hơn $$1$$. Do đó các phần tử trên đường chéo của $$D^k$$, chính là lũy thừa bậc $$k$$ của các giá trị riêng, tiến về $$0$$ hoặc $$1$$, và giới hạn $$M = \lim_{k \to \infty} D^k$$ là ma trận lũy đẳng. Suy ra $$\lim_{k \to \infty} A^k = C^{-1} M C$$ cũng là ma trận lũy đẳng.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Rõ ràng $$a \neq b$$ vì $$A$$ và $$B$$ rời nhau.

Giả sử $$\{a, b\}$$ là một nghiệm và xét các tập $$A, B$$ thỏa mãn $$a \cdot A = b \cdot B$$. Gọi $$d = (a, b)$$ là ước chung lớn nhất của $$a$$ và $$b$$, ta viết $$a = d \cdot a_1$$, $$b = d \cdot b_1$$ với $$(a_1, b_1) = 1$$ và $$a_1 \cdot A = b_1 \cdot B$$. Vậy $$\{a_1, b_1\}$$ cũng là nghiệm, nên chỉ cần tìm các nghiệm $$\{a, b\}$$ thỏa mãn $$(a, b) = 1$$.

Nếu $$1 \in A$$ thì $$a \in a \cdot A = b \cdot B$$, suy ra $$b$$ là ước của $$a$$. Tương tự, nếu $$1 \in B$$ thì $$a$$ là ước của $$b$$. Do đó, trong mọi nghiệm, một trong hai số $$a, b$$ phải là ước của số kia.

Bây giờ ta chứng minh rằng với mọi $$n \ge 2$$, cặp $$(1, n)$$ là một nghiệm (và do đó khi nhân với $$d$$, mọi cặp $$(a, b)$$ với $$a \neq b$$ mà số này là ước của số kia đều là nghiệm). Với mỗi số nguyên dương $$k$$, gọi $$f(k)$$ là số nguyên không âm lớn nhất sao cho $$n^{f(k)} \mid k$$. Đặt $$A = \{k : f(k) \text{ lẻ}\}$$ và $$B = \{k : f(k) \text{ chẵn}\}$$. Đây là một phân hoạch của tập số nguyên dương thỏa mãn $$A = n \cdot B$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Ta sẽ chứng minh bằng hai cách rằng $$\lim_{n \to \infty} f_n(x) = g(0)$$ với mọi $$x \in (0, 1]$$. (Cách thứ hai dài hơn nhưng cho công thức tính trực tiếp $$f_n$$ theo $$g$$.)

**Cách 1.** Trước hết ta chứng minh khẳng định cho hàm $$g$$ không giảm. Khi đó, bằng quy nạp, dễ thấy:

1. mỗi hàm $$f_n$$ cũng không giảm, và
2. $$g(x) = f_0(x) \ge f_1(x) \ge f_2(x) \ge \cdots \ge g(0)$$ với $$x \in (0, 1]$$.

Từ (2) suy ra tồn tại giới hạn

$$
h(x) = \lim_{n \to \infty} f_n(x) \qquad (x \in (0, 1]).
$$

Rõ ràng $$h$$ không giảm và $$g(0) \le h(x) \le f_n(x)$$ với mọi $$x \in (0, 1]$$, $$n = 0, 1, 2, \ldots$$. Vì vậy để chứng minh $$h(x) = g(0)$$ với mọi $$x \in (0, 1]$$, chỉ cần chứng minh $$h(1)$$ không thể lớn hơn $$g(0)$$.

Giả sử $$h(1) > g(0)$$. Khi đó tồn tại $$0 < \delta < 1$$ sao cho $$h(1) > g(\delta)$$. Sử dụng định nghĩa, (2) và (1) ta được

$$
f_{n+1}(1) = \int_0^1 f_n(t)\,dt \le \int_0^\delta g(t)\,dt + \int_\delta^1 f_n(t)\,dt \le \delta g(\delta) + (1 - \delta) f_n(1).
$$

Suy ra

$$
f_n(1) - f_{n+1}(1) \ge \delta\bigl(f_n(1) - g(\delta)\bigr) \ge \delta\bigl(h(1) - g(\delta)\bigr) > 0,
$$

nên $$f_n(1) \to -\infty$$, mâu thuẫn.

Tương tự, ta cũng chứng minh được khẳng định cho các hàm liên tục không tăng.

Bây giờ giả sử $$g$$ là một hàm liên tục tùy ý trên $$[0, 1]$$. Đặt

$$
M(x) = \sup_{t \in [0, x]} g(t), \qquad m(x) = \inf_{t \in [0, x]} g(t) \qquad (x \in [0, 1]).
$$

Khi đó trên $$[0, 1]$$, hàm $$m$$ không tăng, $$M$$ không giảm, cả hai đều liên tục, $$m(x) \le g(x) \le M(x)$$ và $$M(0) = m(0) = g(0)$$. Định nghĩa các dãy hàm $$M_n(x)$$ và $$m_n(x)$$ tương tự $$f_n$$ nhưng bắt đầu từ $$M_0 = M$$ và $$m_0 = m$$.

Bằng quy nạp dễ thấy $$m_n(x) \le f_n(x) \le M_n(x)$$. Theo phần đầu, $$\lim_n m_n(x) = m(0) = g(0) = M(0) = \lim_n M_n(x)$$ với mọi $$x \in (0, 1]$$. Do đó $$\lim_n f_n(x) = g(0)$$.

**Cách 2.** Để ký hiệu rõ ràng hơn, ta ký hiệu biến của $$f_j$$ là $$x_j$$. Theo định nghĩa (và định lý Fubini), ta có

$$
\begin{aligned}
f_{n+1}(x_{n+1}) &= \frac{1}{x_{n+1}} \int_0^{x_{n+1}} \frac{1}{x_n} \int_0^{x_n} \frac{1}{x_{n-1}} \int_0^{x_{n-1}} \cdots \int_0^{x_2} \frac{1}{x_1} \int_0^{x_1} g(x_0)\,dx_0\,dx_1\cdots dx_n \\
&= \frac{1}{x_{n+1}} \iint_{0 \le x_0 \le x_1 \le \cdots \le x_n \le x_{n+1}} g(x_0)\,\frac{dx_0\,dx_1\cdots dx_n}{x_1\cdots x_n} \\
&= \frac{1}{x_{n+1}} \int_0^{x_{n+1}} g(x_0) \left( \iint_{x_0 \le x_1 \le \cdots \le x_n \le x_{n+1}} \frac{dx_1\cdots dx_n}{x_1\cdots x_n} \right) dx_0.
\end{aligned}
$$

Do đó với ký hiệu

$$
h_n(a, b) = \iint_{a \le x_1 \le \cdots \le x_n \le b} \frac{dx_1\cdots dx_n}{x_1\cdots x_n}
$$

và đặt $$x = x_{n+1}$$, $$t = x_0$$, ta có

$$
f_{n+1}(x) = \frac{1}{x} \int_0^x g(t)\, h_n(t, x)\,dt.
$$

Vì $$h_n(a, b)$$ không đổi dưới mọi hoán vị của $$x_1, \ldots, x_n$$ và tích phân trên các siêu phẳng $$(x_i = x_j)$$ bằng $$0$$, ta thu được

$$
\begin{aligned}
n!\, h_n(a, b) &= \iint_{a \le x_1, \ldots, x_n \le b} \frac{dx_1\cdots dx_n}{x_1\cdots x_n} = \int_a^b \cdots \int_a^b \frac{dx_1\cdots dx_n}{x_1\cdots x_n} \\
&= \left( \int_a^b \frac{dx}{x} \right)^n = \bigl(\log(b/a)\bigr)^n.
\end{aligned}
$$

Suy ra

$$
f_{n+1}(x) = \frac{1}{x} \int_0^x g(t)\, \frac{(\log(x/t))^n}{n!}\,dt.
$$

Chú ý rằng nếu $$g$$ là hàm hằng thì theo định nghĩa $$f_n = g$$. Điều này một mặt suy ra

$$
\frac{1}{x} \int_0^x \frac{(\log(x/t))^n}{n!}\,dt = 1,
$$

mặt khác, bằng cách thay $$g$$ bởi $$g - g(0)$$, ta có thể giả sử $$g(0) = 0$$.

Cố định $$x \in (0, 1]$$ và $$\varepsilon > 0$$. Do tính liên tục, tồn tại $$0 < \delta < x$$ và $$M$$ sao cho $$\lvert g(t) \rvert < \varepsilon$$ trên $$[0, \delta]$$ và $$\lvert g(t) \rvert \le M$$ trên $$[0, 1]$$. Vì

$$
\lim_{n \to \infty} \frac{(\log(x/\delta))^n}{n!} = 0,
$$

tồn tại $$n_0$$ sao cho $$(\log(x/\delta))^n / n! < \varepsilon$$ với mọi $$n \ge n_0$$. Khi đó, với mọi $$n \ge n_0$$,

$$
\begin{aligned}
\lvert f_{n+1}(x) \rvert &\le \frac{1}{x} \int_0^x \lvert g(t) \rvert \frac{(\log(x/t))^n}{n!}\,dt \\
&\le \frac{1}{x} \int_0^\delta \varepsilon\,\frac{(\log(x/t))^n}{n!}\,dt + \frac{1}{x} \int_\delta^x \lvert g(t) \rvert \frac{(\log(x/\delta))^n}{n!}\,dt \\
&\le \frac{1}{x} \int_0^x \varepsilon\,\frac{(\log(x/t))^n}{n!}\,dt + \frac{1}{x} \int_\delta^x M\varepsilon\,dt \\
&\le \varepsilon + M\varepsilon.
\end{aligned}
$$

Do đó $$\lim_n f_n(x) = 0 = g(0)$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Đa thức $$f$$ là tích của các nhân tử bậc nhất và bậc hai,

$$
f(z) = \prod_i (k_i z + l_i) \cdot \prod_j (p_j z^2 + q_j z + r_j),
$$

với $$k_i, l_i, p_j, q_j, r_j \in \mathbb{R}$$. Vì mọi nghiệm đều nằm trong nửa mặt phẳng trái, với mỗi $$i$$, $$k_i$$ và $$l_i$$ cùng dấu, và với mỗi $$j$$, $$p_j, q_j, r_j$$ cũng cùng dấu. Do đó, nhân $$f$$ với $$-1$$ nếu cần, các nghiệm của $$f$$ không đổi và mọi hệ số của $$f$$ đều dương.

Để tiện trình bày, ta mở rộng dãy hệ số bằng cách đặt $$a_{n+1} = a_{n+2} = \cdots = 0$$ và $$a_{-1} = a_{-2} = \cdots = 0$$, rồi chứng minh cùng bất đẳng thức cho $$-1 \le k \le n - 2$$ bằng quy nạp.

Với $$n \le 2$$, điều này hiển nhiên: $$a_{k+1}$$ và $$a_{k+2}$$ dương còn ít nhất một trong hai số $$a_k, a_{k+3}$$ bằng $$0$$; do đó $$a_{k+1} a_{k+2} > a_k a_{k+3} = 0$$.

Giả sử $$n \ge 3$$ và khẳng định đúng với mọi giá trị nhỏ hơn của $$n$$. Lấy một ước của $$f(z)$$ có dạng $$z^2 + pz + q$$ với $$p, q > 0$$ (có thể tạo từ một cặp nghiệm phức liên hợp hoặc hai nghiệm thực). Khi đó ta viết được

$$
f(z) = (z^2 + pz + q)(b_{n-2} z^{n-2} + \cdots + b_1 z + b_0) = (z^2 + pz + q) g(z). \tag{1}
$$

Các nghiệm của đa thức $$g(z)$$ cũng nằm trong nửa mặt phẳng trái, nên theo giả thiết quy nạp ta có $$b_k b_{k+3} < b_{k+1} b_{k+2}$$ với mọi $$-1 \le k \le n - 4$$. Đặt thêm $$b_{n-1} = b_n = \cdots = 0$$ và $$b_{-1} = b_{-2} = \cdots = 0$$, ta có $$b_k b_{k+3} \le b_{k+1} b_{k+2}$$ với mọi số nguyên $$k$$. *(Ghi chú: bản PDF gốc in nhầm chiều bất đẳng thức của $$b$$ ở đoạn này; chiều đúng được dùng ngay bên dưới là $$b_{k+1} b_{k+2} \ge b_k b_{k+3}$$.)*

Bây giờ ta chứng minh $$a_{k+1} a_{k+2} > a_k a_{k+3}$$. Nếu $$k = -1$$ hoặc $$k = n - 2$$ thì hiển nhiên đúng vì $$a_{k+1} a_{k+2} > 0$$ và $$a_k a_{k+3} = 0$$. Giả sử $$0 \le k \le n - 3$$. Tính toán trực tiếp ta có

$$
\begin{aligned}
a_{k+1} a_{k+2} - a_k a_{k+3}
&= (q b_{k+1} + p b_k + b_{k-1})(q b_{k+2} + p b_{k+1} + b_k) \\
&\quad - (q b_k + p b_{k-1} + b_{k-2})(q b_{k+3} + p b_{k+2} + b_{k+1}) \\
&= (b_{k-1} b_k - b_{k-2} b_{k+1}) + p(b_k^2 - b_{k-2} b_{k+2}) + q(b_{k-1} b_{k+2} - b_{k-2} b_{k+3}) \\
&\quad + p^2(b_k b_{k+1} - b_{k-1} b_{k+2}) + q^2(b_{k+1} b_{k+2} - b_k b_{k+3}) + pq(b_{k+1}^2 - b_{k-1} b_{k+3}).
\end{aligned}
$$

Ta chứng minh cả sáu hạng tử đều không âm và có ít nhất một hạng tử dương. Hạng tử $$p^2(b_k b_{k+1} - b_{k-1} b_{k+2})$$ dương vì $$0 \le k \le n - 3$$. Hai hạng tử $$b_{k-1} b_k - b_{k-2} b_{k+1}$$ và $$q^2(b_{k+1} b_{k+2} - b_k b_{k+3})$$ không âm theo giả thiết quy nạp.

Để xét dấu $$p(b_k^2 - b_{k-2} b_{k+2})$$, xét

$$
b_{k-1}(b_k^2 - b_{k-2} b_{k+2}) = b_{k-2}(b_k b_{k+1} - b_{k-1} b_{k+2}) + b_k(b_{k-1} b_k - b_{k-2} b_{k+1}) \ge 0.
$$

Nếu $$b_{k-1} > 0$$ ta chia hai vế cho $$b_{k-1}$$ được $$b_k^2 - b_{k-2} b_{k+2} \ge 0$$. Nếu $$b_{k-1} = 0$$ thì $$b_{k-2} = 0$$ hoặc $$b_{k+2} = 0$$, nên $$b_k^2 - b_{k-2} b_{k+2} = b_k^2 \ge 0$$. Vậy $$p(b_k^2 - b_{k-2} b_{k+2}) \ge 0$$ với mọi $$k$$. Tương tự, $$pq(b_{k+1}^2 - b_{k-1} b_{k+3}) \ge 0$$.

Dấu của $$q(b_{k-1} b_{k+2} - b_{k-2} b_{k+3})$$ được kiểm tra tương tự:

$$
b_{k+1}(b_{k-1} b_{k+2} - b_{k-2} b_{k+3}) = b_{k-1}(b_{k+1} b_{k+2} - b_k b_{k+3}) + b_{k+3}(b_{k-1} b_k - b_{k-2} b_{k+1}) \ge 0.
$$

Nếu $$b_{k+1} > 0$$ ta chia hai vế cho $$b_{k+1}$$. Ngược lại thì $$b_{k-2} = 0$$ hoặc $$b_{k+3} = 0$$. Trong mọi trường hợp, $$b_{k-1} b_{k+2} - b_{k-2} b_{k+3} \ge 0$$.

Vậy dấu của tất cả các hạng tử đã được kiểm tra và phép chứng minh hoàn tất.
</details>

<p class="mp-credit">Nguồn: 10th IMC 2003, Cluj-Napoca, tháng 7/2003, Day 1, Problems và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
