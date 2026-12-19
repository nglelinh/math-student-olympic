---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2016, Giải tích Bảng A"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2016-giai-tich-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2016, Giải tích Bảng A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 24, Trường Đại học Quy Nhơn, Quy Nhơn, 11–17/4/2016 &middot; Đề thi chính thức &middot; Giải tích, Bảng A &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Giải tích Bảng A gồm 5 bài (Bài 3.1–3.5 trong kỷ yếu). Dưới đây là đề bài và hướng dẫn giải của cả 5 bài theo kỷ yếu.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$(u_n)_{n=1}^{\infty}$$ là dãy số được xác định bởi các điều kiện

$$
u_1 = a, \qquad u_{n+1} = u_n^2 - u_n + 1 \qquad \forall n \geqslant 1.
$$

1. Tìm tất cả các giá trị thực của $$a$$ để dãy số $$(u_n)_{n=1}^{\infty}$$ hội tụ.
2. Tìm giới hạn của dãy số $$(u_n)_{n=1}^{\infty}$$ khi nó hội tụ.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Phần nguyên của số thực $$x$$ được định nghĩa là số nguyên lớn nhất không vượt quá $$x$$, và được ký hiệu là $$[x]$$. Hiệu $$x - [x]$$ được gọi là phần lẻ của $$x$$, và được ký hiệu là $$\{x\}$$.

Giả sử $$a, b$$ là các số thực dương và $$n$$ là số tự nhiên. Chứng minh rằng

$$
\lim_{n \to \infty} \bigl(a\{nb\} + b\{na\}\bigr) = 0
$$

khi và chỉ khi $$a$$ và $$b$$ là các số nguyên.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$a \geqslant 1$$ là một số thực và $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số thỏa mãn đồng thời hai điều kiện

- $$\bigl(f(ax)\bigr)^2 \leqslant a^3 x^2 f(x)$$ với mọi số thực $$x$$;
- $$f$$ bị chặn trên trong một lân cận nào đó của $$0$$.

Chứng minh rằng $$\lvert f(x) \rvert \leqslant \dfrac{x^2}{a}$$ với mọi số thực $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số khả vi vô hạn lần và thỏa mãn đồng thời hai điều kiện

$$
f(0)f'(0) \geqslant 0, \qquad \lim_{x \to +\infty} f(x) = 0.
$$

1. Chứng minh rằng tồn tại một dãy số $$(x_n)_{n=1}^{\infty}$$ tăng ngặt và không âm sao cho

$$
f^{(n)}(x_n) = 0
$$

với mọi số nguyên dương $$n$$ (trong đó, $$f^{(n)}$$ ký hiệu đạo hàm cấp $$n$$ của $$f$$).

2. Tồn tại hay không một hàm số $$f$$ thỏa mãn mọi yêu cầu của đề bài và không đồng nhất bằng $$0$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Với mỗi số thực $$0 < \alpha \ne 1$$, gọi $$f_\alpha$$ là hàm số được xác định trên khoảng $$(1, \infty)$$ bởi công thức

$$
f_\alpha(x) = \int_{x}^{x^\alpha} \frac{\mathrm{d}t}{\ln t} \qquad (\forall x > 1).
$$

1. Chứng minh rằng $$f_\alpha$$ là một phép đồng phôi, tức là một song ánh liên tục, từ khoảng $$(1, \infty)$$ lên một khoảng $$I_\alpha \subset \mathbb{R}$$ nào đó sao cho ánh xạ ngược $$f_\alpha^{-1} : I_\alpha \to (1, \infty)$$ cũng liên tục.
2. Tìm $$I_\alpha$$.
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Hướng dẫn giải Bài 1</summary>

Công thức truy hồi được viết lại thành $$u_{n+1} = u_n + (u_n - 1)^2$$; suy ra dãy số $$(u_n)_{n=1}^{\infty}$$ đơn điệu không giảm. Nếu dãy hội tụ về $$\ell$$ thì $$\ell = \ell + (\ell - 1)^2 \implies \ell = 1$$.

