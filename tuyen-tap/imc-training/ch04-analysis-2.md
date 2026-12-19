---
layout: page
title: "Chương 4: Giải tích II — Tài liệu ôn luyện IMC"
lang: vi
permalink: /tuyen-tap/imc-training/ch04-analysis-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">Tài liệu ôn luyện IMC</a> / <strong>Chương 4: Giải tích II</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chương 4 &middot; Trang 29–38
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Trước khi chuyển sang lý thuyết hàm số, tính liên tục và tích phân, chúng ta tạm dừng một chút để xét phần mở rộng tự nhiên của dãy số: khái niệm *chuỗi số*. Các bài toán về chuỗi số xuất hiện ở khắp nơi tại kỳ thi IMC và xứng đáng có một chương riêng để luyện tập.

## 4.1 Chuỗi số

Với một dãy số thực $$(a_n)$$, tổng $$\sum_{n=1}^\infty a_n$$ là *chuỗi số* gắn với $$a_n$$. Nếu chuỗi này hội tụ thì $$\lim_{n \to \infty} a_n = 0$$, nhưng điều ngược lại không đúng. Tuy nhiên, nếu $$(a_n)$$ không hội tụ về không thì chuỗi cũng không thể hội tụ. Một số chuỗi lũy thừa rất đáng ghi nhớ vì chúng có thể được áp dụng theo vô số cách. Quen thuộc nhất là

$$(1 + x)^\alpha = \sum_{k=0}^\infty \binom{\alpha}{k} x^k; \quad \text{đặc biệt,} \quad \frac{1}{1 - x} = \sum_{k=0}^\infty x^k.$$

Lấy tích phân đẳng thức sau cho ta

$$\log(1 - x) = -\sum_{k=1}^\infty \frac{x^k}{k}; \quad \text{lấy hàm ngược cho ta} \quad e^x = \sum_{k=0}^\infty \frac{x^k}{k!}.$$

Tất nhiên ta chỉ được dùng các chuỗi lũy thừa này trên miền hội tụ của chúng, tức là $$\lvert x \rvert < 1$$ đối với chuỗi trước và toàn bộ $$\mathbb{R}$$ đối với chuỗi sau. Tương tự, các chuỗi

$$\sin(x) = \sum_{k=0}^\infty (-1)^k \frac{x^{2k+1}}{(2k+1)!} \quad \text{và} \quad \cos(x) = \sum_{k=0}^\infty (-1)^k \frac{x^{2k}}{(2k)!}$$

hội tụ trên toàn bộ $$\mathbb{R}$$. Để xét xem một chuỗi cho trước có hội tụ hay không, thông thường ta so sánh nó với một chuỗi đã biết tính hội tụ hay phân kỳ. Chẳng hạn, rất hữu ích khi nhớ rằng

$$\sum_{n=1}^\infty \frac{1}{n^\alpha} \quad \text{hội tụ khi và chỉ khi } \alpha > 1.$$

Định lý sau đôi khi giúp giải quyết các trường hợp biên khi xét hội tụ.

**Mệnh đề 4.1.** (Định lý Abel) *Giả sử một chuỗi lũy thừa hình thức hội tụ trên khoảng mở $$(-r, r)$$ về hàm $$f$$. Nếu tại $$x = r$$ chuỗi lũy thừa cũng hội tụ về giá trị $$L$$ thì*

$$L = \lim_{x \to r} f(x).$$

Mệnh đề tiếp theo ghi nhận thêm hai tiêu chuẩn hội tụ thường dùng.

**Mệnh đề 4.2.** *Cho dãy $$(a_n)$$ sao cho $$\limsup \lvert a_{n+1}/a_n \rvert < 1$$. Khi đó $$\sum_{n=1}^\infty a_n$$ hội tụ. Tương tự, nếu $$\limsup \lvert a_n \rvert^{1/n} < 1$$ thì chuỗi hội tụ.*

Các tiêu chuẩn này trông có vẻ phức tạp, nhưng thực chất đều là hệ quả trực tiếp của việc chuỗi cấp số nhân hội tụ khi và chỉ khi công bội có giá trị tuyệt đối nhỏ hơn $$1$$.

