---
layout: page
title: "Chương 7: Giải tích III (Hàm liên tục, Khả vi & Giới hạn) — Tài liệu ôn luyện IMC"
lang: vi
permalink: /tuyen-tap/imc-training/ch07-analysis-3/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">Tài liệu ôn luyện IMC</a> / <strong>Chương 7: Giải tích III</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chương 7 &middot; Trang 55–64
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Chúng ta tiếp tục phần giải tích thực bằng cách chuyển sự chú ý từ các dãy số riêng lẻ sang nghiên cứu các lớp hàm số khác nhau. Rất nhiều bài toán IMC xoay quanh hàm liên tục, hàm khả vi, tích phân và bất đẳng thức; dưới đây ta hệ thống lại những kết quả quan trọng nhất trước khi bước vào loạt bài tập phong phú.

## 7.1 Hàm liên tục

Bạn đọc cần ghi nhớ các định lý cơ bản sau từ học phần giải tích thực đầu tiên.

**Mệnh đề 7.1 (Định lý giá trị trung gian).** *Cho $$f : U \subset \mathbb{R} \to \mathbb{R}$$ là một hàm liên tục. Nếu $$U$$ liên thông thì $$f(U)$$ cũng liên thông.*

**Mệnh đề 7.2 (Định lý Weierstrass).** *Cho $$f : C \to \mathbb{R}$$ là một hàm liên tục với $$C$$ là tập compact. Khi đó $$f$$ đạt cả giá trị lớn nhất lẫn giá trị nhỏ nhất trên $$C$$.*

Đôi khi ta cần một phiên bản mạnh hơn của tính liên tục để rút ra kết luận mong muốn.

**Định nghĩa 7.3.** *Ta nói hàm số $$f : \mathbb{R} \to \mathbb{R}$$ là* liên tục đều *nếu với mọi $$\epsilon > 0$$, tồn tại $$\delta > 0$$ sao cho với mọi $$x, y \in \mathbb{R}$$, ta có*

$$\lvert x - y \rvert < \delta \implies \lvert f(x) - f(y) \rvert < \epsilon.$$

Đôi khi tính liên tục đều có sẵn miễn phí:

**Mệnh đề 7.4.** *Cho $$A, B \subset \mathbb{R}$$ và $$f : A \to B$$ là một hàm liên tục. Giả sử $$A$$ compact. Khi đó $$f$$ liên tục đều.*

Hàm liên tục luôn khả tích — một tính chất rất hữu dụng cần nhớ. Tuy nhiên, không phải mọi hàm khả tích đều liên tục. Ta ghi nhận thêm một kết quả hữu ích về việc đổi thứ tự lấy tích phân đối với hàm nhiều biến.

**Mệnh đề 7.5 (Fubini).** *Cho hai khoảng $$I, J \subset \mathbb{R}$$ và hàm $$f : I \times J \to \mathbb{R}$$ sao cho*

$$\int_I \int_J \lvert f(x, y) \rvert \, dy \, dx < \infty,$$

*thì ta có*

$$\int_I \int_J f(x, y) \, dy \, dx = \int_J \int_I f(x, y) \, dx \, dy.$$

## 7.2 Hàm khả vi

Nhắc lại rằng hàm số $$f : \mathbb{R} \to \mathbb{R}$$ được gọi là *khả vi* tại điểm $$x \in \mathbb{R}$$ nếu giới hạn

$$\lim_{h \to 0} \frac{f(x + h) - f(x)}{h}$$

tồn tại và hữu hạn. Đạo hàm có vô số ứng dụng trong các bài toán giải tích thực. Bổ đề sau rất quen thuộc từ bậc phổ thông.

**Bổ đề 7.6.** *Cho $$f : (a, b) \to \mathbb{R}$$ khả vi. Giả sử $$f$$ đạt cực đại hoặc cực tiểu địa phương tại $$x \in (a, b)$$. Khi đó $$f'(x) = 0$$.*

Cần đặc biệt lưu ý rằng đạo hàm của một hàm khả vi không nhất thiết phải liên tục. Tuy vậy, nó vẫn thỏa mãn một phiên bản rất hữu ích của định lý giá trị trung gian.

