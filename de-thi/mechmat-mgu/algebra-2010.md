---
layout: page
title: "Olympic Đại số sinh viên lần thứ V, Mechmat MGU, 3/12/2010"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2010/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2010</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài
      <br><span lang="ru">Пятая студенческая олимпиада по алгебре, мехмат МГУ, 3 декабря 2010 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi gồm 8 bài. Tệp lời giải của bộ môn (“Решения задач пятой олимпиады”, 5 trang) có đầy đủ đề bài và lời giải chính thức của cả 8 bài (riêng Bài 8 có hai lời giải), kèm các bài tập, nhận xét và chú thích.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Tâm hóa tử của một phép thế là tập hợp tất cả các phép thế giao hoán với nó. Hỏi tâm hóa tử của một phép thế trong nhóm $$\mathbf{S}_n$$ có thể có ít nhất bao nhiêu phần tử?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Một vành con của trường số phức (không nhất thiết chứa đơn vị) có thể có nhiều hơn hai tự đẳng cấu bảo toàn môđun hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Chứng minh rằng các hệ số nhị thức $$C_2^2, C_3^2, C_4^2, C_5^2, C_6^2, \ldots$$ nhận mọi số dư có thể khi chia cho $$n$$ khi và chỉ khi $$n$$ là một lũy thừa của hai.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Trong nhóm cộng của các đa thức một biến với hệ số hữu tỉ bậc không quá năm, nhận giá trị nguyên tại các điểm nguyên, có một nhóm con đáng chú ý gồm các đa thức với hệ số nguyên. Hãy tìm chỉ số của nhóm con đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Trong một bảng cỡ $$2010 \times 2010$$ người ta điền các phần tử của trường $$\mathbb{Z}_3$$. Biết rằng hiệu của hai cột bất kỳ là một cột chứa số lượng phần tử $$0, 1$$ và $$2$$ bằng nhau. Chứng minh rằng hiệu của hai hàng bất kỳ là một hàng chứa số lượng phần tử $$0, 1$$ và $$2$$ bằng nhau.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Tìm tất cả các dạng song tuyến tính trên không gian $$\mathbb{R}^n$$ sao cho đa thức đặc trưng của ma trận của chúng không phụ thuộc vào việc chọn cơ sở trong $$\mathbb{R}^n$$ mà ma trận đó được viết.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Ta gọi một phần tử của một nhóm là *bền vững* nếu nó đứng yên dưới tác động của mọi tự đẳng cấu. Hãy mô tả tất cả các nhóm hữu hạn có ít nhất một nửa số phần tử là bền vững.
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Ta gọi một vành kết hợp có đơn vị là *phản thể* nếu nó không chứa phần tử khả nghịch nào khác đơn vị. Hãy chứng minh “phản định lý Wedderburn” sau đây: mọi phản thể hữu hạn đều giao hoán.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: I. V. Arzhantsev.*

**Đáp số.** $$n$$ khi $$n = 1, 2$$ và $$n - 1$$ khi $$n \geqslant 3$$.

**Lời giải.** Phân tích phép thế $$\sigma$$ trong nhóm $$\mathbf{S}_n$$ thành tích các chu trình độc lập. Gọi $$m$$ là số phần tử bất động của $$\sigma$$ trong tập $$\{1, \ldots, n\}$$, và $$n_1, \ldots, n_k$$ là độ dài các chu trình độc lập $$\sigma_1, \ldots, \sigma_k$$ có độ dài $$\geqslant 2$$. Khi đó $$m + n_1 + \ldots + n_k = n$$ và $$\sigma$$ giao hoán với mọi phép thế dạng $$\sigma_0 \sigma_1^{s_1} \ldots \sigma_k^{s_k}$$, trong đó $$\sigma_0 \in S_m$$ là một phép thế tùy ý trên các phần tử bất động của $$\sigma$$. Nghĩa là tâm hóa tử của $$\sigma$$ chứa ít nhất $$m! n_1 \ldots n_k$$ phép thế.