Vì dãy đơn điệu không giảm nên nếu nó hội tụ về $$\ell$$ thì $$u_n \leqslant \ell = 1$$ ($$\forall n \geqslant 1$$). Đặc biệt,

$$
a^2 - a + 1 = u_2 \leqslant 1 \implies 0 \leqslant a \leqslant 1.
$$

Đảo lại, cho $$0 \leqslant a \leqslant 1$$. Khi đó, $$0 \leqslant u_1 \leqslant 1$$. Giả sử với $$n \geqslant 1$$ nào đó, ta đã có $$0 \leqslant u_n \leqslant 1$$. Suy ra

$$
u_n(u_n - 1) \leqslant 0 \implies u_n^2 - u_n + 1 \leqslant 1.
$$

Theo công thức truy hồi, bất đẳng thức cuối này có thể viết lại thành $$u_{n+1} \leqslant 1$$; vậy $$0 \leqslant u_n \leqslant u_{n+1} \leqslant 1$$. Nguyên lý quy nạp cho ta $$0 \leqslant u_n \leqslant 1$$ với mọi $$n \geqslant 1$$. Dãy đã cho đơn điệu và bị chặn nên hội tụ.

**Kết luận:** Các giá trị cần tìm của $$a$$ là $$0 \leqslant a \leqslant 1$$, và khi đó $$\lim_{n \to \infty} u_n = 1$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 2</summary>

Nếu $$a, b \in \mathbb{N}^*$$ thì ta có ngay:

$$
\lim_{n \to \infty} \bigl(a\{nb\} + b\{na\}\bigr) = 0. \tag{1}
$$

Đảo lại, giả sử đã có (1). Dễ thấy $$0 \leqslant \{na\} \leqslant \dfrac{1}{b}\bigl(a\{nb\} + b\{na\}\bigr)$$, nên theo định lý về giới hạn kẹp thì (1) kéo theo

$$
\lim_{n \to \infty} \{na\} = 0, \qquad \text{và tương tự,} \qquad \lim_{n \to \infty} \{nb\} = 0. \tag{2}
$$

Đến đây có thể chứng minh $$a, b \in \mathbb{N}^*$$ theo các cách khác nhau như sau:

*Cách 1:* Giả sử $$a$$ vô tỉ. Khi đó trong biểu diễn thập phân

$$
a = (C, c_1 c_2 \ldots)_{10} = C + \sum_{i=1}^{\infty} \frac{c_i}{10^i}
$$

tồn tại một chữ số $$c \ne 0$$ xuất hiện vô hạn lần; tức là, tồn tại các chỉ số $$i_1 < i_2 < \cdots$$ sao cho $$c = c_{i_1} = c_{i_2} = \cdots$$. Xét $$n = 10^{i_k - 1} \xrightarrow[(k \to \infty)]{} \infty$$, ta có

$$
na = (C c_1 \ldots c_{i_k - 1}, c_{i_k} \ldots c_{i_{k+1}} \ldots)_{10} \implies \{na\} > (0, c)_{10} = \frac{c}{10} > 0,
$$

mâu thuẫn với (2).

Vậy $$a$$ hữu tỉ: $$a = \dfrac{p}{q}$$ với $$p, q \in \mathbb{N}^*$$. Xét $$n = kq + 1 \xrightarrow[(k \to \infty)]{} \infty$$, ta có $$\{na\} = \{kp + a\} = \{a\}$$ nên (2) $$\implies \{a\} = 0$$. Từ đó, $$a \in \mathbb{N}^*$$. Tương tự, $$b \in \mathbb{N}^*$$.

*Cách 2:* Ta sẽ chứng minh rằng $$\{a\} = 0$$. Giả sử điều phải chứng minh là sai. Khi đó $$0 < \{a\} < 1$$. Với $$\varepsilon := \min\{1 - \{a\}, \{a\}\} > 0$$, theo (2) và định nghĩa của giới hạn, tồn tại $$n_0 \in \mathbb{N}^*$$ sao cho $$0 \leqslant \{na\} < \varepsilon$$ với mọi $$n \geqslant n_0$$. Đặc biệt,

