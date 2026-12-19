---
layout: page
title: "Chương 8: Đại số III (Cơ bản về đa thức) — Tài liệu ôn luyện IMC"
lang: vi
permalink: /tuyen-tap/imc-training/ch08-algebra-3/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">Tài liệu ôn luyện IMC</a> / <strong>Chương 8: Đại số III</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chương 8 &middot; Trang 65–70
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Đa thức thường tạo nên những bài toán rất thú vị vì bản chất của chúng nằm ngay tại giao điểm giữa đại số và giải tích; những ai yêu thích hình học đại số hẳn cũng sẽ thêm lĩnh vực này vào bức tranh chung. Trong nhiều bài toán về đa thức, ta cần kết hợp ý tưởng từ ít nhất hai trong các lĩnh vực này — điều được phản ánh rõ nét trong cả phần lý thuyết lẫn hệ thống bài tập dưới đây.

## 8.1 Cơ bản về đa thức

Một *đơn thức* là biểu thức có dạng $$ax^n$$ với $$n \geqslant 0$$ và thường có $$a \in k$$ với $$k \in \{\mathbb{Z}, \mathbb{Q}, \mathbb{R}, \mathbb{C}\}$$. Một *đa thức* là một tổ hợp tuyến tính hữu hạn các đơn thức. Mọi đa thức khác không đều có *bậc*, được định nghĩa là số mũ lớn nhất của $$x$$ có hệ số khác $$0$$; ta thường quy ước $$\deg(0) = -\infty$$. Ta có thể thực hiện phép chia có dư.

**Bổ đề 8.1.** *Cho $$k$$ là một trường và $$p(x), g(x) \in k[x]$$ (với $$g \neq 0$$). Khi đó tồn tại duy nhất hai đa thức $$q(x), r(x) \in k[x]$$ với $$\deg(r) < \deg(g)$$ sao cho $$p(x) = q(x)g(x) + r(x)$$. Đặc biệt, $$x - a$$ là ước của $$p(x) - p(a)$$ với mọi $$a \in k$$.*

Từ đây ta có thể chứng minh vành $$k[x]$$ luôn là một vành ideal chính. Cũng từ đó, số không điểm (nghiệm) của một đa thức khác không bị chặn trên bởi bậc của nó. Nếu $$p(x) \in \mathbb{R}[x]$$ và $$\alpha \in \mathbb{C}$$ là nghiệm của $$p$$ thì liên hợp phức $$\overline{\alpha}$$ cũng là nghiệm của $$p$$. Do đó, mọi đa thức thực bậc lẻ đều có ít nhất một nghiệm thực. Kết quả sau mang tính đặc thù trên $$\mathbb{C}$$.

**Định lý 8.2 (Định lý cơ bản của Đại số).** *Mọi đa thức trong $$\mathbb{C}[X]$$ bậc $$n \geqslant 0$$ đều có thể phân tích thành $$c(x - r_1) \cdots (x - r_n)$$ với các số $$r_1, \dots, r_n \in \mathbb{C}$$, duy nhất sai khác thứ tự.*

Số lần một số phức xuất hiện trong đa tập $$\{r_1, \dots, r_n\}$$ được gọi là *bội* của nghiệm đó. Khi biết các nghiệm $$r_1, \dots, r_n$$ của một đa thức, ta dễ dàng khôi phục các hệ số của nó thông qua các đa thức đối xứng (định lý Viète), chẳng hạn:

$$(x - a)(x - b)(x - c) = x^3 - (a + b + c)x^2 + (ab + bc + ca)x - abc.$$

Từ tất cả các tính chất trên suy ra rằng một đa thức bậc $$n$$ được xác định duy nhất bởi giá trị của nó tại $$n + 1$$ điểm phân biệt.

---

## 8.2 Ví dụ minh họa

**Ví dụ 8.3.** Tìm tất cả các đa thức $$P$$ thỏa mãn $$P(0) = 1$$ và $$P(x^2 + 1) = P(x)^2 + 1$$.

*Lời giải.* Xét dãy số $$a_0 = 0$$ và $$a_{n+1} = a_n^2 + 1$$ với mọi $$n \geqslant 0$$. Ta khẳng định rằng $$P(a_n) = a_n^2 + 1$$ với mọi $$n \geqslant 0$$. Thật vậy, $$P(0) = 0^2 + 1$$, và nếu điều này đúng với $$n$$ thì

$$P(a_{n+1}) = P(a_n^2 + 1) = P(a_n)^2 + 1 = (a_n^2 + 1)^2 + 1 = a_{n+1}^2 + 1;$$

