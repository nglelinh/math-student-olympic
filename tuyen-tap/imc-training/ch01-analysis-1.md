---
layout: page
title: "Chương 1: Giải tích I — Tài liệu ôn luyện IMC"
lang: vi
permalink: /tuyen-tap/imc-training/ch01-analysis-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">Tài liệu ôn luyện IMC</a> / <strong>Chương 1: Giải tích I</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chương 1 &middot; Trang 5–14
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Các bài toán giải tích thực rất phổ biến tại kỳ thi IMC. Nền tảng của lĩnh vực thú vị này chứa đựng nhiều bổ đề nhỏ gọn nhưng mạnh mẽ, có thể khai thác theo những cách không tầm thường để giải quyết các bài toán hóc búa thú vị, thường mà không cần đến các chứng minh $$\epsilon, \delta$$ rườm rà. Do phạm vi rộng của chủ đề này, chúng ta chia thành nhiều phần riêng biệt; hai phần đầu sẽ trình bày lý thuyết dãy số và chuỗi số, trong khi hai phần sau sẽ tập trung vào hàm số, tính liên tục và tích phân. Trước hết hãy bắt đầu với dãy số.

## 1.1 Dãy thực

Ta bắt đầu bằng việc nhắc lại một vài khái niệm tôpô về các tập con của tập số thực. Ta giả sử người đọc đã quen thuộc với tôpô chuẩn trên $$\mathbb{R}$$.

**Định nghĩa 1.1.** Cho $$S \subset \mathbb{R}$$. Ta nói $$x \in S$$ là một *điểm trong* nếu tồn tại một lân cận mở $$x \in U \subset S$$. Ta nói $$x \in S$$ là *điểm cô lập* nếu tồn tại tập mở $$U \ni x$$ sao cho $$U \cap S = \{x\}$$.

Ta nói $$x \in \mathbb{R}$$ là một *điểm giới hạn* của $$S$$ nếu với mọi tập mở $$U \ni x$$, tập $$U \cap S$$ là vô hạn. Ta nói $$x \in \mathbb{R}$$ là một *điểm biên* của $$S$$ nếu với mọi tập mở $$U \ni x$$, cả hai tập $$U \cap S$$ và $$U \cap (\mathbb{R} \setminus S)$$ đều khác rỗng.

**Định nghĩa 1.2.** Ta nói $$x \in \mathbb{R}$$ là một *điểm giới hạn* của dãy $$(a_n)_{n \in \mathbb{N}}$$ nếu tồn tại một dãy con của $$(a_n)$$ hội tụ về $$x$$. Cận dưới đúng (infimum) của tập hợp này được ký hiệu là $$\liminf a_n$$ (*giới hạn dưới*), và cận trên đúng (supremum) của tập hợp này được ký hiệu là $$\limsup a_n$$ (*giới hạn trên*). Nhắc lại rằng một dãy hội tụ khi và chỉ khi hai giá trị này bằng nhau.

Các kết quả sơ cấp sau đây đôi khi rất hữu ích khi chứng minh các mệnh đề về dãy số.

**Bổ đề 1.3.** *Mọi dãy số thực đều chứa một dãy con đơn điệu.*

**Bổ đề 1.4.** *Mọi dãy số thực đơn điệu và bị chặn đều hội tụ.*

**Mệnh đề 1.5.** (Bolzano–Weierstraß) *Mọi dãy bị chặn trong $$\mathbb{R}$$, hay thậm chí trong $$\mathbb{R}^n$$, đều chứa một dãy con hội tụ.*

## 1.2 Dãy số và hàm số

Mặc dù phần trình bày đầy đủ về hàm số được để lại cho chương sau, ta không thể bỏ qua chúng hoàn toàn trong một chuyên đề về dãy và chuỗi. Nhiều dãy số được cho bởi hệ thức truy hồi, thường có thể viết dưới dạng $$a_n = f(a_{n-1}, \ldots, a_{n-k})$$. Ta nhắc lại định nghĩa sau, thường hữu ích hơn định nghĩa $$\epsilon, \delta$$ chuẩn mực.