**Mệnh đề 7.7 (Định lý Darboux).** *Cho $$A \subset \mathbb{R}$$ mở và $$f : A \to \mathbb{R}$$ khả vi trên $$A$$. Với mọi đoạn $$[a, b] \subset A$$ và mọi $$y \in \mathbb{R}$$ thỏa mãn $$f'(a) < y < f'(b)$$, tồn tại $$x \in (a, b)$$ sao cho $$f'(x) = y$$.*

**Mệnh đề 7.8 (Định lý Rolle / Lagrange).** *Cho $$f : [a, b] \to \mathbb{R}$$ liên tục trên $$[a, b]$$ và khả vi trên $$(a, b)$$. Khi đó tồn tại $$c \in (a, b)$$ sao cho*

$$f'(c) = \frac{f(b) - f(a)}{b - a}.$$

Đặc biệt, nếu $$f(b) = f(a)$$ thì tồn tại $$c \in (a, b)$$ sao cho $$f'(c) = 0$$. Bằng cách chọn khéo léo hàm $$f$$, định lý này có thể chứng minh sự tồn tại của những điểm thỏa mãn các phương trình rất ấn tượng. Một định lý khác cũng thường mang lại hiệu quả tương tự là định lý Taylor.

**Định lý 7.9 (Định lý Taylor).** *Cho $$k \in \mathbb{N}$$ và $$f : \mathbb{R} \to \mathbb{R}$$ là hàm khả vi $$k + 1$$ lần. Với mọi $$a, x \in \mathbb{R}$$, tồn tại $$c$$ nằm giữa $$a$$ và $$x$$ sao cho*

$$f(x) = f(a) + f'(a)(x - a) + \frac{f''(a)}{2!}(x - a)^2 + \dots + \frac{f^{(k)}(a)}{k!}(x - a)^k + \frac{f^{(k+1)}(c)}{(k + 1)!}(x - a)^{k+1}.$$

Một công cụ rất tiện lợi để tính giới hạn là quy tắc l'Hôpital.

