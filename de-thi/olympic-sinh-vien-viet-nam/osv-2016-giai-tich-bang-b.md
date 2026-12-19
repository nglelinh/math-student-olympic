---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2016, Giải tích Bảng B"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2016-giai-tich-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2016, Giải tích Bảng B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 24, Trường Đại học Quy Nhơn, Quy Nhơn, 11–17/4/2016 &middot; Đề thi chính thức &middot; Giải tích, Bảng B &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Giải tích Bảng B gồm 5 bài (Bài 3.6–3.10 trong kỷ yếu). Dưới đây là đề bài và hướng dẫn giải của cả 5 bài theo kỷ yếu.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$(u_n)_{n=1}^{\infty}$$ là dãy số được xác định bởi các điều kiện

$$
u_1 = a, \qquad u_{n+1} = u_n + (u_n - 2016)^2 \qquad \forall n \geqslant 1.
$$

1. Tìm tất cả các giá trị thực của $$a$$ để dãy số $$(u_n)_{n=1}^{\infty}$$ hội tụ.
2. Tìm giới hạn của dãy số đó khi nó hội tụ.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$\alpha$$ là một số thực và $$f : [0, 1] \to \mathbb{R}$$ là hàm số được xác định bởi công thức

$$
f(x) = \begin{cases}
x^\alpha \sin \dfrac{1}{x} & \text{nếu } x \ne 0, \\
0 & \text{nếu } x = 0.
\end{cases}
$$

Chứng minh các khẳng định sau:

1. $$f$$ liên tục nếu và chỉ nếu $$\alpha > 0$$.
2. $$f$$ khả vi nếu và chỉ nếu $$\alpha > 1$$.
3. $$f$$ khả vi liên tục nếu và chỉ nếu $$\alpha > 2$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$a \geqslant 1$$ là một số thực và $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số thỏa mãn đồng thời hai điều kiện

- $$\bigl(f(ax)\bigr)^2 \leqslant a^3 x^2 f(x)$$ với mọi số thực $$x$$;
- $$f$$ bị chặn trên trong khoảng $$(-1, 1)$$.

Chứng minh rằng $$\lvert f(x) \rvert \leqslant \dfrac{x^2}{a}$$ với mọi số thực $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Giả sử $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số khả vi liên tục hai lần và thỏa mãn điều kiện

$$
\lim_{\lvert x \rvert \to +\infty} \frac{f(x)}{x} = 0.
$$

Chứng minh rằng phương trình $$f''(x) = 0$$ có ít nhất một nghiệm.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$f : (1, \infty) \to \mathbb{R}$$ là hàm số được xác định bởi công thức

$$
f(x) = \int_{\sqrt{x}}^{x} \frac{\mathrm{d}t}{\ln t} \qquad (\forall x > 1).
$$

Hãy tìm tập tất cả các giá trị của $$f$$.
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Hướng dẫn giải Bài 1</summary>

Từ công thức truy hồi ta thấy ngay dãy số $$(u_n)_{n=1}^{\infty}$$ đơn điệu không giảm. Nếu nó hội tụ về $$\ell$$ thì $$\ell = \ell + (\ell - 2016)^2 \implies \ell = 2016$$. Vì dãy đơn điệu không giảm nên nếu nó hội tụ về $$\ell$$ thì $$u_n \leqslant \ell = 2016$$ ($$\forall n \geqslant 1$$). Đặc biệt,

$$
a + (a - 2016)^2 = u_2 \leqslant 2016 \implies (a - 2016)(a - 2015) \leqslant 0 \implies 2015 \leqslant a \leqslant 2016.
$$

Đảo lại, cho $$2015 \leqslant a \leqslant 2016$$. Khi đó, $$2015 \leqslant u_1 \leqslant 2016$$. Giả sử với $$n \geqslant 1$$ nào đó, ta đã có $$2015 \leqslant u_n \leqslant 2016$$. Suy ra