**Định nghĩa 1.6.** Một hàm $$f : U \to \mathbb{R}$$ trên tập con $$U \subset \mathbb{R}$$ được gọi là *liên tục* tại $$x \in U$$ nếu với mọi dãy $$(a_n)$$ gồm các phần tử thuộc $$U$$ hội tụ về $$x$$, dãy $$f(a_n)$$ hội tụ về $$f(x)$$. Ta nói $$f$$ *liên tục* nếu nó liên tục tại mọi $$x \in U$$.

Định nghĩa này giúp ta dễ dàng xác định các giá trị giới hạn khả dĩ của một dãy truy hồi.

**Mệnh đề 1.7.** *Cho dãy $$(a_n)$$ xác định truy hồi bởi $$a_n = f(a_{n-1}, \ldots, a_{n-k})$$ với một hàm liên tục $$f$$. Giả sử $$(a_n)$$ hội tụ về giới hạn $$L$$. Khi đó $$L = f(L, \ldots, L)$$.*

Tuy nhiên, mệnh đề trên chưa chứng minh rằng dãy đó thực sự hội tụ. Định lý sau đôi khi giúp ích cho việc này.

**Mệnh đề 1.8.** (Định lý điểm bất động Banach) *Cho $$X$$ là một tập con đóng, liên thông của $$\mathbb{R}$$. Giả sử $$f$$ là một ánh xạ co; nói cách khác, tồn tại $$0 < c < 1$$ sao cho*

$$\lvert f(x) - f(y) \rvert \leqslant c \lvert x - y \rvert \quad \text{với mọi } x, y \in X.$$

*Khi đó tồn tại duy nhất một nghiệm $$x^*$$ của phương trình $$f(x) = x$$. Hơn nữa, với mọi $$x_0 \in X$$, dãy xác định bởi $$x_n = f(x_{n-1})$$ với $$n \geqslant 1$$ hội tụ về $$x^*$$.*

Theo định nghĩa tích phân Riemann, ta biết rằng với một hàm khả tích $$f$$, tổng có dạng

$$\sum_{i=1}^n f(x_i)(a_{i+1} - a_i) \quad \text{hội tụ về} \quad \int_a^b f(x)\,dx$$

nếu $$x_i \in (a_i, a_{i+1})$$ với phân hoạch $$a = a_0 < \ldots < a_{n+1} = b$$ có độ mịn tiến về không khi $$n \to \infty$$. Định nghĩa tổng Riemann không giúp tính trực tiếp tích phân một cách dễ dàng, vì vậy đôi khi một tổng được ngụy trang khéo léo dưới dạng tổng Riemann. Khi đó, giá trị của nó chỉ có thể được tìm ra bằng cách nhận diện tích phân mà nó ẩn chứa. Tuy nhiên, chúng có thể rất khó nhận ra khi được che giấu kỹ.

## 1.3 Bất đẳng thức

Tập số thực có tính chất sắp thứ tự toàn phần. Điều này cho phép chúng thỏa mãn nhiều bất đẳng thức thú vị và hữu ích, trong đó cơ bản nhất là:

$$x^2 \geqslant 0 \quad \text{với mọi } x \in \mathbb{R}, \text{ và} \quad x^2 = 0 \iff x = 0.$$

Một bất đẳng thức rất nổi tiếng và thường xuyên hữu ích khác là định lý sau.

**Định lý 1.9.** *Cho $$a_1, \ldots, a_n > 0$$ là các số thực dương và với $$p \neq 0$$, đặt*

$$M_p = \left(\frac{a_1^p + \ldots + a_n^p}{n}\right)^{1/p}, \quad \text{và} \quad M_0 = \sqrt[n]{a_1 \cdots a_n}.$$

*Khi đó nếu $$p < q$$, ta có $$M_p \leqslant M_q$$. Dấu bằng xảy ra khi và chỉ khi tất cả các $$a_i$$ bằng nhau. Đặc biệt, ta có*

$$\frac{a_1 + \ldots + a_n}{n} \geqslant \sqrt[n]{a_1 \cdots a_n} \geqslant \frac{n}{\frac{1}{a_1} + \ldots + \frac{1}{a_n}}.$$

Một phiên bản tổng quát hơn có trọng số có thể được suy ra từ bất đẳng thức Jensen, vốn sẽ được bàn ở chương tiếp theo. Bất đẳng thức sau cũng rất nổi tiếng.

