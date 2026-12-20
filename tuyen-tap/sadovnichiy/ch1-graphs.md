---
layout: page
title: "Chương I — Đồ thị hàm số (Bài 1–13)"
lang: vi
permalink: /tuyen-tap/sadovnichiy/ch1-graphs/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/sadovnichiy/' | relative_url }}">Sadovnichiy (1978)</a> / <strong>Đồ thị</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих олимпиад по математике</em> (V. A. Sadovnichiy, A. S. Podkolzin, 1978) &middot; Chương I &middot; Đồ thị (Графики) &middot; 13 bài (1–13)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Mục **Đồ thị hàm số** (*Графики*) mở đầu Chương I của tuyển tập Sadovnichiy &amp; Podkolzin (1978), gồm 13 bài toán (trang 7–8) về hàm giới hạn, hàm lượng giác ngược, tích phân phụ thuộc cận và đường cong ẩn.

## Đề bài

<div class="textbook-statement" markdown="1">
**Bài 1** *(MTILP, 1977)*. Dựng đồ thị hàm số $$y = \displaystyle\lim_{n \to \infty} \sin^{2n} x$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2** *(MAI, 1976)*. Vẽ đồ thị hàm số $$f(x) = e^{\log_{\sqrt{e}} (\sin x + \cos x)}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3** *(MAMI, 1977)*. Dựng đồ thị hàm số

$$f(x) = \begin{cases} \lvert x \rvert^{1/\lvert x \rvert}, & x \ne 0, \\ 1, & x = 0. \end{cases}$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4** *(MIIX, 1977)*. Dựng đồ thị hàm số $$y = \displaystyle\lim_{\alpha \to +\infty} \frac{x}{1 + x^2 - e^{\alpha x}}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5** *(MESI, 1975)*. Dựng đồ thị hàm số $$y = \displaystyle\lim_{n \to \infty} \sqrt[n]{1 + x^n + (x^2/2)^n}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6** *(MIIGAiK, 1977)*. Dựng đồ thị hàm số $$y = \dfrac{x^2}{\lvert x \rvert + e^{1/x}}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7** *(STANKIN, 1977)*. Dựng đồ thị hàm số $$y = \cos(2\arccos x)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 8** *(MIIT, 1977)*. Dựng đồ thị hàm số $$y = \tan(3\arctan x)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 9** *(MAMI, 1975)*. Dựng đồ thị hàm số $$y = \displaystyle\lim_{n \to \infty} (x - 1)\arctan(x^n)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 10** *(STANKIN, 1977)*. Chứng minh hàm số $$y = \left(1 + \dfrac{1}{x}\right)^x$$ tăng trên $$x > 0$$ và dựng đồ thị của nó với $$x > 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 11** *(MINKh, 1976)*. Dựng đồ thị hàm số $$y = x^x$$ ($$x > 0$$).
</div>

<div class="textbook-statement" markdown="1">
**Bài 12** *(MIIGA, 1976)*. Dựng đồ thị hàm số $$f(x) = \displaystyle\int_1^x \frac{e^t}{t}\,dt$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 13** *(MEIS, 1977)*. Dựng đường cong cho bởi phương trình $$x^3 + y^3 - 3xy = 0$$ *(lá Descartes)*.
</div>

## Lời giải (các bài lẻ)

<div class="textbook-solution" markdown="1">
**Bài 1**. Với $$x = \dfrac{\pi}{2} + k\pi$$ ($$k \in \mathbb{Z}$$), $$\sin^2 x = 1$$ nên $$y = 1$$. Với mọi $$x$$ khác, $$0 \le \sin^2 x < 1$$ nên $$y = 0$$. Đồ thị gồm trục $$Ox$$ bị đục lỗ tại $$\dfrac{\pi}{2} + k\pi$$ và các điểm cô lập $$\left(\dfrac{\pi}{2} + k\pi, 1\right)$$.
</div>

<div class="textbook-solution" markdown="1">
**Bài 3**. Hàm chẵn, liên tục tại $$x = 0$$? Không: khi $$x \to 0$$, $$\lvert x \rvert^{1/\lvert x \rvert} = e^{\frac{\ln \lvert x \rvert}{\lvert x \rvert}} \to 0$$, nên $$f$$ gián đoạn khử được tại $$0$$ ($$f(0) = 1$$). Với $$x > 0$$, $$f'(x) = f(x)\dfrac{1 - \ln x}{x^2}$$: tăng trên $$(0, e)$$, đạt cực đại $$f(e) = e^{1/e}$$ tại $$x = e$$, giảm trên $$(e, +\infty)$$ về tiệm cận ngang $$y = 1$$. Lấy đối xứng qua $$Oy$$ cho $$x < 0$$.
</div>

<div class="textbook-solution" markdown="1">
**Bài 5**. Xét $$x \ge 0$$ (theo giới hạn căn bậc $$n$$ của tổng lũy thừa dương): $$y = \max(1, x, x^2/2)$$. So sánh: $$1$$ lớn nhất trên $$[0, 1]$$; $$x$$ lớn nhất trên $$[1, 2]$$; $$x^2/2$$ lớn nhất trên $$[2, +\infty)$$. (Trên miền $$x < 0$$ biểu thức gốc chỉ xác định rõ với $$n$$ lẻ hoặc theo giá trị tuyệt đối tùy quy ước.)
</div>

<div class="textbook-solution" markdown="1">
**Bài 7**. Miền xác định $$[-1, 1]$$. Đặt $$\theta = \arccos x \in [0, \pi]$$, ta có $$y = \cos 2\theta = 2\cos^2\theta - 1 = 2x^2 - 1$$ trên đoạn $$[-1, 1]$$.
</div>

<div class="textbook-solution" markdown="1">
**Bài 9**. Với $$\lvert x \rvert < 1$$, $$x^n \to 0 \implies y = 0$$. Với $$x = 1$$, $$y = 0$$. Với $$x > 1$$, $$x^n \to +\infty \implies y = \dfrac{\pi}{2}(x - 1)$$. Với $$x = -1$$, $$\arctan((-1)^n)$$ dao động nên không có giới hạn. Với $$x < -1$$, $$\arctan(x^n)$$ cũng dao động giữa $$\pm\dfrac{\pi}{2}$$ nên không có giới hạn.
</div>

<div class="textbook-solution" markdown="1">
**Bài 11**. Với $$x > 0$$, $$y = e^{x\ln x}$$, $$y' = x^x(1 + \ln x)$$. Hàm giảm trên $$(0, 1/e)$$, đạt cực tiểu $$y(1/e) = e^{-1/e}$$ tại $$x = 1/e$$, tăng ngặt lên $$+\infty$$ trên $$(1/e, +\infty)$$, và $$\lim_{x \to 0+} x^x = 1$$.
</div>

<div class="textbook-solution" markdown="1">
**Bài 13**. Đường cong **lá Descartes** (folium of Descartes): nhận $$y = x$$ làm trục đối xứng, có điểm tự cắt (nút) tại gốc $$(0, 0)$$ với hai tiếp tuyến $$Ox$$ và $$Oy$$, đi qua đỉnh $$(3/2, 3/2)$$ (tại đó tiếp tuyến $$x + y = 3$$), tạo vòng khép kín ở góc phần tư I và nhận đường thẳng $$x + y + 1 = 0$$ làm tiệm cận xiên ở góc phần tư II và IV. Tham số hóa: $$x = \dfrac{3t}{1 + t^3}$$, $$y = \dfrac{3t^2}{1 + t^3}$$ ($$t \ne -1$$).
</div>

</article>
