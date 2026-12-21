---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2015, Giải tích Bảng A"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2015-giai-tich-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2015, Giải tích Bảng A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên toàn quốc lần thứ 23, Trường Đại học Kinh tế – Đại học Huế, 13–19/4/2015 &middot; Đề thi chính thức &middot; Giải tích, Bảng A &middot; 5 bài (180 phút)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Đề thi Giải tích Bảng A kỳ thi lần thứ 23 gồm 5 bài (thời gian làm bài 180 phút). Nguồn: [Kỷ yếu OTSV 2015 (Hội Toán học Việt Nam)](https://www.vms.org.vn/storage/attachments/OTSV2015_Ky_yeu.pdf).

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho dãy số $$(a_n)$$ được xác định bởi công thức truy hồi:
$$2 a_{n+1} - 2 a_n + a_n^2 = 0, \qquad n = 0, 1, 2, \dots$$
1. Chứng minh rằng $$(a_n)$$ là một dãy đơn điệu.
2. Biết $$a_0 = 1$$, hãy tìm $$\lim_{n \to \infty} a_n$$.
3. Tìm điều kiện của $$a_0$$ để dãy $$(a_n)$$ có giới hạn hữu hạn. Trong trường hợp này, hãy tìm $$\lim_{n \to \infty} n a_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$\alpha, \beta$$ là hai số thực bất kỳ mà $$\lvert \alpha \rvert \neq \lvert \beta \rvert$$. Tìm tất cả các hàm $$f : \mathbb{R} \to \mathbb{R}$$ liên tục tại $$0$$ và thỏa mãn phương trình
$$f(\alpha x) = f(\beta x) + x^2$$
với mọi $$x \in \mathbb{R}$$. Có tồn tại hàm $$f$$ thỏa mãn các điều kiện nói trên không nếu $$\lvert \alpha \rvert = \lvert \beta \rvert$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$f$$ là một hàm nhận giá trị thực, xác định và liên tục trên $$[0, 1]$$. Chứng minh rằng tồn tại các số $$x_1, x_2, x_3 \in (0, 1)$$ sao cho
$$\frac{f(x_1)}{4 x_1} + \frac{f(x_2)}{6 x_2^2} = f(x_3).$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$f : [0, \infty) \to [0, \infty)$$ là một hàm liên tục. Biết rằng tồn tại giới hạn
$$\lim_{x \to \infty} f(x) \int_0^x (f(t))^2\,dt = a \in (0, \infty),$$
hãy tìm $$\lim_{x \to \infty} \sqrt[3]{x}\, f(x)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$(a_n)$$ là một dãy đơn điệu giảm, không âm, sao cho chuỗi $$\sum_{n=1}^\infty a_n$$ hội tụ. Chứng minh rằng chuỗi $$\sum_{n=1}^\infty n(a_n - a_{n+1})$$ cũng hội tụ.
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Hướng dẫn giải Bài 1</summary>

1. Ta có $$a_{n+1} - a_n = -\frac{a_n^2}{2} \leq 0$$ với mọi $$n \geq 0$$, nên $$(a_n)$$ là dãy đơn điệu không tăng.
2. Khi $$a_0 = 1$$, viết $$a_{n+1} = a_n\left(1 - \frac{a_n}{2}\right)$$. Bằng quy nạp ta có $$0 < a_n \leq 1$$ với mọi $$n$$. Vì dãy giảm và bị chặn dưới bởi $$0$$ nên tồn tại $$L = \lim_{n \to \infty} a_n \geq 0$$. Chuyển qua giới hạn thu được $$2L - 2L + L^2 = 0 \implies L = 0$$.
3. Nếu $$a_0 < 0$$ thì $$a_n \leq a_0 < 0$$ nên $$a_{n+1} - a_n \leq -\frac{a_0^2}{2} < 0 \implies a_n \to -\infty$$. Nếu $$a_0 > 2$$ thì $$a_1 = a_0(1 - a_0/2) < 0$$, quay về trường hợp trên nên $$a_n \to -\infty$$. Nếu $$a_0 \in \{0, 2\}$$ thì $$a_n = 0$$ với mọi $$n \geq 1$$, nên $$\lim_{n \to \infty} n a_n = 0$$. Nếu $$0 < a_0 < 2$$ thì $$0 < a_n < 2$$ với mọi $$n$$ và $$a_n \to 0$$; khi đó
$$\frac{1}{a_{n+1}} - \frac{1}{a_n} = \frac{1}{a_n(1 - a_n/2)} - \frac{1}{a_n} = \frac{1}{2 - a_n} \to \frac{1}{2}.$$
Theo định lý Stolz–Cesàro, $$\lim_{n \to \infty} \frac{1}{n a_n} = \frac{1}{2} \implies \lim_{n \to \infty} n a_n = 2$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 2</summary>