**Định lý 1.10.** (Cauchy–Schwarz) *Cho $$X$$ là một không gian tích vô hướng và $$u, v \in X$$. Khi đó $$\lvert u \cdot v \rvert \leqslant \lVert u \rVert \cdot \lVert v \rVert$$. Dấu bằng chỉ xảy ra khi $$u$$ và $$v$$ phụ thuộc tuyến tính. Đặc biệt, với mọi $$x, y \in \mathbb{R}^n$$, ta có*

$$\left(\sum_{i=1}^n x_i y_i\right)^2 \leqslant \left(\sum_{i=1}^n x_i^2\right)\left(\sum_{i=1}^n y_i^2\right).$$

Bất đẳng thức sau đây trông có vẻ hiển nhiên sau khi hiểu nội dung, nhưng nó có thể được sử dụng theo những cách không tầm thường.

**Mệnh đề 1.11.** (Bất đẳng thức sắp xếp lại) *Cho $$x_1 \geqslant \ldots \geqslant x_n$$ và $$y_1 \geqslant \ldots \geqslant y_n$$ là các số thực. Khi đó với mọi hoán vị $$\sigma \in S_n$$, ta có*

$$x_1 y_1 + \ldots + x_n y_n \geqslant x_1 y_{\sigma(1)} + \ldots + x_n y_{\sigma(n)} \geqslant x_1 y_n + \ldots + x_n y_1.$$

Từ đây có thể suy ra kết quả sau.

**Định lý 1.12.** (Bất đẳng thức Chebyshev) *Cho $$x_1 \geqslant \ldots \geqslant x_n$$ và $$y_1 \geqslant \ldots \geqslant y_n$$ là các số thực. Khi đó*

$$\frac{x_1 y_1 + \ldots + x_n y_n}{n} \geqslant \frac{x_1 + \ldots + x_n}{n} \cdot \frac{y_1 + \ldots + y_n}{n} \geqslant \frac{x_1 y_n + \ldots + x_n y_1}{n}.$$

Các bất đẳng thức sau giúp xử lý các số mũ tùy ý.

**Mệnh đề 1.13.** (Bất đẳng thức Bernoulli) *Cho $$r \geqslant 1$$ và $$x > -1$$. Khi đó*

$$(1 + x)^r \geqslant 1 + rx.$$

**Mệnh đề 1.14.** (Bất đẳng thức Schur) *Cho $$x, y, z \geqslant 0$$ và $$t > 0$$. Khi đó*

$$x^t(x - y)(x - z) + y^t(y - z)(y - x) + z^t(z - x)(z - y) \geqslant 0.$$

## 1.4 Ví dụ

**Ví dụ 1.15.** Chứng minh rằng

$$\sqrt{6 + \sqrt{6 + \sqrt{6 + \ldots}}}$$

hội tụ và tìm giới hạn của nó.

**Lời giải:** Trước hết ta hình thức hóa bài toán: xét dãy $$a_1, a_2, \ldots$$ xác định bởi

$$a_1 = \sqrt{6} \quad \text{và} \quad a_{n+1} = \sqrt{6 + a_n}$$

với mọi $$n \geqslant 1$$. Ta cần chứng minh $$\lim_{n \to \infty} a_n$$ tồn tại và tìm giá trị của nó. Để chứng minh dãy hội tụ, ta sẽ chỉ ra rằng dãy vừa tăng vừa bị chặn trên. Thật vậy, ta có ngay

$$a_n \leqslant 3 \implies a_{n+1} = \sqrt{6 + a_n} \leqslant \sqrt{9} = 3,$$

do đó dãy bị chặn trên theo quy nạp. Để chứng minh dãy tăng, ta lưu ý rằng

$$a_{n+1} \geqslant a_n \iff 6 + a_n \geqslant a_n^2 \iff a_n \in [-2, 3].$$

Do đó dãy hội tụ. Vì hàm $$f(x) = \sqrt{6 + x}$$ liên tục với $$x > -6$$, giới hạn $$L$$ của dãy phải thỏa mãn $$f(L) = L$$; tức là $$L = \sqrt{6 + L}$$. Dễ dàng suy ra $$L = 3$$. $$\triangle$$

**Ví dụ 1.16.** Tính giới hạn