khẳng định được chứng minh bằng quy nạp. Điều này có nghĩa là đa thức $$Q(x) = P(x) - x^2 - 1$$ thỏa mãn $$Q(a_n) = 0$$ với mọi $$n \geqslant 0$$. Tuy nhiên, chỉ có đa thức không mới có vô số nghiệm. Do đó $$Q = 0$$ và $$P(x) = x^2 + 1$$. Thử lại thấy đa thức này thỏa mãn phương trình ban đầu nên đó là nghiệm duy nhất. $$\triangle$$

**Ví dụ 8.4.** Tìm tất cả các đa thức thực $$p(x)$$ bậc $$n \geqslant 0$$ sao cho

$$(n - 2)p'(x)p''(x) = np(x)p'''(x)$$

với mọi $$x \in \mathbb{R}$$.

*Lời giải.* Nếu $$n \leqslant 1$$ thì cả hai vế đều bằng $$0$$. Nếu $$n = 2$$ thì cũng tương tự vì $$n - 2 = 0$$ và $$p''' = 0$$. Do đó từ đây ta giả sử $$n \geqslant 3$$.

Xét hai hàm số $$f(x) = (n - 2)\log p(x)$$ và $$g(x) = n\log p''(x)$$. Ta có

$$f'(x) = (n - 2)\frac{p'(x)}{p(x)} \qquad \text{và} \qquad g'(x) = n\frac{p'''(x)}{p''(x)}.$$

Do đó

$$f'(x) = g'(x) \iff (n - 2)\frac{p'(x)}{p(x)} = n\frac{p'''(x)}{p''(x)} \iff (n - 2)p'(x)p''(x) = np(x)p'''(x);$$

đúng bằng giả thiết của bài toán. Suy ra $$f(x) = g(x) + c$$ với một hằng số $$c \in \mathbb{R}$$ nào đó. Nói cách khác,

$$f(x) - g(x) = c \iff (n - 2)\log p(x) - n\log p''(x) = c \iff \log\left(\frac{p(x)^{n-2}}{p''(x)^n}\right) = c.$$

Do đó tồn tại hằng số $$C \in \mathbb{R}$$ sao cho $$p(x)^{n-2} = Cp''(x)^n$$ với mọi $$x \in \mathbb{R}$$. Gọi $$\alpha \in \mathbb{C}$$ là một nghiệm bất kỳ của hai vế với bội $$d$$. Vế trái kéo theo $$n - 2 \mid d$$, còn vế phải kéo theo $$n \mid d$$.

Nếu $$n$$ lẻ, hai quan hệ này suy ra $$n(n - 2) \mid d$$, mà $$d \leqslant n(n - 2)$$ (bậc của cả hai vế) nên phải xảy ra dấu bằng. Từ đó $$p(x) = a(x - b)^n$$ với $$a, b \in \mathbb{R}$$; kiểm tra trực tiếp thấy các đa thức này luôn thỏa mãn phương trình.

Nếu $$n$$ chẵn, lập luận tương tự cho thấy $$d$$ phải bằng $$n(n - 2)$$ hoặc $$n(n - 2)/2$$. Trường hợp đầu giống hệt ở trên; trong trường hợp sau phải có hai nghiệm phân biệt cùng bội $$n(n - 2)/2$$, tức là $$p(x) = a(x - b)^{n/2}(x - \overline{b})^{n/2}$$ với $$a \in \mathbb{R}$$ và $$b \in \mathbb{C}$$. Thử lại thấy các đa thức này cũng luôn thỏa mãn phương trình, hoàn tất bài toán. $$\triangle$$

---

## 8.3 Bài tập

**Bài 8.1.** Chứng minh rằng $$x^2 + x + 1$$ chia hết $$x^{2n} + x^n + 1$$ khi và chỉ khi $$n$$ không chia hết cho $$3$$.

**Bài 8.2.** Tìm tất cả các đa thức $$p(x) \in \mathbb{R}[x]$$ thỏa mãn $$p(x^2) = p(x) \cdot p(x + 2)$$.

**Bài 8.3.** Gọi $$a, b, c$$ là các nghiệm của $$p(x) = 3x^3 - 14x^2 + x + 62$$. Hãy tính

$$\frac{1}{a + 3} + \frac{1}{b + 3} + \frac{1}{c + 3}.$$

**Bài 8.4.** Cho $$a_0, \dots, a_n > 0$$. Chứng minh rằng đa thức

