---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2014, Giải tích"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2014-giai-tich/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2014, Giải tích</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỳ thi Olympic Toán học Sinh viên toàn quốc lần thứ 22, Trường Đại học Phạm Văn Đồng, Quảng Ngãi, 07–13/4/2014 &middot; Đề thi chính thức (đề chung trước khi chia bảng A/B) &middot; Giải tích &middot; 6 bài (tự chọn 6a hoặc 6b)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Ở môn Giải tích kỳ thi năm 2014 (thời gian làm bài 180 phút, đề chung trước khi chia hai bảng A và B), thí sinh làm 5 bài bắt buộc (Bài 1–5) và chọn một trong hai câu **6a** hoặc **6b**. Nguồn: [Kỷ yếu OTSV 2014](https://cscb.vimaru.edu.vn/sites/cscb.vimaru.edu.vn/files/OTSV2014_Ky_yeu_0.pdf) và [Bản lưu đề thi OSV 2014 Giải tích](https://www.scribd.com/document/841247940/OlympicSV2014-Giaitich).

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho số thực $$a \geq 0$$ và xét dãy số $$(u_n)$$ xác định bởi
$$u_1 = 1, \qquad u_{n+1} = \sqrt{u_n^2 + a^n} \quad (n \geq 1).$$
Tìm tất cả các giá trị của $$a \geq 0$$ để dãy $$(u_n)$$ hội tụ và tính giới hạn của dãy trong các trường hợp đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho hai hàm số $$f, g \colon \mathbb{R} \to \mathbb{R}$$ thỏa mãn
$$\bigl(f(x) - f(y)\bigr)\bigl(g(x) - g(y)\bigr) = 0 \qquad \text{với mọi } x, y \in \mathbb{R}.$$
Chứng minh rằng ít nhất một trong hai hàm $$f, g$$ là hàm hằng trên $$\mathbb{R}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.**
1. Cho hàm số $$f \colon [0, +\infty) \to \mathbb{R}$$ đơn điệu trên $$[0, +\infty)$$ sao cho
$$\lim_{x \to +\infty} \frac{1}{x} \int_0^x f(t)\,dt = +\infty.$$
Chứng minh rằng $$\lim_{x \to +\infty} f(x) = +\infty$$.
2. Kết luận trên còn đúng không nếu thay giả thiết «đơn điệu» bằng giả thiết «liên tục trên $$[0, +\infty)$$»?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho hàm số $$f$$ liên tục trên $$[0, 1]$$, khả vi trên $$(0, 1)$$ thỏa mãn $$f(0) = f(1) = \frac{2015}{2014}$$ và
$$2013 f'(x) + 2014 f(x) \geq 2015 \qquad \text{với mọi } x \in (0, 1).$$
Chứng minh rằng $$f(x) = \frac{2015}{2014}$$ với mọi $$x \in [0, 1]$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho dãy số $$(x_n)$$ thỏa mãn $$x_0 \geq 4$$, $$x_1 \geq 4$$ và
$$x_{n+2} = \sqrt{x_{n+1}} + \sqrt{x_n} \qquad \text{với mọi } n \geq 0.$$
Chứng minh rằng dãy $$(x_n)$$ hội tụ và tìm $$\lim_{n \to \infty} x_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6a (Tự chọn).** Với mỗi số nguyên dương $$n$$, đặt
$$a_n = 3 - \underbrace{\sqrt{6 + \sqrt{6 + \cdots + \sqrt{6}}}}_{n \text{ dấu căn}}.$$
Chứng minh rằng chuỗi số $$\sum_{n=1}^{\infty} a_n$$ hội tụ.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6b (Tự chọn).** Cho hàm số $$f$$ liên tục trên $$[0, +\infty)$$ thỏa mãn
$$\int_0^x f^2(t)\,dt \leq \frac{x^3}{3} \qquad \text{với mọi } x \geq 0.$$
Chứng minh rằng
$$\int_0^x f(t)\,dt \leq \frac{x^2}{2} \qquad \text{với mọi } x \geq 0.$$
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Hướng dẫn giải Bài 1</summary>

Bình phương hệ thức truy hồi, ta có $$u_{n+1}^2 - u_n^2 = a^n$$ với mọi $$n \geq 1$$. Cộng dồn từ $$k = 1$$ đến $$n - 1$$ với $$u_1^2 = 1$$:
$$u_n^2 = 1 + a + a^2 + \cdots + a^{n-1}.$$
- Nếu $$0 \leq a < 1$$: $$u_n^2 = \frac{1 - a^n}{1 - a} \to \frac{1}{1 - a}$$ khi $$n \to \infty$$. Do $$u_n > 0$$, dãy hội tụ và
  $$\lim_{n \to \infty} u_n = \frac{1}{\sqrt{1 - a}}.$$
- Nếu $$a \geq 1$$: $$u_n^2 \geq n \to +\infty$$ nên dãy phân kỳ.