## 4.2 Các phép biến đổi chuỗi số

Dưới đây là một số điều kiện để ta có thể đổi thứ tự lấy tổng; thao tác này đôi khi rất hữu ích nhưng luôn đòi hỏi sự biện minh chặt chẽ.

**Mệnh đề 4.3.** *Cho $$(a_n)$$ là một dãy số thực. Nếu*

$$\sum_{n=1}^\infty \lvert a_n \rvert$$

*hội tụ thì chuỗi*

$$\sum_{n=1}^\infty a_n$$

*cũng hội tụ và tổng của nó không phụ thuộc vào thứ tự các số hạng.*

**Mệnh đề 4.4.** *Cho $$(a_{m,n})$$ là một dãy số thực hai chỉ số. Nếu*

$$\sum_{m=1}^\infty \sum_{n=1}^\infty \lvert a_{m,n} \rvert$$

*hội tụ thì ta có*

$$\sum_{m=1}^\infty \sum_{n=1}^\infty a_{m,n} = \sum_{n=1}^\infty \sum_{m=1}^\infty a_{m,n}.$$

Tương tự chương trước, một số dãy có thể viết dưới dạng $$a_n = f(n)$$ với một hàm $$f : \mathbb{R} \to \mathbb{R}$$ tự nhiên. Nếu $$f$$ dương và giảm thì ta có đánh giá:

$$\sum_{n=a+1}^b f(n) \leqslant \int_a^b f(x)\,dx \leqslant \sum_{n=a}^{b-1} f(n) \quad \text{với mọi } a, b \in \mathbb{N}.$$

Điều này thường cho phép ước lượng rất sắc nét tốc độ tăng của chuỗi; dù không cho nhiều thông tin về giá trị chính xác của tổng, ta chắc chắn có

$$\sum_{n=1}^\infty f(n) < \infty \iff \int_1^\infty f(x)\,dx < \infty,$$

điều này rất hữu ích để chứng minh tính hội tụ hay phân kỳ của chuỗi nếu việc tính tích phân dễ hơn phân tích chuỗi trực tiếp. Khi làm việc với tích vô hạn, mệnh đề sau thường giữ vai trò then chốt.

**Mệnh đề 4.5.** *Cho $$(a_n)$$ là một dãy số dương. Khi đó $$L := \sum_{i=1}^\infty a_n < \infty$$ khi và chỉ khi $$\prod_{i=1}^\infty (1 + a_n) < \infty$$. Chính xác hơn, nếu điều này xảy ra thì*

$$1 + L < \prod_{i=1}^\infty (1 + a_n) < e^L.$$

## 4.3 Ví dụ

**Ví dụ 4.6.** Tính tổng

$$\sum_{n=1}^\infty \frac{1}{n 2^n}.$$

**Lời giải:** Ta lấy tích phân hàm sinh:

$$\sum_{n=0}^\infty X^n = \frac{1}{1 - X} \implies \sum_{n=0}^\infty \frac{X^{n+1}}{n+1} = -\log(1 - X) \quad \text{với } \lvert X \rvert < 1.$$

Thay $$X = 1/2$$ vào ta thu được giá trị của chuỗi chính là $$\log(2)$$. $$\triangle$$

**Ví dụ 4.7.** Chứng minh rằng với mọi $$n \in \mathbb{N}$$, ta có

$$\left(1 + \frac{1}{2}\right)\left(1 + \frac{1}{2^2}\right) \cdots \left(1 + \frac{1}{2^n}\right) < \frac{5}{2}.$$

**Lời giải:** Nếu áp dụng trực tiếp mệnh đề trên với $$1/2 + 1/4 + \ldots = 1$$, ta chỉ chặn được tích vô hạn bởi $$e > 5/2$$, quá thô. Để làm chặt hơn, ta nhân hai vế với $$2/3$$ để quy về chứng minh tích tương tự khi bỏ nhân tử đầu tiên bị chặn trên bởi $$5/3$$. Nay vì $$1/4 + 1/8 + \ldots = 1/2$$, mệnh đề trên chặn tích vô hạn này bởi $$\sqrt{e} < 5/3$$, hoàn tất chứng minh. $$\triangle$$

## 4.4 Bài tập

