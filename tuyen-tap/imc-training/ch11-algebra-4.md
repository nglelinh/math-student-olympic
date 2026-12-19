---
layout: page
title: "Chương 11: Đại số IV — Tài liệu ôn luyện IMC"
lang: vi
permalink: /tuyen-tap/imc-training/ch11-algebra-4/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">Tài liệu ôn luyện IMC</a> / <strong>Chương 11: Đại số IV</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chương 11 &middot; Trang 87–90
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Ta khép lại phần đại số bằng việc trình bày một số ý tưởng nâng cao hơn xoay quanh lý thuyết đa thức, đôi khi rất hữu ích để giải quyết những câu hỏi tinh tế về các đối tượng phong phú này.

## 11.1 Một số ý tưởng nâng cao về đa thức

Ta biết rằng $$n + 1$$ giá trị phân biệt xác định duy nhất một đa thức bậc $$n$$. Cụ thể hơn, với $$x_0, \dots, x_n \in \mathbb{C}$$ (phân biệt) và $$y_0, \dots, y_n \in \mathbb{C}$$, đa thức nội suy Lagrange

$$p(x) = \sum_{i=0}^n y_i \prod_{\substack{0 \leqslant j \leqslant n \\ j \neq i}} \frac{x - x_j}{x_i - x_j}$$

thỏa mãn $$p(x_i) = y_i$$ với mọi $$0 \leqslant i \leqslant n$$. Theo hướng giải tích hơn, ta có thể lấy đạo hàm của đa thức. Nếu $$p(x) = c(x - r_1) \cdots (x - r_n)$$ như trên thì theo quy tắc đạo hàm của tích,

$$p'(x) = p(x) \sum_{i=1}^n \frac{1}{x - r_i}.$$

Từ đây suy ra rằng nếu $$\alpha$$ là một nghiệm của $$p$$ với bội $$k \geqslant 1$$, thì $$\alpha$$ là một nghiệm của $$p'$$ với bội $$k - 1$$. Ta có định lý sau.

**Định lý 11.1.** *(Định lý Gauss-Lucas)* *Với $$p \in \mathbb{C}[x]$$, mọi nghiệm của $$p'$$ đều nằm trong bao lồi của các nghiệm của $$p$$.*

Không gian các đa thức có bậc bị chặn là một không gian vectơ; do đó ta có thể áp dụng các kiến thức đại số tuyến tính vào những không gian này!

Cuối cùng, ta lưu ý rằng các đa thức với hệ số nguyên, tức $$p(x) \in \mathbb{Z}[x]$$, cho phép nhiều ứng dụng số học rất thú vị. Nhận xét cơ bản nhất là

$$a \equiv b \pmod{n} \implies p(a) \equiv p(b) \pmod{n}.$$

Phát biểu theo cách khác, với mọi $$a, b \in \mathbb{Z}$$, ta có

$$a - b \mid p(a) - p(b).$$

Chẳng hạn, nếu cả $$p(0)$$ và $$p(1)$$ đều lẻ thì $$p$$ không thể có nghiệm nguyên nào, đơn giản vì mọi giá trị nguyên của nó đều lẻ. Nếu $$g(x) \in \mathbb{Z}[x]$$ là đa thức monic và ta thực hiện phép chia có dư $$p$$ cho $$g$$, thì cả đa thức thương $$q(x)$$ và đa thức dư $$r(x)$$ đều có hệ số nguyên. Đặc biệt, đa thức

$$\frac{p(x) - p(a)}{x - a}$$

cũng thuộc $$\mathbb{Z}[x]$$, một điều đôi khi rất hữu ích. Cuối cùng, nếu biết rằng $$p(a_i) = 0$$ với mọi phần tử trong $$\{a_1, \dots, a_k\}$$ thì

$$(x - a_1) \dots (x - a_k) \mid p(x);$$

điều này có thể mang lại những ứng dụng bất ngờ đối với các giá trị mà $$p(x)$$ có thể nhận tại một điểm $$x$$ cho trước.

## 11.2 Các ví dụ

**Ví dụ 11.2.** Có tồn tại đa thức $$p(x) \in \mathbb{Z}[x]$$ sao cho $$p(0)p(2) = -2$$ không?