Vậy dãy $$(u_n)$$ hội tụ khi và chỉ khi $$0 \leq a < 1$$, với giới hạn $$\frac{1}{\sqrt{1 - a}}$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 2</summary>

Giả sử phản chứng rằng cả $$f$$ và $$g$$ đều không phải hàm hằng trên $$\mathbb{R}$$. Khi đó tồn tại $$x_1, x_2 \in \mathbb{R}$$ sao cho $$f(x_1) \neq f(x_2)$$, và tồn tại $$y_1, y_2 \in \mathbb{R}$$ sao cho $$g(y_1) \neq g(y_2)$$.

Từ giả thiết với $$(x_1, x_2)$$ ta có $$g(x_1) = g(x_2)$$. Vì $$g(y_1) \neq g(y_2)$$, tồn tại $$z \in \{y_1, y_2\}$$ sao cho $$g(z) \neq g(x_1) = g(x_2)$$.

Áp dụng giả thiết cho cặp $$(z, x_1)$$ suy ra $$f(z) = f(x_1)$$; áp dụng cho cặp $$(z, x_2)$$ suy ra $$f(z) = f(x_2)$$. Từ đó $$f(x_1) = f(x_2)$$, mâu thuẫn. Vậy ít nhất một trong hai hàm $$f, g$$ là hàm hằng.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 3</summary>

1. Nếu $$f$$ đơn điệu giảm trên $$[0, +\infty)$$ thì $$f(t) \leq f(0)$$ với mọi $$t \geq 0$$, suy ra $$\frac{1}{x} \int_0^x f(t)\,dt \leq f(0)$$, mâu thuẫn với giả thiết giới hạn bằng $$+\infty$$. Do đó $$f$$ phải đơn điệu tăng trên $$[0, +\infty)$$.

   Với mọi $$x > 0$$, vì $$f$$ tăng nên $$f(t) \leq f(x)$$ với mọi $$t \in [0, x]$$, dẫn tới:
   $$f(x) \geq \frac{1}{x} \int_0^x f(t)\,dt.$$
   Cho $$x \to +\infty$$, ta suy ra $$\lim_{x \to +\infty} f(x) = +\infty$$.

2. Kết luận **không còn đúng** nếu chỉ giả thiết $$f$$ liên tục. Xét phản ví dụ $$f(x) = x \lvert \sin x \rvert$$ liên tục trên $$[0, +\infty)$$. Khi đó $$f(k\pi) = 0$$ với mọi $$k \in \mathbb{N}$$, nên $$\lim_{x \to +\infty} f(x)$$ không bằng $$+\infty$$ (không tồn tại). Tuy nhiên, trên mỗi đoạn $$[k\pi, (k+1)\pi]$$:
   $$\int_{k\pi}^{(k+1)\pi} t \lvert \sin t \rvert\,dt \geq k\pi \int_{k\pi}^{(k+1)\pi} \lvert \sin t \rvert\,dt = 2k\pi,$$
   nên với $$n = \lfloor x/\pi \rfloor$$ ta có
   $$\frac{1}{x} \int_0^x f(t)\,dt \geq \frac{1}{(n+1)\pi} \sum_{k=0}^{n-1} 2k\pi = \frac{n(n-1)}{n+1} \xrightarrow{x \to +\infty} +\infty.$$

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 4</summary>

Xét hàm số
$$g(x) = e^{\frac{2014}{2013} x} \left(f(x) - \frac{2015}{2014}\right)$$
liên tục trên $$[0, 1]$$ và khả vi trên $$(0, 1)$$. Đạo hàm của $$g$$ trên $$(0, 1)$$ là:
$$g'(x) = \frac{1}{2013} e^{\frac{2014}{2013} x} \bigl(2013 f'(x) + 2014 f(x) - 2015\bigr) \geq 0.$$
Do đó $$g$$ đơn điệu tăng trên $$[0, 1]$$. Mặt khác, từ $$f(0) = f(1) = \frac{2015}{2014}$$ ta có $$g(0) = g(1) = 0$$. Vậy $$0 = g(0) \leq g(x) \leq g(1) = 0$$ với mọi $$x \in [0, 1]$$, suy ra $$g(x) \equiv 0$$ và do đó $$f(x) = \frac{2015}{2014}$$ với mọi $$x \in [0, 1]$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 5</summary>

Bằng quy nạp dễ thấy $$x_n \geq 4$$ với mọi $$n \geq 0$$ (vì nếu $$x_n, x_{n+1} \geq 4$$ thì $$x_{n+2} = \sqrt{x_{n+1}} + \sqrt{x_n} \geq 2 + 2 = 4$$).