*Trường hợp 1.* $$m \geqslant 2$$. Khi đó $$m! n_1 \ldots n_k \geqslant (1 + (m - 1))(1 + (n_1 - 1)) \ldots (1 + (n_k - 1))$$. Tích sau bằng tổng của $$2^{k+1}$$ số hạng, mỗi số hạng đều không nhỏ hơn $$1$$. Do đó toàn bộ tích không nhỏ hơn

$$
(m - 1) + (n_1 - 1) + \ldots + (n_k - 1) + 2^{k+1} - (k + 1) = n + 2^{k+1} - 2(k + 1).
$$

Nhận xét rằng $$2^{k+1} \geqslant 2(k + 1)$$, và vì thế tâm hóa tử của phép thế $$\sigma$$ chứa ít nhất $$n$$ phần tử.

*Trường hợp 2.* $$m = 0$$. Cũng như trong trường hợp 1, ta chứng minh được $$n_1 \ldots n_k \geqslant n_1 + \ldots + n_k = n$$.

*Trường hợp 3.* $$m = 1$$. Ở đây $$n_1 \ldots n_k \geqslant n_1 + \ldots + n_k = n - 1$$.

Vậy tâm hóa tử của phép thế $$\sigma$$ chứa ít nhất $$n - 1$$ phần tử. Giả sử $$n \geqslant 3$$. Đặt $$\sigma = (12\ldots n-1)$$. Nếu $$\tau\sigma = \sigma\tau$$ thì $$\sigma(\tau(n)) = \tau(n)$$, và suy ra $$\tau(n) = n$$. Cuối cùng, nếu $$\tau(1) = s$$ với $$s < n$$ thì $$\tau(2) = \sigma(s)$$, v.v., từ đó $$\tau = \sigma^s$$, $$0 \leqslant s \leqslant n - 1$$. Điều này chứng minh tâm hóa tử của $$\sigma$$ chứa đúng $$n - 1$$ phần tử.

**Bài tập.** Giải bài toán tương tự cho nhóm thay phiên.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: A. A. Klyachko và A. A. Nechaev.*

**Đáp số.** Không thể.

**Lời giải.** Bài toán dễ dàng quy về trường hợp vành có chứa đơn vị (thậm chí là một trường). Thật vậy, một tự đẳng cấu $$\varphi$$ của vành $$R \subseteq \mathbb{C}$$ mở rộng một cách tự nhiên thành tự đẳng cấu $$f$$ của trường thương $$F = \{\frac{a}{b} \mid a \in R,\, b \in R \setminus \{0\}\} \subseteq \mathbb{C}$$ theo công thức $$f\!\left(\frac{a}{b}\right) = \frac{\varphi(a)}{\varphi(b)}$$. Khi đó tự đẳng cấu $$f$$ của trường $$F$$ cũng bảo toàn môđun.

Vì đơn vị được ánh xạ vào đơn vị bởi mọi tự đẳng cấu, ta có các đẳng thức $$\lvert f(x) \rvert = \lvert x \rvert$$ và $$\lvert f(x) - 1 \rvert = \lvert f(x - 1) \rvert = \lvert x - 1 \rvert$$ với mọi $$x \in F$$. Hệ phương trình này (đối với $$f(x)$$) chỉ có hai nghiệm: $$f(x) = x$$ và $$f(x) = \overline{x}$$.

Còn lại cần chứng minh rằng nếu $$f(x_0) = x_0$$ với một số không thực $$x_0 \in F$$ nào đó, thì $$f(x) = x$$ với mọi $$x \in F$$. Giả sử ngược lại, ta có $$f(x_0) = x_0$$ và $$f(x_1) = \overline{x_1}$$ với một số cặp số không thực $$x_0, x_1 \in F$$. Nhưng khi đó $$\lvert x_0 - x_1 \rvert = \lvert f(x_0 - x_1) \rvert = \lvert x_0 - \overline{x_1} \rvert$$, điều này không thể xảy ra với các số không thực $$x_0$$ và $$x_1$$.

**Bài tập 1.** Chứng minh rằng trường số phức có vô số tự đẳng cấu[^1], nhưng chỉ có hai trong số đó