**Lời giải:** Theo nhận xét trên, ta có $$2 \mid p(2) - p(0)$$, nên $$p(0)$$ và $$p(2)$$ phải cùng tính chẵn lẻ. Nếu cả hai đều lẻ thì tích của chúng cũng lẻ; vậy cả hai đều phải chẵn. Tuy nhiên khi đó tích của chúng chia hết cho $$4$$, nên đặc biệt không thể bằng $$-2$$. Do đó không tồn tại đa thức nào như vậy. $$\triangle$$

**Ví dụ 11.3.** Có tồn tại đa thức $$p(x) \in \mathbb{Z}[x]$$ sao cho

$$p(0) = 2, \quad p(2) = 4 \quad \text{và} \quad p(4) = 18?$$

**Lời giải:** Giả sử tồn tại $$p \in \mathbb{Z}[x]$$ sao cho $$p(0) = 2$$ và $$p(2) = 4$$. Đặt $$q(x) = p(x) - x - 2 \in \mathbb{Z}[x]$$. Theo cách xây dựng, $$q(0) = q(2) = 0$$, do đó

$$x(x - 2) \mid q(x) = p(x) - x - 2.$$

Thay $$x = 4$$ vào, ta được $$8 \mid p(4) - 6$$, nên đặc biệt $$p(4) \neq 18$$. $$\triangle$$

## 11.3 Bài tập

**Bài 11.1.** *Cho $$p(x) \in \mathbb{Z}[x]$$ là một đa thức sao cho phương trình $$p(x) = 1$$ có ba nghiệm nguyên phân biệt. Chứng minh rằng $$p$$ không có nghiệm nguyên nào.*

**Bài 11.2.** *Cho $$p(x) \in \mathbb{Z}[x]$$ là một đa thức thỏa mãn $$p(1) = 44$$, $$p(5) = 0$$ và $$p(9) = -12$$. Chứng minh rằng $$p(12)$$ chia hết cho $$231$$.*

**Bài 11.3.** *Cho $$p(x) \in \mathbb{Z}[x]$$ là một đa thức có tính chất tồn tại bốn số nguyên phân biệt $$a, b, c, d \in \mathbb{Z}$$ sao cho $$p(a) = p(b) = p(c) = p(d) = 5$$. Chứng minh rằng không tồn tại số nguyên $$k$$ nào sao cho $$p(k) = 8$$.*

**Bài 11.4.** *Cho $$p(x) \in \mathbb{Z}[x]$$ là một đa thức thỏa mãn $$p(1) = 4$$, $$p(5) = 16$$ và $$p(9) = 60$$. Chứng minh rằng $$p$$ không có nghiệm nguyên nào.*

**Bài 11.5.** *Cho $$p(x)$$ là đa thức bậc $$n$$ duy nhất thỏa mãn $$p(k) = 2^k$$ với mọi số nguyên $$0 \leqslant k \leqslant n$$. Tính $$p(n + 1)$$.*

**Bài 11.6.** *Cho $$p(x) \in \mathbb{R}[x]$$ là đa thức bậc $$n$$ duy nhất thỏa mãn $$p(k) = k/(k + 1)$$ với mọi số nguyên $$0 \leqslant k \leqslant n$$. Tính $$p(n + 1)$$.*

**Bài 11.7.** *Cho $$r, s, t$$ là ba nghiệm của một đa thức bậc ba $$p$$. Gọi $$q$$ là đa thức bậc ba duy nhất thỏa mãn $$q(r) = s + t$$, $$q(s) = t + r$$ và $$q(t) = r + s$$. Biểu diễn $$q(0)$$ theo các hệ số của $$p$$.*

**Bài 11.8.** *Cho $$a, b, c \in \mathbb{R}$$ và $$p$$ là đa thức bậc hai duy nhất thỏa mãn $$p(a) = bc$$, $$p(b) = ca$$ và $$p(c) = ab$$. Tính $$p(a + b + c)$$.*

**Bài 11.9.** *Cho $$p(x) \in \mathbb{Z}[x]$$ sao cho $$p(x)$$ và $$p(p(p(x)))$$ có chung một nghiệm. Chứng minh rằng chúng thậm chí có chung một nghiệm nguyên.*

**Bài 11.10.** *Cho $$a_1, \dots, a_n$$ là các số nguyên phân biệt với $$n \geqslant 2$$. Chứng minh rằng đa thức $$p(x) = (x - a_1) \cdots (x - a_n) - 1$$ bất khả quy trong $$\mathbb{Z}[x]$$.*