$$\lim_{n \to \infty} \left(\frac{1}{n} + \frac{1}{n+1} + \ldots + \frac{1}{2n-1}\right).$$

**Lời giải:** Định nghĩa hàm $$f$$ bằng cách đặt $$f(x) = 1/n$$ nếu $$x \in [n, n+1]$$ khi $$n$$ chạy qua các số nguyên dương. Lưu ý rằng trên đoạn $$[n, n+1]$$, ta có

$$\left\lvert f(x) - \frac{1}{x} \right\rvert \leqslant \frac{1}{n} - \frac{1}{n+1} = \frac{1}{n(n+1)}.$$

Khi đó ta có thể tính

$$\frac{1}{n+1} \geqslant \int_n^{2n} \left\lvert f(x) - \frac{1}{x} \right\rvert dx = \sum_{k=n}^{2n-1} \frac{1}{k} - \int_n^{2n} \frac{1}{x}\,dx = \sum_{k=n}^{2n-1} \frac{1}{k} - \log(2).$$

Nếu cho $$n \to \infty$$, sai số tiến về không và ta tìm được giới hạn bằng $$\log(2)$$, hoàn tất chứng minh. $$\triangle$$

## 1.5 Bài tập

**Bài 1.1.** Chứng minh rằng với mọi $$x, y, z \in \mathbb{R}$$,

$$x^2 + y^2 + z^2 \geqslant xy + yz + zx.$$

**Bài 1.2.** Cho dãy $$(x_n)$$ xác định bởi $$x_0 = 1$$ và $$x_{n+1} = \sin(x_n)$$. Tương tự, cho $$(y_n)$$ xác định bởi $$y_0 = 1$$ và $$y_{n+1} = \cos(y_n)$$. Chứng minh rằng cả hai dãy đều hội tụ.

**Bài 1.3.** Xét các dãy

$$a_n = \frac{\operatorname{lcm}(1, 2, \ldots, n)}{n!} \quad \text{và} \quad b_n = \frac{\operatorname{lcm}(1, 2, \ldots, n-1)}{\operatorname{lcm}(1, 2, \ldots, n)}.$$

Có dãy nào trong hai dãy này hội tụ không? Nếu có, giới hạn của nó là bao nhiêu?

**Bài 1.4.** Cho $$a, b > 0$$ và $$n \in \mathbb{N}$$. Chứng minh rằng

$$\frac{a^n + b^n}{2} \geqslant \left(\frac{a + b}{2}\right)^n.$$

**Bài 1.5.** Cho $$a, b > 0$$. Định nghĩa hai dãy $$(a_n)$$ và $$(b_n)$$ bằng cách đặt $$a_0 = a$$ và $$b_0 = b$$, và với mọi $$n \geqslant 1$$:

$$a_n = \frac{a_{n-1} + b_{n-1}}{2} \quad \text{và} \quad b_n = \sqrt{a_{n-1} b_{n-1}}.$$

Chứng minh rằng $$a_n$$ và $$b_n$$ hội tụ về cùng một giới hạn.

**Bài 1.6.** Cho dãy $$(a_n)$$ xác định bởi $$a_1 = \sqrt{2}$$ và $$a_{n+1} = \sqrt{2}^{a_n}$$ với mọi $$n \geqslant 1$$. Chứng minh rằng $$(a_n)$$ hội tụ và tìm giới hạn của nó.

**Bài 1.7.** Chứng minh rằng

$$\sqrt{1 + 2\sqrt{1 + 3\sqrt{1 + 4\sqrt{1 + \ldots}}}} = 3.$$

**Bài 1.8.** Cho $$(a_n)$$ là một dãy số thực thỏa mãn $$(2 - a_n)a_{n+1} = 1$$ với mọi $$n \geqslant 1$$. Chứng minh rằng $$(a_n)$$ hội tụ và tìm giới hạn của nó.

**Bài 1.9.** Chứng minh rằng

$$\sqrt{7 - \sqrt{7 + \sqrt{7 - \sqrt{7 + \ldots}}}}$$

hội tụ và tìm giới hạn của nó.

**Bài 1.10.** Chứng minh rằng dãy số xác định bởi

$$a_n = \sqrt{1 + \sqrt{2 + \sqrt{3 + \ldots + \sqrt{n}}}}$$