$$
0 \leqslant \{n_0 a\},\; \{(n_0 + 1)a\} < \varepsilon. \tag{3}
$$

Lại có

$$
\{(n_0 + 1)a\} = \bigl\{[a] + \{a\} + [n_0 a] + \{n_0 a\}\bigr\} = \bigl\{\{a\} + \{n_0 a\}\bigr\}. \tag{4}
$$

Nhưng $$0 < \{a\} \leqslant \{a\} + \{n_0 a\} < \{a\} + \varepsilon \leqslant 1$$ nên (3)–(4) kéo theo

$$
\varepsilon > \{(n_0 + 1)a\} = \{a\} + \{n_0 a\} \geqslant \{a\},
$$

mâu thuẫn với định nghĩa của $$\varepsilon$$! Mâu thuẫn đó chứng tỏ rằng $$\{a\} = 0$$, tức là $$a \in \mathbb{N}^*$$. Tương tự, ta có $$b \in \mathbb{N}^*$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 3</summary>

Trong điều kiện thứ nhất, chọn $$x = 0$$ ta thấy $$f(0)^2 \leqslant 0 \implies f(0) = 0$$. Với $$x \ne 0$$, từ điều kiện này ta cũng có $$f(x) \geqslant \dfrac{f(ax)^2}{a^3 x^2} \geqslant 0$$. Vậy $$f(x) \geqslant 0$$ với mọi $$x$$.

Nếu $$a = 1$$, điều kiện thứ nhất trở thành $$f(x)^2 \leqslant x^2 f(x)$$, ta suy ra $$0 \leqslant f(x) \leqslant x^2$$ với mọi số thực $$x$$, nên điều phải chứng minh là đúng.

Bây giờ, xét trường hợp $$a > 1$$. Đặt $$g(x) := \dfrac{\lvert f(x) \rvert}{x^2 / a} = \dfrac{f(x)}{x^2 / a} \geqslant 0$$ với mọi $$x \ne 0$$. Từ nay, xét $$x \ne 0$$ và chỉ còn phải chứng minh rằng $$g(x) \leqslant 1$$. Theo định nghĩa của $$g$$, ta có $$f(x) = \dfrac{x^2}{a} g(x)$$. Từ đó, viết lại điều kiện thứ nhất theo $$g$$ như sau:

$$
\left(\frac{(ax)^2}{a} g(ax)\right)^2 \leqslant a^3 x^2 \frac{x^2}{a} g(x) \iff g(ax)^2 \leqslant g(x). \tag{1}
$$

Dùng (1), bằng quy nạp theo $$n \in \mathbb{N}$$, ta thấy:

$$
g(x) \leqslant g\!\left(\frac{x}{a^n}\right)^{2^{-n}} \qquad \forall n \in \mathbb{N}. \tag{2}
$$

Theo điều kiện thứ hai, tồn tại $$m, M \in (0, \infty)$$ sao cho $$(0 \leqslant)\; f(t) \leqslant M$$ khi $$\lvert t \rvert < m$$. Vì $$a > 1$$ nên cũng tồn tại $$n_0 \in \mathbb{N}$$ (phụ thuộc vào $$x$$) để $$\left\lvert \dfrac{x}{a^n} \right\rvert < m$$ với mọi $$n \geqslant n_0$$; và với các số tự nhiên $$n$$ như thế, (2) kéo theo

$$
g(x) \leqslant \left(\frac{f\!\left(\frac{x}{a^n}\right)}{\left(\frac{x}{a^n}\right)^2 / a}\right)^{2^{-n}} \leqslant \frac{a^{\frac{2n+1}{2^n}}}{\lvert x \rvert^{2^{1-n}}} M^{2^{-n}}. \tag{3}
$$