$$p(x) = x^{n+1} - a_n x^n - \dots - a_1 x - a_0$$

có duy nhất một nghiệm dương.

**Bài 8.5.** Định nghĩa hàm $$f : \mathbb{N} \to \mathbb{N}$$ bởi $$f(n) = 1! + 2! + \dots + n!$$. Tìm các đa thức $$p(x), q(x) \in \mathbb{Z}[x]$$ sao cho $$f(n + 2) = p(n)f(n + 1) + q(n)f(n)$$ với mọi $$n \in \mathbb{N}$$.

**Bài 8.6.** Số lượng hệ số khác $$0$$ nhỏ nhất mà một đa thức bậc $$5$$ trong $$\mathbb{Z}[x]$$ có thể có là bao nhiêu để tất cả các nghiệm của nó đều thực?

**Bài 8.7.** Có tồn tại một dãy vô hạn các số thực khác không $$a_0, a_1, \dots$$ sao cho với mọi $$n \geqslant 1$$, đa thức $$p_n(x) = a_0 + a_1 x + \dots + a_n x^n$$ có $$n$$ nghiệm thực phân biệt hay không?

**Bài 8.8.** Xét tất cả các đường thẳng cắt đồ thị của đa thức $$p(x) = 2x^4 + 7x^3 + 3x - 5$$ tại bốn điểm phân biệt có hoành độ $$x_1, x_2, x_3, x_4$$. Chứng minh rằng $$x_1 + x_2 + x_3 + x_4$$ không phụ thuộc vào cách chọn đường thẳng. Giá trị đó là bao nhiêu?

**Bài 8.9.** Gọi $$a, b, c$$ là ba nghiệm thực của $$p(x) = 5x^3 + 4x^2 - 8x + 6$$. Hãy tính

$$a(1 + b + c) + b(1 + a + c) + c(1 + a + b).$$

**Bài 8.10.** Có tồn tại đa thức $$p(x) \in \mathbb{R}[x]$$ sao cho $$p(1/k) = (k + 2)/k$$ với mọi số nguyên dương $$k$$ hay không? Còn với điều kiện $$p(k) = 1/(2k + 1)$$ thì sao?

**Bài 8.11.** Tìm tất cả các bộ ba số phức $$x, y, z \in \mathbb{C}$$ thỏa mãn

$$\begin{cases} x + y + z = 3; \\ x^2 + y^2 + z^2 = 11; \\ x^3 + y^3 + z^3 = 27. \end{cases}$$

**Bài 8.12.** Cho các số phức $$a_1, \dots, a_n$$ và $$b_1, \dots, b_n$$. Xét bảng vuông $$n \times n$$ mà ô $$(i, j)$$ ghi số $$a_i + b_j$$ với mọi $$1 \leqslant i, j \leqslant n$$. Giả sử tích tất cả các số trên mỗi hàng không phụ thuộc vào cách chọn hàng. Chứng minh rằng tích tất cả các số trên mỗi cột cũng không phụ thuộc vào cách chọn cột.

**Bài 8.13.** Giả sử tích hai nghiệm nào đó của đa thức $$x^4 - 18x^3 + kx^2 + 200x - 1984$$ bằng $$-32$$. Tìm $$k$$.

**Bài 8.14.** Trong một giải đấu, $$n$$ đội đấu vòng tròn một lượt; không có trận hòa nào. Gọi $$w_i$$ là số trận thắng và $$\ell_i$$ là số trận thua của đội $$i$$. Chứng minh rằng $$\sum_{i=1}^{n} w_i^2 = \sum_{i=1}^{n} \ell_i^2$$.

**Bài 8.15.** Trên bảng viết một số số thực. Mỗi bước ta chọn hai số $$a, b$$ trên bảng và thay chúng bằng $$2ab - a - b + 1$$. Nếu ban đầu ta viết các số $$49/1, 49/2, \dots, 49/97$$ thì số cuối cùng còn lại trên bảng có thể là gì? Điều gì xảy ra nếu ban đầu là $$1/2016, 2/2016, \dots, 2015/2016$$?

**Bài 8.16.** Chứng minh rằng với mọi $$\lvert x \rvert < 1$$,

$$\sum_{k=0}^{\infty} x^k \frac{1 + x^{2k+2}}{(1 - x^{2k+2})^2} = \sum_{k=0}^{\infty} (-1)^k \frac{x^k}{(1 - x^{k+1})^2}.$$