$$
(u_n - 2016)(u_n - 2016 + 1) \leqslant 0 \implies (u_n - 2016)^2 + u_n - 2016 \leqslant 0.
$$

Theo công thức truy hồi, bất đẳng thức cuối này có thể viết lại thành $$u_{n+1} \leqslant 2016$$; vậy $$2015 \leqslant u_n \leqslant u_{n+1} \leqslant 2016$$. Sử dụng nguyên lý quy nạp ta thu được $$2015 \leqslant u_n \leqslant 2016$$ với mọi $$n \geqslant 1$$.

Dãy đã cho đơn điệu và bị chặn nên hội tụ.

**Kết luận:** Các giá trị cần tìm của $$a$$ là $$2015 \leqslant a \leqslant 2016$$, và khi đó $$\lim_{n \to \infty} u_n = 2016$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 2</summary>

1. Dễ thấy hàm $$f$$ liên tục trên $$(0, 1]$$ nên $$f$$ liên tục trên $$[0, 1]$$ khi và chỉ khi nó liên tục (bên phải) tại điểm $$0$$.

Nếu $$\alpha > 0$$ thì $$\lim_{x \to 0^+} x^\alpha = 0$$, nên từ bất đẳng thức $$\lvert f(x) \rvert \leqslant x^\alpha$$ ($$\forall x \in (0, 1]$$) ta suy ra ngay $$\lim_{x \to 0^+} f(x) = 0 = f(0)$$, tức là $$f$$ liên tục (bên phải) tại điểm $$0$$.

Đảo lại, vì $$x_n := \bigl(\frac{\pi}{2} + 2n\pi\bigr)^{-1} \xrightarrow[(n \to +\infty)]{} 0^+$$ với $$\sin \frac{1}{x_n} \equiv 1$$, ta thấy nếu $$f$$ liên tục (bên phải) tại điểm $$0$$ thì phải có $$\lim_{n \to +\infty} x_n^\alpha = \lim_{n \to +\infty} f(x_n) = f(0) = 0$$. Suy ra $$\alpha > 0$$.

2. Dễ thấy hàm $$f$$ khả vi trên $$(0, 1]$$ nên $$f$$ khả vi trên $$[0, 1]$$ khi và chỉ khi nó có đạo hàm bên phải tại điểm $$0$$.

Nếu $$\alpha > 1$$ thì $$\lim_{x \to 0^+} \dfrac{f(x) - f(0)}{x - 0} = \lim_{x \to 0^+} x^{\alpha - 1} \sin \dfrac{1}{x} = 0$$ (chính là kết quả của phần 1 vì $$\alpha - 1 > 0$$), nên $$f$$ có đạo hàm bên phải $$f_+'(0) = 0$$.

Đảo lại, vì $$y_n := (2n\pi)^{-1} \xrightarrow[(n \to +\infty)]{} 0^+$$ với $$\sin \frac{1}{y_n} \equiv 0$$, ta thấy nếu $$f$$ có đạo hàm bên phải tại điểm $$0$$ thì $$f_+'(0) = \lim_{n \to +\infty} \dfrac{f(y_n) - f(0)}{y_n - 0} = 0$$.

Vậy, với $$x_n$$ như đã nói ở phần 1, ta có $$0 = f_+'(0) = \lim_{n \to +\infty} \dfrac{f(x_n) - f(0)}{x_n - 0} = \lim_{n \to +\infty} x_n^{\alpha - 1}$$. Điều này chỉ xảy ra khi $$\alpha > 1$$.

3. Dễ thấy hàm $$f$$ khả vi liên tục trên $$(0, 1]$$ với

$$
f'(x) = \alpha x^{\alpha - 1} \sin \frac{1}{x} - x^{\alpha - 2} \cos \frac{1}{x} \qquad \forall x \in (0, 1], \tag{1}
$$

