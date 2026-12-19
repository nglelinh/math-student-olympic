---
layout: page
title: "Chương 10: Giải tích IV — Tài liệu ôn luyện IMC"
lang: vi
permalink: /tuyen-tap/imc-training/ch10-analysis-4/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">Tài liệu ôn luyện IMC</a> / <strong>Chương 10: Giải tích IV</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chương 10 &middot; Trang 77–86
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Ta kết thúc phần thảo luận về giải tích bằng một số khái niệm nâng cao hơn liên quan đến hàm số, bao gồm các phép thế khéo léo, phương trình hàm và bất đẳng thức.

## 10.1 Hàm lượng giác

Các hàm lượng giác, bắt nguồn từ $$\sin$$ và $$\cos$$, mang tính số học nhiều hơn ta tưởng khi nhìn thoáng qua. Ở chương trước ta đã thấy định nghĩa của chúng thông qua khai triển chuỗi lũy thừa. Sử dụng số phức, chúng được định nghĩa dễ dàng hơn nhiều:

$$\sin(x) = \frac{e^{ix} - e^{-ix}}{2i} \quad \text{và} \quad \cos(x) = \frac{e^{ix} + e^{-ix}}{2}.$$

Đôi khi, các tương tự thực của chúng cũng xuất hiện, đó là các hàm hyperbolic:

$$\sinh(x) = \frac{e^x - e^{-x}}{2} \qquad \cosh(x) = \frac{e^x + e^{-x}}{2}.$$

Ứng dụng của hàm lượng giác hiệu quả nhất khi ta nhận ra các công thức đặc trưng của chúng; ta liệt kê một vài công thức tại đây:

$$\begin{aligned}
\sin(x)^2 + \cos(x)^2 &= 1; \\
\sin(x \pm y) &= \sin(x)\cos(y) \pm \cos(x)\sin(y); \\
\cos(x \pm y) &= \cos(x)\cos(y) \mp \sin(x)\sin(y); \\
\tan(x \pm y) &= \frac{\tan(x) \pm \tan(y)}{1 \mp \tan(x)\tan(y)}; \\
\sin(2x) &= 2\sin(x)\cos(x); \\
\cos(2x) &= 2\cos(x)^2 - 1; \\
\tan(2x) &= \frac{2\tan(x)}{1 - \tan(x)^2}; \\
\sin(x) + \sin(y) &= 2\sin\frac{x+y}{2}\cos\frac{x-y}{2}; \\
\sin(x) - \sin(y) &= 2\cos\frac{x+y}{2}\sin\frac{x-y}{2}; \\
\cos(x) + \cos(y) &= 2\cos\frac{x+y}{2}\cos\frac{x-y}{2}; \\
\cos(x) - \cos(y) &= -2\sin\frac{x+y}{2}\sin\frac{x-y}{2}.
\end{aligned}$$

Đôi khi khó nhận ra khi nào một phép thế lượng giác khéo léo là hướng đi đúng, nhưng chẳng hạn các biểu thức như $$2x^2 - 1$$ có thể gợi ý sự xuất hiện của hàm cô-sin. Tương tự, sự xuất hiện bất ngờ của hằng số $$\pi$$ thường báo hiệu một cấu trúc lượng giác ẩn đang chờ được khám phá và khai thác.

## 10.2 Phương trình hàm

Phương trình hàm là một chủ đề rất kinh điển, ngay cả trong các kỳ thi Olympic trung học, yêu cầu tìm tất cả các hàm số thỏa mãn một hệ điều kiện cho trước. Phương trình hàm sau đây đặc biệt nổi tiếng.

**Mệnh đề 10.1.** *(Phương trình Cauchy)* *Cho $$f : \mathbb{Q} \to \mathbb{R}$$ là một hàm số thỏa mãn phương trình $$f(x + y) = f(x) + f(y)$$ với mọi $$x, y \in \mathbb{Q}$$. Khi đó $$f(x) = cx$$ với một hằng số $$c \in \mathbb{R}$$ nào đó.*

Cần nhấn mạnh rằng bằng tiên đề chọn, người ta có thể xây dựng các nghiệm rất xấu và gián đoạn của phương trình này cho hàm tổng quát $$f : \mathbb{R} \to \mathbb{R}$$, nhưng trên $$\mathbb{Q}$$ mọi thứ đều diễn ra rất đẹp. Khi kết hợp thêm điều kiện liên tục, kết luận tương tự cũng đúng trên toàn bộ $$\mathbb{R}$$.