- liên tục[^2];
- biến số thực thành số thực[^2];
- giao hoán với phép liên hợp[^2].

**Bài tập 2.** Chứng minh rằng trường số thực, trường số hữu tỉ và mọi trường lớp thặng dư đều không có tự đẳng cấu khác đồng nhất.

**Bài tập 3.** Chứng minh rằng nhóm tự đẳng cấu của mỗi trường hữu hạn $$F$$ là nhóm tuần hoàn và được sinh bởi *tự đẳng cấu Frobenius*: $$x \mapsto x^{\operatorname{char} F}$$.

**Bài tập 4.** Một vành con của trường số phức, bất biến đối với phép liên hợp, có thể có nhiều hơn hai tự đẳng cấu giao hoán với phép liên hợp hay không?

[^1]: Đây là một bài toán khó, đòi hỏi sử dụng tiên đề chọn và khái niệm cơ sở siêu việt.
[^2]: Còn đây là một bài toán đơn giản.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: V. T. Markov.*

**Lời giải.** Giả sử $$n = 2^m$$. Đủ chứng minh rằng các số $$\frac{i(i+1)}{2}$$ cho các số dư đôi một khác nhau khi chia cho $$n$$ với $$0 \leqslant i \leqslant n - 1$$, hay hiệu

$$
\frac{i(i+1)}{2} - \frac{j(j+1)}{2} = \frac{(i - j)(i + j + 1)}{2} \quad \text{với } 0 \leqslant j < i < n
$$

không chia hết cho $$n$$. Nhận thấy rằng trong hai số $$i - j$$ và $$i + j + 1$$ có đúng một số chẵn, và sau khi chia cho $$2$$ nó trở nên nhỏ hơn $$n$$.

Bây giờ giả sử $$n$$ chia hết cho một số nguyên tố lẻ $$p$$. Nếu trong dãy của ta xuất hiện mọi số dư theo môđun $$n$$, thì điều đó cũng đúng theo môđun $$p$$, nên có thể coi $$n = p$$. Phép chia cho $$2$$ là phép nhân với một phần tử khả nghịch theo môđun $$p$$, nên có thể bỏ qua. Khi đó các số dư khác không chỉ có thể xuất phát từ các số hạng $$1 \times 2,\, 2 \times 3,\, \ldots,\, (p - 2) \times (p - 1)$$ (về sau dãy lặp lại tuần hoàn), mà ở đây chỉ có $$p - 2$$ số hạng như vậy.

**Bài tập.** Với những số tự nhiên $$n$$ nào thì các hệ số nhị thức $$C_3^3, C_4^3, C_5^3, C_6^3, C_7^3, \ldots$$ nhận mọi số dư có thể khi chia cho $$n$$?
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: A. A. Klyachko[^3].*

**Đáp số.** $$5! \cdot 4! \cdot 3! \cdot 2! = 34560$$.

**Lời giải.** Các đa thức nhận giá trị nguyên tại các điểm nguyên có cấu tạo như thế nào? Nhận xét rằng mẫu số các hệ số của mỗi đa thức như vậy chia hết giai thừa bậc của nó. Điều này suy ra từ công thức nội suy Lagrange. Chẳng hạn, với một đa thức $$f$$ bậc không quá năm, ta có:

$$
f(x) = f(0)\frac{(x-1)(x-2)(x-3)(x-4)(x-5)}{(0-1)(0-2)(0-3)(0-4)(0-5)} + \cdots + f(5)\frac{(x-0)(x-1)(x-2)(x-3)(x-4)}{(5-0)(5-1)(5-2)(5-3)(5-4)}.
$$

Mặt khác, các hệ số nhị thức

$$
1,\; x,\; \frac{x(x-1)}{2},\; \frac{x(x-1)(x-2)}{3!},\; \frac{x(x-1)(x-2)(x-3)}{4!},\; \frac{x(x-1)(x-2)(x-3)(x-4)}{5!}
$$

là những ví dụ về đa thức bậc $$k$$ nhận giá trị nguyên tại các điểm nguyên, với hệ số cao nhất là $$\frac{1}{k!}$$. Từ điều vừa nói suy ra rằng:

> *mỗi đa thức bậc không quá $$n$$ nhận giá trị nguyên tại các điểm nguyên biểu diễn duy nhất dưới dạng tổ hợp tuyến tính nguyên của các hệ số nhị thức $$C_x^0, C_x^1, \ldots, C_x^n$$.*

Điều này được chứng minh bằng quy nạp hiển nhiên theo bậc. Cũng hiển nhiên tương tự rằng:

> *mỗi đa thức bậc không quá $$n$$ với hệ số nguyên biểu diễn duy nhất dưới dạng tổ hợp tuyến tính nguyên của các đa thức $$0!C_x^0, 1!C_x^1, \ldots, n!C_x^n$$.*

Như vậy, ta đã tìm được các cơ sở tương thích của nhóm abel tự do đang xét và nhóm con của nó. Từ đó rõ ràng chỉ số là tích các giai thừa $$0!\cdot 1!\cdot \cdots \cdot n!$$, và nhóm thương tương ứng là tổng trực tiếp các nhóm tuần hoàn $$\mathbb{Z}_2 \oplus \mathbb{Z}_6 \oplus \cdots \oplus \mathbb{Z}_{n!}$$.

**Bài tập 1.** Giải bài toán tương tự cho đa thức hai biến.

**Bài tập 2.** Có đúng không rằng một đa thức một biến bậc không quá một trăm nhận giá trị nguyên tại các điểm $$0, 1, \ldots, 100$$ thì nhận giá trị nguyên tại mọi điểm nguyên?

[^3]: Bài toán này được lấy từ cuốn sách [Klyachko Aleksandr A. *Teoriya Galua: Uch. posobie*. — Kuibyshev: KGU, 1982].
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Không rõ tác giả. Bài toán đã được đề xuất tại Olympic Mechmat MGU năm 1980.*

**Lời giải.** Với ma trận $$A = (a_{ij})$$ trên $$\mathbb{Z}_3$$, ta tương ứng ma trận phức $$B$$ có các phần tử $$b_{ij} = \varepsilon^{a_{ij}}$$, trong đó $$\varepsilon$$ là một căn nguyên thủy bậc ba của đơn vị, tức là tại vị trí các số $$0$$ ta viết $$1$$, tại vị trí các số $$1$$ ta viết $$\frac{-1 + \sqrt{3}i}{2}$$, và tại vị trí các số $$2$$ ta viết $$\frac{-1 - \sqrt{3}i}{2}$$. Trong ma trận $$B$$, hai cột bất kỳ đều trực giao theo nghĩa Hermite, tức là ma trận $$\frac{1}{\sqrt{2010}} B$$ là ma trận unita. Do đó hai hàng bất kỳ của nó cũng trực giao, tức là với hai hàng bất kỳ $$(x_1, \ldots, x_{2010})$$ và $$(y_1, \ldots, y_{2010})$$ của ma trận $$B$$ ta có $$x_1 \overline{y_1} + \cdots + x_{2010} \overline{y_{2010}} = 0$$. Nhưng mỗi số hạng trong tổng này là một trong các căn bậc ba của đơn vị, nên tổng chỉ có thể bằng không khi mỗi căn xuất hiện trong tổng một số lần bằng nhau. Nói cách khác, hiệu của hai hàng bất kỳ của ma trận $$A$$ chứa số lượng phần tử $$0, 1$$ và $$2$$ bằng nhau, điều phải chứng minh.

**Bài tập.** Khẳng định tương tự đúng với những vành lớp thặng dư $$\mathbb{Z}_n$$ nào? Đúng với những trường hữu hạn nào?
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: V. V. Batyrev.*

**Đáp số.** Chỉ có dạng không.

**Lời giải.** Gọi $$b(\cdot, \cdot)$$ là dạng song tuyến tính đã cho và $$B = (b_{ij})$$ là ma trận của nó trong cơ sở $$e_1, \ldots, e_n$$. Khi đó đa thức đặc trưng

$$
\det(B - tE) = (-1)^n t^n + a_1 t^{n-1} + \ldots + a_n
$$

