---
layout: page
title: "Olympic Đại số sinh viên lần thứ VI, Mechmat MGU, 2/12/2011"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2011/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2011</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài
      <br><span lang="ru">Шестая студенческая олимпиада по алгебре, мехмат МГУ, 2 декабря 2011 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi gồm 8 bài. Tệp lời giải của bộ môn (“Решения задач шестой студенческой олимпиады по алгебре”, 7 trang) có đầy đủ đề bài và lời giải chính thức của cả 8 bài (riêng Bài 1 và Bài 8 có hai lời giải), kèm các bài tập, nhận xét và chú thích.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Chứng minh rằng nếu tất cả các phần tử của một ma trận vuông thực cấp lớn hơn hai đều khác không, thì có thể nhân chúng với các số dương sao cho ma trận trở thành suy biến.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Chứng minh rằng một ma trận thực $$A$$ cỡ $$2011 \times 2011$$ suy biến khi và chỉ khi có thể biến đổi nó thành $$-A$$ bằng các phép biến đổi sơ cấp dạng *cộng vào một hàng một hàng khác đã nhân với một số*.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Dù Rồng Gorynych có viết các số thực nào lên các ô đen của bàn cờ vua, Ivanushka khờ khạo luôn có thể điền vào các ô trắng sao cho nhận được ma trận hạng $$r$$. Điều đó có thể thực hiện được với những giá trị $$r$$ nào?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Chứng minh rằng mọi đa thức một biến với hệ số phức biến tất cả các căn của đơn vị thành căn của đơn vị đều là đơn thức.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Chứng minh rằng một nhóm giải được mà nhóm con giao hoán tử tách ra làm thừa số trực tiếp thì là nhóm abel.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$\mathbb{K}$$ là một trường có đặc số không và $$\mathbb{L}_1, \ldots, \mathbb{L}_n$$ là một họ các mở rộng hữu hạn của nó. Chứng minh rằng $$\mathbb{L}_1 \oplus \ldots \oplus \mathbb{L}_n$$ được sinh trên $$\mathbb{K}$$ bởi một phần tử (tức là tồn tại một phần tử $$h$$ của đại số này sao cho mọi phần tử khác đều biểu diễn được dưới dạng đa thức của $$h$$ với hệ số trong $$\mathbb{K}$$).
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Chứng minh rằng một nhóm đơn không thể chứa hai nhóm con có hai chỉ số nguyên tố khác nhau.
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Chứng minh rằng tích của năm ma trận phức $$3 \times 3$$ bất kỳ có thể biểu diễn dưới dạng tổ hợp tuyến tính của các tích gồm ít hơn năm thừa số, mỗi thừa số bằng một trong năm ma trận đó. (Tích của không thừa số được coi là ma trận đơn vị.)

Hãy giải bài toán tương tự cho các ma trận $$2 \times 2$$. Trong trường hợp này có thể thay số năm bằng số nhỏ nhất nào?
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Olympic Mechmat năm 1980.*

**Lời giải 1.** Xét một cột của ma trận. Giả sử trong cột đó có cả số dương lẫn số âm. Gọi tổng các số trong cột đó là $$S \neq 0$$. Chọn một phần tử $$x$$ của cột này trái dấu với $$S$$. Khi đó, bằng cách nhân $$x$$ với một số dương thích hợp, ta có thể làm cho tổng các số trong cột này bằng không. Như vậy, nếu trong mỗi cột đều có các số mang cả hai dấu, thì ta có thể nhân mỗi cột một số với một số dương sao cho tổng các hàng bằng không, tức là ma trận trở thành suy biến.

Giả sử $$A$$ là ma trận $$n \times n$$ thỏa mãn điều kiện bài toán mà không thể nhân các phần tử với số dương để thành ma trận suy biến. Khi đó trong $$A$$ có một cột mà tất cả các phần tử đều cùng dấu. Ký hiệu chỉ số của một cột như vậy là $$k$$. Xét các ma trận $$A_1, \ldots, A_n$$, trong đó $$A_i$$ nhận được từ $$A$$ bằng cách nhân hàng thứ $$i$$ với $$-1$$. Ta chứng minh rằng tồn tại một chỉ số $$1 \leqslant j \leqslant n$$ sao cho trong mỗi cột của ma trận $$A_j$$ đều có các phần tử mang cả hai dấu. Thật vậy, giả sử với mỗi $$1 \leqslant i \leqslant n$$ trong ma trận $$A_i$$ có một cột có chỉ số $$\varphi(i)$$ mà mọi phần tử đều cùng dấu. Tuy nhiên, do $$n \geqslant 3$$ suy ra rằng tất cả các số $$\varphi(1), \ldots, \varphi(n), k$$ đều khác nhau, điều này không thể xảy ra.

Vậy trong mỗi cột của ma trận $$A_j$$ đều có các số mang cả hai dấu. Theo điều đã chứng minh ở trên, ta có thể nhân các phần tử của $$A_j$$ với các số dương sao cho ma trận $$B_j$$ thu được là suy biến. Nhân các phần tử của $$A$$ với chính những số đó, ta nhận được ma trận $$B$$. Nhận xét rằng ma trận $$B$$ nhận được từ $$B_j$$ bằng cách nhân hàng thứ $$j$$ với $$-1$$. Do đó hạng của $$B$$ và $$B_j$$ bằng nhau, suy ra $$B$$ suy biến.