Đặt $$M = \max(x_0, x_1) \geq 4$$ và xét dãy phụ $$(b_k)$$ xác định bởi $$b_0 = M$$, $$b_{k+1} = 2\sqrt{b_k}$$. Bằng quy nạp theo $$k \geq 0$$, ta chứng minh $$x_{2k} \leq b_k$$ và $$x_{2k+1} \leq b_k$$:
- Với $$k = 0$$: $$x_0, x_1 \leq M = b_0$$.
- Nếu $$x_{2k}, x_{2k+1} \leq b_k$$ thì
  $$x_{2k+2} = \sqrt{x_{2k+1}} + \sqrt{x_{2k}} \leq 2\sqrt{b_k} = b_{k+1},$$
  và vì $$b_k \geq 4$$ nên $$b_{k+1} = 2\sqrt{b_k} \leq b_k$$, suy ra
  $$x_{2k+3} = \sqrt{x_{2k+2}} + \sqrt{x_{2k+1}} \leq \sqrt{b_{k+1}} + \sqrt{b_k} \leq 2\sqrt{b_k} = b_{k+1}.$$

Mặt khác, bằng quy nạp $$b_k = 4 \cdot \left(\frac{M}{4}\right)^{1/2^k} \to 4$$ khi $$k \to \infty$$. Vì $$4 \leq x_{2k}, x_{2k+1} \leq b_k$$, theo định lý kẹp ta suy ra $$\lim_{n \to \infty} x_n = 4$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 6a (Tự chọn)</summary>

Đặt $$u_1 = \sqrt{6}$$ và $$u_{n+1} = \sqrt{6 + u_n}$$ với $$n \geq 1$$, khi đó $$a_n = 3 - u_n$$. Bằng quy nạp dễ thấy $$0 < u_n < 3$$ và $$(u_n)$$ tăng ngặt, nên $$u_n \to L \in (0, 3]$$ thỏa mãn $$L = \sqrt{6 + L}$$, suy ra $$L = 3$$.

Với mọi $$n \geq 1$$, ta có $$a_n > 0$$ và
$$a_{n+1} = 3 - \sqrt{6 + u_n} = \frac{9 - (6 + u_n)}{3 + \sqrt{6 + u_n}} = \frac{3 - u_n}{3 + u_{n+1}} = \frac{a_n}{3 + u_{n+1}}.$$
Do đó
$$\lim_{n \to \infty} \frac{a_{n+1}}{a_n} = \lim_{n \to \infty} \frac{1}{3 + u_{n+1}} = \frac{1}{6} < 1.$$
Theo tiêu chuẩn tỉ số d'Alembert, chuỗi số $$\sum_{n=1}^{\infty} a_n$$ hội tụ.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 6b (Tự chọn)</summary>

Cố định $$x > 0$$ (với $$x = 0$$ bất đẳng thức hiển nhiên). Với mọi $$t > 0$$, áp dụng bất đẳng thức Cauchy–Schwarz cho $$f$$ trên $$[0, t]$$:
$$\left(\int_0^t f(s)\,ds\right)^2 \leq t \int_0^t f^2(s)\,ds \leq \frac{t^4}{3},$$
tuy nhiên bước này chỉ cho cận $$\frac{t^2}{\sqrt{3}}$$. Để đạt đúng hằng số $$\frac{1}{2}$$, ta đặt $$G(t) = \int_0^t \left(\frac{s^2}{1} - f^2(s)\right) ds = \frac{t^3}{3} - \int_0^t f^2(s)\,ds \geq 0$$ với mọi $$t \geq 0$$.

Sử dụng bất đẳng thức AM–GM $$2 t f(t) \leq t^2 + f^2(t)$$, ta có $$f(t) \leq \frac{t}{2} + \frac{f^2(t)}{2t}$$ với mọi $$t > 0$$. Với mọi $$\varepsilon \in (0, x)$$, tích phân từng phần cho thấy:
$$\int_{\varepsilon}^{x} f(t)\,dt \leq \int_{\varepsilon}^{x} \frac{t}{2}\,dt + \int_{\varepsilon}^{x} \frac{f^2(t)}{2t}\,dt.$$
Đặt $$H(t) = \int_0^t f^2(s)\,ds \leq \frac{t^3}{3}$$, ta tích phân từng phần:
$$\int_{\varepsilon}^{x} \frac{f^2(t)}{2t}\,dt = \left[\frac{H(t)}{2t}\right]_{\varepsilon}^{x} + \int_{\varepsilon}^{x} \frac{H(t)}{2t^2}\,dt \leq \frac{x^2}{6} + \int_{\varepsilon}^{x} \frac{t}{6}\,dt = \frac{x^2}{6} + \frac{x^2 - \varepsilon^2}{12}.$$
Cộng với $$\int_{\varepsilon}^{x} \frac{t}{2}\,dt = \frac{x^2 - \varepsilon^2}{4}$$ rồi cho $$\varepsilon \to 0^+$$, ta thu được:
$$\int_0^x f(t)\,dt \leq \frac{x^2}{4} + \frac{x^2}{6} + \frac{x^2}{12} = \frac{x^2}{2}.$$

</details>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
</style>
