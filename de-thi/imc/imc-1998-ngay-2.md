---
layout: page
title: "IMC 1998, ngày thi thứ hai (Blagoevgrad, 29/7–3/8/1998)"
lang: vi
permalink: /de-thi/imc/imc-1998-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1998, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, Blagoevgrad, 29/7–3/8/1998 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** *(20 điểm)* Cho $$V$$ là một không gian vectơ thực, và $$f, f_1, f_2, \ldots, f_k$$ là các ánh xạ tuyến tính từ $$V$$ vào $$\mathbb{R}$$. Giả sử $$f(x) = 0$$ mỗi khi $$f_1(x) = f_2(x) = \cdots = f_k(x) = 0$$. Chứng minh rằng $$f$$ là một tổ hợp tuyến tính của $$f_1, f_2, \ldots, f_k$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** *(20 điểm)* Cho

$$
\mathcal{P} = \left\{f : f(x) = \sum_{k=0}^{3} a_k x^k,\; a_k \in \mathbb{R},\; \vert f(\pm 1)\vert \le 1,\; \left\vert f\left(\pm\frac{1}{2}\right)\right\vert \le 1\right\}.
$$

Hãy tính

$$
\sup_{f \in \mathcal{P}} \max_{-1 \le x \le 1} \vert f''(x)\vert
$$

và tìm tất cả các đa thức $$f \in \mathcal{P}$$ đạt cận trên đúng nói trên.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** *(20 điểm)* Cho $$0 < c < 1$$ và

$$
f(x) = \begin{cases} \dfrac{x}{c} & \text{với } x \in [0, c], \\[6pt] \dfrac{1 - x}{1 - c} & \text{với } x \in [c, 1]. \end{cases}
$$

Ta nói $$p$$ là một điểm $$n$$-tuần hoàn nếu

$$
\underbrace{f(f(\ldots f}_{n}(p))) = p
$$

và $$n$$ là số nguyên dương nhỏ nhất có tính chất này. Chứng minh rằng với mọi $$n \ge 1$$, tập các điểm $$n$$-tuần hoàn là khác rỗng và hữu hạn.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** *(20 điểm)* Cho $$A_n = \{1, 2, \ldots, n\}$$, với $$n \ge 3$$. Gọi $$\mathcal{F}$$ là họ tất cả các hàm không hằng $$f : A_n \to A_n$$ thỏa mãn hai điều kiện sau:

(1) $$f(k) \le f(k + 1)$$ với $$k = 1, 2, \ldots, n - 1$$;

(2) $$f(k) = f(f(k + 1))$$ với $$k = 1, 2, \ldots, n - 1$$.

Tìm số lượng hàm trong $$\mathcal{F}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** *(20 điểm)* Giả sử $$\mathcal{S}$$ là một họ các mặt cầu (tức là biên của các hình cầu bán kính dương) trong $$\mathbb{R}^n$$ ($$n \ge 2$$) sao cho giao của hai mặt cầu bất kỳ chứa nhiều nhất một điểm. Chứng minh rằng tập $$M$$ các điểm thuộc ít nhất hai mặt cầu khác nhau của $$\mathcal{S}$$ là đếm được.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** *(20 điểm)* Cho $$f : (0, 1) \to [0, \infty)$$ là hàm bằng $$0$$ khắp nơi trừ tại các điểm phân biệt $$a_1, a_2, \ldots$$. Đặt $$b_n = f(a_n)$$.

(a) Chứng minh rằng nếu $$\sum_{n=1}^{\infty} b_n < \infty$$, thì $$f$$ khả vi tại ít nhất một điểm $$x \in (0, 1)$$.

(b) Chứng minh rằng với mọi dãy số thực không âm $$(b_n)_{n=1}^{\infty}$$ thỏa $$\sum_{n=1}^{\infty} b_n = \infty$$, tồn tại một dãy $$(a_n)_{n=1}^{\infty}$$ sao cho hàm $$f$$ định nghĩa như trên không khả vi tại bất kỳ điểm nào.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Ta dùng quy nạp theo $$k$$. Bằng cách rút gọn về một tập con, ta có thể giả sử $$f_1, \ldots, f_k$$ độc lập tuyến tính.

Vì $$f_k$$ độc lập tuyến tính với $$f_1, \ldots, f_{k-1}$$, theo giả thiết quy nạp tồn tại vectơ $$a_k \in V$$ sao cho $$f_1(a_k) = \cdots = f_{k-1}(a_k) = 0$$ và $$f_k(a_k) \ne 0$$. Chuẩn hóa để có $$f_k(a_k) = 1$$. Định nghĩa tương tự các vectơ $$a_1, \ldots, a_{k-1}$$ sao cho