**Bài 11.11.** *Cho $$p(x) \in \mathbb{Z}[x]$$ là một đa thức bậc $$5$$ thỏa mãn $$p(0) = 100$$, $$p(1) = 105$$, $$p(2) = 110$$, $$p(3) = 115$$ và $$p(4) > 0$$. Tìm giá trị nhỏ nhất có thể của $$p(4)$$.*

**Bài 11.12.** *Cho $$n \geqslant 1$$ là một số nguyên. Tìm tất cả các đa thức $$p(x) \in \mathbb{Z}[x]$$ bậc $$n$$ sao cho $$p(p(x)) = p(x^n) + p(x) - 1$$.*

**Bài 11.13.** *Cho $$p(x) \in \mathbb{Z}[x]$$ là một đa thức monic sao cho $$\lvert p(0) \rvert$$ không phải là số chính phương. Chứng minh rằng đa thức $$p(x^2)$$ bất khả quy trong $$\mathbb{Z}[x]$$.*

**Bài 11.14.** *Cho $$p(x) \in \mathbb{Z}[x]$$ là một đa thức có tính chất với hai số nguyên phân biệt $$c, d \in \mathbb{Z}$$, ta có $$p(c) = d$$ và $$p(d) = c$$. Chứng minh rằng phương trình $$p(x) = x$$ có nhiều nhất một nghiệm nguyên.*

**Bài 11.15.** *Xét $$a_1, a_2, a_3 \in \mathbb{Z}$$ và đặt $$a_4 = a_1$$. Chứng minh rằng không tồn tại đa thức $$p(x) \in \mathbb{Z}[x]$$ sao cho $$p(a_i) = a_{i+1}$$ với mọi $$i \in \{1, 2, 3\}$$.*

**Bài 11.16.** *Tìm tất cả các số tự nhiên $$n$$ có tính chất tồn tại đa thức $$p \in \mathbb{Z}[x]$$ sao cho với mọi ước dương $$d \mid n$$, ta có $$p(d) = (n/d)^2$$.*

**Bài 11.17.** *Cho $$p(x) \in \mathbb{Z}[x]$$ là một đa thức monic bậc $$4$$. Ký hiệu $$r_1, r_2, r_3, r_4$$ là các nghiệm của nó và giả sử $$r_1 + r_2 \in \mathbb{Q}$$ trong khi $$r_1 + r_2 \neq r_3 + r_4$$. Chứng minh rằng $$r_1 r_2 \in \mathbb{Q}$$.*

**Bài 11.18. (*)** *Cho $$p(x) \in \mathbb{Z}[x]$$ là một đa thức và $$m \neq 0$$ là một số nguyên. Định nghĩa dãy $$(a_n)$$ bằng cách đặt $$a_1 = m$$ và $$a_{n+1} = p(a_n)$$ với mọi $$n \geqslant 1$$. Giả sử $$a_n \neq 0$$ và $$a_n \mid a_{n+1}$$ với mọi $$n \geqslant 1$$. Chứng minh rằng nếu mọi $$a_i$$ đều phân biệt thì phải có $$p(0) = 0$$. Cũng chứng minh rằng nếu $$p(0) \neq 0$$ thì dãy về sau trở nên tuần hoàn với chu kỳ $$1$$ hoặc $$2$$.*

**Bài 11.19. (*)** *Cho $$p(x) \in \mathbb{Z}[x]$$ là một đa thức có tính chất với mọi số nguyên $$n \geqslant 1$$, ta có $$p(n) > n$$. Định nghĩa dãy $$(a_n)$$ bằng cách đặt $$a_1 = 1$$ và $$a_{n+1} = p(a_n)$$ với mọi $$n \geqslant 1$$. Giả sử với mọi $$m \in \mathbb{N}$$, tồn tại $$n \geqslant 1$$ sao cho $$m \mid a_n$$. Chứng minh rằng $$p(x) = x + 1$$.*

**Bài 11.20. (*)** *Cho $$p \in \mathbb{Z}[x]$$ là một đa thức bậc $$n$$ và $$q$$ là một đa thức có dạng $$(p \circ p \circ \dots \circ p)(x)$$. Chứng minh rằng có nhiều nhất $$n$$ số nguyên phân biệt $$t$$ sao cho $$q(t) = t$$.*

## 11.4 Các bài toán IMC

**Bài 11.21. (2005)** *Tìm tất cả các đa thức bậc $$n$$ mà các hệ số của chúng là một hoán vị của tập $$\{0, 1, \dots, n\}$$ và mọi nghiệm đều là số hữu tỉ.*