Một kỹ thuật phổ biến khi giải phương trình hàm là liên tục thay thế các biểu thức vào chính nó. Nếu bạn nhận ra một biểu thức $$g(x)$$ trong phương trình hàm chứa hàm ẩn $$f$$ có tính chất $$g(g(\dots(g(x))\dots)) = x$$, ta thường suy ra được nhiều thông tin thú vị. Các ví dụ thường gặp là

$$g(x) = 1 - x \quad \text{với} \quad g(g(x)) = x, \quad \text{và} \quad g(x) = \frac{1}{1 - x}, \quad \text{với} \quad g(g(g(x))) = x.$$

Tại kỳ thi IMC, khác với các kỳ thi Olympic trung học, phương trình hàm thường được kết hợp với đạo hàm hoặc tích phân để tạo thành các phương trình vi phân thú vị. Điều quan trọng là phải nhớ nghiệm của một số phương trình cơ bản nhất, chẳng hạn như

$$f(x) = \alpha \cdot f'(x) \implies f(x) = c \cdot e^{\alpha x}.$$

Ta cũng nhất thiết phải nhớ rằng

$$\frac{d}{dx} \log(f(x)) = \frac{f'(x)}{f(x)}.$$

Các mẹo khác để giải phương trình hàm là cố gắng chứng minh $$f$$ toàn ánh hoặc đơn ánh, vì điều này đôi khi cho phép ta giản ước $$f$$ trong các biểu thức. Nếu gặp biểu thức $$f(f(x))$$, việc xét $$f(f(f(x)))$$ theo hai cách khác nhau có thể mang lại thêm thông tin. Đôi khi cũng hữu ích khi xác định tập hợp các $$x$$ sao cho $$f(x) = x$$. Đừng bao giờ quên áp dụng quy nạp nếu có điều kiện cộng tính trên đối số của hàm; đôi khi nó kết hợp với tính liên tục tạo ra hiệu quả rất mạnh mẽ. Nếu phương trình hàm có tính đối xứng, hãy khai thác tính đối xứng đó. Cuối cùng, điều quan trọng nhất khi đối mặt với một phương trình hàm là thử thay một số giá trị tường minh cho các biến; việc thế $$x = 0$$ hoặc $$x = y$$ thường làm lộ ra các phương trình mạnh mẽ ẩn sau vẻ bề ngoài rối rắm.

## 10.3 Bất đẳng thức

Một trong những bất đẳng thức đơn giản nhất về hàm số đến từ việc xét đạo hàm của nó.

**Mệnh đề 10.2.** *Cho $$f : [a, b] \to \mathbb{R}$$ là một hàm số liên tục trên $$[a, b]$$ và khả vi liên tục trên $$(a, b)$$. Giả sử $$f'(x) \geqslant 0$$ với mọi $$x \in (a, b)$$. Khi đó $$f(b) \geqslant f(a)$$, đẳng thức xảy ra khi và chỉ khi $$f' = 0$$.*

Tuy nhiên, còn có những bất đẳng thức sâu sắc hơn về hàm số, trong đó bất đẳng thức sau rất nổi tiếng.

**Định lý 10.3.** *(Bất đẳng thức Jensen)* *Cho $$f : [a, b] \to \mathbb{R}$$ là hàm liên tục trên $$[a, b]$$ và khả vi hai lần trên $$(a, b)$$. Giả sử $$f''(x) \geqslant 0$$ với mọi $$x \in (a, b)$$. Với mọi $$x_1, \dots, x_n \in [a, b]$$ tùy ý và mọi $$\lambda_1, \dots, \lambda_n \geqslant 0$$ thỏa mãn $$\lambda_1 + \dots + \lambda_n = 1$$, ta có*

$$f(\lambda_1 x_1 + \dots + \lambda_n x_n) \leqslant \lambda_1 f(x_1) + \dots + \lambda_n f(x_n).$$

*Đặc biệt, ta có*

$$f\!\left(\frac{x_1 + \dots + x_n}{n}\right) \leqslant \frac{f(x_1) + \dots + f(x_n)}{n}.$$

*Điều này kéo theo phiên bản liên tục sau:*

$$\text{nếu } \int_C \lambda(x)\,dx = 1 \quad \text{thì} \quad f\!\left(\int_C x\lambda(x)\,dx\right) \leqslant \int_C f(x)\lambda(x)\,dx.$$

Có một phiên bản liên tục tương ứng với bất đẳng thức tổng quát về các trung bình lũy thừa.

**Định lý 10.4.** *Cho $$p \geqslant q$$ và $$f$$ khả tích trên tập đo được $$C \subset \mathbb{R}$$. Khi đó*

$$\left(\int_C \lvert f(x) \rvert^p\,dx\right)^{1/p} \geqslant \left(\int_C \lvert f(x) \rvert^q\,dx\right)^{1/q},$$

*đẳng thức chỉ xảy ra khi $$p = q$$ hoặc $$f$$ là hàm hằng.*

Kết quả sau là một dạng phát biểu khác của bất đẳng thức Cauchy-Schwarz.

**Hệ quả 10.5.** *Cho $$f, g$$ là các hàm khả tích trên tập đo được $$C \subset \mathbb{R}$$. Khi đó*

$$\left(\int_C f(x)g(x)\,dx\right)^2 \leqslant \left(\int_C \lvert f(x) \rvert^2\,dx\right)\left(\int_C \lvert g(x) \rvert^2\,dx\right).$$

Cuối cùng, bất đẳng thức Hölder kết hợp cả hai kết quả trên.

**Định lý 10.6.** *(Bất đẳng thức Hölder)* *Cho $$p, q \geqslant 1$$ thỏa mãn $$1/p + 1/q = 1$$. Khi đó với mọi cặp hàm khả tích trên tập con đo được $$C \subset \mathbb{R}$$, ta có*

$$\int_C \lvert f(x)g(x) \rvert\,dx \leqslant \left(\int_C \lvert f(x) \rvert^p\,dx\right)^{1/p} \left(\int_C \lvert g(x) \rvert^q\,dx\right)^{1/q}.$$

*Đẳng thức chỉ xảy ra khi $$\lvert f \rvert^p$$ và $$\lvert g \rvert^q$$ tỉ lệ với nhau theo một hằng số cố định.*

## 10.4 Các ví dụ

**Ví dụ 10.7.** *(IMC 2022)* Cho $$f : [0, 1] \to (0, \infty)$$ là một hàm khả tích có tính chất $$f(x) \cdot f(1 - x) = 1$$ với mọi $$x \in [0, 1]$$. Chứng minh rằng

$$\int_0^1 f(x)\,dx \geqslant 1.$$

**Lời giải:** Ta suy ra các bất đẳng thức

$$\left(\sqrt{f(x)} - \sqrt{f(1 - x)}\right)^2 \geqslant 0 \implies f(x) + f(1 - x) \geqslant 2\sqrt{f(x)f(1 - x)} = 2.$$

Bằng tính đối xứng, ta có

$$\int_0^1 f(x)\,dx = \int_0^1 f(1 - x)\,dx.$$

Do đó, ta thu được

$$\int_0^1 f(x)\,dx = \int_0^1 \frac{f(x) + f(1 - x)}{2}\,dx \geqslant \int_0^1 1\,dx = 1,$$

hoàn tất chứng minh. $$\triangle$$

**Ví dụ 10.8.** Tìm tất cả các hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(0) = 1 \quad \text{và} \quad f(2x) - f(x) = x$$

với mọi $$x \in \mathbb{R}$$.

**Lời giải:** Ta viết lại phương trình đã cho thành $$f(x/2) = f(x) - x/2$$ với mọi $$x \in \mathbb{R}$$. Lặp lại phép thế này, ta thu được

$$\begin{aligned}
f(x/4) &= f(x/2) - x/4 = f(x) - x/2 - x/4; \\
f(x/8) &= f(x) - x/2 - x/4 - x/8; \\
&\dots \\
f(x/2^n) &= f(x) - \sum_{k=1}^n \frac{x}{2^k} = f(x) - \frac{2^n - 1}{2^n}x.
\end{aligned}$$

Bây giờ cho $$n \to \infty$$, sử dụng tính liên tục giả thiết của $$f$$, ta được

$$1 = f(0) = f(x) - x.$$

Vậy $$f(x) = x + 1$$ với mọi $$x \in \mathbb{R}$$. $$\triangle$$

## 10.5 Bài tập

**Bài 10.1.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(x) + xf(1 - x) = 1 + x \quad \text{với mọi } x \in \mathbb{R}.$$

**Bài 10.2.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(x) = 1 + \int_0^x f(t)\,dt.$$

**Bài 10.3.** *Tìm tất cả các hàm số $$f : \mathbb{Z} \to \mathbb{Z}$$ thỏa mãn $$f(1) = 3$$ và*

$$f(x + y) = f(x) + f(y) + 1 \quad \text{với mọi } x, y \in \mathbb{Z}.$$

**Bài 10.4.** *Tìm tất cả các hàm tăng và nhân tính hoàn toàn (tức là $$f(mn) = f(m)f(n)$$ với mọi $$m, n$$) $$f : \mathbb{N} \to \mathbb{N}$$ thỏa mãn $$f(2) = 2$$.*

**Bài 10.5.** *Một hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(x) = f(x^2)$$ với mọi $$x \in \mathbb{R}$$. Chứng minh rằng $$f$$ là hàm hằng.*

**Bài 10.6.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ liên tục tại $$0$$ thỏa mãn*

$$f(x) = f\!\left(\frac{x}{1 - x}\right) \quad \text{với mọi } x \neq 1.$$

**Bài 10.7.** *Tìm tất cả các hàm số $$f : \mathbb{Z} \to \mathbb{Z}$$ với $$f(0) = 1$$ thỏa mãn*

$$f(f(n)) = n \quad \text{và} \quad f(f(n + 2) + 2) = n \quad \text{với mọi } n \in \mathbb{Z}.$$

**Bài 10.8.** *Tìm tất cả các hàm liên tục $$f : \mathbb{R} \setminus \{0, 1\} \to \mathbb{R}$$ sao cho với mọi $$x \in \mathbb{R} \setminus \{0, 1\}$$, ta có*

$$f(x) + f\!\left(\frac{x - 1}{x}\right) = x + 1.$$

**Bài 10.9.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(x)f(y) = f(x) + yf(x) \quad \text{với mọi } x, y \in \mathbb{R}.$$

**Bài 10.10.** *Xét hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ có tính chất*

$$f(2x^2 - 1) = 2xf(x) \quad \text{với mọi } x \in [0, 1].$$

*Chứng minh rằng $$f = 0$$ trên $$[-1, 1]$$.*

**Bài 10.11.** *Tìm tất cả các hàm khả vi liên tục $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn với mọi $$x \in \mathbb{R}$$ phương trình*

$$f(x)^2 = \int_0^x f(t)^2 + f'(t)^2\,dt + 2023.$$

**Bài 10.12.** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn với mọi $$x, y \in \mathbb{R}$$ phương trình*

$$f(x^2 - y^2) = (x - y)(f(x) + f(y)).$$

**Bài 10.13.** *Xét một hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(2x - f(x)) = x \quad \text{với mọi } x \in \mathbb{R}.$$

*Giả sử $$f(\alpha) = \alpha$$ với một $$\alpha \in \mathbb{R}$$ nào đó. Chứng minh rằng khi đó $$f(x) = x$$ với mọi $$x \in \mathbb{R}$$. Kết luận này có còn đúng không nếu không nhất thiết tồn tại một $$\alpha$$ như vậy?*

**Bài 10.14.** *Cho $$c > 0$$. Tìm tất cả các hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ có tính chất*

$$f(x) = f(x^2 + c) \quad \text{với mọi } x \in \mathbb{R}.$$

**Bài 10.15.** *Tìm tất cả các số $$\alpha > 0$$ có tính chất: với mọi hàm khả vi $$f : \mathbb{R} \to \mathbb{R}_{>0}$$ sao cho $$f'(x) > f(x)$$ với mọi $$x \in \mathbb{R}$$, tồn tại một số $$N \in \mathbb{R}$$ sao cho $$f(x) > e^{\alpha x}$$ với mọi $$x > N$$.*

**Bài 10.16.** *Cho $$a, b \in (0, 1/2)$$ và $$g$$ là một hàm liên tục thỏa mãn*

$$g(g(x)) = ag(x) + bx \quad \text{với mọi } x \in \mathbb{R}.$$

*Chứng minh rằng $$g(x) = cx$$ với một $$c \in \mathbb{R}$$ nào đó.*

**Bài 10.17.** *Chứng minh rằng không tồn tại hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(f(x) + y) = f(x) + 3x + yf(y) \quad \text{với mọi } x, y \in \mathbb{R}.$$

**Bài 10.18.** *Tìm tất cả các hàm khả vi $$f : (0, \infty) \to (0, \infty)$$ sao cho tồn tại $$a \in \mathbb{R}$$ thỏa mãn*

$$f'(a/x) = x/f(x) \quad \text{với mọi } x > 0.$$

**Bài 10.19.** *Tìm tất cả các hàm số $$f : \mathbb{R} \setminus \{0\} \to \mathbb{R} \setminus \{0\}$$ thỏa mãn*

$$xf(x^2 f(y)) = yf(x) \quad \text{với mọi } x, y \in \mathbb{R}.$$

**Bài 10.20.** *Tìm tất cả các hàm khả vi hai lần $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f'(x)f''(x) = 0$$ với mọi $$x \in \mathbb{R}$$.*

**Bài 10.21.** *Tìm tất cả các hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$f(x) + \int_0^x (x - t)f(t)\,dt = 1 \quad \text{với mọi } x \in \mathbb{R}.$$

**Bài 10.22.** *Cho $$f : [-2, 2] \to \mathbb{R}$$ khả vi liên tục. Chứng minh rằng tồn tại $$x \in (-2, 2)$$ sao cho*

$$f'(x) - f(x)^2 < 1.$$

**Bài 10.23. (*)** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn*

$$\lvert x \rvert f(y) + yf(x) = f(xy) + f(x^2) + f(f(y)) \quad \text{với mọi } x, y \in \mathbb{R}.$$

**Bài 10.24. (*)** *Cho $$a > 0$$. Với giá trị nào của $$a$$ thì tích phân*

$$\int_a^{a^2} \frac{1}{x + \sqrt{x}}\,dx \quad \text{đạt giá trị nhỏ nhất?}$$

**Bài 10.25. (*)** *Xét tập hợp các hàm khả vi liên tục $$f : [0, 1] \to \mathbb{R}$$ thỏa mãn $$f(0) = 0$$ và $$f(1) = 1$$. Tìm giá trị nhỏ nhất của*

$$\int_0^1 \lvert f'(x) - f(x) \rvert\,dx.$$

**Bài 10.26. (*)** *Cho $$f : [0, 1] \to \mathbb{R}$$ liên tục. Chứng minh rằng*

$$\int_0^1 \int_0^1 \lvert f(x) + f(y) \rvert\,dx\,dy \geqslant \int_0^1 \lvert f(x) \rvert\,dx.$$

**Bài 10.27. (*)** *Cho $$f(x, y) : [0, 1] \times [0, 1] \to \mathbb{R}$$ liên tục. Định nghĩa*

$$A = \int_0^1 \left(\int_0^1 f(x, y)\,dx\right)^2 dy + \int_0^1 \left(\int_0^1 f(x, y)\,dy\right)^2 dx$$

*và đại lượng tương ứng*

$$B = \left(\int_0^1 \int_0^1 f(x, y)\,dx\,dy\right)^2 + \int_0^1 \int_0^1 f(x, y)^2\,dx\,dy.$$

*Chứng minh rằng $$A \leqslant B$$.*

## 10.6 Các bài toán IMC

**Bài 10.28. (1994)** *Cho $$f : (a, b) \to \mathbb{R}$$ là một hàm khả vi liên tục có các tính chất*

$$\lim_{x \to a} f(x) = \infty, \quad \lim_{x \to b} f(x) = -\infty \quad \text{và} \quad f'(x) + f(x)^2 \geqslant -1 \quad \text{với mọi } x \in (a, b).$$

*Chứng minh rằng $$b - a \geqslant \pi$$ và tìm tất cả các hàm $$f$$ để đẳng thức xảy ra.*

**Bài 10.29. (1994)** *Cho $$f : [a, b] \to \mathbb{R}$$ khả vi liên tục với $$f(a) = 0$$. Giả sử với một số $$\lambda > 0$$ nào đó, ta có*

$$\lvert f'(x) \rvert \leqslant \lambda \lvert f(x) \rvert \quad \text{với mọi } x \in [a, b].$$

*Chứng minh rằng $$f = 0$$.*

**Bài 10.30. (1995)** *Cho $$f : [0, 1] \to \mathbb{R}$$ là một hàm liên tục sao cho với mọi $$x \in [0, 1]$$, ta có*

$$\int_x^1 f(t)\,dt \geqslant \frac{1 - x^2}{2}.$$

*Chứng minh rằng*

$$\int_0^1 f(t)^2\,dt \geqslant \frac{1}{3}.$$

**Bài 10.31. (1996)** *Cho $$n \in \mathbb{N}$$. Tính tích phân*

$$\int_{-\pi}^{\pi} \frac{\sin(nx)}{(1 + 2^x)\sin(x)}\,dx.$$

**Bài 10.32. (1998)** *Cho $$f : [0, 1] \to \mathbb{R}$$ là một hàm liên tục có tính chất với mọi $$x, y \in [0, 1]$$, ta có*

$$xf(y) + yf(x) \leqslant 1.$$

*Chứng minh rằng*

$$\int_0^1 f(x)\,dx \leqslant \frac{\pi}{4}.$$

*Đẳng thức có thể xảy ra không?*

**Bài 10.33. (1999)** *Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số thỏa mãn*

$$\left\lvert \sum_{k=1}^n 3^k (f(x + ky) - f(x - ky)) \right\rvert \leqslant 1,$$

*với mọi $$n \in \mathbb{N}$$ và mọi $$x, y \in \mathbb{R}$$. Chứng minh rằng $$f$$ phải là hàm hằng.*

**Bài 10.34. (1999)** *Tìm tất cả các hàm đơn điệu ngặt $$f : (0, \infty) \to (0, \infty)$$ thỏa mãn*

$$f(x^2 / f(x)) = x \quad \text{với mọi } x > 0.$$

**Bài 10.35. (1999)** *Tìm tất cả các hàm số $$f : (0, \infty) \to (0, \infty)$$ thỏa mãn*

$$f(x)^2 \geqslant f(x + y)(f(x) + y) \quad \text{với mọi } x, y > 0.$$

**Bài 10.36. (2000)** *Tìm tất cả các hàm số $$f : \mathbb{R}_{>0} \to \mathbb{R}_{>0}$$ thỏa mãn với mọi $$x, y > 0$$ phương trình*

$$f(x)f(yf(x)) = f(x + y).$$

**Bài 10.37. (2001)** *Chứng minh rằng không tồn tại hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn đồng thời $$f(0) > 0$$ và*

$$f(x + y) \geqslant f(x) + yf(f(x)) \quad \text{với mọi } x, y \in \mathbb{R}.$$

**Bài 10.38. (2001)(*)** *Với mỗi số nguyên dương $$n$$, đặt $$f_n(\theta) = \sin(\theta)\sin(2\theta)\sin(4\theta) \cdots \sin(2^n\theta)$$. Chứng minh rằng*

$$\lvert f_n(\theta) \rvert \leqslant \frac{2}{\sqrt{3}} \lvert f_n(\pi/3) \rvert \quad \text{với mọi } \theta \in \mathbb{R} \text{ và } n \in \mathbb{N}.$$

**Bài 10.39. (2002)** *Có tồn tại một hàm khả vi liên tục $$f : \mathbb{R} \to \mathbb{R}$$ sao cho với mọi $$x \in \mathbb{R}$$ ta có cả*

$$f(x) > 0 \quad \text{và} \quad f'(x) = f(f(x))?$$

**Bài 10.40. (2003)** *Với mọi lựa chọn $$m, n \geqslant 1$$, tính giới hạn*

$$\lim_{x \to 0} \int_x^{2x} \frac{\sin(t)^m}{t^n}\,dt.$$

**Bài 10.41. (2004)** *Chứng minh rằng*

$$\int_0^1 \int_0^1 \frac{dx\,dy}{1/x + \lvert \log(y) \rvert - 1} \leqslant 1.$$

**Bài 10.42. (2005)(*)** *Cho $$f : \mathbb{R} \to [0, \infty)$$ là một hàm khả vi liên tục. Chứng minh rằng*

$$\left\lvert \int_0^1 f(x)^3\,dx - f(0)^2 \int_0^1 f(x)\,dx \right\rvert \leqslant \max_{0 \leqslant x \leqslant 1} \lvert f'(x) \rvert \left(\int_0^1 f(x)\,dx\right)^2.$$

**Bài 10.43. (2005)** *Cho $$f : (0, \infty) \to \mathbb{R}$$ là một hàm khả vi liên tục hai lần sao cho*

$$\lvert f''(x) + 2xf'(x) + (x^2 + 1)f(x) \rvert \leqslant 1$$

*với mọi $$x > 0$$. Chứng minh rằng $$\lim_{x \to \infty} f(x) = 0$$.*

**Bài 10.44. (2006)** *Với mỗi $$x \in (0, \pi/2)$$ cho trước, hãy xác định số nào lớn hơn giữa $$\tan(\sin(x))$$ và $$\sin(\tan(x))$$.*

**Bài 10.45. (2009)** *Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm khả vi hai lần thỏa mãn $$f(0) = 1$$ và $$f'(0) = 0$$, hơn nữa*

$$f''(x) - 5f'(x) + 6f(x) \geqslant 0 \quad \text{với mọi } x \geqslant 0.$$

*Chứng minh rằng với mọi $$x \geqslant 0$$, ta có*

$$f(x) \geqslant 3e^{2x} - 2e^{3x}.$$

**Bài 10.46. (2010)** *Cho $$0 < a < b$$. Chứng minh rằng*

$$\int_a^b (x^2 + 1)e^{-x^2}\,dx \geqslant e^{-a^2} - e^{-b^2}.$$

**Bài 10.47. (2012)** *Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm khả vi liên tục có tính chất*

$$f'(t) > f(f(t)) \quad \text{với mọi } t \in \mathbb{R}.$$

*Chứng minh rằng*

$$f(f(f(t))) \leqslant 0 \quad \text{với mọi } t \geqslant 0.$$

**Bài 10.48. (2013)** *Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm khả vi hai lần có tính chất $$f(0) = 0$$. Chứng minh rằng tồn tại $$c \in (-\pi/2, \pi/2)$$ sao cho*

$$f''(c) = f(c)(1 + 2\tan(c)^2).$$

**Bài 10.49. (2014)(*)** *Định nghĩa $$f(x) = \sin(x)/x$$. Chứng minh rằng với mọi $$x > 0$$ và $$n \geqslant 1$$, ta có*

$$\lvert f^{(n)}(x) \rvert < \frac{1}{n + 1},$$

*trong đó $$f^{(n)}$$ ký hiệu đạo hàm cấp $$n$$ của $$f$$.*

**Bài 10.50. (2016)** *Xét tập hợp các hàm liên tục $$f : [0, 1] \to \mathbb{R}$$ thỏa mãn*

$$f(x) + f(y) \geqslant \lvert x - y \rvert \quad \text{với mọi } x, y \in [0, 1].$$

*Tìm giá trị nhỏ nhất của*

$$\int_0^1 f(x)\,dx$$

*đối với các hàm trong tập hợp này.*

**Bài 10.51. (2017)** *Xét một hàm khả vi $$f : \mathbb{R} \to (0, \infty)$$ có tính chất với một hằng số $$L > 0$$ nào đó, ta có*

$$\lvert f'(x) - f'(y) \rvert \leqslant L \lvert x - y \rvert \quad \text{với mọi } x, y \in \mathbb{R}.$$

*Chứng minh rằng với mọi $$x \in \mathbb{R}$$, ta có*

$$f'(x)^2 < 2Lf(x).$$

**Bài 10.52. (2018)** *Tìm tất cả các hàm khả vi $$f : (0, \infty) \to \mathbb{R}$$ có tính chất*

$$f(b) - f(a) = (b - a)f'(\sqrt{ab}) \quad \text{với mọi } a, b > 0.$$

**Bài 10.53. (2019)** *Cho $$f : (-1, 1) \to \mathbb{R}$$ là một hàm khả vi hai lần sao cho $$2f'(x) + xf''(x) \geqslant 1$$ với mọi $$x \in (-1, 1)$$. Chứng minh rằng*

$$\int_{-1}^1 xf(x)\,dx \geqslant \frac{1}{3}.$$

**Bài 10.54. (2020)** *Tìm tất cả các hàm khả vi liên tục hai lần $$f : \mathbb{R} \to (0, \infty)$$ sao cho*

$$f''(x)f(x) \geqslant 2f'(x)^2 \quad \text{với mọi } x \in \mathbb{R}.$$

**Bài 10.55. (2023)** *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ có đạo hàm cấp hai liên tục thỏa mãn đẳng thức*

$$f(7x + 1) = 49f(x) \quad \text{với mọi } x \in \mathbb{R}.$$

</article>