$$
f_i(a_j) = \begin{cases} 1 & \text{nếu } i = j, \\ 0 & \text{nếu } i \ne j. \end{cases}
$$

Với mọi $$x \in V$$ và mọi $$1 \le i \le k$$, ta có

$$
f_i\bigl(x - f_1(x)a_1 - f_2(x)a_2 - \cdots - f_k(x)a_k\bigr) = f_i(x) - \sum_{j=1}^{k} f_j(x) f_i(a_j) = f_i(x) - f_i(x) f_i(a_i) = 0,
$$

nên $$f\bigl(x - f_1(x)a_1 - \cdots - f_k(x)a_k\bigr) = 0$$. Theo tính tuyến tính của $$f$$, suy ra

$$
f(x) = f_1(x) f(a_1) + \cdots + f_k(x) f(a_k),
$$

biểu diễn $$f$$ thành một tổ hợp tuyến tính của $$f_1, \ldots, f_k$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Ký hiệu $$x_0 = -1$$, $$x_1 = -\frac{1}{2}$$, $$x_2 = \frac{1}{2}$$, $$x_3 = 1$$, và xét các đa thức nội suy Lagrange:

$$
w(x) = \prod_{i=0}^{3} (x - x_i), \qquad w_k(x) = \frac{w(x)}{x - x_k}\;(k = 0, \ldots, 3), \qquad l_k(x) = \frac{w_k(x)}{w_k(x_k)}.
$$

Khi đó với mọi $$f \in \mathcal{P}$$,

$$
f''(x) = \sum_{k=0}^{3} l_k''(x) f(x_k), \qquad \vert f''(x)\vert \le \sum_{k=0}^{3} \vert l_k''(x)\vert.
$$

Vì $$f''$$ là hàm bậc nhất nên $$\max_{-1 \le x \le 1} \vert f''(x)\vert$$ đạt được tại $$x = -1$$ hoặc $$x = 1$$. Không mất tính tổng quát, giả sử đạt tại $$x = 1$$. Khi đó

$$
\sup_{f \in \mathcal{P}} \max_{-1 \le x \le 1} \vert f''(x)\vert = \sum_{k=0}^{3} \vert l_k''(1)\vert.
$$

Để dấu bằng xảy ra với đa thức cực trị $$f_*$$, ta cần $$f_*(x_k) = \operatorname{sign} l_k''(1)$$ với $$k = 0, 1, 2, 3$$. Dễ kiểm tra rằng $$\{l_k''(1)\}_{k=0}^{3}$$ đan dấu, nên $$f_*(x_k) = (-1)^{k-1}$$ ($$k = 0, \ldots, 3$$). Do đó $$f_*(x) = T_3(x) = 4x^3 - 3x$$ (đa thức Chebyshev loại một), và $$f_*''(1) = 24$$. Đa thức cực trị còn lại (ứng với $$x = -1$$) là $$-T_3(x)$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Đặt $$f_n(x) = \underbrace{f(f(\ldots f}_{n}(x)))$$. Dễ thấy $$f_n$$ là hàm đơn điệu từng khúc gồm $$2^n$$ đoạn thẳng; mỗi đoạn có một đầu mút nằm trên $$\{(x, y) : 0 \le x \le 1,\, y = 0\}$$ và đầu mút còn lại nằm trên $$\{(x, y) : 0 \le x \le 1,\, y = 1\}$$. Do đó đồ thị của hàm đồng nhất $$y = x$$ cắt mỗi đoạn thẳng đúng một lần, nên số điểm thỏa $$f_n(x) = x$$ bằng đúng $$2^n$$.

Vì mọi điểm $$n$$-tuần hoàn đều thỏa $$f_n(x) = x$$, số điểm $$n$$-tuần hoàn là hữu hạn.

Một điểm $$x$$ là $$n$$-tuần hoàn khi $$f_n(x) = x$$ và $$f_k(x) \ne x$$ với mọi $$k = 1, \ldots, n - 1$$. Như trên, mỗi phương trình $$f_k(x) = x$$ có đúng $$2^k$$ nghiệm, nên có nhiều nhất $$2^1 + 2^2 + \cdots + 2^{n-1} = 2^n - 2$$ điểm thỏa $$f_k(x) = x$$ với một $$k \in \{1, \ldots, n - 1\}$$ nào đó. Do đó ít nhất $$2$$ trong số $$2^n$$ nghiệm của $$f_n(x) = x$$ là các điểm $$n$$-tuần hoàn.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Rõ ràng ánh xạ đồng nhất $$\mathrm{id} : A_n \to A_n$$ không thỏa điều kiện (2). Vì $$\mathrm{id}$$ là đơn ánh tăng duy nhất trên $$A_n$$, $$\mathcal{F}$$ không chứa đơn ánh nào.