**Bài 4.1.** Tính tổng

$$\sum_{n=2}^\infty \frac{1}{n(n - 1)}.$$

**Bài 4.2.** Tính tổng

$$\frac{1}{3} + \frac{2}{9} + \frac{3}{27} + \frac{4}{81} + \ldots$$

**Bài 4.3.** Cho dãy $$(a_n)$$ thỏa mãn $$a_n > 0$$ và $$a_n < a_{2n} + a_{2n+1}$$ với mọi $$n \geqslant 1$$. Chứng minh rằng $$\sum_{n=1}^\infty a_n$$ phân kỳ.

**Bài 4.4.** Cho $$(a_n)$$ là một dãy giảm các số thực dương. Chứng minh rằng $$\sum_{n=1}^\infty a_n$$ hội tụ khi và chỉ khi $$\sum_{n=1}^\infty 2^n a_{2^n}$$ hội tụ.

**Bài 4.5.** Tính tổng

$$\frac{0}{1!} + \frac{1}{2!} + \frac{2}{3!} + \ldots$$

**Bài 4.6.** Cho $$0 < x < 1$$. Tính tích

$$\prod_{n=0}^\infty \left(1 + x^{2^n}\right).$$

**Bài 4.7.** Với mỗi số nguyên dương $$n$$, đặt

$$S_n = \sum_{\substack{x, y \leqslant n \\ x + y \geqslant n}} \frac{1}{xy}.$$

Tính giới hạn $$\lim_{n \to \infty} S_n$$.

**Bài 4.8.** Tính tổng

$$\frac{3}{1 \cdot 2} - \frac{5}{2 \cdot 3} + \frac{7}{3 \cdot 4} - \frac{9}{4 \cdot 5} + \ldots$$

**Bài 4.9.** Cho dãy Fibonacci xác định bởi $$F_0 = F_1 = 1$$ và $$F_{n+2} = F_{n+1} + F_n$$ với mọi $$n \geqslant 0$$. Tính các tổng

$$\sum_{n=1}^\infty \frac{F_n}{F_{n-1} F_{n+1}} \quad \text{và} \quad \sum_{n=1}^\infty \frac{1}{F_{n-1} F_{n+1}}.$$

**Bài 4.10.** Tính tích vô hạn

$$\prod_{n=2}^\infty \frac{n^3 - 1}{n^3 + 1}.$$

**Bài 4.11.** Chứng minh đẳng thức

$$4 \sum_{k=1}^n k \sin\left(\frac{k\pi}{2n}\right)^2 = (n + 1)^2 + \cot\left(\frac{\pi}{2n}\right)^2.$$

**Bài 4.12.** Tìm tất cả các số thực $$\alpha > 0$$ sao cho

$$\sum_{n=1}^\infty \frac{2012}{(n + \alpha)(16n + 2012)} = 1.$$

**Bài 4.13.** Cho $$x_1, \ldots, x_n \in \mathbb{R}$$. Chứng minh rằng

$$\sum_{i=1}^n \sum_{j=1}^n \min(i, j) x_i x_j \geqslant 0.$$

**Bài 4.14.** Tính tổng

$$\sum_{n=0}^\infty \frac{n}{n^4 + n^2 + 1}.$$

**Bài 4.15.** Cho số thực $$\lvert x \rvert < 1$$. Tính tổng

$$\frac{x}{x + 1} + \frac{x^2}{(x + 1)(x^2 + 1)} + \frac{x^4}{(x + 1)(x^2 + 1)(x^4 + 1)} + \ldots$$

**Bài 4.16.** Tính tổng

$$\sum_{n=1}^\infty \frac{1}{n(2n + 1)}.$$

**Bài 4.17.** Tính tổng chuỗi

$$\sum_{n=1}^\infty \frac{1}{n(9n^2 - 1)}.$$

**Bài 4.18.** Tính tổng

$$\sum_{n=0}^\infty \frac{(-1)^n}{3n + 1}.$$

**Bài 4.19.** Gọi $$B(n)$$ là số chữ số $$1$$ trong biểu diễn nhị phân của số nguyên dương $$n$$. Tính tổng

$$\sum_{n=1}^\infty \frac{B(n)}{n(n + 1)}.$$