Dễ thấy $$\lim_{n \to \infty} \dfrac{2n + 1}{2^n} = 0$$ (có thể dùng quy tắc L'Hôpital), nên cho $$n \to \infty$$ trong (3) ta có ngay $$g(x) \leqslant 1$$, điều phải chứng minh.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 4</summary>

1. Nếu $$f'(x) > 0$$ với mọi $$x \geqslant 0$$, thì nói riêng $$f'(0) > 0$$, nên điều kiện đầu của bài toán kéo theo $$f(0) \geqslant 0$$; nhưng lúc này $$f$$ tăng ngặt trên $$[0, \infty)$$ nên điều kiện thứ hai không thể thỏa mãn được. Một cách tương tự, nếu $$f'(x) < 0$$ với mọi $$x \geqslant 0$$, thì ta cũng gặp mâu thuẫn. Vậy $$\exists x_1 \geqslant 0,\; f'(x_1) = 0$$.

Giả sử với $$k \geqslant 1$$ nào đó, ta đã chứng minh được sự tồn tại của $$k$$ số $$0 \leqslant x_1 < x_2 < \cdots < x_k$$ sao cho $$f^{(n)}(x_n) = 0$$ với mọi số nguyên dương $$n \leqslant k$$. Nếu $$f^{(k+1)}(x) > 0$$ với mọi $$x > x_k$$, thì $$f^{(k)}$$ tăng ngặt trên $$[x_k, \infty)$$; suy ra

$$
f^{(k)}(x) \geqslant f^{(k)}(x_k + 1) > f^{(k)}(x_k) = 0 \qquad \forall x \geqslant x_k + 1.
$$

Với mỗi $$x \geqslant x_k + 1$$, lấy $$\int_{x_k + 1}^{x} \mathrm{d}t$$ hai vế của bất đẳng thức $$f^{(k)}(t) \geqslant f^{(k)}(x_k + 1)$$ cả thảy $$k$$ lần, ta sẽ thu được một bất đẳng thức có dạng

$$
f(x) \geqslant \frac{f^{(k)}(x_k + 1)}{k!} x^k + \text{một đa thức có bậc bé hơn } k \text{ của biến } x;
$$

vì thế $$\lim_{x \to +\infty} f(x) = +\infty$$, mâu thuẫn với điều kiện thứ hai. Một cách tương tự, nếu $$f^{(k+1)}(x) < 0$$ với mọi $$x > x_k$$, thì ta sẽ có $$\lim_{x \to +\infty} f(x) = -\infty$$, cũng mâu thuẫn với điều kiện thứ hai. Vậy $$\exists x_{k+1} > x_k,\; f^{(k+1)}(x_{k+1}) = 0$$. Nguyên lý quy nạp cho ta kết luận của bài toán.

2. **Có tồn tại.** Một ví dụ về hàm số $$f$$ thỏa mãn mọi yêu cầu của đề bài và không đồng nhất bằng $$0$$ được cho chẳng hạn bởi công thức $$f(x) = \dfrac{x}{e^x}$$ (điều kiện thứ hai được kiểm tra bằng quy tắc L'Hôpital, và $$f(0)f'(0) = 0 \geqslant 0$$).

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 5</summary>

1. Dùng định lý cơ bản của phép tính vi–tích phân (về đạo hàm theo cận của tích phân xác định):

$$
f_\alpha'(x) = \frac{\alpha x^{\alpha - 1}}{\ln x^\alpha} - \frac{1}{\ln x} = \frac{x^{\alpha - 1} - 1}{\ln x} \qquad \forall x > 1.
$$

Vì thế: nếu $$\alpha > 1$$ thì $$f_\alpha' > 0$$ nên $$f_\alpha$$ tăng ngặt trên $$I := (1, \infty)$$; còn nếu $$0 < \alpha < 1$$ thì $$f_\alpha' < 0$$ nên $$f_\alpha$$ giảm ngặt trên $$I$$. Vậy $$f_\alpha$$ luôn là một song ánh khả vi (nên liên tục) từ khoảng $$I$$ lên một khoảng $$I_\alpha \subset \mathbb{R}$$, là ảnh của $$f_\alpha$$. Ánh xạ ngược $$g_\alpha := f_\alpha^{-1} : I_\alpha \to I$$ cũng khả vi, $$g_\alpha'(y) = \dfrac{1}{f_\alpha'(x)}$$ với mọi $$y = f_\alpha(x) \in I_\alpha$$, nên liên tục. Suy ra $$f_\alpha$$ là một phép đồng phôi.