Lấy $$f \in \mathcal{F}$$ bất kỳ và giả sử $$\#(f^{-1}(\{k\})) \ge 2$$. Do $$f$$ không giảm, tồn tại $$i \in A_n$$ sao cho $$f(i) = f(i + 1) = k$$. Theo (2), $$f(k) = f(f(i + 1)) = f(i) = k$$. Nếu $$\{i < k : f(i) < k\} \ne \varnothing$$, lấy $$j = \max\{i < k : f(i) < k\}$$ thì $$f(j) < f(j + 1) = k = f(f(j + 1))$$, mâu thuẫn. Vậy $$f(i) = k$$ với mọi $$i \le k$$.

Nếu $$\#(f^{-1}(\{l\})) \ge 2$$ với một $$l \ge k$$ nào đó, lập luận tương tự cho $$f(i) = l = k$$ với mọi $$i \le k$$. Do đó $$\#(f^{-1}(\{i\})) \in \{0, 1\}$$ với mọi $$i > k$$, kéo theo $$f(i) \le i$$ với mọi $$i > k$$. Nếu $$f(l) = l$$, đặt $$j = \max\{i < l : f(i) < l\}$$ thì $$f(j) < f(j + 1) = l = f(f(j + 1))$$, mâu thuẫn. Vì vậy $$f(i) \le i - 1$$ với mọi $$i > k$$.

Đặt $$m = \max\{i : f(i) = k\}$$. Vì $$f$$ không hằng nên $$m \le n - 1$$. Do $$k = f(m) = f(f(m + 1))$$, ta có $$f(m + 1) \in [k + 1, m]$$. Nếu $$f(l) > l - 1$$ với một $$l > m + 1$$ nào đó thì $$l - 1$$ và $$l$$ đều thuộc $$f^{-1}(\{f(l)\})$$, mâu thuẫn trên. Suy ra $$f(i) = i - 1$$ với mọi $$i > m + 1$$.

Như vậy mỗi hàm $$f \in \mathcal{F}$$ được xác định duy nhất bởi bộ ba số tự nhiên $$(k, l, m)$$ thỏa mãn $$1 \le k < l = f(m + 1) \le m \le n - 1$$:

$$
f(i) = \begin{cases} k & \text{nếu } i \le m, \\ l & \text{nếu } i = m + 1, \\ i - 1 & \text{nếu } i > m + 1. \end{cases}
$$

Do đó

$$
\#(\mathcal{F}) = \binom{n}{3}.
$$
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Với mỗi $$x \in M$$, chọn hai mặt cầu $$S, T \in \mathcal{S}$$ sao cho $$S \ne T$$ và $$x \in S \cap T$$. Ký hiệu $$U, V, W$$ là ba thành phần liên thông của $$\mathbb{R}^n \setminus (S \cup T)$$ sao cho $$\partial U = S$$, $$\partial V = T$$ và $$x$$ là điểm duy nhất của $$\overline{U} \cap \overline{V}$$. Chọn ba điểm tọa độ hữu tỉ $$u \in U$$, $$v \in V$$ và $$w \in W$$. Ta khẳng định $$x$$ được xác định duy nhất bởi bộ ba $$\langle u, v, w \rangle$$; vì tập tất cả các bộ ba như vậy là đếm được nên $$M$$ đếm được.

Để chứng minh khẳng định, giả sử từ một điểm $$x' \in M$$ ta thu được cùng bộ ba $$\langle u, v, w \rangle$$ thông qua hai mặt cầu $$S', T' \in \mathcal{S}$$ và các thành phần liên thông $$U', V', W'$$ của $$\mathbb{R}^n \setminus (S' \cup T')$$. Vì $$S \cap S'$$ có tối đa một điểm và $$U \cap U' \ne \varnothing$$, ta phải có $$U \subset U'$$ hoặc $$U' \subset U$$; tương tự cho cặp $$V, V'$$ và $$W, W'$$.

Bằng cách hoán đổi vai trò của $$x, x'$$ và/hoặc $$U, V$$ nếu cần, chỉ có hai trường hợp:

- (a) $$U \supset U'$$ và $$V \supset V'$$: ta nhớ lại $$\overline{U} \cap \overline{V} = \{x\}$$ và $$x' \in \overline{U'} \cap \overline{V'} \subset \overline{U} \cap \overline{V}$$, suy ra $$x = x'$$.
- (b) $$U \subset U'$$, $$V \supset V'$$ và $$W \subset W'$$: từ $$W \subset W'$$ suy ra $$U' \subset \overline{U \cup V}$$; vì $$U'$$ mở và liên thông, còn $$\overline{U} \cap \overline{V}$$ chỉ gồm một điểm, ta suy ra $$U' = U$$ và quay về trường hợp (a).
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** (a) Trước hết ta xây dựng một dãy số dương $$(c_n)$$ sao cho $$c_n \to \infty$$ và $$\sum_{n=1}^{\infty} c_n b_n < \frac{1}{2}$$. Đặt $$B = \sum_{n=1}^{\infty} b_n$$ (giả sử $$B > 0$$, vì nếu $$B = 0$$ thì $$f \equiv 0$$ hiển nhiên khả vi). Với mỗi $$k = 0, 1, \ldots$$, gọi $$N_k$$ là số nguyên dương đầu tiên sao cho

$$
\sum_{n=N_k}^{\infty} b_n \le \frac{B}{4^k}.
$$

Đặt $$c_n = \frac{2^k}{5B}$$ với mỗi $$N_k \le n < N_{k+1}$$. Khi đó $$c_n \to \infty$$ và

$$
\sum_{n=1}^{\infty} c_n b_n = \sum_{k=0}^{\infty} \sum_{N_k \le n < N_{k+1}} c_n b_n \le \sum_{k=0}^{\infty} \frac{2^k}{5B} \sum_{n=N_k}^{\infty} b_n \le \sum_{k=0}^{\infty} \frac{2^k}{5B} \cdot \frac{B}{4^k} = \frac{2}{5}.
$$

Xét các khoảng $$I_n = (a_n - c_n b_n,\, a_n + c_n b_n)$$. Tổng độ dài của chúng là $$2\sum_{n=1}^{\infty} c_n b_n \le \frac{4}{5} < 1$$, nên tồn tại điểm $$x_0 \in (0, 1)$$ không thuộc bất kỳ khoảng $$I_n$$ nào. Ta chứng minh $$f$$ khả vi tại $$x_0$$ với $$f'(x_0) = 0$$.

Do $$x_0 \notin I_n$$, ta có $$x_0 \ne a_n$$ với mọi $$n$$ nên $$f(x_0) = 0$$. Với mọi $$x \in (0, 1) \setminus \{x_0\}$$:
- nếu $$x = a_n$$ với một $$n$$ nào đó, thì $$\left\vert\frac{f(x) - f(x_0)}{x - x_0}\right\vert = \frac{f(a_n) - 0}{\vert a_n - x_0\vert} \le \frac{b_n}{c_n b_n} = \frac{1}{c_n}$$;
- nếu không, $$\frac{f(x) - f(x_0)}{x - x_0} = 0$$.

Vì $$c_n \to \infty$$, với mọi $$\varepsilon > 0$$ chỉ có hữu hạn điểm $$x \in (0, 1) \setminus \{x_0\}$$ mà $$\left\vert\frac{f(x) - f(x_0)}{x - x_0}\right\vert \ge \varepsilon$$. Do đó $$f'(x_0) = 0$$.

*Nhận xét.* Biến phân toàn phần của $$f$$ hữu hạn, nên $$f$$ thực chất khả vi hầu khắp nơi.

(b) Bỏ các phần tử bằng $$0$$ khỏi dãy $$(b_n)$$. Vì $$f(x) = 0$$ trừ trên một tập đếm được, nếu $$f$$ khả vi tại $$x_0$$ thì bắt buộc $$f(x_0) = 0$$ và $$f'(x_0) = 0$$.

Dễ xây dựng dãy $$(\beta_n)$$ thỏa mãn $$0 < \beta_n \le b_n$$, $$\beta_n \to 0$$ và $$\sum_{n=1}^{\infty} \beta_n = \infty$$. Chọn các điểm phân biệt $$a_1, a_2, \ldots \in (0, 1)$$ sao cho các khoảng $$I_n = (a_n - \beta_n,\, a_n + \beta_n)$$ phủ mỗi điểm của $$(0, 1)$$ vô số lần (điều này làm được vì tổng độ dài $$2\sum \beta_n = \infty$$). Khi đó với mọi $$x_0 \in (0, 1)$$ có $$f(x_0) = 0$$ và mọi $$\varepsilon > 0$$, tồn tại $$n$$ sao cho $$\beta_n < \varepsilon$$ và $$x_0 \in I_n$$, kéo theo

$$
\frac{\vert f(a_n) - f(x_0)\vert}{\vert a_n - x_0\vert} > \frac{b_n}{\beta_n} \ge 1.
$$

Do đó $$f$$ không khả vi tại $$x_0$$.
</details>

<p class="mp-credit">Nguồn: IMC 1998 (5th IMC), Blagoevgrad, Bulgaria, Day 2, July 29–August 3, 1998, Problems and Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