trong cơ sở $$\lambda e_1, \ldots, \lambda e_n$$, với $$\lambda \in \mathbb{R} \setminus \{0\}$$, có dạng

$$
(-1)^n t^n + \lambda^2 a_1 t^{n-1} + \ldots + \lambda^{2n} a_n.
$$

Vì các đa thức nói trên trùng nhau với mọi giá trị khác không của $$\lambda$$, ta kết luận rằng $$a_1 = \ldots = a_n = 0$$. Nói riêng, vết của ma trận $$B$$ bằng không. Mọi vectơ khác không $$v \in \mathbb{R}^n$$ đều có thể bổ sung thành một cơ sở $$v_1 = v, v_2, \ldots, v_n$$ trong $$\mathbb{R}^n$$. Thay $$v$$ bằng $$\lambda v$$ và cho vết của ma trận tương ứng bằng không, ta thu được

$$
\lambda^2 b(v, v) + b(v_2, v_2) + \ldots + b(v_n, v_n) = 0.
$$

Nghĩa là $$b(v, v) = 0$$ và dạng $$b(\cdot, \cdot)$$ là phản đối xứng. Nếu

$$
a = b(v_1, v_2) \neq 0,
$$

thì hạn chế của dạng $$b$$ lên không gian con $$U = \langle v_1, v_2 \rangle$$ là không suy biến, nên $$\mathbb{R}^n = U \oplus U^\perp$$. Sự phân tích này xác định sự phân tích đa thức đặc trưng của ma trận $$B$$ thành tích $$f_1(t) f_2(t)$$, trong đó $$f_1(t) = t^2 + a^2$$. Nếu thay vectơ $$v_1$$ bằng $$\lambda v_1$$ và giữ nguyên các vectơ cơ sở còn lại, thừa số thứ nhất sẽ trở thành $$t^2 + \lambda^2 a$$, từ đó suy ra $$a = 0$$, mâu thuẫn. Vậy dạng $$b(\cdot, \cdot)$$ là dạng không.

**Nhận xét.** Chứng minh trên vẫn đúng trên mọi trường có nhiều hơn ba phần tử và đặc số khác hai.

**Bài tập.** Giải bài toán tương tự trên trường có ba phần tử.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: A. A. Klyachko.*

**Đáp số.** Các nhóm tuần hoàn cấp một, hai và bốn.

**Lời giải.** Nhận xét rằng mọi phần tử bền vững đều là phần tử trung tâm, vì chúng phải đứng yên dưới phép liên hợp bởi bất kỳ phần tử nào của nhóm. Nghĩa là tâm của nhóm đang xét có chỉ số không quá hai. Nhưng nhóm thương theo tâm, như đã biết, không thể là nhóm tuần hoàn và do đó không thể có cấp hai. Vậy tâm trùng với toàn bộ nhóm, tức là nhóm là abel.

Vì trong một nhóm abel (viết theo lối cộng) ánh xạ $$x \mapsto -x$$ là một tự đẳng cấu, mọi phần tử bền vững khác không đều phải có cấp hai. Điều này có nghĩa là trong nhóm có một nhóm con chỉ số không quá hai đẳng cấu với $$\mathbb{Z}_2 \oplus \cdots \oplus \mathbb{Z}_2$$, nên bản thân nhóm đẳng cấu với $$\mathbb{Z}_2 \oplus \cdots \oplus \mathbb{Z}_2$$ hoặc $$\mathbb{Z}_4 \oplus \mathbb{Z}_2 \oplus \cdots \oplus \mathbb{Z}_2$$. Không khó kiểm tra rằng trong nhóm $$\mathbb{Z}_2 \oplus \cdots \oplus \mathbb{Z}_2$$ không có phần tử bền vững khác không nào nếu số hạng nhiều hơn một (bởi vì, chẳng hạn, một phần tử có tọa độ thứ hai khác không bị dịch chuyển bởi tự đẳng cấu $$(x, y, z, t, \ldots) \mapsto (x + y, y, z, t, \ldots)$$); còn trong nhóm $$\mathbb{Z}_4 \oplus \mathbb{Z}_2 \oplus \cdots \oplus \mathbb{Z}_2$$ chỉ có duy nhất một phần tử bền vững khác không là $$(2, 0, 0, \ldots, 0)$$ (hãy chứng minh!). Từ đó suy ra mọi thứ.

