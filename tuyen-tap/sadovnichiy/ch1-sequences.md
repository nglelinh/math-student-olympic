---
layout: page
title: "Chương I — Dãy số và giới hạn (Bài 40–88)"
lang: vi
permalink: /tuyen-tap/sadovnichiy/ch1-sequences/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/sadovnichiy/' | relative_url }}">Sadovnichiy (1978)</a> / <strong>Dãy số &amp; giới hạn</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих олимпиад по математике</em> (V. A. Sadovnichiy, A. S. Podkolzin, 1978) &middot; Chương I &middot; Dãy số và giới hạn (Последовательности и пределы) &middot; 49 bài (40–88)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Mục **Dãy số và giới hạn** (*Последовательности и пределы*) gồm 49 bài toán (đánh số 40–88 trong sách gốc, trang 11–16).

## Đề bài

<div class="textbook-statement" markdown="1">
**Bài 40** *(MVTU, 1977)*. Tìm $$x$$ nếu $$\displaystyle\lim_{n \to \infty} \frac{n^{1975}}{n^x - (n - 1)^x} = \frac{1}{1976}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 41** *(MEIS, 1977)*. Cho $$S_1 = \sqrt{2}$$, $$S_{n+1} = \sqrt{2 + S_n}$$. Chứng minh $$\{S_n\}$$ hội tụ và tìm giới hạn.
</div>

<div class="textbook-statement" markdown="1">
**Bài 42** *(MFI, 1976)*. Tính các giới hạn: (1) $$\displaystyle\lim_{n \to \infty} \cos\frac{x}{2}\cos\frac{x}{4}\cdots\cos\frac{x}{2^n}$$; (2) $$\displaystyle\lim_{n \to \infty} \sin^2\!\bigl(\pi\sqrt{n^2 + n}\bigr)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 43** *(MINKh, 1975)*. Chứng minh dãy $$2,\; 2 + \dfrac{1}{2},\; 2 + \dfrac{1}{2 + \frac{1}{2}},\; \ldots$$ có giới hạn và tìm giới hạn đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 44** *(MINKh, 1977)*. Chứng minh dãy $$a_1 = 0, a_n = \dfrac{a_{n-1} + 3}{4}$$ có giới hạn và tìm giới hạn đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 45** *(MATI, 1977)*. Trên đoạn $$AB$$, đặt $$M_1 = A, M_2 = B$$, và mỗi $$M_{n+1}$$ là trung điểm của $$M_{n-1} M_n$$. Dãy $$\{M_n\}$$ hội tụ về điểm nào?
</div>

<div class="textbook-statement" markdown="1">
**Bài 46** *(MINKh, 1976)*. Trên hyperbol $$xy = 1$$ lấy hai điểm $$A_n, B_n$$ có hoành độ $$\dfrac{n}{n + 1}$$ và $$\dfrac{n + 1}{n}$$. Gọi $$M_n$$ là tâm đường tròn đi qua $$A_n, B_n$$ và đỉnh hyperbol. Tìm $$\lim_{n \to \infty} M_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 47** *(MADI, 1976)*. Tính $$\displaystyle\lim_{n \to \infty} \left(\frac{1}{1\cdot 2\cdot 3} + \frac{1}{2\cdot 3\cdot 4} + \cdots + \frac{1}{n(n+1)(n+2)}\right)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 48** *(MFTI, 1977)*. Tìm $$\displaystyle\lim_{n \to \infty} \sum_{k = n^2}^{(n+1)^2} \frac{1}{\sqrt{k}}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 49** *(UDN, 1976)*. Có tồn tại $$\displaystyle\lim_{n \to \infty} \sin n$$ ($$n \in \mathbb{N}$$) không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 50** *(MTILP, 1977)*. Tính $$\displaystyle\lim_{n \to \infty} \frac{1}{n}\left(\sin\frac{\pi}{n} + \sin\frac{2\pi}{n} + \cdots + \sin\frac{(n - 1)\pi}{n}\right)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 51** *(MISiS, 1976)*. Tính $$\displaystyle\lim_{n \to \infty} \left(\frac{2^{1/n}}{n + 1} + \frac{2^{2/n}}{n + \frac{1}{2}} + \cdots + \frac{2^{n/n}}{n + \frac{1}{n}}\right)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 52** *(MINKh, 1976)*. Cho $$f$$ liên tục và dương trên $$[0, 1]$$. Chứng minh