**Bài 4.20.** Chứng minh rằng tổng

$$\sum_{n=1}^\infty (-1)^n \frac{\log(n)}{n^\alpha}$$

hội tụ với mọi $$\alpha > 0$$.

**Bài 4.21.** ($$\ast$$) Tính tổng

$$\sum_{k=1}^\infty \frac{6^k}{(3^{k+1} - 2^{k+1})(3^k - 2^k)}.$$

**Bài 4.22.** ($$\ast$$) Gọi $$T$$ là tập hợp các bộ ba số nguyên dương $$(a, b, c)$$ sao cho tồn tại một tam giác có độ dài ba cạnh $$a, b, c$$. Tính tổng

$$\sum_{(a, b, c) \in T} \frac{2^a}{3^b 5^c}.$$

**Bài 4.23.** ($$\ast$$) Tính tổng kép

$$\sum_{n=1}^\infty \sum_{m=1}^\infty \frac{1}{m^2 n + m n^2 + 2mn}.$$

**Bài 4.24.** ($$\ast$$) Tìm giá trị của tổng kép

$$\sum_{n=1}^\infty \sum_{m=1}^\infty \frac{m^2 n}{3^m (n 3^m + m 3^n)}.$$

**Bài 4.25.** ($$\ast$$) Tính tổng

$$\sum_{n=1}^\infty \sum_{m=1}^\infty \frac{1}{mn(m + n + 1)}.$$

Còn đối với

$$\sum_{k=1}^\infty \sum_{n=1}^\infty \sum_{m=1}^\infty \frac{1}{mnk(m + n + k + 1)}$$

thì sao? Bạn có thể tổng quát hóa bài toán này cho nhiều biến hơn không?

**Bài 4.26.** ($$\ast$$) Tính tổng

$$\sum_{n=0}^\infty \cos^{-1}(n^2 + n + 1),$$

trong đó $$\cos^{-1}(t)$$ với $$t > 0$$ được định nghĩa là số $$\theta \in (0, \pi/2]$$ duy nhất sao cho $$\cos(\theta) = t$$. *(Lưu ý: bản gốc PDF viết $$\cos^{-1}$$, nhưng với $$t > 0$$ thông thường là $$\cot^{-1}$$.)*

**Bài 4.27.** ($$\ast$$) Tìm giá trị của tổng kép

$$\sum_{k=1}^\infty \frac{(-1)^{k-1}}{k} \sum_{n=0}^\infty \frac{1}{k 2^n + 1}.$$

**Bài 4.28.** ($$\ast$$) Gọi $$\alpha(n)$$ là số chữ số $$0$$ trong biểu diễn cơ số $$3$$ của $$n$$. Với những số thực dương $$x$$ nào thì chuỗi

$$\sum_{n=1}^\infty \frac{x^{\alpha(n)}}{n^3}$$

hội tụ?

## 4.5 Bài toán IMC

**Bài 4.29.** (1995) ($$\ast$$) Cho dãy số thực $$(b_n)$$ xác định bởi $$b_0 = 1$$ và $$b_{n+1} = 2 + \sqrt{b_n} - 2\sqrt{1 + \sqrt{b_n}}$$. Tính tổng

$$\sum_{n=1}^\infty b_n 2^n.$$

**Bài 4.30.** (1996) ($$\ast$$) Chứng minh rằng

$$\lim_{x \to \infty} \sum_{n=1}^\infty \frac{nx}{(n^2 + x)^2} = \frac{1}{2}.$$

**Bài 4.31.** (1997) ($$\ast$$) Cho $$(a_n)$$ là một dãy số dương với $$\lim_{n \to \infty} a_n = 0$$. Tính giới hạn

$$\lim_{n \to \infty} \frac{1}{n} \sum_{k=1}^n \log\left(\frac{k}{n} + a_n\right).$$

**Bài 4.32.** (1997) Chứng minh rằng chuỗi

$$\sum_{n=1}^\infty \frac{(-1)^n \sin(\log(n))}{n^\alpha}$$

hội tụ khi và chỉ khi $$\alpha > 0$$.