**Bài tập.** Trong những nhóm nào thì các phần tử bền vững chiếm ít nhất một phần ba?
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải 1.** Nhận xét rằng vì $$-1$$ luôn là phần tử khả nghịch của vành nên $$-1 = 1$$.

Trong vành $$R$$ không có phần tử lũy linh khác không, vì nếu $$r^n = 0$$ thì phần tử $$1 + r$$ khả nghịch (hãy chứng minh điều này).

Xét một phần tử tùy ý $$a \in R$$ và nửa nhóm con nhân $$G$$ do nó sinh ra (tức là tất cả các phần tử dạng $$a^k$$, $$k \in \mathbb{N}$$). Nhận xét rằng nếu xét trên nửa nhóm $$G$$ ánh xạ $$x \mapsto x^2$$, thì ánh xạ đó là đơn ánh, vì từ $$x^2 = y^2$$ suy ra (với điều kiện $$1 + 1 = 0$$) rằng $$0 = x^2 - y^2 = (x - y)(x + y) = (x - y)^2$$. Do trong vành $$R$$ không có phần tử lũy linh khác không nên $$x = y$$. Nghĩa là phép bình phương thực hiện một hoán vị nào đó trên các phần tử của nửa nhóm (hữu hạn) $$G$$. Từ đây rõ ràng tồn tại một số tự nhiên $$m$$ khác không sao cho $$a^{2^m} = a$$.

Đặt $$e = a^{2^m - 1}$$. Nhận xét rằng phần tử $$e \in R$$ là lũy đẳng (tức là $$e^2 = e$$), vì

$$
e^2 = (a^{2^m - 1})^2 = a^{2^{m+1} - 2} = a^{2^m} a^{2^m - 2} = a \cdot a^{2^m - 2} = a^{2^m - 1} = e.
$$

Ngoài ra, dễ thấy $$ae = a$$.

Giả sử $$m > 1$$. Xét các phần tử $$b = a + (1 - e)$$ và $$c = a^{2^m - 2} + (1 - e)$$ của vành $$R$$. Nhân chúng với nhau:

$$
bc = a^{2^m - 1} + a(1 - e) + (1 - e)a^{2^m - 2} + (1 - e)^2 = e + ae(1 - e) + (1 - e)e \cdot a^{2^m - 2} + (1 - e) = e + (1 - e) = 1.
$$

Như vậy, phần tử $$b$$ khả nghịch, tức là $$b = 1 = e + (1 - e)$$. Suy ra $$a = e$$. Nếu $$m = 1$$ thì $$a = e$$ theo cách đặt. Do đó mọi phần tử bất kỳ của vành đều là lũy đẳng.

Bây giờ xét hai phần tử bất kỳ $$x$$ và $$y$$ của vành $$R$$:

$$
x + y = (x + y)^2 = x^2 + xy + yx + y^2 = x + y + xy + yx.
$$

Nghĩa là $$xy + yx = 0$$, điều này tương đương với $$xy = yx$$ vì $$-1 = 1$$.

**Lời giải 2.** Trừ một luôn là phần tử khả nghịch, nên trong phản thể ta có $$-1 = 1$$, tức là mọi phản thể $$A$$ đều có đặc số hai và do đó là một đại số trên $$\mathbb{Z}_2$$.