là dãy hội tụ.

**Bài 1.11.** Với mọi $$n \geqslant 1$$, đặt

$$a_n = \frac{1 \cdot 4 \cdot 7 \cdots (3n - 2)}{2 \cdot 5 \cdot 8 \cdots (3n - 1)}.$$

Chứng minh rằng

$$\frac{1}{\sqrt{3n + 1}} \leqslant a_n \leqslant \frac{1}{\sqrt[3]{3n + 1}}.$$

**Bài 1.12.** Cho $$d \in \mathbb{R}$$. Với mỗi số nguyên dương $$m$$, định nghĩa dãy $$a_m(n)$$ bởi $$a_m(0) = d \cdot 2^{-m}$$ và $$a_m(n+1) = a_m(n)^2 + 2a_m(n)$$ với mọi $$n \geqslant 0$$. Tính giới hạn $$\lim_{n \to \infty} a_n(n)$$.

**Bài 1.13.** Cho $$\alpha \in \mathbb{R}$$ và định nghĩa dãy $$(a_n)$$ bởi $$a_0 = \alpha$$, $$a_1 = 1$$ và $$a_{n+2} = \lvert a_{n+1} - a_n \rvert$$ với mọi $$n \geqslant 0$$. Với những giá trị nào của $$\alpha$$ thì dãy này có phần tử lặp lại? Hay nói cách khác, với những giá trị nào của $$\alpha$$ thì dãy này trở nên tuần hoàn kể từ một lúc nào đó?

**Bài 1.14.** Cho $$\alpha > 0$$. Chứng minh rằng

$$\lim_{n \to \infty} \left(1 + \frac{\alpha}{n}\right)^n = e^{\alpha}.$$

**Bài 1.15.** Dãy $$a_n = \tan(\pi\sqrt{n^2 - n})$$ có hội tụ không?

**Bài 1.16.** Cho dãy $$(a_n)_{n \geqslant 0}$$ thỏa mãn $$a_{n+1} = 4a_n(1 - a_n)$$ với mọi $$n \geqslant 0$$. Có bao nhiêu dãy như vậy thỏa mãn $$a_{2023} = a_0$$?

**Bài 1.17.** Cho $$m, n \in \mathbb{N}$$. Tính giới hạn

$$\lim_{x \to 0} \frac{\cos(x)^{1/m} - \cos(x)^{1/n}}{x^2}.$$

**Bài 1.18.** Cho $$x_1, \ldots, x_n \in \mathbb{R}$$ và $$y_1, \ldots, y_n > 0$$. Chứng minh rằng

$$\frac{x_1^2}{y_1} + \ldots + \frac{x_n^2}{y_n} \geqslant \frac{(x_1 + \ldots + x_n)^2}{y_1 + \ldots + y_n}.$$

**Bài 1.19.** Chứng minh rằng với mọi số nguyên $$n > 1$$, ta có

$$1 \cdot 3 \cdot 5 \cdots (2n - 1) < n^n.$$

**Bài 1.20.** Chứng minh rằng với mọi $$a, b, c > 0$$, ta có

$$\frac{bc}{b + c} + \frac{ca}{c + a} + \frac{ab}{a + b} \leqslant \frac{a + b + c}{2}.$$

**Bài 1.21.** Chứng minh rằng với mọi $$x, y, z \in \mathbb{R}$$, ta có

$$x^4 + y^4 + z^2 \geqslant \sqrt{8}\,xyz.$$

**Bài 1.22.** Chứng minh rằng với mọi $$x, y, z \in \mathbb{R}$$, ta có

$$x^2 + y^2 + z^2 \geqslant x\sqrt{y^2 + z^2} + y\sqrt{x^2 + z^2}.$$

Khi nào dấu bằng xảy ra?

**Bài 1.23.** Cho $$x, y, z \geqslant 0$$ thỏa mãn $$(1 + x)(1 + y)(1 + z) = 8$$. Chứng minh rằng $$xyz \leqslant 1$$.

**Bài 1.24.** Chứng minh rằng với mọi $$x, y, z, w > 0$$, ta có

$$\frac{1}{x} + \frac{1}{y} + \frac{4}{z} + \frac{16}{w} \geqslant \frac{64}{x + y + z + w}.$$