nên $$f$$ khả vi liên tục trên $$[0, 1]$$ khi và chỉ khi nó có đạo hàm bên phải $$f_+'(0) = 0$$ (kết quả của phần 2) và $$\lim_{x \to 0^+} f'(x) = f_+'(0)$$.

Nếu $$\alpha > 2$$ thì từ (1):

$$
\lvert f'(x) \rvert \leqslant \lvert \alpha \rvert x^{\alpha - 1} + x^{\alpha - 2} \xrightarrow[(x \to 0^+)]{} 0 \implies \lim_{x \to 0^+} f'(x) = 0 = f_+'(0).
$$

Đảo lại, với $$y_n$$ như đã dùng ở phần 2, vì $$\cos \frac{1}{y_n} \equiv 1$$, ta thấy nếu $$\lim_{x \to 0^+} f'(x) = f_+'(0) = 0$$ thì $$0 = -\lim_{n \to +\infty} f'(y_n) = \lim_{n \to +\infty} y_n^{\alpha - 2}$$. Điều này chỉ xảy ra khi $$\alpha > 2$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 3</summary>

*(Trùng với Bài 3 của Đề thi Giải tích Bảng A, với khoảng $$m = 1$$.)*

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

Theo điều kiện thứ hai, tồn tại $$M \in (0, \infty)$$ sao cho $$(0 \leqslant)\; f(t) \leqslant M$$ khi $$\lvert t \rvert < 1$$. Vì $$a > 1$$ nên tồn tại $$n_0 \in \mathbb{N}$$ (phụ thuộc vào $$x$$) để $$\left\lvert \dfrac{x}{a^n} \right\rvert < 1$$ với mọi $$n \geqslant n_0$$; và với các số tự nhiên $$n$$ như thế, (2) kéo theo

$$
g(x) \leqslant \left(\frac{f\!\left(\frac{x}{a^n}\right)}{\left(\frac{x}{a^n}\right)^2 / a}\right)^{2^{-n}} \leqslant \frac{a^{\frac{2n+1}{2^n}}}{\lvert x \rvert^{2^{1-n}}} M^{2^{-n}}. \tag{3}
$$