**Bài 8.17.** Cho $$p(x) = (x - 1)(x - 2)(x - 3)$$. Có bao nhiêu đa thức $$q \in \mathbb{R}[x]$$ sao cho tồn tại đa thức $$r(x)$$ bậc không quá $$3$$ thỏa mãn $$p(q(x)) = p(x) \cdot r(x)$$?

**Bài 8.18.** Cho đa thức $$p(x) \in \mathbb{C}[x]$$ sao cho $$p'(x)$$ có ít nhất hai nghiệm phân biệt. Chứng minh rằng

$$\inf_{r \in \mathbb{R}} \max\{\lvert z - w \rvert : p(z) = p(w) = r\} > 0.$$

**Bài 8.19.** Có tồn tại các đa thức $$a(x), b(x), c(y)$$ và $$d(y)$$ sao cho

$$1 + xy + x^2y^2 = a(x)c(y) + b(x)d(y)$$

hay không?

**Bài 8.20.** Cho đa thức $$p(x) \in \mathbb{R}[x]$$ thỏa mãn $$p(x) \geqslant 0$$ với mọi $$x \in \mathbb{R}$$. Chứng minh rằng tồn tại các đa thức $$f_1, \dots, f_k \in \mathbb{R}[x]$$ sao cho

$$p(x) = \sum_{j=1}^{k} f_j(x)^2.$$

**Bài 8.21.** Tìm tất cả các đa thức $$p(x) \in \mathbb{R}[x]$$ bậc $$n \geqslant 2$$ sao cho tồn tại các số thực $$r_1 < \dots < r_n$$ thỏa mãn $$p(r_i) = 0$$ với mọi $$1 \leqslant i \leqslant n$$ và $$p'((r_i + r_{i+1})/2) = 0$$ với mọi $$1 \leqslant i < n$$.

**Bài 8.22. (∗)** Với mỗi đa thức $$p(x) \in \mathbb{R}[x]$$, gọi $$\Gamma(p)$$ là tổng bình phương các hệ số của nó. Cho $$f(x) = 3x^2 + 7x + 2$$, hãy tìm một đa thức $$g(x)$$ thỏa mãn $$g(0) = 1$$ và $$\Gamma(g^n) = \Gamma(f^n)$$ với mọi $$n \geqslant 1$$.

---

## 8.4 Các bài toán IMC

**Bài 8.23. (1994)** Cho $$A$$ và $$B$$ là hai ma trận thực $$n \times n$$. Giả sử tồn tại $$n + 1$$ số thực phân biệt $$t_0, \dots, t_n$$ sao cho các ma trận $$A + t_i B$$ đều lũy linh với mọi $$0 \leqslant i \leqslant n$$. Chứng minh rằng cả $$A$$ và $$B$$ đều lũy linh.

**Bài 8.24. (1995)** Cho đa thức $$p(x) \in \mathbb{C}[x]$$ bậc $$n$$ có tất cả các nghiệm nằm trên đường tròn đơn vị phức. Chứng minh rằng tất cả các nghiệm của đa thức $$2xp'(x) - np(x)$$ cũng nằm trên đường tròn đơn vị.

**Bài 8.25. (1998)** Cho đa thức $$p(x) \in \mathbb{R}[x]$$ bậc $$n$$ chỉ có nghiệm thực. Chứng minh rằng với mọi $$x \in \mathbb{R}$$, ta có $$(n - 1)p'(x)^2 \geqslant np(x)p''(x)$$. Khi nào dấu bằng xảy ra?

**Bài 8.26. (1998)** Gọi $$P$$ là tập các đa thức thực bậc không quá $$3$$ thỏa mãn $$\lvert f(\pm 1) \rvert \leqslant 1$$ và $$\lvert f(\pm 1/2) \rvert \leqslant 1$$. Tìm $$\sup_{f \in P} \max_{x \in [-1, 1]} \lvert f''(x) \rvert$$.

**Bài 8.27. (2000)** Cho $$p(x) = x^5 + x$$ và $$q(x) = x^5 + x^2$$. Tìm tất cả các cặp số phức phân biệt $$w, z \in \mathbb{C}$$ sao cho $$p(w) = p(z)$$ và $$q(w) = q(z)$$.

**Bài 8.28. (2000)** Cho $$p$$ là một đa thức phức bậc $$n \geqslant 1$$. Chứng minh rằng có ít nhất $$n + 1$$ số phức phân biệt $$z \in \mathbb{C}$$ sao cho $$p(z) \in \{0, 1\}$$.