**Bài 1.25.** Chứng minh rằng với mọi $$x, y \geqslant 0$$, ta có

$$x^4 + y^4 + 8 \geqslant 8xy.$$

**Bài 1.26.** Cho $$m \in \mathbb{N}$$ và $$a, b > 0$$. Chứng minh rằng

$$\left(1 + \frac{a}{b}\right)^m + \left(1 + \frac{b}{a}\right)^m \geqslant 2^{m+1}.$$

**Bài 1.27.** Cho $$m, n \in \mathbb{N}$$ và $$x, y \geqslant 0$$. Chứng minh rằng

$$x^m y^n \leqslant \left(\frac{mx + ny}{m + n}\right)^{m+n}.$$

**Bài 1.28.** Cho số nguyên $$n \geqslant 2$$ và $$a > 1$$. Chứng minh rằng

$$a^n - 1 > n\left(a^{\frac{n+1}{2}} - a^{\frac{n-1}{2}}\right).$$

**Bài 1.29.** Cho $$A, B$$ và $$C$$ là ba góc của một tam giác. Chứng minh rằng

$$\sin(A) + \sin(B) + \sin(C) \geqslant \frac{3\sqrt{3}}{2}.$$

**Bài 1.30.** Cho $$a_1, a_2, a_3 > 0$$. Chứng minh rằng

$$\frac{a_1^2 + a_2^2 + a_3^2}{a_1^3 + a_2^3 + a_3^3} \geqslant \frac{a_1^3 + a_2^3 + a_3^3}{a_1^4 + a_2^4 + a_3^4}.$$

**Bài 1.31.** Cho $$a, b, p \in \mathbb{R}$$ với $$0 \leqslant p \leqslant 1$$. Chứng minh rằng

$$\lvert a + b \rvert^p \leqslant \lvert a \rvert^p + \lvert b \rvert^p.$$

**Bài 1.32.** Cho $$n > 8$$. Trong hai số $$\sqrt{n}^{\sqrt{n+1}}$$ và $$\sqrt{n+1}^{\sqrt{n}}$$, số nào lớn hơn?

**Bài 1.33.** Cho $$0 \leqslant p, q, r \leqslant 1$$. Chứng minh rằng

$$(p - q)(q - r)(r - p) < \frac{8}{27}.$$

**Bài 1.34.** Cho $$a, b, c, A, B, C \in \mathbb{R}$$ với $$a, A \neq 0$$. Giả sử rằng

$$\lvert ax^2 + bx + c \rvert \leqslant \lvert Ax^2 + Bx + C \rvert$$

với mọi $$x \in \mathbb{R}$$. Chứng minh rằng

$$\lvert b^2 - 4ac \rvert \leqslant \lvert B^2 - 4AC \rvert.$$

**Bài 1.35.** Cho $$x_1, \ldots, x_n$$ là một hoán vị của tập $$\{1, 2, \ldots, n\}$$. Tìm giá trị lớn nhất của

$$x_1 x_2 + x_2 x_3 + \ldots + x_{n-1} x_n + x_n x_1.$$

**Bài 1.36.** Chứng minh rằng với mọi $$n \in \mathbb{N}$$, ta có

$$\frac{1}{2ne} < \frac{1}{e} - \left(1 - \frac{1}{n}\right)^n < \frac{1}{ne}.$$

**Bài 1.37.** ($$\ast$$) Cho số thực dương $$a \neq 1$$. Tính giới hạn

$$\lim_{x \to \infty} \left(\frac{a^x - 1}{x(a - 1)}\right)^{1/x}.$$

**Bài 1.38.** ($$\ast$$) Tính giới hạn

$$\lim_{n \to \infty} \frac{1}{\sqrt{n}} \left(\frac{1}{\sqrt{1}} + \frac{1}{\sqrt{2}} + \ldots + \frac{1}{\sqrt{n}}\right).$$

**Bài 1.39.** ($$\ast$$) Tính giới hạn

$$\lim_{k \to \infty} \frac{1}{k} \int_0^k (1 + \sin(2x))^{1/x}\,dx.$$

**Bài 1.40.** ($$\ast$$) Tính giới hạn

$$\lim_{n \to \infty} \left(\left(\frac{1}{n}\right)^1 \left(\frac{2}{n}\right)^2 \cdots \left(\frac{n}{n}\right)^n\right)^{1/n^2}.$$