**Mệnh đề 7.10 (Quy tắc l'Hôpital).** *Cho $$f$$ và $$g$$ là hai hàm khả vi trên $$S \subset \mathbb{R}$$ sao cho giới hạn*

$$L = \lim_{x \to s} \frac{f'(x)}{g'(x)}$$

*tồn tại với $$s \in \overline{S} \cap \{\pm\infty\}$$ (ghi chú: bản gốc ghi $$s \in S \cap \{\pm\infty\}$$). Khi đó, nếu $$\lim_{x \to s} f(x) = \lim_{x \to s} g(x) = 0$$ hoặc $$\lim_{x \to s} \lvert g(x) \rvert = \infty$$ thì*

$$\lim_{x \to s} \frac{f(x)}{g(x)} = L.$$

## 7.3 Giới hạn và hàm số

Định lý sau hẳn đã rất quen thuộc với bạn đọc.

**Định lý 7.11 (Định lý cơ bản của Giải tích).** *Cho $$f : [a, b] \to \mathbb{R}$$ là hàm liên tục. Định nghĩa hàm $$F : [a, b] \to \mathbb{R}$$ bởi*

$$F(x) = \int_a^x f(t) \, dt.$$

*Khi đó $$F$$ liên tục trên $$[a, b]$$ và khả vi trên $$(a, b)$$, thỏa mãn $$F'(x) = f(x)$$.*

Lưu ý rằng $$F'$$ và $$f$$ có thể không còn trùng nhau nếu $$f$$ không liên tục, nhưng ngay cả trong trường hợp đó $$F$$ vẫn liên tục.

Một số bài tập không chỉ xét giới hạn của dãy số mà còn xét giới hạn của dãy hàm. Có nhiều dạng hội tụ khác nhau cho một dãy hàm.

**Định nghĩa 7.12.** *Cho $$A \subset \mathbb{R}$$ và dãy hàm $$f_n : A \to \mathbb{R}$$ với mọi $$n \in \mathbb{N}$$. Ta nói dãy hàm này* hội tụ từng điểm *về hàm $$f : A \to \mathbb{R}$$ nếu với mỗi $$x \in A$$, ta có*

$$\lim_{n \to \infty} f_n(x) = f(x).$$

*Ta nói $$(f_n)$$* hội tụ đều *về $$f$$ nếu với mọi $$\epsilon > 0$$, tồn tại $$N \in \mathbb{N}$$ sao cho với mọi $$n \geqslant N$$ và mọi $$x \in A$$, ta có $$\lvert f_n(x) - f(x) \rvert < \epsilon$$.*

Mệnh đề dưới đây cho thấy vì sao hội tụ đều hữu ích và thường được ưu tiên hơn hội tụ từng điểm.

**Mệnh đề 7.13.** *Cho $$(f_n)$$ là dãy các hàm số $$A \to \mathbb{R}$$ trên tập $$A \subset \mathbb{R}$$. Nếu mọi $$f_n$$ đều liên tục và $$(f_n)$$ hội tụ đều về $$f : A \to \mathbb{R}$$ thì $$f$$ cũng liên tục.*

Cần tránh nghĩ rằng hàm liên tục lúc nào cũng "đẹp". Có nhiều phản ví dụ rất kỳ lạ và phức tạp, chẳng hạn như "cầu thang Quỷ" (Devil's Staircase). Để xem thêm, bạn đọc có thể tham khảo cuốn *Counterexamples in Analysis* của B. R. Gelbaum và J. M. H. Olmsted. Cuối cùng, ta có định lý hội tụ bị chặn.

**Định lý 7.14 (Định lý hội tụ bị chặn Lebesgue).** *Cho các hàm $$f_n(x)$$ ($$n \geqslant 1$$) và $$g(x)$$ trên $$[a, b]$$ sao cho $$\lvert f_n(x) \rvert \leqslant g(x)$$ với mọi $$n$$ và mọi $$x \in [a, b]$$. Giả sử*

$$\int_a^b g(x) \, dx < \infty$$

*và giới hạn từng điểm $$\lim_{n \to \infty} f_n(x)$$ tồn tại với mọi $$x \in [a, b]$$. Khi đó*

$$\lim_{n \to \infty} \int_a^b f_n(x) \, dx = \int_a^b \lim_{n \to \infty} f_n(x) \, dx.$$

---

## 7.4 Ví dụ minh họa

**Ví dụ 7.15.** Cho hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ có tính chất tồn tại $$x \in \mathbb{R}$$ sao cho $$f(f(x)) = x$$. Chứng minh rằng tồn tại $$y \in \mathbb{R}$$ sao cho $$f(y) = y$$.

*Lời giải.* Giả sử ngược lại rằng $$f(y) \neq y$$ với mọi $$y \in \mathbb{R}$$. Do $$f$$ liên tục nên hoặc $$f(y) > y$$ với mọi $$y \in \mathbb{R}$$, hoặc $$f(y) < y$$ với mọi $$y \in \mathbb{R}$$. Trong trường hợp thứ nhất, ta suy ra $$x = f(f(x)) > f(x) > x$$, mâu thuẫn. Trường hợp thứ hai cũng dẫn đến mâu thuẫn hoàn toàn tương tự. $$\triangle$$

**Ví dụ 7.16.** Cho hàm $$f : [0, 1] \to \mathbb{R}$$ liên tục trên $$[0, 1]$$, khả vi trên $$(0, 1)$$ và thỏa mãn $$f(0) = 0 = f(1)$$. Chứng minh rằng với mọi $$\alpha \in \mathbb{R}$$, tồn tại $$c \in (0, 1)$$ sao cho

$$f'(c) + \alpha f(c) = 0.$$

*Lời giải.* Xét hàm $$g(x) = e^{\alpha x} f(x)$$. Ta có $$g(0) = 0 = g(1)$$, nên áp dụng định lý Rolle cho $$g$$ ta tìm được $$c \in (0, 1)$$ sao cho

$$g'(c) = 0 \iff e^{\alpha c} f'(c) + \alpha e^{\alpha c} f(c) = 0 \iff f'(c) + \alpha f(c) = 0;$$

điều này hoàn tất chứng minh. $$\triangle$$

---

## 7.5 Bài tập

**Bài 7.1.** Chứng minh rằng mọi hàm liên tục $$f : [0, 1] \to \mathbb{R}$$ có ít nhất một không điểm đều phải có không điểm nhỏ nhất và không điểm lớn nhất.

**Bài 7.2.** Cho $$a < b$$ là hai số thực và hàm liên tục $$f : [a, b] \to [a, b]$$. Chứng minh rằng tồn tại $$c \in [a, b]$$ sao cho $$f(c) = c$$.

**Bài 7.3.** Cho các số thực $$a_0, \dots, a_n$$ thỏa mãn

$$\frac{a_0}{1} + \frac{a_1}{2} + \dots + \frac{a_n}{n + 1} = 0.$$

Chứng minh rằng đa thức $$p(x) = a_n x^n + \dots + a_1 x + a_0$$ có ít nhất một nghiệm thực.

**Bài 7.4.** Tìm hai hàm số khả vi liên tục khác hằng $$f, g : [-1, 1] \to \mathbb{R}$$ thỏa mãn $$(f + g)^2 = f^2 + g^2$$. Chứng minh rằng hai hàm như vậy cũng thỏa mãn $$(f \cdot g)' = f' \cdot g'$$. Có thể tìm thêm các hàm thỏa mãn

$$\int_0^x f(t) \, dt \cdot \int_0^x g(t) \, dt = \int_0^x f(t)g(t) \, dt \qquad \text{với mọi } x \in [0, 1]$$

hay không?

**Bài 7.5.** Cho hàm $$f : [0, 1] \to \mathbb{R}$$ liên tục trên $$[0, 1]$$, khả vi trên $$(0, 1)$$ và thỏa mãn $$f(0) = 0 = f(1)$$. Chứng minh rằng với mọi $$\alpha \in \mathbb{R}$$, tồn tại $$c \in (0, 1)$$ sao cho

$$f'(c) + \alpha f(c)\tan(c) = 0.$$

**Bài 7.6.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ khả vi. Chứng minh rằng tồn tại $$x \in \mathbb{R} \setminus \{0, 1\}$$ sao cho

$$f'(x) = \left(\frac{2}{1 - x} - \frac{2}{x}\right) f(x).$$

**Bài 7.7.** Cho hàm liên tục $$f : [0, 1] \to [0, 1]$$ sao cho $$f(f(f(x))) = x$$ với mọi $$x \in [0, 1]$$. Chứng minh rằng $$f(x) = x$$ với mọi $$x \in [0, 1]$$.

**Bài 7.8.** Cho hàm khả vi $$f : [0, 1] \to [0, 1]$$ sao cho $$\lvert f'(x) \rvert \neq 1$$ với mọi $$x \in [0, 1]$$. Chứng minh rằng tồn tại duy nhất $$\alpha, \beta \in [0, 1]$$ sao cho $$f(\alpha) = \alpha$$ và $$f(\beta) = 1 - \beta$$.

**Bài 7.9.** Cho hàm liên tục $$f : [0, 1] \to \mathbb{R}$$ thỏa mãn $$f(0) = f(1)$$. Chứng minh rằng với mọi $$n \in \mathbb{N}$$, tồn tại $$x \in [0, 1 - 1/n]$$ sao cho $$f(x) = f(x + 1/n)$$.

**Bài 7.10.** Cho hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$\lim_{x \to \infty} f(x) = \lim_{x \to \infty} f'(x) = 0 \qquad \text{và} \qquad \lim_{x \to \infty} \frac{f''(x)}{f'(x)} = 2.$$

Tính $$\lim_{x \to \infty} f'(x)/f(x)$$.

**Bài 7.11.** Cho $$f(x) = e^{x^2}$$. Tìm một khoảng $$(a, b)$$ và một hàm $$g : (a, b) \to \mathbb{R}$$ sao cho $$(f \cdot g)' = f' \cdot g'$$ trên $$(a, b)$$.

**Bài 7.12.** Cho $$f : (a, b) \to \mathbb{R}$$ là một hàm lồi bị chặn, tức là với mọi $$x, y \in (a, b)$$, ta có

$$f\left(\frac{x + y}{2}\right) \leqslant \frac{f(x) + f(y)}{2}.$$

Chứng minh rằng $$f$$ liên tục.

**Bài 7.13.** Cho $$\alpha > 0$$ và hàm khả vi $$f : [0, 1] \to \mathbb{R}$$ thỏa mãn $$f(0) = 0$$ và $$f(x) > 0$$ với mọi $$x > 0$$. Chứng minh rằng tồn tại $$c > 0$$ sao cho

$$\alpha \frac{f'(c)}{f(c)} = \frac{f'(1 - c)}{f(1 - c)}.$$

**Bài 7.14.** Cho hàm $$f : \mathbb{R} \to \mathbb{R}$$ khả vi liên tục ba lần. Chứng minh rằng tồn tại $$a \in \mathbb{R}$$ sao cho

$$f(a) \cdot f'(a) \cdot f''(a) \cdot f'''(a) \geqslant 0.$$

**Bài 7.15.** Cho hàm $$f : [-1, 1] \to \mathbb{R}$$ khả vi hai lần thỏa mãn $$f(-1) = f(0) = f(1)$$. Chứng minh rằng tồn tại $$x \in (-1, 1)$$ sao cho $$f''(x) = f'(x)^2$$.

**Bài 7.16.** Với những giá trị $$\alpha \in \mathbb{R}$$ nào tồn tại hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ sao cho $$f(f(x)) = \alpha x^9$$?

**Bài 7.17.** Cho $$f, g : \mathbb{R} \to \mathbb{R}$$ là hai hàm khả vi khác hằng thỏa mãn với mọi $$x, y \in \mathbb{R}$$:

$$f(x + y) = f(x)f(y) - g(x)g(y) \qquad \text{và} \qquad g(x + y) = f(x)g(y) + g(x)f(y).$$

Nếu $$f'(0) = 0$$, chứng minh rằng $$f(x)^2 + g(x)^2 = 1$$ với mọi $$x \in \mathbb{R}$$.

**Bài 7.18.** Cho hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ sao cho với mọi số nguyên $$k \geqslant 1$$, ta có

$$\int_0^k f(x)^2 \, dx = \int_0^k f(x)f(k - x) \, dx.$$

Chứng minh rằng $$f(2023) = f(2024)$$.

**Bài 7.19.** Cho hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$. Định nghĩa $$g : \mathbb{R} \to \mathbb{R}$$ bởi

$$g(x) = f(x) \int_0^x f(t) \, dt.$$

Giả sử $$g$$ không giảm. Chứng minh rằng $$f = 0$$.

**Bài 7.20. (∗)** Cho hàm $$f : \mathbb{R} \to \mathbb{R}$$ khả vi hai lần thỏa mãn

$$f(x) + f''(x) = -xg(x)f'(x)$$

với một hàm $$g : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$g(x) \geqslant 0$$ với mọi $$x \in \mathbb{R}$$. Chứng minh rằng $$\lvert f(x) \rvert$$ bị chặn.

**Bài 7.21. (∗)** Cho hàm $$f : \mathbb{R} \to \mathbb{R}$$ khả vi ba lần có ít nhất năm không điểm. Chứng minh rằng $$f + 6f' + 12f'' + 8f'''$$ có ít nhất hai không điểm.

**Bài 7.22. (∗)** Cho hàm $$f : \mathbb{R} \to \mathbb{R}$$ khả vi liên tục ba lần thỏa mãn cả bốn hàm $$f, f', f'', f'''$$ đều dương trên toàn $$\mathbb{R}$$. Giả sử thêm rằng $$f'''(x) \leqslant f(x)$$ với mọi $$x \in \mathbb{R}$$. Chứng minh rằng $$f'(x) < 2f(x)$$ với mọi $$x \in \mathbb{R}$$.

---

## 7.6 Các bài toán IMC

**Bài 7.23. (1994)** Cho $$b > 0$$ và hàm liên tục $$f : [0, b] \to \mathbb{R}$$. Nếu $$g : \mathbb{R} \to \mathbb{R}$$ là hàm tuần hoàn chu kỳ $$b$$, chứng minh rằng

$$\lim_{n \to \infty} \int_0^b f(x)g(nx) \, dx = \frac{1}{b} \int_0^b f(x) \, dx \cdot \int_0^b g(x) \, dx.$$

**Bài 7.24. (1994)(∗)** Cho $$N > 0$$ và hàm $$f : [0, N] \to \mathbb{R}$$ khả vi liên tục hai lần thỏa mãn $$\lvert f'(x) \rvert < 1$$ và $$f''(x) > 0$$ với mọi $$x \in [0, N]$$. Giả sử $$0 \leqslant m_0 < m_1 < \dots < m_k \leqslant N$$ là các số nguyên sao cho $$n_i = f(m_i)$$ cũng là số nguyên. Đặt $$b_i = n_i - n_{i-1}$$ và $$a_i = m_i - m_{i-1}$$. Chứng minh rằng

$$-1 < \frac{b_1}{a_1} < \dots < \frac{b_k}{a_k} < 1.$$

Đồng thời chứng minh rằng với mọi $$A > 1$$, không có quá $$N/A$$ chỉ số $$j \in \{0, \dots, k\}$$ thỏa mãn $$a_j > A$$. Từ đó suy ra $$k \leqslant 3N^{2/3}$$.

**Bài 7.25. (1994)** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là hàm trơn và $$a, b \in \mathbb{R}$$ sao cho

$$\log\left(\frac{f(b) + f'(b) + \dots + f^{(n)}(b)}{f(a) + f'(a) + \dots + f^{(n)}(a)}\right) = b - a.$$

Chứng minh rằng tồn tại $$c \in (a, b)$$ sao cho $$f^{(n+1)}(c) = f(c)$$.

**Bài 7.26. (1995)** Cho hàm $$f : (0, \infty) \to \mathbb{R}$$ khả vi liên tục hai lần. Giả sử $$\lim_{x \to 0} f'(x) = -\infty$$ và $$\lim_{x \to 0} f''(x) = \infty$$. Chứng minh rằng $$\lim_{x \to 0} f(x)/f'(x) = 0$$.

**Bài 7.27. (1995)** Xét hàm $$F : (1, \infty) \to \mathbb{R}$$ định nghĩa bởi

$$F(x) = \int_x^{x^2} \frac{dt}{\log(t)}.$$

Chứng minh rằng $$F$$ là đơn ánh và tìm miền giá trị của nó.

**Bài 7.28. (1995)** Chứng minh rằng mọi hàm số có dạng

$$f(x) = \frac{a_0}{2} + \cos(x) + \sum_{n=2}^{N} a_n \cos(nx)$$

với $$\lvert a_0 \rvert < 1$$ đều nhận cả giá trị dương lẫn giá trị âm trên $$[0, 2\pi)$$.

**Bài 7.29. (1995)** Giả sử ta có một dãy vô hạn các hàm liên tục $$f_n : [0, 1] \to \mathbb{R}$$ ($$n \geqslant 1$$) sao cho

$$\int_0^1 f_m(x)f_n(x) \, dx = \begin{cases} 1 & \text{nếu } m = n; \\ 0 & \text{nếu } m \neq n. \end{cases}$$

Giả sử thêm rằng

$$\sup\{\lvert f_n(x) \rvert : x \in [0, 1], \, n \in \mathbb{N}\} < \infty.$$

Chứng minh rằng $$\lim_{k \to \infty} f_k(x)$$ không thể tồn tại với mọi $$x \in [0, 1]$$.

**Bài 7.30. (1996)** Cho hàm liên tục $$f : [0, 1] \to [0, 1]$$. Xét dãy bất kỳ xác định bởi $$x_{n+1} = f(x_n)$$. Chứng minh rằng $$(x_n)$$ hội tụ khi và chỉ khi $$\lim_{n \to \infty} (x_{n+1} - x_n) = 0$$.

**Bài 7.31. (1997)** Cho $$f$$ là hàm khả vi liên tục ba lần thỏa mãn $$f(0) = f'(0) = 0 < f''(0)$$. Định nghĩa

$$g(x) = \frac{d}{dx}\left(\frac{\sqrt{f(x)}}{f'(x)}\right)$$

với $$x \neq 0$$ và $$g(0) = 0$$. Chứng minh rằng $$g$$ bị chặn trong một lân cận của $$0$$. Kết luận này có còn đúng nếu $$f$$ chỉ khả vi liên tục hai lần hay không?

**Bài 7.32. (1998)** Cho $$f : [0, 1] \to \mathbb{R}$$ xác định bởi $$f(x) = 2x(1 - x)$$. Ký hiệu $$f_n = f \circ \dots \circ f$$ là hợp $$n$$ lần của $$f$$. Hãy tính

$$\int_0^1 f_n(x) \, dx.$$

Dãy này có hội tụ không?

**Bài 7.33. (1998)** Cho $$f : \mathbb{R} \to \mathbb{R}$$ khả vi hai lần thỏa mãn $$f(0) = 2$$, $$f'(0) = -2$$ và $$f(1) = 1$$. Chứng minh rằng tồn tại $$c \in (0, 1)$$ sao cho

$$f(c) \cdot f'(c) + f''(c) = 0.$$

**Bài 7.34. (1998)** Cho $$c \in (0, 1)$$ và định nghĩa

$$f(x) = \begin{cases} x/c & \text{nếu } x \in [0, c]; \\ (1 - x)/(1 - c) & \text{nếu } x \in [c, 1]. \end{cases}$$

Chứng minh rằng phương trình $$f^n(x) = x$$ chỉ có hữu hạn nghiệm với mọi $$n \geqslant 1$$, trong đó $$f^n$$ là hợp $$n$$ lần của $$f$$. Đồng thời chứng minh rằng với mọi $$n$$, tồn tại nghiệm của $$f^n(x) = x$$ nhận $$n$$ là chu kỳ nhỏ nhất.

**Bài 7.35. (1998)(∗)** Cho hàm $$f : (0, 1) \to [0, \infty)$$ chỉ khác $$0$$ tại các điểm phân biệt $$a_1, a_2, \dots$$. Giả sử

$$\sum_{n=1}^{\infty} f(a_n) < \infty.$$

Chứng minh rằng $$f$$ khả vi tại ít nhất một điểm $$x \in (0, 1)$$.

**Bài 7.36. (2000)** Cho hàm tăng ngặt $$f : [0, 1] \to [0, 1]$$. Chứng minh rằng tồn tại $$x \in [0, 1]$$ sao cho $$f(x) = x$$. Điều gì xảy ra nếu $$f$$ giảm ngặt?

**Bài 7.37. (2002)** Cho hàm liên tục $$f : [a, b] \to [a, b]$$ và điểm $$p \in [a, b]$$. Xác định dãy $$(p_n)$$ bởi $$p_0 = p$$ và $$p_{n+1} = f(p_n)$$ với mọi $$n \geqslant 0$$. Giả sử tập $$T_p = \{p_n \mid n \in \mathbb{N}\}$$ là đóng. Chứng minh rằng $$T_p$$ hữu hạn.

**Bài 7.38. (2003)(∗)** Cho hàm $$g : [0, 1] \to \mathbb{R}$$ và định nghĩa dãy hàm $$f_n : (0, 1] \to \mathbb{R}$$ bởi $$f_0(x) = g(x)$$ và

$$f_{n+1}(x) = \frac{1}{x} \int_0^x f_n(t) \, dt$$

với mọi $$x \in (0, 1]$$ và $$n \geqslant 0$$. Tìm $$\lim_{n \to \infty} f_n(x)$$ với mọi $$x \in (0, 1]$$.

**Bài 7.39. (2004)** Cho $$f, g : [a, b] \to [0, \infty)$$ là hai hàm liên tục và không giảm sao cho với mọi $$x \in [a, b]$$, ta có

$$\int_a^x \sqrt{f(t)} \, dt \leqslant \int_a^x \sqrt{g(t)} \, dt,$$

với dấu bằng xảy ra tại $$x = b$$. Chứng minh rằng

$$\int_a^b \sqrt{1 + f(t)} \, dt \geqslant \int_a^b \sqrt{1 + g(t)} \, dt.$$

**Bài 7.40. (2005)** Cho $$f(x) = x^2 + bx + c$$ với $$b, c \in \mathbb{R}$$. Định nghĩa tập (có thể rỗng) $$M = \{x \in \mathbb{R} : \lvert f(x) \rvert < 1\}$$. Rõ ràng $$M$$ là hợp các khoảng mở rời nhau. Gọi $$\lvert M \rvert$$ là tổng độ dài của các khoảng đó. Chứng minh rằng $$\lvert M \rvert \leqslant 2\sqrt{2}$$.

**Bài 7.41. (2005)** Cho hàm $$f : \mathbb{R} \to \mathbb{R}$$ khả vi ba lần. Chứng minh rằng tồn tại $$c \in (-1, 1)$$ sao cho

$$f'''(c) = 3f(1) - 3f(-1) - 6f'(0).$$

**Bài 7.42. (2006)** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một toàn ánh đơn điệu. Chứng minh rằng $$f$$ liên tục.

**Bài 7.43. (2006)** Tìm tất cả các hàm $$f : \mathbb{R} \to \mathbb{R}$$ sao cho với mọi số thực $$a < b$$, ảnh $$f([a, b])$$ là một đoạn đóng có độ dài $$b - a$$.

**Bài 7.44. (2007)** Cho hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ có tính chất rằng với mọi $$c > 0$$, đồ thị của $$f$$ có thể biến thành đồ thị của $$c \cdot f$$ bằng phép tịnh tiến và phép quay. Điều này có kéo theo $$f(x) = ax + b$$ với $$a, b \in \mathbb{R}$$ hay không?

**Bài 7.45. (2007)** Cho $$C \subset \mathbb{R}$$ là một tập compact và $$f : C \to C$$ là hàm liên tục không giảm. Chứng minh rằng tồn tại $$p \in C$$ sao cho $$f(p) = p$$.

**Bài 7.46. (2008)** Tìm tất cả các hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$x - y \in \mathbb{Q} \implies f(x) - f(y) \in \mathbb{Q}.$$

**Bài 7.47. (2009)** Cho hai hàm $$f, g : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(r) \leqslant g(r)$$ với mọi $$r \in \mathbb{Q}$$. Nếu $$f$$ và $$g$$ không giảm, có suy ra được $$f(x) \leqslant g(x)$$ với mọi $$x \in \mathbb{R}$$ không? Điều gì xảy ra nếu $$f$$ và $$g$$ đều liên tục?

**Bài 7.48. (2011)** Cho hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$. Một điểm $$x \in \mathbb{R}$$ được gọi là *điểm bóng* (shadow-point) của $$f$$ nếu tồn tại $$y > x$$ sao cho $$f(y) > f(x)$$. Cho $$a < b$$ là hai số thực không phải là điểm bóng của $$f$$ sao cho mọi điểm trong $$(a, b)$$ đều là điểm bóng của $$f$$. Chứng minh rằng $$f(x) \leqslant f(b)$$ với mọi $$x \in (a, b)$$ và $$f(a) = f(b)$$.

**Bài 7.49. (2015)** Tính

$$\lim_{A \to \infty} \frac{1}{A} \int_1^A A^{1/x} \, dx.$$

**Bài 7.50. (2016)** Cho $$f : [a, b] \to \mathbb{R}$$ liên tục trên $$[a, b]$$ và khả vi trên $$(a, b)$$. Giả sử $$f$$ có vô số không điểm nhưng không tồn tại $$x \in (a, b)$$ sao cho $$f(x) = f'(x) = 0$$. Chứng minh rằng $$f(a)f(b) = 0$$ và cho một ví dụ về hàm số như vậy trên $$[0, 1]$$.

**Bài 7.51. (2017)** Cho hàm liên tục $$f : [0, \infty) \to \mathbb{R}$$ thỏa mãn $$\lim_{x \to \infty} f(x) = L$$ tồn tại. Chứng minh rằng

$$\lim_{n \to \infty} \int_0^1 f(nx) \, dx = L.$$

**Bài 7.52. (2017)(∗)** Xét dãy hàm khả vi liên tục $$f_1, f_2, \dots : [0, 1] \to \mathbb{R}$$ xác định bởi

$$f_1 = 1, \qquad f'_{n+1} = f_n f_{n+1} \text{ trên } (0, 1) \qquad \text{và} \qquad f_{n+1}(0) = 1.$$

Chứng minh rằng $$\lim_{n \to \infty} f_n(x)$$ tồn tại với mọi $$x \in [0, 1)$$ và tìm hàm giới hạn.

**Bài 7.53. (2019)** Cho $$f, g : \mathbb{R} \to \mathbb{R}$$ là hai hàm liên tục sao cho $$g$$ khả vi. Giả sử

$$\big(f(0) - g'(0)\big)\big(g'(1) - f(1)\big) > 0.$$

Chứng minh rằng tồn tại $$c \in (0, 1)$$ sao cho $$f(c) = g'(c)$$.

**Bài 7.54. (2023)** Gọi $$V$$ là tập tất cả các hàm $$f : [0, 1] \to \mathbb{R}$$ liên tục trên $$[0, 1]$$, khả vi trên $$(0, 1)$$ và thỏa mãn $$f(0) = 0$$, $$f(1) = 1$$. Tìm tất cả $$\alpha \in \mathbb{R}$$ sao cho với mọi $$f \in V$$, tồn tại $$\xi \in (0, 1)$$ sao cho $$f(\xi) + \alpha = f'(\xi)$$.

</article>