**Lời giải 2.** Trong công thức khai triển định thức của ma trận cấp $$n \geqslant 3$$ có cả số hạng dương lẫn số hạng âm (hãy chứng minh!). Không mất tính tổng quát, giả sử định thức của ma trận đã cho là dương. Khi đó xét số hạng âm $$S$$ có giá trị tuyệt đối lớn nhất. Nhân tất cả các phần tử của ma trận có mặt trong số hạng này với $$x$$. Khi đó định thức mới sẽ là một đa thức theo $$x$$ bậc $$n$$, trong đó hệ số của $$x^n$$ chính là $$S$$. Với $$x$$ đủ lớn, định thức sẽ âm (hãy chứng minh điều này!), còn tại $$x = 1$$ nó dương. Vì đa thức là hàm liên tục nên tại một giá trị dương $$x$$ nào đó nó bằng $$0$$.

**Bài tập.** Khẳng định có còn đúng không nếu đúng một phần tử của ma trận bằng không?
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Dưới các phép biến đổi sơ cấp loại này, định thức được bảo toàn, nên một ma trận không suy biến $$A$$ không thể biến thành $$-A$$, vì $$\lvert -A \rvert = (-1)^{2011} \lvert A \rvert = -\lvert A \rvert \neq \lvert A \rvert$$ nếu $$\lvert A \rvert \neq 0$$.

Bây giờ giả sử ma trận $$A$$ suy biến. Khi đó, như đã biết, nó có thể được biến đổi thành một ma trận $$A'$$ có một hàng toàn không nhờ một số phép biến đổi $$T_1, \ldots, T_k$$ thuộc loại đã nêu: $$A' = T_k \circ \ldots \circ T_1(A)$$. Ma trận $$A'$$ có hàng cuối bằng không rất dễ biến thành $$-A'$$. Thật vậy, với mọi $$i$$ từ $$1$$ đến $$2010$$, chỉ cần thực hiện các phép biến đổi sau:

- $$U_i$$: cộng hàng thứ $$i$$ vào hàng cuối;
- $$V_i$$: trừ hai lần hàng cuối khỏi hàng thứ $$i$$;
- $$U_i$$: cộng thêm một lần nữa hàng thứ $$i$$ vào hàng cuối.

Khi đó rõ ràng