**Bài 1.41.** ($$\ast$$) Với $$x \in \mathbb{R}$$, tính giá trị giới hạn

$$\lim_{n \to \infty} \cos\frac{x}{2} \cdot \cos\frac{x}{4} \cdots \cos\frac{x}{2^n}.$$

**Bài 1.42.** ($$\ast$$) Chứng minh rằng

$$\lim_{n \to \infty} \frac{1}{n} \left(\frac{2 \cdot 4 \cdots (2n)}{1 \cdot 3 \cdots (2n - 1)}\right)^2 = \pi.$$

**Bài 1.43.** ($$\ast$$) Cho $$a_1, \ldots, a_n \geqslant 0$$. Chứng minh rằng

$$(1 + a_1) \cdots (1 + a_n) \geqslant \left(1 + \sqrt[n]{a_1 \cdots a_n}\right)^n.$$

**Bài 1.44.** ($$\ast$$) Xét $$a_1, \ldots, a_n \geqslant 0$$ sao cho $$a_1 + \ldots + a_n = 1$$. Chứng minh rằng

$$(a_1 + a_2)(a_1 + a_2 + a_3) \cdots (a_1 + a_2 + \ldots + a_{n-1}) \geqslant 4^{n-1} a_1 \cdots a_n.$$

**Bài 1.45.** ($$\ast$$) Cho $$a_1 < a_2 < \ldots < a_{2n+1}$$ là các số thực. Chứng minh rằng

$$\sqrt[n]{a_1 - a_2 + a_3 - \ldots - a_{2n} + a_{2n+1}} \geqslant \sqrt[n]{a_1} - \sqrt[n]{a_2} + \sqrt[n]{a_3} - \ldots - \sqrt[n]{a_{2n}} + \sqrt[n]{a_{2n+1}}.$$

**Bài 1.46.** ($$\ast$$) Cho $$n > 1$$ và $$x_1, \ldots, x_n > 0$$ sao cho $$x_1 + \ldots + x_n = 1$$. Chứng minh rằng

$$\frac{x_1}{\sqrt{1 - x_1}} + \ldots + \frac{x_n}{\sqrt{1 - x_n}} \geqslant \frac{\sqrt{x_1} + \ldots + \sqrt{x_n}}{\sqrt{n - 1}}.$$

**Bài 1.47.** ($$\ast$$) Cho $$a, b, c$$ là độ dài ba cạnh của một tam giác. Chứng minh rằng

$$\frac{3}{2} \leqslant \frac{a}{b + c} + \frac{b}{c + a} + \frac{c}{a + b} \leqslant 2.$$

**Bài 1.48.** ($$\ast$$) Cho $$a_1, \ldots, a_n \geqslant 0$$ và $$b_1, \ldots, b_n \geqslant 0$$. Chứng minh rằng

$$(a_1 \cdots a_n)^{1/n} + (b_1 \cdots b_n)^{1/n} \leqslant \bigl((a_1 + b_1) \cdots (a_n + b_n)\bigr)^{1/n}.$$

## 1.6 Bài toán IMC

**Bài 1.49.** (1996) ($$\ast$$) Cho dãy $$(a_n)$$ xác định bởi $$a_1 = 1$$ và

$$a_n = \frac{1}{n} \sum_{k=1}^{n-1} a_k a_{n-k}$$

với mọi $$n \geqslant 2$$. Chứng minh rằng $$2/3 \leqslant \limsup \lvert a_n \rvert^{1/n} < 1/\sqrt{2}$$.

**Bài 1.50.** (1996) ($$\ast$$) Chứng minh rằng với mọi dãy $$(a_n)$$ gồm các số thực dương sao cho $$\sum_{n=1}^{\infty} a_n < \infty$$, ta có

$$\sum_{n=1}^{\infty} (a_1 a_2 \cdots a_n)^{1/n} < e \sum_{n=1}^{\infty} a_n.$$

**Bài 1.51.** (1999) Cho $$x_1, \ldots, x_n \geqslant -1$$ thỏa mãn $$\sum_{i=1}^n x_i^3 = 0$$. Chứng minh rằng $$\sum_{i=1}^n x_i \leqslant n/3$$.