2. Để tìm $$I_\alpha$$ trong trường hợp $$\alpha > 1$$, ta đánh giá

$$
f_\alpha(x) \geqslant (x^\alpha - x) \min\!\left\{\frac{1}{\ln t} : x \leqslant t \leqslant x^\alpha\right\} = \frac{x^\alpha - x}{\ln x^\alpha} = \frac{x}{\alpha} \cdot \frac{x^{\alpha - 1} - 1}{\ln x} \xrightarrow[(x \to +\infty)]{} +\infty \tag{1}
$$

(quy tắc L'Hôpital).

Đổi biến số $$t = e^u$$, ta lại có $$f_\alpha(x) = \int_{\ln x}^{\alpha \ln x} e^u \dfrac{\mathrm{d}u}{u}$$. Với mọi $$x > 1$$, khi $$\ln x < u < \alpha \ln x$$, ta có $$x < e^u < x^\alpha$$, suy ra

$$
x \ln \alpha = x \int_{\ln x}^{\alpha \ln x} \frac{\mathrm{d}u}{u} < f_\alpha(x) < x^\alpha \int_{\ln x}^{\alpha \ln x} \frac{\mathrm{d}u}{u} = x^\alpha \ln \alpha \implies \lim_{x \to 1^+} f_\alpha(x) = \ln \alpha. \tag{2}
$$

Từ (1)–(2), ta thấy $$I_\alpha = (\ln \alpha, +\infty)$$.

Để tìm $$I_\alpha$$ trong trường hợp $$0 < \alpha < 1$$, ta có thể dùng một trong các cách:

*Cách 1:* Tương tự trường hợp $$\alpha > 1$$, lần này ta đánh giá

$$
f_\alpha(x) \leqslant -(x - x^\alpha) \min\!\left\{\frac{1}{\ln t} : x^\alpha \leqslant t \leqslant x\right\} = \frac{x^\alpha - x}{\ln x} = x^\alpha \cdot \frac{1 - x^{1-\alpha}}{\ln x} \xrightarrow[(x \to +\infty)]{} -\infty \tag{3}
$$

(quy tắc L'Hôpital).

Cũng đổi biến số $$t = e^u$$, và để ý: với mọi $$x > 1$$, khi $$\alpha \ln x < u < \ln x$$, ta có $$x^\alpha < e^u < x$$, suy ra

$$
x \ln \alpha = -x \int_{\alpha \ln x}^{\ln x} \frac{\mathrm{d}u}{u} < f_\alpha(x) < -x^\alpha \int_{\alpha \ln x}^{\ln x} \frac{\mathrm{d}u}{u} = x^\alpha \ln \alpha \implies \lim_{x \to 1^+} f_\alpha(x) = \ln \alpha. \tag{4}
$$

Từ (3)–(4), ta thấy $$I_\alpha = (-\infty, \ln \alpha)$$.

*Cách 2:* Ta có $$f_\alpha(x) = -f_{1/\alpha}(z)$$ với $$z := x^\alpha$$; mà $$\dfrac{1}{\alpha} > 1$$, $$\lim_{x \to +\infty} z = +\infty$$ và $$z \to 1^+$$ khi $$x \to 1^+$$ nên dùng chính kết quả của trường hợp đã chứng minh ở trên ta có ngay:

$$
\lim_{x \to +\infty} f_\alpha(x) = -\lim_{z \to +\infty} f_{1/\alpha}(z) = -\infty, \qquad \lim_{x \to 1^+} f_\alpha(x) = -\lim_{z \to 1^+} f_{1/\alpha}(z) = -\ln(1/\alpha) = \ln \alpha.
$$

Suy ra $$I_\alpha = (-\infty, \ln \alpha)$$.

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 24, Trường Đại học Quy Nhơn, Quy Nhơn, 11–17/4/2016, phần Đề thi chính thức và Hướng dẫn giải, Giải tích Bảng A (Bài 3.1–3.5).</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