$$
-A = T_1^{-1} \circ \cdots \circ T_k^{-1}(-A')
$$

$$
= T_1^{-1} \circ \cdots \circ T_k^{-1} \circ U_1 \circ V_1 \circ U_1 \circ \cdots \circ U_{2010} \circ V_{2010} \circ U_{2010}(A')
$$

$$
= T_1^{-1} \circ \cdots \circ T_k^{-1} \circ U_1 \circ V_1 \circ U_1 \circ \cdots \circ U_{2010} \circ V_{2010} \circ U_{2010} \circ T_k \circ \cdots \circ T_1(A).
$$

**Bài tập.** Chứng minh rằng mọi ma trận $$2012 \times 2012$$ đều có thể biến thành âm của chính nó bằng các phép biến đổi loại đã nêu. Hãy tìm số phép biến đổi ít nhất cần thiết để biến ma trận đơn vị thành âm của ma trận đơn vị.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: A. A. Klyachko.*

**Đáp số.** $$4, 5, 6, 7$$ và $$8$$.

**Lời giải.** Bằng cách hoán vị các hàng và các cột, bàn cờ vua được đưa về dạng:

<table style="border-collapse:collapse;margin:.8rem auto;" aria-label="Bàn cờ vua sau khi hoán vị hàng và cột">
  <tbody>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td></tr>
  </tbody>
</table>

Trên bàn cờ đơn giản hóa này, rõ ràng Ivanushka không thể đạt được hạng $$0, 1, 2$$ hoặc $$3$$ (nếu Rồng không cố tình nhường), vì Rồng hoàn toàn kiểm soát một định thức con cấp bốn và có thể làm cho nó khác không nếu muốn.

Bây giờ ta chứng minh rằng Ivanushka có thể đạt được bất kỳ hạng nào lớn hơn ba, dù Rồng Gorynych cố cản trở thế nào. Nói cách khác, với mọi số $$r \in \{4, 5, 6, 7, 8\}$$ và mọi ma trận $$Z, G$$ cỡ $$4 \times 4$$, Ivanushka phải chọn được các ma trận $$I$$ và $$D$$ cỡ $$4 \times 4$$ sao cho $$\operatorname{rk} \begin{pmatrix} Z & I \\ D & G \end{pmatrix} = r$$. Chẳng hạn, cặp ma trận sau là một lời giải: $$I = E$$ và $$D = X + GZ$$, trong đó $$X$$ là một ma trận $$4 \times 4$$ bất kỳ có hạng $$r - 4$$. Thật vậy,

$$
\operatorname{rk} \begin{pmatrix} Z & E \\ X + GZ & G \end{pmatrix}
= \operatorname{rk} \left( \begin{pmatrix} Z & E \\ X + GZ & G \end{pmatrix} \begin{pmatrix} E & 0 \\ -Z & E \end{pmatrix} \right)
= \operatorname{rk} \begin{pmatrix} 0 & E \\ X & G \end{pmatrix}
$$

$$
= \operatorname{rk} \left( \begin{pmatrix} E & 0 \\ -G & E \end{pmatrix} \begin{pmatrix} 0 & E \\ X & G \end{pmatrix} \right)
= \operatorname{rk} \begin{pmatrix} 0 & E \\ X & 0 \end{pmatrix}
= 4 + \operatorname{rk} X = r.
$$

Ta đã sử dụng tính chất rằng việc nhân bên trái và bên phải với các ma trận không suy biến không làm thay đổi hạng.

**Bài tập.** Đáp số sẽ thay đổi thế nào nếu Ivanushka chỉ kiểm soát một đường chéo chính của bàn cờ vua, còn Rồng Gorynych kiểm soát tất cả phần còn lại?
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Nếu đa thức $$f(x) = \sum a_k x^k$$ biến các căn của đơn vị thành căn của đơn vị, thì $$f(a)\overline{f}(\overline{a}) = 1$$ với mọi căn của đơn vị $$a$$, trong đó $$\overline{f}(x) = \sum \overline{a_k} x^k$$ là đa thức liên hợp. Mặt khác $$\overline{a} = \frac{1}{a}$$, tức là đa thức Laurent $$g(x) = f(x)\overline{f}\!\left(\frac{1}{x}\right) - 1$$ có vô số nghiệm (mọi căn của đơn vị đều là nghiệm của nó). Do đó $$g(x)$$ là hằng số, tức là

$$
f(x)\overline{f}\!\left(\frac{1}{x}\right) = \text{const}.
$$

Điều này chỉ có thể xảy ra nếu $$f$$ là đơn thức, vì khi nhân hai đa thức Laurent, bậc lớn nhất của các số hạng cộng lại và bậc nhỏ nhất của các số hạng cũng cộng lại:

$$
(b_p x^p + b_{p+1} x^{p+1} + \cdots + b_P x^P)(c_q x^q + c_{q+1} x^{q+1} + \cdots + c_Q x^Q) = b_p c_q x^{p+q} + \cdots + b_P c_Q x^{P+Q}.
$$

**Bài tập 1.** Có đúng không rằng một phân thức hữu tỉ trên trường số phức nhận giá trị thực tại mọi điểm thực mà nó xác định thì bằng một phân thức có hệ số thực?
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: V. Shmarov.*

**Lời giải.** Nhóm con giao hoán tử của tích trực tiếp các nhóm bằng tích trực tiếp các nhóm con giao hoán tử của chúng (hãy chứng minh!). Do đó, nếu $$G = G' \times A$$ thì $$A' = \{1\}$$ và $$G' = G''$$. Đẳng thức thứ nhất nghĩa là nhóm $$A$$ là abel, còn đẳng thức thứ hai nghĩa là $$G' = G'' = G''' = \cdots = \{1\}$$ nhờ tính giải được.

**Bài tập.** Chứng minh rằng tâm của tích trực tiếp các nhóm bằng tích trực tiếp các tâm của chúng. Chứng minh phân tích tương tự cho mỗi lớp liên hợp của tích trực tiếp các nhóm. Có đúng không rằng mỗi ideal của tổng trực tiếp các vành đều là tổng trực tiếp của một số ideal của các vành thành phần?
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: A. V. Grishin.*

**Lời giải.** *Bước 1.* Ta chứng minh rằng mỗi mở rộng hữu hạn $$\mathbb{L}$$ của trường $$\mathbb{K}$$ được sinh trên $$\mathbb{K}$$ bởi một phần tử (định lý về phần tử nguyên thủy). Ở đây ta theo cách trình bày ở mục 46 của cuốn sách (B. L. van der Waerden. *Algebra*. M.: Nauka, 1976).

Dùng quy nạp, chỉ cần chứng minh khẳng định cho trường hợp mở rộng $$\mathbb{L}$$ sinh bởi hai phần tử, tức là $$\mathbb{L} = \mathbb{K}(\alpha, \beta)$$. Gọi $$f(x)$$ và $$g(x)$$ là các đa thức tối tiểu của $$\alpha$$ và $$\beta$$ trên trường $$\mathbb{K}$$, và $$\mathbb{F}$$ là một mở rộng hữu hạn của $$\mathbb{K}$$ trong đó $$f(x)$$ và $$g(x)$$ phân tích thành các nhân tử tuyến tính. Gọi $$\alpha_1 = \alpha, \alpha_2, \ldots, \alpha_m$$ và $$\beta_1 = \beta, \beta_2, \ldots, \beta_k$$ là các nghiệm của chúng trong trường $$\mathbb{F}$$. Từ tính bất khả quy của $$f(x)$$ và $$g(x)$$ trên $$\mathbb{K}$$ suy ra các nghiệm này đôi một phân biệt trong $$\mathbb{F}$$. Vì trường $$\mathbb{K}$$ vô hạn, tồn tại phần tử $$c \in \mathbb{K}$$ sao cho $$\alpha_i + c\beta_j \neq \alpha_1 + c\beta_1$$ với mọi $$i, j \neq 1$$. Ta chứng minh rằng $$\mathbb{L} = \mathbb{K}(\theta)$$, trong đó $$\theta = \alpha + c\beta$$.

Phần tử $$\beta$$ thỏa mãn các phương trình $$g(x) = 0$$ và $$f(\theta - cx) = 0$$ có hệ số nằm trong $$\mathbb{K}(\theta)$$. Các đa thức $$g(x)$$ và $$f(\theta - cx)$$ chỉ có duy nhất một nghiệm chung, vì với các nghiệm còn lại $$\beta_j$$ của $$g(x)$$ ta có $$\theta - c\beta_j \neq \alpha_i$$. Nghĩa là $$g(x)$$ và $$f(\theta - cx)$$ chỉ có một nhân tử tuyến tính chung là $$x - \beta$$. Hệ số của nhân tử này nằm trong $$\mathbb{K}(\theta)$$. Do đó $$\beta$$ và $$\alpha = \theta - c\beta$$ nằm trong $$\mathbb{K}(\theta)$$, và $$\mathbb{L} = \mathbb{K}(\theta)$$.[^1]

Tiếp theo ta dùng hướng tiếp cận ở chương 11 của cuốn sách (E. B. Vinberg. *Kurs algebry*. M.: Faktorial Press, 2002).

*Bước 2.* Cho $$A$$ là một đại số trên trường $$\mathbb{K}$$ và $$\mathbb{F}$$ là một mở rộng nào đó của $$\mathbb{K}$$. Không gian vectơ $$A(\mathbb{F}) := A \otimes_{\mathbb{K}} \mathbb{F}$$, được trang bị phép nhân

$$
(\lambda \otimes u)(\mu \otimes v) = \lambda\mu \otimes uv,
$$

là một đại số trên trường $$\mathbb{F}$$. Rõ ràng nếu $$A = A_1 \oplus A_2$$ là tổng trực tiếp các đại số thì $$A(\mathbb{F}) = A_1(\mathbb{F}) \oplus A_2(\mathbb{F})$$. Hơn nữa, nếu $$A = \mathbb{K}(\alpha)$$ là mở rộng đơn của trường $$\mathbb{K}$$, xét như một đại số trên $$\mathbb{K}$$, và $$f(x)$$ là đa thức tối tiểu của $$\alpha$$ trên $$\mathbb{K}$$, thì $$A \cong \mathbb{K}[x]/(f(x))$$. Nếu trên trường $$\mathbb{F}$$ đa thức $$f(x)$$ phân tích thành các nhân tử tuyến tính, thì

$$
A(\mathbb{F}) \cong \mathbb{F}[x]/(f(x)) \cong \mathbb{F} \oplus \ldots \oplus \mathbb{F} \quad (m \text{ bản sao}),
$$

trong đó $$m$$ là bậc của đa thức $$f(x)$$.

*Bước 3.* Cho $$A$$ là một đại số hữu hạn chiều $$s$$ trên trường $$\mathbb{K}$$. Ta chứng minh rằng nếu với một mở rộng $$\mathbb{F}$$ nào đó của $$\mathbb{K}$$ đại số $$A(\mathbb{F})$$ được sinh trên $$\mathbb{F}$$ bởi một phần tử, thì đại số $$A$$ cũng được sinh trên $$\mathbb{K}$$ bởi một phần tử. Nếu không phải như vậy, thì với mọi $$a \in A$$ các phần tử $$1, a, \ldots, a^{s-1}$$ phụ thuộc tuyến tính trên $$\mathbb{K}$$. Điều này có thể viết dưới dạng đẳng thức đồng nhất bằng không của định thức lập từ tọa độ của các phần tử $$1, a, \ldots, a^{s-1}$$ trong một cơ sở nào đó của không gian $$A$$. Như một hàm của tọa độ của phần tử $$a$$, định thức này là một đa thức có hệ số trong $$\mathbb{K}$$. Vì nó bằng không tại mọi giá trị của các biến trong trường $$\mathbb{K}$$ (vô hạn), nó là đa thức không, và do đó bằng không tại mọi giá trị của các biến trong mở rộng $$\mathbb{F}$$ của $$\mathbb{K}$$. Suy ra đại số $$A(\mathbb{F})$$ không được sinh trên $$\mathbb{F}$$ bởi một phần tử, mâu thuẫn.

*Bước 4.* Quay lại đại số $$A = \mathbb{L}_1 \oplus \ldots \oplus \mathbb{L}_n$$ trong đề bài. Theo điều đã chứng minh ở trên, tồn tại một mở rộng hữu hạn $$\mathbb{F}$$ của trường $$\mathbb{K}$$ sao cho $$A(\mathbb{F}) \cong \mathbb{F} \oplus \ldots \oplus \mathbb{F}$$ ($$r$$ bản sao) với một số tự nhiên $$r$$ nào đó. Đủ chứng minh rằng đại số này được sinh trên $$\mathbb{F}$$ bởi một phần tử. Xét phần tử $$c = (c_1, \ldots, c_r)$$, trong đó tất cả các thành phần $$c_i \in \mathbb{F}$$ đôi một khác nhau. Khi đó định thức lập từ tọa độ của các phần tử $$1, c, \ldots, c^{r-1}$$ là định thức Vandermonde của $$c_1, \ldots, c_r$$, và do đó khác không.

**Nhận xét.** Thay cho các bước 2–4, ta có thể chứng minh rằng có thể chọn các phần tử sinh của các trường $$\mathbb{L}_i$$ sao cho các đa thức tối tiểu $$f_i$$ của chúng đôi một không tỉ lệ. Sau đó bộ các phần tử sinh này sẽ sinh một đại số con đẳng cấu với $$K[x]/(f_1, \ldots, f_n)$$, và từ lập luận số chiều nó sẽ trùng với toàn bộ đại số.

[^1]: Lưu ý rằng định lý về phần tử nguyên thủy không phải lúc nào cũng đúng trên các trường đặc số dương. Ví dụ, ta có thể xét mở rộng hữu hạn $$\mathbb{Z}_p(x^p, y^p) \subset \mathbb{Z}_p(x, y)$$.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: E. P. Vdovin.*

**Lời giải.** Gọi $$G$$ là một nhóm đơn và giả sử nó chứa hai nhóm con có hai chỉ số nguyên tố khác nhau $$p$$ và $$q$$. Không mất tính tổng quát có thể coi $$p < q$$. Gọi $$H$$ là nhóm con của $$G$$ có chỉ số $$p$$. Xét tác động của nhóm $$G$$ lên tập các lớp ghép phải $$\{Hx \mid x \in G\}$$ bằng phép nhân phải. Tác động này sinh ra một đồng cấu $$\varphi$$ từ $$G$$ vào nhóm đối xứng $$S_p$$ bậc $$p$$. Vì $$H \neq G$$, ảnh của nhóm $$G$$ qua đồng cấu vừa xây dựng là không tầm thường. Do nhóm $$G$$ đơn nên ảnh $$\varphi(G)$$ đẳng cấu với nhóm $$G$$ (nói riêng, $$G$$ là nhóm hữu hạn). Nhưng $$q$$ một mặt chia hết $$\lvert G \rvert$$, mặt khác lại không chia hết $$\lvert S_p \rvert$$, suy ra không chia hết $$\lvert \varphi(G) \rvert = \lvert G \rvert$$, mâu thuẫn.

**Bài tập 1.** Chứng minh rằng nếu một nhóm đơn chứa một nhóm con có chỉ số nguyên tố $$p$$, thì $$p$$ là ước nguyên tố lớn nhất của cấp của nhóm và $$p^2$$ không chia hết cấp của nhóm.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: A. E. Guterman và O. V. Markova.*

**Lời giải 1.** Giả sử có năm ma trận $$3 \times 3$$: $$A, B, C, D$$ và $$F$$. Xét tất cả các dãy hữu hạn lập từ các ma trận này, và sắp thứ tự các dãy theo độ dài, còn khi cùng độ dài thì theo thứ tự bảng chữ cái:

$$
\text{dãy rỗng} < (A) < (B) < (C) < (D) < (F) < (A, A) < (A, B) < \ldots
$$

Ta gọi một dãy là *rút gọn được* nếu tích các phần tử của nó biểu diễn tuyến tính được qua tích các phần tử của các dãy nhỏ hơn (theo nghĩa này). (Tích các phần tử của dãy rỗng, như thường lệ, được coi là ma trận đơn vị.)

Giả sử tồn tại một dãy độ dài năm mà tích các phần tử của nó không biểu diễn được qua tích các phần tử của các dãy có độ dài nhỏ hơn. Dãy nhỏ nhất (theo thứ tự đã đưa vào) như vậy rõ ràng là không rút gọn được. Vì thế, để thu được mâu thuẫn, chỉ cần chứng minh rằng mọi dãy $$(X_1, X_2, X_3, X_4, X_5)$$ độ dài năm đều rút gọn được.

Giả sử ngược lại. Nhận xét rằng điều đó nghĩa là không có dãy con nào (liên tiếp) của dãy đang xét là rút gọn được.

Ta đếm xem có bao nhiêu dãy con khác nhau:

- **Độ dài 0:** một dãy con (rỗng).
- **Độ dài 1:** ít nhất hai dãy con khác nhau, vì nếu không dãy của ta sẽ có dạng $$(X, X, X, X, X)$$ và rút gọn được theo định lý Hamilton–Cayley.
- **Độ dài 2:** ít nhất hai dãy con khác nhau, vì nếu $$(X_1, X_2)$$ trùng với $$(X_2, X_3)$$ thì $$X_1 = X_2 = X_3$$, còn dãy $$(X, X, X)$$ rút gọn được theo định lý Hamilton–Cayley.
- **Độ dài 3:** ít nhất hai dãy con khác nhau vì lý do tương tự: $$(X_1, X_2, X_3)$$ trùng với $$(X_2, X_3, X_4)$$ kéo theo $$X_1 = X_2 = X_3 = X_4$$, còn $$(X, X, X)$$ rút gọn được theo định lý Hamilton–Cayley.
- **Độ dài 4:** ít nhất hai dãy con khác nhau lại vì lý do tương tự: $$(X_1, X_2, X_3, X_4)$$ trùng với $$(X_2, X_3, X_4, X_5)$$ kéo theo $$X_1 = X_2 = X_3 = X_4 = X_5$$, còn $$(X, X, X)$$ rút gọn được theo định lý Hamilton–Cayley.

Tổng cộng ta đếm được chín dãy con không rút gọn được. Nhận xét rằng nếu lấy tích các phần tử của bất kỳ tập nào gồm các dãy con không rút gọn được khác nhau, các ma trận thu được tự động độc lập tuyến tính (rõ ràng vì sao chứ?). Trong khi đó số chiều của không gian các ma trận bằng chín, tức là mọi thứ (và nói riêng tích $$X_1 X_2 X_3 X_4 X_5$$) đều biểu diễn được qua chín tích gồm không quá bốn thừa số này.

Bài toán về ma trận $$2 \times 2$$ giải tương tự nhưng đơn giản hơn. Số $$5$$ trong trường hợp này có thể thay bằng số $$3$$.

**Lời giải 2.** Ký hiệu $$M_n(\mathbb{C})$$ là không gian (đại số) tất cả các ma trận cỡ $$n \times n$$ trên trường số phức $$\mathbb{C}$$.

Xét một tích $$U = B_1 \cdots B_l \in M_n(\mathbb{C})$$. Ký hiệu $$\mathcal{S} = \{A_1, \ldots, A_k\}$$, $$k \leqslant l$$, là một cơ sở của bao tuyến tính của tập $$B_1, \ldots, B_l$$. Sau đây ta coi $$\mathcal{S}$$ khác rỗng, vì nếu $$\mathcal{S}$$ rỗng thì $$B_i = 0$$ với mọi $$i$$ và $$U = 0 = B_1$$.

Ta có vài nhận xét hiển nhiên:

1. Đủ giải bài toán chỉ cho các tích gồm $$l$$ ma trận từ $$\mathcal{S}$$. (Khai triển mỗi ma trận $$B_r$$ theo cơ sở $$\mathcal{S}$$, thay vào $$U$$ và mở ngoặc.)
   Gọi $$\mathcal{L}_i(\mathcal{S})$$ là tập tất cả các tổ hợp tuyến tính với hệ số trong $$\mathbb{C}$$ (*bao tuyến tính*) của các tích không quá $$i$$ thừa số từ $$\mathcal{S}$$. Nói riêng, $$\mathcal{L}_0(\mathcal{S}) = \{\alpha E \mid \alpha \in \mathbb{C}\}$$, $$\mathcal{L}_1(\mathcal{S}) = \{\alpha_0 E + \alpha_1 A_1 + \alpha_2 A_2 + \ldots + \alpha_k A_k \mid \alpha_0, \ldots, \alpha_k \in \mathbb{C}\}$$, v.v. Ký hiệu bao tuyến tính của mọi tích có thể của các ma trận từ $$\mathcal{S}$$ là $$\mathcal{L}(\mathcal{S})$$.
2. $$\mathcal{L}(\mathcal{S})$$ và $$\mathcal{L}_i(\mathcal{S})$$ là các không gian con trong $$M_n(\mathbb{C})$$, do đó $$\dim \mathcal{L}(\mathcal{S}),\, \dim \mathcal{L}_i(\mathcal{S}) \leqslant \dim M_n(\mathbb{C}) = n^2$$.
3. Có chuỗi bao hàm $$\mathcal{L}_0(\mathcal{S}) \subseteq \mathcal{L}_1(\mathcal{S}) \subseteq \ldots \subseteq \mathcal{L}_i(\mathcal{S}) \subseteq \ldots \subseteq \mathcal{L}(\mathcal{S}) \subseteq M_n(\mathbb{C})$$.
4. Nếu $$\mathcal{L}_{i+1}(\mathcal{S}) = \mathcal{L}_i(\mathcal{S})$$ thì $$\mathcal{L}_{i+j}(\mathcal{S}) = \mathcal{L}_i(\mathcal{S}) = \mathcal{L}(\mathcal{S})$$ với mọi $$j \in \mathbb{N} \cup \{0\}$$.
5. Nếu $$\mathcal{L}_{i+1}(\mathcal{S}) \neq \mathcal{L}_i(\mathcal{S})$$ thì $$\dim \mathcal{L}_{i+1}(\mathcal{S}) \geqslant \dim \mathcal{L}_i(\mathcal{S}) + 1$$.

*Trường hợp $$n = 2$$:*

Nhận thấy $$\dim M_2(\mathbb{C}) = 4$$, nên có các khả năng sau:

1. $$\dim \mathcal{L}_1(\mathcal{S}) \leqslant 2$$. Khi đó $$\mathcal{L}_1(\mathcal{S}) = \langle E, A \rangle$$. Theo định lý Hamilton–Cayley, $$A^2$$ biểu diễn được thành đa thức của $$E$$ và $$A$$, từ đó $$\mathcal{L}_2(\mathcal{S}) = \mathcal{L}_1(\mathcal{S})$$.
2. $$\dim \mathcal{L}_1(\mathcal{S}) = 3$$. Khi đó hoặc $$\mathcal{L}_2(\mathcal{S}) = \mathcal{L}_1(\mathcal{S})$$, hoặc $$\dim \mathcal{L}_2(\mathcal{S}) \geqslant \dim \mathcal{L}_1(\mathcal{S}) + 1 = 4 = \dim M_2(\mathbb{C})$$, và do đó $$\mathcal{L}_3(\mathcal{S}) = \mathcal{L}_2(\mathcal{S})$$.
3. $$\dim \mathcal{L}_1(\mathcal{S}) = 4 = \dim M_2(\mathbb{C})$$. Khi đó $$\mathcal{L}_1(\mathcal{S}) = M_2(\mathbb{C})$$, và do đó $$\mathcal{L}_k(\mathcal{S}) = \mathcal{L}_1(\mathcal{S})$$ với mọi $$k \geqslant 2$$.

*Trường hợp $$n = 3$$:*

Với ký hiệu đã đưa vào, khẳng định cần chứng minh có dạng: $$W = A_{i_1} A_{i_2} A_{i_3} A_{i_4} A_{i_5} \in \mathcal{L}_4(\mathcal{S})$$, ở đây các $$A_i \in \mathcal{S}$$ có thể lặp lại, và để giải bài toán ta chỉ cần chứng minh $$\mathcal{L}(\mathcal{S}) = \mathcal{L}_4(\mathcal{S})$$.

1. Nếu $$\dim \mathcal{L}_1(\mathcal{S}) \leqslant 2$$ thì $$W \in \mathcal{L}_2(\mathcal{S})$$ như trong trường hợp $$n = 2$$.
2. Như vậy, về sau ta giả sử $$\dim \mathcal{L}(\mathcal{S}) \geqslant \dim \mathcal{L}_1(\mathcal{S}) \geqslant 3$$.
   Nếu $$\dim \mathcal{L}_1(\mathcal{S}) \geqslant \dim \mathcal{L}(\mathcal{S}) - 3$$ và $$\mathcal{L}_3(\mathcal{S}) \neq \mathcal{L}(\mathcal{S})$$, thì ta có
   $$
   \dim \mathcal{L}(\mathcal{S}) \geqslant \dim \mathcal{L}_4(\mathcal{S}) \geqslant \dim \mathcal{L}_3(\mathcal{S}) + 1 \geqslant \dim \mathcal{L}_2(\mathcal{S}) + 2 \geqslant \dim \mathcal{L}_1(\mathcal{S}) + 3 \geqslant \dim \mathcal{L}(\mathcal{S}),
   $$
   từ đó $$\mathcal{L}(\mathcal{S}) = \mathcal{L}_4(\mathcal{S})$$.
   Ta đã chứng minh rằng nếu $$\dim \mathcal{L}(\mathcal{S}) \leqslant 6$$ thì khẳng định đúng.
3. Giả sử $$7 \leqslant \dim \mathcal{L}(\mathcal{S}) \leqslant 9$$ và $$\dim \mathcal{L}(\mathcal{S}) - 4 \geqslant \dim \mathcal{L}_1(\mathcal{S}) \geqslant 3$$.
   Nếu $$A_{i_1} A_{i_2} \in \mathcal{L}_1(\mathcal{S})$$, hoặc $$A_{i_1} A_{i_2} A_{i_3} \in \mathcal{L}_2(\mathcal{S})$$, hoặc $$A_{i_1} A_{i_2} A_{i_3} A_{i_4} \in \mathcal{L}_3(\mathcal{S})$$, tức là với một $$r \in \{2, 3, 4\}$$ nào đó ta có $$A_{i_1} A_{i_2} \cdots A_{i_r} \in \mathcal{L}_{r-1}(\mathcal{S})$$. Theo cách đặt, đồng thời ta có $$A_{i_{r+1}} \cdots A_{i_5} \in \mathcal{L}_{5-r}(\mathcal{S})$$. Vì bậc đa thức cộng lại khi nhân nên từ hai điều kiện này suy ra
   $$
   W = (A_{i_1} A_{i_2} \cdots A_{i_r}) \cdot (A_{i_{r+1}} \cdots A_{i_5}) \in \mathcal{L}_{(r-1)+(5-r)}(\mathcal{S}) = \mathcal{L}_4(\mathcal{S}).
   $$
   Do đó có thể coi $$A_{i_1} A_{i_2} \cdots A_{i_r} \notin \mathcal{L}_{r-1}(\mathcal{S})$$ với mọi $$r \in \{2, 3, 4\}$$. Điều này có nghĩa là $$\dim \mathcal{L}_r(\mathcal{S}) \geqslant \dim \mathcal{L}_{r-1}(\mathcal{S}) + 1$$ với mọi $$r \in \{2, 3, 4\}$$, từ đó như ở mục 2 ta có
   $$
   \dim \mathcal{L}_4(\mathcal{S}) \geqslant \dim \mathcal{L}_1(\mathcal{S}) + 3 \geqslant 6.
   $$
4. Giả sử $$\dim \mathcal{L}_2(\mathcal{S}) = \dim \mathcal{L}_1(\mathcal{S}) + 1$$. Trong trường hợp này mọi đơn thức bậc 2 trong $$\mathcal{L}_2(\mathcal{S})$$ đều biểu diễn được dưới dạng tổ hợp tuyến tính của đơn thức $$A_{i_1} A_{i_2}$$ và các phần tử trong $$\mathcal{L}_1(\mathcal{S})$$. Khi đó $$W$$ là tổ hợp tuyến tính của đơn thức $$A_{i_1}^3 A_{i_2} A_{i_5}$$ và các phần tử trong $$\mathcal{L}_4(\mathcal{S})$$. Theo định lý Hamilton–Cayley, với mọi ma trận $$A \in M_3(\mathbb{C})$$ ta có đẳng thức $$A^{3+l} = \alpha_{2_l} A^2 + \alpha_{1_l} A + \alpha_{0_l} E$$, với $$l \in \mathbb{N} \cup \{0\}$$, $$\alpha_i \in \mathbb{C}$$. Do đó thay vào $$W$$ và mở ngoặc ta nhận được $$W \in \mathcal{L}_4(\mathcal{S})$$.
5. Bây giờ giả sử $$\dim \mathcal{L}_2(\mathcal{S}) \geqslant \dim \mathcal{L}_1(\mathcal{S}) + 2$$. Trong trường hợp này $$\dim \mathcal{L}_4(\mathcal{S}) \geqslant \dim \mathcal{L}_1(\mathcal{S}) + 4 \geqslant 7$$.
   - Nếu $$\dim \mathcal{L}(\mathcal{S}) = 7$$ thì $$\dim \mathcal{L}_4(\mathcal{S}) = \dim \mathcal{L}(\mathcal{S})$$, điều phải chứng minh.
   - Khi $$\dim \mathcal{L}(\mathcal{S}) = 8$$ và $$\dim \mathcal{L}_1(\mathcal{S}) = 4$$, ta có $$\dim \mathcal{L}_4(\mathcal{S}) = 8 = \dim \mathcal{L}(\mathcal{S})$$, nên $$\mathcal{L}_4(\mathcal{S}) = \mathcal{L}(\mathcal{S})$$, điều phải chứng minh.
   - Khi $$\dim \mathcal{L}(\mathcal{S}) = 9$$ và $$\dim \mathcal{L}_1(\mathcal{S}) = 5$$, ta cũng có $$\dim \mathcal{L}_4(\mathcal{S}) = 9 = \dim \mathcal{L}(\mathcal{S})$$, nên $$\mathcal{L}_4(\mathcal{S}) = \mathcal{L}(\mathcal{S})$$, điều phải chứng minh.
6. Nghĩa là có thể coi $$\dim \mathcal{L}_1(\mathcal{S}) \leqslant 4$$ khi $$\dim \mathcal{L}(\mathcal{S}) = 9$$ và $$\dim \mathcal{L}_1(\mathcal{S}) = 3$$ khi $$\dim \mathcal{L}(\mathcal{S}) = 8$$.
   - $$\alpha$$. Giả sử mọi đơn thức bậc 3 trong $$\mathcal{L}_3(\mathcal{S})$$ đều biểu diễn được dưới dạng tổ hợp tuyến tính của $$A_{i_1} A_{i_2} A_{i_3}$$ và các phần tử trong $$\mathcal{L}_2(\mathcal{S})$$. Khi đó ta nhận được $$W$$ là tổ hợp tuyến tính của đơn thức $$A_{i_1}^3 A_{i_2} A_{i_3} \in \mathcal{L}_4(\mathcal{S})$$ (áp dụng định lý Hamilton–Cayley tương tự mục 4) và các phần tử trong $$\mathcal{L}_4(\mathcal{S})$$, tức là $$W \in \mathcal{L}_4(\mathcal{S})$$.
   - $$\beta$$. Nếu mục trên không xảy ra, thì $$\dim \mathcal{L}_3(\mathcal{S}) - \dim \mathcal{L}_2(\mathcal{S}) \geqslant 2$$. Trong trường hợp này $$\dim \mathcal{L}_4(\mathcal{S}) \geqslant \dim \mathcal{L}_1(\mathcal{S}) + 5$$.
     - (a) Khi $$\dim \mathcal{L}_1(\mathcal{S}) = 4$$, ta có $$\dim \mathcal{L}_4(\mathcal{S}) = 9 = \dim M_3(\mathbb{C})$$, $$\mathcal{L}_4(\mathcal{S}) = M_3(\mathbb{C})$$, điều phải chứng minh.
     - (b) Khi $$\dim \mathcal{L}_1(\mathcal{S}) = 3$$ và $$\dim \mathcal{L}(\mathcal{S}) = 8$$, ta có $$\dim \mathcal{L}_4(\mathcal{S}) = 8$$, $$\mathcal{L}_4(\mathcal{S}) = \mathcal{L}(\mathcal{S})$$, điều phải chứng minh.
     - (c) Còn lại xét khả năng $$\dim \mathcal{L}_1(\mathcal{S}) = 3$$ và $$\mathcal{L}(\mathcal{S}) = M_3(\mathbb{C})$$, bên trong có hai trường hợp con: hoặc $$i_1 = i_2$$, hoặc chúng khác nhau.
       - (i) Nếu $$i_1 = i_2$$, thì hoặc mọi tích trong $$\mathcal{L}_4(\mathcal{S})$$ biểu diễn được dưới dạng tổ hợp tuyến tính của tích $$A_{i_1}^2 A_{i_3} A_{i_4}$$ và các ma trận trong $$\mathcal{L}_3(\mathcal{S})$$, hoặc $$\dim \mathcal{L}_4(\mathcal{S}) = 9$$. Trong trường hợp đầu, tích $$W$$ biểu diễn được dưới dạng tổ hợp tuyến tính của tích $$A_{i_1}^3 A_{i_3} A_{i_4}$$ (nằm trong $$\mathcal{L}_4(\mathcal{S})$$ theo định lý Hamilton–Cayley) và các ma trận trong $$\mathcal{L}_4(\mathcal{S})$$, tức là $$W \in \mathcal{L}_4(\mathcal{S})$$, còn trong trường hợp thứ hai mọi thứ hiển nhiên đúng.
       - (ii) Nếu $$i_1 \neq i_2$$, thì hoặc $$\dim \mathcal{L}_4(\mathcal{S}) = 9$$ và $$W \in \mathcal{L}_4(\mathcal{S}) = M_3(\mathbb{C})$$, hoặc $$W$$ biểu diễn được dưới dạng tổ hợp tuyến tính của tích $$A_{i_1}^2 A_{i_2} A_{i_3} A_{i_4}$$ (nằm trong $$\mathcal{L}_4(\mathcal{S})$$ theo điều đã chứng minh ở i)) và các ma trận trong $$\mathcal{L}_4(\mathcal{S})$$. Do đó $$W \in \mathcal{L}_4(\mathcal{S})$$.

**Bài tập 1.** Đưa ra ví dụ về một tập ma trận $$\mathcal{S}$$ cho thấy trong trường hợp $$2 \times 2$$ không thể thay số $$3$$ bằng số nhỏ hơn.

**Bài tập 2.** Đưa ra ví dụ về một tập ma trận $$\mathcal{S}$$ cho thấy trong trường hợp $$3 \times 3$$ không thể thay số $$5$$ bằng số nhỏ hơn. Trong trường hợp này có thể nói gì về $$\mathcal{L}(\mathcal{S})$$?

**Bài tập 3.** Giải bài toán tương tự cho các ma trận $$4 \times 4$$.

**Bài tập 4.** Chứng minh rằng tồn tại hai ma trận $$3 \times 3$$ sao cho mọi ma trận $$3 \times 3$$ đều có thể biểu diễn dưới dạng tổ hợp tuyến tính các tích của hai ma trận đó. Khẳng định tương ứng có đúng với $$n > 3$$ không?

**Bài tập 5.** Có thể thay số năm bằng số nhỏ nhất nào khi tất cả các ma trận trong tích là

a) ma trận đường chéo,

b) ma trận tam giác trên lũy linh (đường chéo bằng không),

c) ma trận tam giác trên,

d) đôi một giao hoán

trong trường hợp ma trận $$3 \times 3$$ và trong trường hợp ma trận $$n \times n$$?
</details>

<p class="mp-credit">Nguồn: «Шестая студенческая олимпиада по алгебре, 2 декабря 2011 года» và «Решения задач шестой студенческой олимпиады по алгебре», trang của Bộ môn Đại số cao cấp: <a href="http://halgebra.math.msu.su/Olympiad/">http://halgebra.math.msu.su/Olympiad/</a>. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