**Bài 1.52.** (2000) Cho $$(x_i)$$ là một dãy giảm các số dương. Chứng minh rằng

$$\left(\sum_{i=1}^n x_i^2\right)^{1/2} \leqslant \sum_{i=1}^n \frac{x_i}{\sqrt{i}}.$$

**Bài 1.53.** (2001) ($$\ast$$) Cho $$a_0 = \sqrt{2}$$, $$b_0 = 2$$ và với mọi $$n \geqslant 0$$: $$a_{n+1} = \sqrt{2 - \sqrt{4 - a_n^2}}$$ và $$b_{n+1} = 2b_n / (2 + \sqrt{4 + b_n^2})$$. Chứng minh rằng cả $$a_n$$ và $$b_n$$ đều là dãy giảm và hội tụ về không. Hơn nữa, chứng minh rằng dãy $$2^n a_n$$ là dãy tăng và dãy $$2^n b_n$$ là dãy giảm, nhưng chúng hội tụ về cùng một giới hạn. Cuối cùng, chứng minh rằng tồn tại hằng số $$C > 0$$ sao cho $$0 < b_n - a_n < C/8^n$$ với mọi $$n \in \mathbb{N}$$.

**Bài 1.54.** (2004) Cho $$S \subset \mathbb{R}$$ sao cho $$\lvert s_1 + s_2 + \ldots + s_k \rvert < 1$$ với mọi tập con hữu hạn $$\{s_1, \ldots, s_k\} \subset S$$. Chứng minh rằng $$S$$ là tập hữu hạn hoặc đếm được.

**Bài 1.55.** (2004) Với mỗi $$n \geqslant 2$$, gọi $$S_n$$ là tập tất cả các tổng $$\sum_{k=1}^n x_k$$ với $$0 \leqslant x_1, \ldots, x_n \leqslant \pi/2$$ và

$$\sum_{k=1}^n \sin(x_k) = 1.$$

Chứng minh rằng $$S_n$$ là một đoạn. Gọi $$l_n$$ là độ dài của nó. Tính $$\lim_{n \to \infty} l_n$$.

**Bài 1.56.** (2010) Cho $$a_1 = \sqrt{5}$$ và $$a_{n+1} = a_n^2 - 2$$. Tính giới hạn

$$\lim_{n \to \infty} \frac{\prod_{k=1}^n a_k}{a_{n+1}}.$$

**Bài 1.57.** (2010) ($$\ast$$) Cho các số thực $$-1 \leqslant a, b, c \leqslant 1$$ thỏa mãn $$1 + 2abc \geqslant a^2 + b^2 + c^2$$. Chứng minh rằng với mọi số nguyên dương $$n$$, ta có $$1 + 2(abc)^n \geqslant a^{2n} + b^{2n} + c^{2n}$$.

**Bài 1.58.** (2010) Một dãy số thực $$(x_n)$$ thỏa mãn $$x_{n+1} = x_n \cos(x_n)$$ với mọi $$n \geqslant 1$$. Dãy này có hội tụ với mọi cách chọn $$x_1$$ không? Còn đối với dãy $$x_{n+1} = x_n \sin(x_n)$$ thì sao?

**Bài 1.59.** (2010) Cho các số thực $$a_0, \ldots, a_n > 0$$ sao cho $$a_{k+1} - a_k \geqslant 1$$ với mọi $$0 \leqslant k < n$$. Chứng minh rằng

$$1 + \frac{1}{a_0}\left(1 + \frac{1}{a_1 - a_0}\right) \cdots \left(1 + \frac{1}{a_n - a_0}\right) \leqslant \left(1 + \frac{1}{a_0}\right)\left(1 + \frac{1}{a_1}\right) \cdots \left(1 + \frac{1}{a_n}\right).$$

**Bài 1.60.** (2011) Cho dãy số thực $$(a_n)$$ với $$1/2 < a_n < 1$$ với mọi $$n \geqslant 0$$. Định nghĩa dãy $$x_n$$ bởi $$x_0 = a_0$$ và

$$x_{n+1} = \frac{a_{n+1} + x_n}{1 + a_{n+1} x_n}.$$

Dãy này có luôn hội tụ không? Các giới hạn khả dĩ của nó là gì?

</article>