$$\lim_{n \to \infty} \sqrt[n]{f\!\left(\frac{1}{n}\right)f\!\left(\frac{2}{n}\right)\cdots f\!\left(\frac{n}{n}\right)} = \exp\!\left(\int_0^1 \ln f(x)\,dx\right).$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 53** *(MAI, 1977)*. Với những số thực $$a, b$$ nào thì dãy $$x_0 = a, x_{n+1} = 1 + b x_n$$ hội tụ?
</div>

<div class="textbook-statement" markdown="1">
**Bài 54** *(MOPI, 1976)*. Chứng minh tập $$M = \left\{\dfrac{1}{2} \pm \dfrac{n}{2n + 1} : n \in \mathbb{N}\right\}$$ chỉ có hai điểm tụ là $$0$$ và $$1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 55** *(Mechmat MGU, 1975)*. Cho $$x_1 = x \in [0, 1]$$; với $$n \ge 2$$ đặt $$x_n = \dfrac{1}{2}x_{n-1}$$ nếu $$n$$ chẵn và $$x_n = \dfrac{1 + x_{n-1}}{2}$$ nếu $$n$$ lẻ. Dãy có thể có bao nhiêu điểm tụ?
</div>

<div class="textbook-statement" markdown="1">
**Bài 56**. Điểm $$x = 0$$ có phải là điểm tụ của dãy $$x_n = \sqrt{n}\sin n$$ hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 57** *(MIET, 1975)*. Tính $$\displaystyle\lim_{n \to \infty} \left(\frac{2^3 - 1}{2^3 + 1}\cdot\frac{3^3 - 1}{3^3 + 1}\cdots\frac{n^3 - 1}{n^3 + 1}\right)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 58**. Cho $$x_1 > 0$$, $$x_{n+1} = \dfrac{1}{2}\left(x_n + \dfrac{1}{x_n}\right)$$. Chứng minh tồn tại $$\lim x_n$$ và tìm giới hạn.
</div>

<div class="textbook-statement" markdown="1">
**Bài 59** *(MEI, 1975)*. Cho $$u_1 = b, u_{n+1} = u_n^2 + (1 - 2a)u_n + a^2$$. Với những $$a, b$$ nào dãy hội tụ và giới hạn bằng bao nhiêu?
</div>

<div class="textbook-statement" markdown="1">
**Bài 60** *(MIEI, 1975)*. Cho $$x_0 = 1/3, x_n = 0{,}5 x_{n-1}^2 - 1$$. Tìm $$\lim_{n \to \infty} x_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 61** *(MVTU, 1975)*. Với $$x_0 > 0, a \ge 0$$, chứng minh dãy $$x_{n+1} = \dfrac{x_n(x_n^2 + 3a)}{3x_n^2 + a}$$ hội tụ và tìm giới hạn.
</div>

<div class="textbook-statement" markdown="1">
**Bài 62** *(MISiS, 1977)*. Cho $$x_{k+1} = \dfrac{1}{2}\left(2x_k + \dfrac{a}{x_k^2}\right)$$ ($$a > 0, x_0 > 0$$). (a) Chứng minh dãy hội tụ và tìm giới hạn. (b) Đặt $$z_k = x_k - \sqrt[3]{a}$$ ($$z_1 \ne 0$$); chứng minh $$z_k > 0$$, $$z_{k+1} < \dfrac{2}{3}z_k$$ và $$z_{k+1} < \dfrac{1}{\sqrt[3]{a}} z_k$$ (lưu ý sách in gốc).
</div>

<div class="textbook-statement" markdown="1">
**Bài 63** *(MEI, 1977)*. Cho $$a_1 = 1, a_k = k(a_{k-1} + 1)$$. Tính $$\displaystyle\lim_{n \to \infty} \prod_{k=1}^n \left(1 + \frac{1}{a_k}\right)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 64**. Tính tích vô hạn $$\dfrac{3}{2}\cdot\dfrac{5}{4}\cdot\dfrac{17}{16}\cdots\dfrac{2^{2^n} + 1}{2^{2^n}}\cdots$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 65** *(MAI, 1976)*. Cho $$x_0 = 25, x_n = \arctan x_{n-1}$$. Chứng minh dãy hội tụ và tìm giới hạn.
</div>