Xét một phần tử tùy ý $$a \in A \setminus \{0, 1\}$$. Đa thức tối tiểu $$f \in \mathbb{Z}_2[x]$$ của phần tử này (tức là đa thức khác không trên $$\mathbb{Z}_2$$ có bậc nhỏ nhất triệt tiêu $$a$$) chia hết cho $$x$$ (nếu không đẳng thức $$0 = f(a) = 1 + a(\ldots)$$ sẽ chứng tỏ $$a$$ khả nghịch). Vì lý do tương tự, đa thức $$f$$ buộc phải chia hết cho $$x + 1$$ (nếu không $$a + 1$$ sẽ là một phần tử khả nghịch khác đơn vị). Như vậy $$f(x) = (x^2 + x)g(x)$$. Khi đó đa thức $$g(x)$$ không chia hết cho $$x$$, vì nếu không phần tử $$1 + (a + 1)g(a)$$ sẽ là phần tử khả nghịch khác đơn vị: $$(1 + (a + 1)g(a))^2 = 1 + ((a + 1)g(a))^2 = 1 + f(a)(\ldots) = 1$$. Vì lý do tương tự, đa thức $$g$$ không chia hết cho $$x + 1$$.

Bây giờ nhận xét rằng đa thức $$h(x) = (x^2 + x) + g(x)$$ nguyên tố cùng nhau với $$f(x)$$, vì nó không chia hết cho $$x$$, không chia hết cho $$x + 1$$, và không chia hết cho bất kỳ ước nào của đa thức $$g$$. Điều này có nghĩa là $$1 = u(x)h(x) + v(x)f(x)$$ với một số đa thức $$u$$ và $$v$$. Thay $$x = a$$ vào đẳng thức này, ta thu được tính khả nghịch của phần tử $$h(a)$$. Vì $$A$$ là phản thể nên $$h(a) = 1$$. Nghĩa là bậc của đa thức $$h(x) + 1 = (x^2 + x) + g(x) + 1$$ không nhỏ hơn bậc của đa thức $$f(x) = (x^2 + x)g(x)$$ (do tính tối tiểu của $$f$$). Suy ra đa thức $$g$$ bằng $$1$$ và $$a^2 = a$$ với mọi $$a \in A$$.

Nói riêng, với mọi $$a, b \in A$$ ta có $$a + b = (a + b)^2 = a^2 + ab + ba + b^2 = a + ab + ba + b$$, tức là $$ab = ba$$, điều phải chứng minh.

**Bài tập 1.** Tính hữu hạn của phản thể đã được sử dụng ở đâu trong lời giải này?

**Bài tập 2.** *Định lý Wedderburn* thực sự phát biểu rằng *mọi thể hữu hạn* (tức là vành kết hợp có đơn vị mà mọi phần tử khác không đều khả nghịch) *đều giao hoán*. Hãy thử chứng minh định lý khó hơn nhiều này (nhưng hoàn toàn trong tầm tay sinh viên năm hai) hoặc đọc chứng minh của nó trong một cuốn sách nào đó.

**Bài tập 3.** Hãy đưa ra ví dụ về các thể và phản thể (vô hạn) không giao hoán.

**Bài tập 4.** Chứng minh rằng với một đại số hữu hạn chiều $$A$$ có đơn vị trên trường $$F$$, các điều kiện sau tương đương:

1. $$A$$ là một thể;
2. trong $$A$$ không có ước của không;
3. đa thức tối tiểu (trên $$F$$) của mỗi phần tử là bất khả quy (trên $$F$$);

và các điều kiện sau cũng tương đương:

1'. đại số $$A$$ đẳng cấu với tổng trực tiếp các thể;
2'. trong $$A$$ không có phần tử lũy linh khác không;
3'. đa thức tối tiểu (trên $$F$$) của mỗi phần tử không chứa nhân tử bình phương, tức là không chia hết cho bình phương của bất kỳ đa thức nào (trên $$F$$) khác hằng số.

**Bài tập 5.** Chứng minh rằng mỗi nửa nhóm hữu hạn đều chứa một phần tử lũy đẳng (tức là phần tử bằng bình phương của chính nó).
</details>

<p class="mp-credit">Nguồn: «Пятая олимпиада (3 декабря 2010 года)» và «Решения задач пятой олимпиады», Olympic Đại số sinh viên lần thứ V, 3 декабря 2010 года, trang của Bộ môn Đại số cao cấp: <a href="http://halgebra.math.msu.su/Olympiad/">http://halgebra.math.msu.su/Olympiad/</a>. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