**Bài 4.33.** (1999) Cho $$\pi : \mathbb{N} \to \mathbb{N}$$ là một song ánh. Chứng minh rằng tổng sau phân kỳ:

$$\sum_{n=1}^\infty \frac{\pi(n)}{n^2}.$$

**Bài 4.34.** (2001) Tính giới hạn

$$\lim_{t \to 1} (1 - t) \sum_{n=1}^\infty \frac{t^n}{1 + t^n}.$$

**Bài 4.35.** (2003) ($$\ast$$) Cho dãy $$(a_n)$$ xác định bởi $$a_0 = 1$$ và

$$a_{n+1} = \frac{1}{n + 1} \sum_{k=0}^n \frac{a_k}{n - k + 2}.$$

Tìm giới hạn

$$\lim_{n \to \infty} \sum_{k=0}^n \frac{a_k}{2^k}.$$

**Bài 4.36.** (2010) ($$\ast$$) Tính tổng

$$\sum_{k=0}^\infty \frac{1}{(4k + 1)(4k + 2)(4k + 3)(4k + 4)}.$$

**Bài 4.37.** (2011) ($$\ast$$) Tìm giá trị của tổng

$$\sum_{n=1}^\infty \log\left(1 + \frac{1}{n}\right) \log\left(1 + \frac{1}{2n}\right) \log\left(1 + \frac{1}{2n + 1}\right).$$

**Bài 4.38.** (2012) ($$\ast$$) Định nghĩa dãy $$(a_n)$$ bằng cách đặt $$a_0 = 1$$, $$a_1 = 1/2$$ và với mọi $$n \geqslant 1$$:

$$a_{n+1} = \frac{n a_n^2}{1 + (n + 1)a_n}.$$

Chứng minh rằng chuỗi $$\sum_{k=0}^\infty \frac{a_{k+1}}{a_k}$$ hội tụ và tìm giới hạn của nó.

**Bài 4.39.** (2014) ($$\ast$$) Xét dãy

$$(a_n) = (1, 1, 2, 1, 2, 3, 1, 2, 3, 4, 1, 2, 3, 4, 5, \ldots)$$

Tìm tất cả các cặp số thực dương $$(\alpha, \beta)$$ sao cho

$$\lim_{n \to \infty} \frac{1}{n^\alpha} \sum_{k=1}^n a_k = \beta.$$

**Bài 4.40.** (2015) Định nghĩa dãy $$a_n$$ bởi $$a_0 = 0$$, $$a_1 = 3/2$$ và $$a_{n+2} = \frac{5}{2} a_{n+1} - a_n$$ với mọi $$n \geqslant 0$$. Tính tổng

$$\sum_{n=0}^\infty \frac{1}{a_{2^n}}.$$

**Bài 4.41.** (2015) Chứng minh rằng

$$\sum_{n=1}^\infty \frac{1}{\sqrt{n}(n + 1)} < 2.$$

**Bài 4.42.** (2016) Cho dãy số thực dương $$(x_n)$$ thỏa mãn

$$\sum_{n=1}^\infty \frac{x_n}{2n - 1} = 1.$$

Chứng minh rằng

$$\sum_{k=1}^\infty \sum_{n=1}^k \frac{x_n}{k^2} \leqslant 2.$$

**Bài 4.43.** (2018) Cho $$(a_n)$$ và $$(b_n)$$ là hai dãy số dương. Chứng minh rằng

$$\sum_{n=1}^\infty \sqrt{\frac{a_n}{b_n}} < \infty \iff \text{tồn tại } (c_n) \text{ sao cho } \sum_{n=1}^\infty \frac{a_n}{c_n} < \infty \quad \text{và} \quad \sum_{n=1}^\infty \frac{c_n}{b_n} < \infty.$$

**Bài 4.44.** (2018) Cho dãy $$(a_n)$$ xác định bởi $$a_0 = 0$$ và $$a_{n+1}^3 = a_n^2 - 8$$. Chứng minh rằng

$$\sum_{n=0}^\infty \lvert a_{n+1} - a_n \rvert < \infty.$$

**Bài 4.45.** (2019) Tính tích vô hạn

$$\prod_{n=3}^\infty \frac{(n^3 + 3n)^2}{n^6 - 64}.$$

</article>