Dễ thấy $$\lim_{n \to \infty} \dfrac{2n + 1}{2^n} = 0$$ (có thể dùng quy tắc L'Hôpital), nên cho $$n \to \infty$$ trong (3) ta có ngay $$g(x) \leqslant 1$$, điều phải chứng minh.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 4</summary>

Giả sử phản chứng rằng phương trình $$f''(x) = 0$$ vô nghiệm. Theo giả thiết, $$f''$$ liên tục nên từ đây suy ra: $$f''$$ không đổi dấu trên $$\mathbb{R}$$. Nếu cần, thay $$f$$ bởi $$-f$$, ta có thể xem rằng $$f''(x) > 0$$ với mọi $$x$$.

Lúc này $$f'$$ tăng ngặt. Nếu tồn tại $$a$$ để $$f'(a) > 0$$ thì với mọi $$x > a$$ ta có

$$
f(x) = f(a) + \int_{a}^{x} f'(t)\,\mathrm{d}t > f(a) + \int_{a}^{x} f'(a)\,\mathrm{d}t = f(a) + f'(a)(x - a);
$$

chia hai vế cho $$x > \max\{a, 0\}$$ rồi lấy $$\lim_{x \to +\infty}$$, dùng giả thiết ta thấy:

$$
0 = \lim_{x \to +\infty} \frac{f(x)}{x} \geqslant \lim_{x \to +\infty} \frac{f(a)}{x} + f'(a) \lim_{x \to +\infty} \frac{x - a}{x} = f'(a),
$$

vô lý!

Mâu thuẫn đó chứng tỏ rằng $$f'(x) \leqslant 0$$ với mọi $$x$$. Mà $$f'$$ tăng ngặt, nên tồn tại $$b$$ để $$f'(b) < 0$$. Với mọi $$x < b$$, ta lại có

$$
f(x) = f(b) - \int_{x}^{b} f'(t)\,\mathrm{d}t > f(b) - \int_{x}^{b} f'(b)\,\mathrm{d}t = f(b) + f'(b)(x - b).
$$

Chia hai vế của bất đẳng thức này cho $$x < \min\{b, 0\}$$ rồi lấy $$\lim_{x \to -\infty}$$, dùng giả thiết ta thấy:

$$
0 = \lim_{x \to -\infty} \frac{f(x)}{x} \leqslant \lim_{x \to -\infty} \frac{f(b)}{x} + f'(b) \lim_{x \to -\infty} \frac{x - b}{x} = f'(b),
$$

cũng vô lý! Tất cả các mâu thuẫn gặp được chứng tỏ rằng phương trình $$f''(x) = 0$$ phải có ít nhất một nghiệm.

*Ghi chú:* Thực ra chỉ cần giả thiết $$f$$ khả vi hai lần ($$f''$$ không nhất thiết liên tục). Khi đó, dùng tính chất nhận giá trị trung gian của hàm đạo hàm (định lý Darboux), ta thấy nếu phương trình $$f''(x) = 0$$ vô nghiệm thì $$f''$$ cũng không đổi dấu trên $$\mathbb{R}$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 5</summary>

Dùng định lý cơ bản của phép tính vi–tích phân (về đạo hàm theo cận của tích phân xác định):

$$
f'(x) = \frac{1}{\ln x} - \frac{(1/2)x^{-1/2}}{\ln x^{1/2}} = \frac{1 - x^{-1/2}}{\ln x} = \frac{\sqrt{x} - 1}{\sqrt{x}\,\ln x} > 0 \qquad \forall x > 1
$$

nên $$f$$ tăng ngặt và liên tục trên $$I := (1, \infty)$$.

Để tìm tập ảnh $$J$$ của $$f$$, ta đánh giá

$$
f(x) \geqslant (x - \sqrt{x}) \min\!\left\{\frac{1}{\ln t} : \sqrt{x} \leqslant t \leqslant x\right\} = \frac{x - \sqrt{x}}{\ln x}. \tag{1}
$$

Theo quy tắc L'Hôpital, $$f(x) \to +\infty$$ khi $$x \to +\infty$$.

Đổi biến số $$t = e^u$$, ta có: $$f(x) = \int_{(1/2)\ln x}^{\ln x} e^u \dfrac{\mathrm{d}u}{u}$$ và để ý: với mọi $$x > 1$$, khi $$(1/2)\ln x < u < \ln x$$, thì $$\sqrt{x} < e^u < x$$, suy ra

$$
\sqrt{x}\,\ln 2 = \sqrt{x} \int_{(1/2)\ln x}^{\ln x} \frac{\mathrm{d}u}{u} < f(x) < x \int_{(1/2)\ln x}^{\ln x} \frac{\mathrm{d}u}{u} = x \ln 2 \implies \lim_{x \to 1^+} f(x) = \ln 2. \tag{2}
$$

Từ (1)–(2), ta thấy $$J = (\ln 2, +\infty)$$.

*Ghi chú:* Để chứng minh $$f(x) \to +\infty$$ khi $$x \to +\infty$$ ta cũng có thể dùng bất đẳng thức $$e^t \geqslant 1 + t > t \implies \ln t < t \implies \dfrac{1}{\ln t} > \dfrac{1}{t}$$ với mọi $$t > 1$$. Vậy $$f(x) > \int_{\sqrt{x}}^{x} \dfrac{\mathrm{d}t}{t} = \ln \sqrt{x} \xrightarrow[(x \to +\infty)]{} +\infty$$.

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 24, Trường Đại học Quy Nhơn, Quy Nhơn, 11–17/4/2016, phần Đề thi chính thức và Hướng dẫn giải, Giải tích Bảng B (Bài 3.6–3.10).</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