<div class="textbook-statement" markdown="1">
**Bài 66** *(MATI, 1976)*. Gọi $$x_1 < x_2 < \cdots$$ là tất cả các nghiệm dương của $$\tan x = x$$. Tìm $$\lim_{n \to \infty} (x_n - x_{n-1})$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 67** *(MISiS, 1975)*. Tìm giới hạn dãy $$y_1 = x, y_{n+1} = a\sin y_n$$ với $$\lvert a \rvert \le \pi/2$$ và $$x \in \mathbb{R}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 68** *(MFTI, 1975)*. Chứng minh $$x = \cos x$$ có duy nhất nghiệm $$x_0$$ và dãy $$x_1 = 20, x_n = \cos x_{n-1}$$ hội tụ về $$x_0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 69**. Tìm $$\displaystyle\lim_{n \to \infty} n\sin(2\pi e\,n!)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 70** *(MADI, 1976)*. Tìm $$\displaystyle\lim_{m \to \infty}\left(\lim_{n \to \infty} \cos^{2n}(\pi m! x)\right)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 71** *(MFTI, 1977)*. Cho $$x_1 \in (0, \pi)$$ và $$x_n = \sin x_{n-1}$$. Chứng minh $$x_n \sim \sqrt{\dfrac{3}{n}}$$ khi $$n \to \infty$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 72** *(MADI, 1976)*. Với $$a > b > 0$$, đặt $$a_1 = \dfrac{a + b}{2}, b_1 = \sqrt{ab}$$ và $$a_{n+1} = \dfrac{a_n + b_n}{2}, b_{n+1} = \sqrt{a_n b_n}$$. Chứng minh hai dãy hội tụ về cùng một giới hạn *(trung bình số học–hình học AGM)*.
</div>

<div class="textbook-statement" markdown="1">
**Bài 73** *(MFTI, 1976)*. Nếu $$\lim x_n = a$$ và $$\lim y_n = b$$, chứng minh $$\dfrac{x_1 y_n + x_2 y_{n-1} + \cdots + x_n y_1}{n} \to ab$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 74**. Trong không gian 3 chiều cho 5 dãy điểm $$\{A_k\}, \{B_k\}, \{C_k\}, \{D_k\}, \{E_k\}$$ sao cho $$A_{k+1}, \ldots, E_{k+1}$$ lần lượt là trung điểm của $$A_k B_k, \ldots, E_k A_k$$. Chứng minh cả 5 dãy hội tụ về cùng một điểm $$O$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 75** *(MIEM, 1976)*. Trên 3 cạnh tam giác viết 3 số $$a_1^{(1)}, a_2^{(1)}, a_3^{(1)}$$; lặp lại thao tác thay mỗi số bởi trung bình cộng hai số kia. Chứng minh cả 3 dãy hội tụ về $$\dfrac{a_1^{(1)} + a_2^{(1)} + a_3^{(1)}}{3}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 76** *(MGPI, 1975)*. Cho $$p$$ nguyên tố, $$a, b \in \mathbb{Z}$$ với $$a^2 + ab - b^2 \not\equiv 0 \pmod{p}$$, $$v_0 = a, v_1 = b, v_{n+1} = v_{n-1} + v_n$$. Chứng minh $$\{v_n \bmod p\}$$ thuần tuần hoàn và chu kỳ không phụ thuộc $$a, b$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 77** *(Mechmat MGU, 1977)*. Cho dãy các số tự nhiên phân biệt $$a_1, a_2, \ldots$$ đều $$\ge 2$$. Chứng minh tồn tại dãy con $$a_{i_k}$$ sao cho $$a_{i_k} > i_k$$ với mọi $$k$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 78** *(MIEM, 1975)*. Cho dãy số dương $$\{a_n\}$$. Chứng minh $$\displaystyle\varlimsup_{n \to \infty} \left(\frac{a_1 + a_{n+1}}{a_n}\right)^n \ge e$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 79**. Cho họ số dương $$\{a_{jk}\}$$ sao cho $$\lim_{k \to \infty} a_{jk} = +\infty$$ với mọi $$j$$. Chứng minh tồn tại dãy $$\{b_k\}$$ sao cho $$b_k \to +\infty$$ và $$\lim_{k \to \infty} b_k / a_{jk} = 0$$ với mọi $$j$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 80** *(STANKIN, 1976)*. Nếu $$\{b_n\}$$ hội tụ, dãy $$c_n = n(b_n - b_{n-1})$$ có thể tiến tới $$\infty$$ hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 81** *(UDN, 1977)*. Tính $$\displaystyle\lim_{n \to +\infty} \sum_{k=1}^{n} \frac{k^3 + 6k^2 + 11k + 5}{(k + 3)!}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 82**. Với $$s > -1$$ cố định, tìm $$\displaystyle\lim_{n \to \infty} \frac{1^s + 2^s + \cdots + n^s}{n^{s+1}}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 83** *(MIIT, 1977)*. Tìm $$\displaystyle\lim_{n \to \infty} \bigl\{(2 + \sqrt{3})^n\bigr\}$$ (phần lẻ).
</div>