Đặt $$g(x) = f(x) - \frac{x^2}{\alpha^2 - \beta^2}$$ (với $$\lvert \alpha \rvert \neq \lvert \beta \rvert$$). Khi đó $$g$$ liên tục tại $$0$$ và thỏa mãn $$g(\alpha x) = g(\beta x)$$ với mọi $$x \in \mathbb{R}$$.
- Không mất tổng quát giả sử $$\lvert \alpha \rvert > \lvert \beta \rvert$$ (nếu ngược lại đổi vai trò $$\alpha, \beta$$). Đặt $$q = \frac{\beta}{\alpha}$$ ($$\lvert q \rvert < 1$$), ta có $$g(x) = g(qx) = \cdots = g(q^n x)$$ với mọi $$n \geq 1$$. Cho $$n \to \infty$$ và dùng tính liên tục tại $$0$$ cho $$g(x) = g(0) = c$$.
Vậy mọi nghiệm có dạng **$$f(x) = c + \frac{x^2}{\alpha^2 - \beta^2}$$** (với $$c \in \mathbb{R}$$ tùy ý).

Khi $$\lvert \alpha \rvert = \lvert \beta \rvert$$: **không tồn tại** hàm $$f$$ thỏa mãn. Nếu $$\alpha = \beta$$ thì $$0 = x^2$$ với mọi $$x$$, vô lý. Nếu $$\alpha = -\beta$$ thì đặt $$F(x) = f(\alpha x)$$ ta có $$F(x) - F(-x) = x^2$$; thay $$x$$ bởi $$-x$$ và cộng lại cho $$0 = 2x^2$$, vô lý.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 3</summary>

Đặt $$F(x) = \int_0^x f(t)\,dt$$ khả vi liên tục trên $$[0, 1]$$ với $$F(0) = 0$$ và $$F'(x) = f(x)$$.
- Áp dụng định lý Lagrange cho $$F$$ trên $$[0, 1]$$: tồn tại $$x_3 \in (0, 1)$$ sao cho $$F(1) - F(0) = f(x_3)$$.
- Áp dụng định lý giá trị trung bình Cauchy cho $$F(x)$$ và $$x^2$$ trên $$[0, 1]$$: tồn tại $$x_1 \in (0, 1)$$ sao cho $$\frac{F(1)}{1} = \frac{f(x_1)}{2 x_1}$$.
- Áp dụng định lý Cauchy cho $$F(x)$$ và $$x^3$$ trên $$[0, 1]$$: tồn tại $$x_2 \in (0, 1)$$ sao cho $$\frac{F(1)}{1} = \frac{f(x_2)}{3 x_2^2}$$.

Cộng hai đẳng thức sau rồi chia cho $$2$$ thu được
$$\frac{f(x_1)}{4 x_1} + \frac{f(x_2)}{6 x_2^2} = F(1) = f(x_3).$$

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 4</summary>

Đặt $$F(x) = \int_0^x (f(t))^2\,dt$$, ta có $$F'(x) = (f(x))^2 \geq 0$$ và giả thiết viết thành $$F'(x) (F(x))^2 = \bigl(f(x) F(x)\bigr)^2 \to a^2 > 0$$ khi $$x \to \infty$$.

Từ đó $$\frac{d}{dx}\bigl[(F(x))^3\bigr] = 3 (F(x))^2 F'(x) \to 3 a^2 > 0$$ khi $$x \to \infty$$. Vì vậy $$(F(x))^3 \to \infty$$, và theo quy tắc L'Hôpital:
$$\lim_{x \to \infty} \frac{(F(x))^3}{x} = \lim_{x \to \infty} 3 (F(x))^2 F'(x) = 3 a^2 \implies \lim_{x \to \infty} \frac{F(x)}{\sqrt[3]{x}} = \sqrt[3]{3 a^2}.$$
Chia giới hạn ban đầu $$f(x) F(x) \to a$$ cho $$\frac{F(x)}{\sqrt[3]{x}} \to \sqrt[3]{3 a^2}$$ thu được
$$\lim_{x \to \infty} \sqrt[3]{x}\, f(x) = \frac{a}{\sqrt[3]{3 a^2}} = \sqrt[3]{\frac{a}{3}}.$$

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 5</summary>

Do $$(a_n)$$ giảm và không âm, các số hạng $$n(a_n - a_{n+1}) \geq 0$$. Xét tổng riêng thứ $$N$$:
$$S_N = \sum_{n=1}^N n(a_n - a_{n+1}) = \sum_{n=1}^N a_n - N a_{N+1} \leq \sum_{n=1}^N a_n \leq \sum_{n=1}^\infty a_n < \infty.$$
Vì dãy tổng riêng $$(S_N)$$ tăng và bị chặn trên nên chuỗi $$\sum_{n=1}^\infty n(a_n - a_{n+1})$$ hội tụ. (Hơn nữa vì $$N a_{N+1} \to 0$$, tổng của chuỗi đúng bằng $$\sum_{n=1}^\infty a_n$$.)

</details>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
</style>