**Bài 8.29. (2001)** Cho số nguyên dương $$k$$ và đa thức $$p(x)$$ bậc $$n$$ có mọi hệ số thuộc $$\{0, \pm 1\}$$ và chia hết cho $$(x - 1)^k$$. Cho số nguyên tố $$q$$ thỏa mãn $$q\log(n + 1) < k\log(q)$$. Chứng minh rằng tất cả các căn bậc $$q$$ của đơn vị trong $$\mathbb{C}$$ đều là nghiệm của $$p(x)$$.

**Bài 8.30. (2001)** Giả sử với một số nguyên dương $$k$$, đa thức $$1 + x + \dots + x^k$$ được viết thành tích của hai đa thức thực có các hệ số không âm. Chứng minh rằng mọi hệ số của cả hai đa thức trong phép phân tích đó đều thuộc tập $$\{0, 1\}$$.

**Bài 8.31. (2003)(∗)** Cho $$f(z) = a_n z^n + \dots + a_1 z + a_0 \in \mathbb{R}[z]$$. Chứng minh rằng nếu mọi nghiệm $$z$$ của $$f$$ đều thỏa mãn $$\Re(z) < 0$$ thì $$a_k a_{k+3} < a_{k+1} a_{k+2}$$ với mọi $$0 \leqslant k \leqslant n - 3$$.

**Bài 8.32. (2004)** Cho $$p(x) = x^2 - 1$$. Phương trình $$(p \circ p \circ \dots \circ p)(x) = 0$$ (hợp $$p$$ với chính nó $$2004$$ lần) có bao nhiêu nghiệm thực phân biệt?

**Bài 8.33. (2005)** Cho hàm $$f : \mathbb{R} \to \mathbb{R}$$ có tính chất $$f(x)^n \in \mathbb{R}[x]$$ với mọi $$n \geqslant 2$$. Chứng minh rằng $$f \in \mathbb{R}[x]$$.

**Bài 8.34. (2007)** Một đa thức $$p(x_1, \dots, x_k)$$ được gọi là *tốt* nếu tồn tại các ma trận thực $$2 \times 2$$ là $$A_1, \dots, A_k$$ sao cho

$$p(x_1, \dots, x_k) = \det\left(\sum_{i=1}^{k} x_i A_i\right).$$

Tìm tất cả các giá trị của $$k$$ sao cho mọi đa thức thuần nhất bậc $$2$$ theo $$k$$ biến đều là đa thức tốt.

**Bài 8.35. (2007)(∗)** Cho đa thức khác không $$f(x) \in \mathbb{R}[x]$$. Xét dãy đa thức $$f_0, f_1, \dots$$ xác định bởi $$f_0 = f$$ và $$f_{n+1} = f_n + f'_n$$ với mọi $$n \geqslant 0$$. Chứng minh rằng tồn tại $$N \in \mathbb{N}$$ sao cho với mọi $$n \geqslant N$$, tất cả các nghiệm của $$f_n$$ đều thực.

**Bài 8.36. (2008)** Gọi $$V$$ là không gian vectơ thực gồm tất cả các đa thức thực một biến và $$P : V \to \mathbb{R}$$ là một ánh xạ tuyến tính. Giả sử với mọi $$f, g \in V$$ mà $$P(fg) = 0$$ thì $$P(f) = 0$$ hoặc $$P(g) = 0$$. Chứng minh rằng tồn tại $$x_0, c \in \mathbb{R}$$ sao cho $$P(f) = cf(x_0)$$ với mọi $$f \in V$$.

**Bài 8.37. (2008)** Cho $$n, k \in \mathbb{N}$$ và giả sử đa thức $$x^{2k} - x^k + 1$$ chia hết $$x^{2n} + x^n + 1$$. Chứng minh rằng $$x^{2k} + x^k + 1$$ cũng chia hết $$x^{2n} + x^n + 1$$.

**Bài 8.38. (2009)(∗)** Cho đa thức phức $$p(z) = a_0 + a_1 z + \dots + a_n z^n$$. Giả sử $$1 = c_0 \geqslant c_1 \geqslant \dots \geqslant c_n \geqslant 0$$ là dãy số thực thỏa mãn $$2c_k \leqslant c_{k-1} + c_{k+1}$$ với mọi $$1 \leqslant k \leqslant n - 1$$. Đặt $$q(z) = c_0 a_0 + c_1 a_1 z + \dots + c_n a_n z^n$$. Chứng minh rằng