<div class="textbook-statement" markdown="1">
**Bài 84** *(Mechmat MGU, 1977)*. Cho dãy thực $$\{f_n\}$$ thỏa mãn

$$\lim_{n \to \infty} \frac{f_{n+1} f_n - f_{n-1} f_{n+2}}{f_{n+1}^2 - f_n f_{n+2}} = \alpha + \beta, \qquad \lim_{n \to \infty} \frac{f_n^2 - f_{n-1} f_{n+1}}{f_{n+1}^2 - f_n f_{n+2}} = \alpha\beta \quad (\lvert \alpha \rvert < \lvert \beta \rvert).$$

Chứng minh $$\lim_{n \to \infty} \dfrac{f_n}{f_{n+1}} = \alpha$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 85** *(MEI, 1975)*. Cho dãy $$\{x_n\}$$ thỏa mãn $$0 \le x_{m+n} \le x_n + x_m$$ với mọi $$m, n$$. Chứng minh $$\{x_n / n\}$$ hội tụ *(bổ đề Fekete)*.
</div>

<div class="textbook-statement" markdown="1">
**Bài 86** *(Mechmat MGU, 1976)*. Cho hàm thực $$f$$ khả vi, tuần hoàn chu kỳ $$1$$ với $$\lvert f'(x) \rvert < 1$$. Đặt $$p(x) = x + f(x)$$. Chứng minh $$\displaystyle\lim_{n \to \infty} \frac{x + p(x) + p(p(x)) + \cdots + p^{\circ (n-1)}(x)}{n^2}$$ tồn tại và không phụ thuộc $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 87** *(Mechmat MGU, 1976)*. Chứng minh $$\displaystyle\lim_{n \to \infty} \left(1 + n + \frac{n^2}{2!} + \cdots + \frac{n^n}{n!}\right)e^{-n} = \frac{1}{2}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 88** *(Mechmat MGU, 1975)*. Cho $$A_0 = 1, A_{n+1} = A_n - \dfrac{A_n^2}{1975}$$. Tính $$A_{1975}$$ với sai số tương đối không quá $$1\%$$.
</div>

## Đáp số &amp; gợi ý (chọn lọc)

<div class="textbook-solution" markdown="1">
**Bài 40**: $$x = 1976$$. &emsp; **Bài 41**: $$2$$. &emsp; **Bài 42**: (1) $$\dfrac{\sin x}{x}$$ ($$= 1$$ khi $$x = 0$$); (2) $$1$$. &emsp; **Bài 43**: $$1 + \sqrt{2}$$. &emsp; **Bài 44**: $$1$$. &emsp; **Bài 45**: Điểm $$M$$ chia $$AB$$ theo tỉ lệ $$AM : MB = 2 : 1$$. &emsp; **Bài 47**: $$\dfrac{1}{4}$$. &emsp; **Bài 48**: $$2$$. &emsp; **Bài 50**: $$\dfrac{2}{\pi}$$. &emsp; **Bài 51**: $$\dfrac{1}{\ln 2}$$. &emsp; **Bài 57**: $$\dfrac{2}{3}$$. &emsp; **Bài 58**: $$1$$. &emsp; **Bài 60**: $$1 - \sqrt{3}$$. &emsp; **Bài 61**: $$\sqrt{a}$$. &emsp; **Bài 64**: $$2$$ (nhân tử và mẫu với $$1 - \frac{1}{2} = \frac{1}{2}$$). &emsp; **Bài 65**: $$0$$. &emsp; **Bài 66**: $$\pi$$. &emsp; **Bài 69**: $$2\pi$$. &emsp; **Bài 81**: $$\dfrac{7}{6}e$$ (kiểm tra tổng rút gọn). &emsp; **Bài 82**: $$\dfrac{1}{s + 1}$$. &emsp; **Bài 83**: $$1$$. &emsp; **Bài 88**: $$\approx \dfrac{1}{2}$$.
</div>

</article>