**Bài 11.22. (2006)** *Cho $$p, q \in \mathbb{R}[x]$$ là hai đa thức sao cho với vô hạn số nguyên $$n$$, giá trị $$p(n)/q(n)$$ là một số nguyên. Chứng minh rằng $$q \mid p$$.*

**Bài 11.23. (2007)** *Cho $$p(x) \in \mathbb{Z}[x]$$ là một đa thức bậc $$2$$. Giả sử $$p(n)$$ chia hết cho $$5$$ với mọi số nguyên $$n$$. Chứng minh rằng mọi hệ số của $$p$$ đều chia hết cho $$5$$.*

**Bài 11.24. (2007)** *Cho $$n$$ là một số nguyên dương và $$a_1, \dots, a_n$$ là các số nguyên tùy ý. Giả sử hàm $$f : \mathbb{Z} \to \mathbb{R}$$ thỏa mãn $$\sum_{i=1}^n f(k + a_i \ell) = 0$$ với mọi $$k, \ell \in \mathbb{Z}$$ và $$\ell \neq 0$$. Chứng minh rằng $$f = 0$$.*

**Bài 11.25. (2007)(*)** *Một đa thức $$p(x) \in \mathbb{Z}[x]$$ có thể có nhiều nhất bao nhiêu hệ số khác không nếu $$\lvert p(z) \rvert \leqslant 2$$ với mọi $$z \in \mathbb{C}$$ thỏa mãn $$\lvert z \rvert = 1$$?*

**Bài 11.26. (2008)** *Cho $$p(x) \in \mathbb{Z}[x]$$ và $$a_1 < \dots < a_k$$ là các số nguyên. Chứng minh rằng tồn tại một số nguyên $$a \in \mathbb{Z}$$ sao cho $$p(a_i)$$ chia hết $$p(a)$$ với mọi $$1 \leqslant i \leqslant k$$. Có tồn tại số nguyên $$a$$ sao cho tích $$p(a_1) \cdots p(a_k)$$ chia hết $$p(a)$$ không?*

**Bài 11.27. (2008)** *Cho $$f(x), g(x) \in \mathbb{Z}[x]$$ là các đa thức khác hằng sao cho $$g(x) \mid f(x)$$. Chứng minh rằng nếu đa thức $$f(x) - 2008$$ có ít nhất $$81$$ nghiệm phân biệt thì bậc của $$g(x)$$ lớn hơn $$5$$.*

**Bài 11.28. (2009)** *Cho $$p$$ là một số nguyên tố và $$W$$ là tập con nhỏ nhất của $$\mathbb{F}_p[x]$$ sao cho $$x + 1 \in W$$ và $$x^{p-2} + x^{p-3} + \dots + x^2 + 2x + 1 \in W$$, đồng thời với mọi $$h_1(x), h_2(x) \in W$$, phần dư khi chia $$h_1(h_2(x))$$ cho $$x^p - x$$ cũng thuộc $$W$$. Hỏi $$W$$ chứa bao nhiêu đa thức?*

**Bài 11.29. (2011)** *Cho $$p$$ là một số nguyên tố. Ta gọi một số nguyên dương $$n$$ là* thú vị *nếu*

$$x^n - 1 = (x^p - x + 1)f(x) + pg(x)$$

*với một số đa thức $$f, g \in \mathbb{Z}[x]$$. Chứng minh rằng $$p^p - 1$$ là số thú vị. Với những số nguyên tố $$p$$ nào thì $$p^p - 1$$ là số thú vị nhỏ nhất?*

**Bài 11.30. (2011)(*)** *Cho $$f(x) \in \mathbb{R}[x]$$ là một đa thức bậc $$n$$. Giả sử $$\frac{f(k) - f(m)}{k - m}$$ là một số nguyên với mọi số nguyên $$0 \leqslant k < m \leqslant n$$. Chứng minh rằng $$a - b$$ chia hết $$f(a) - f(b)$$ với mọi cặp số nguyên phân biệt $$a$$ và $$b$$.*

**Bài 11.31. (2012)(*)** *Cho $$a \in \mathbb{Q}$$ và $$n \in \mathbb{N}$$. Chứng minh rằng đa thức $$x^{2^n}(x + a)^{2^n} + 1$$ bất khả quy trong $$\mathbb{Q}[x]$$.*

</article>