$$\max_{\lvert z \rvert \leqslant 1} \lvert q(z) \rvert \leqslant \max_{\lvert z \rvert \leqslant 1} \lvert p(z) \rvert.$$

**Bài 8.39. (2010)** Giả sử đối với hàm $$f : \mathbb{R} \to \mathbb{R}$$ và hai số thực $$a < b$$, ta có $$f(x) = 0$$ với mọi $$x \in (a, b)$$. Chứng minh rằng $$f(x) = 0$$ với mọi $$x \in \mathbb{R}$$ nếu

$$\sum_{k=0}^{p-1} f\left(y + \frac{k}{p}\right) = 0$$

với mọi số nguyên tố $$p$$ và mọi $$y \in \mathbb{R}$$.

**Bài 8.40. (2012)** Homer Simpson và Albert Einstein chơi một trò chơi. Họ lần lượt chọn một hệ số $$a_i$$ của đa thức $$p(x) = x^{2012} + a_{2011} x^{2011} + \dots + a_1 x + a_0$$ và gán cho nó một giá trị thực nào đó. Khi một hệ số đã được gán thì không thể thay đổi. Homer đi trước và mục tiêu của anh là đảm bảo $$p(x)$$ chia hết cho một đa thức $$m(x)$$ đã thống nhất trước. Ai có chiến lược thắng khi $$m(x) = x - 2012$$? Và khi $$m(x) = x^2 + 1$$ thì sao?

**Bài 8.41. (2014)** Cho số nguyên $$n \geqslant 1$$. Chứng minh rằng ta có thể chọn các số $$a_0, \dots, a_n > 0$$ sao cho với mọi cách chọn dấu, đa thức $$\pm a_n x^n \pm a_{n-1} x^{n-1} \pm \dots \pm a_1 x \pm a_0$$ có đúng $$n$$ nghiệm thực phân biệt.

**Bài 8.42. (2015)(∗)** Cho số nguyên dương $$n$$ và đa thức $$p(x) \in \mathbb{Z}[x]$$ bậc $$n$$. Chứng minh rằng $$\max_{0 \leqslant x \leqslant 1} \lvert p(x) \rvert > 1/e^n$$.

**Bài 8.43. (2017)(∗)** Cho $$k, n \in \mathbb{N}$$ với $$n \geqslant k^2 - 3k + 3$$ và đa thức phức $$f(z) = z^{n-1} + c_{n-2} z^{n-2} + \dots + c_0$$ sao cho $$c_i c_j = 0$$ mỗi khi $$i + j = n - 2$$. Chứng minh rằng $$f(z)$$ và $$z^n - 1$$ có không quá $$n - k$$ nghiệm chung.

**Bài 8.44. (2017)(∗)** Cho đa thức khác hằng $$p(x) \in \mathbb{R}[x]$$. Với mỗi $$n \in \mathbb{N}$$, đặt $$q_n(x) = (x + 1)^n p(x) + x^n p(x + 1)$$. Chứng minh rằng chỉ có hữu hạn giá trị $$n$$ sao cho mọi nghiệm của $$q_n(x)$$ đều thực.

**Bài 8.45. (2019)(∗)** Tìm tất cả các cặp đa thức phức monic (hệ số cao nhất bằng $$1$$) $$p(x), q(x)$$ sao cho $$p(x)$$ chia hết $$q(x)^2 + 1$$ và $$q(x)$$ chia hết $$p(x)^2 + 1$$.

**Bài 8.46. (2020)(∗)** Một đa thức $$p(x) \in \mathbb{R}[x]$$ thỏa mãn phương trình $$p(x + 1) - p(x) = x^{100}$$ với mọi $$x \in \mathbb{R}$$. Chứng minh rằng $$p(1 - t) \geqslant p(t)$$ với mọi $$0 \leqslant t \leqslant 1/2$$.

**Bài 8.47. (2021)** Cho $$D \subset \mathbb{C}$$ là một tập mở chứa đĩa đơn vị đóng $$\{z : \lvert z \rvert \leqslant 1\}$$. Cho hàm chỉnh hình $$f : D \to \mathbb{C}$$ và đa thức monic $$p(z)$$. Chứng minh rằng

$$\lvert f(0) \rvert \leqslant \max_{\lvert z \rvert = 1} \lvert f(z)p(z) \rvert.$$

**Bài 8.48. (2023)** Tìm tất cả các đa thức $$P$$ hai biến với hệ số thực thỏa mãn đồng nhất thức

$$P(x, y)P(z, t) = P(xz - yt, xt + yz).$$

</article>
