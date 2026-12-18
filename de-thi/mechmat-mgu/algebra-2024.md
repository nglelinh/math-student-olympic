---
layout: page
title: "Olympic Đại số sinh viên lần thứ XVI, Mechmat MGU, 22/3/2024"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2024/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2024</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài
      <br><span lang="ru">Шестнадцатая студенческая олимпиада по алгебре, мехмат МГУ, 22 марта 2024 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi gồm 8 bài. Kết quả Olympic và lời giải các bài được bộ môn hẹn đăng không muộn hơn ngày 14 tháng 4. Dưới đây là lời giải chính thức của các bài 1, 2, 5, 6, 7 và 8 (tệp “Решение некоторых задач”).

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Một toán tử tuyến tính trên không gian các ma trận $$n \times n$$ biến mỗi ma trận khả nghịch thành một ma trận có cùng định thức. Chứng minh rằng nó cũng biến mỗi ma trận suy biến thành một ma trận suy biến.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Trong báo cáo của mình, một nghiên cứu sinh xét một nhóm con $$G$$ nào đó của nhóm cộng các ma trận phức $$n \times n$$ là $$\mathrm{M}_n(\mathbb{C})$$ và tuyên bố rằng bao tuyến tính (phức) của $$G$$ trùng với $$\mathrm{M}_n(\mathbb{C})$$. Một giáo sư có mặt trong hội trường đã nghe định nghĩa chính xác của $$G$$, nhưng ngay lập tức nhận xét rằng trong $$G$$ nhất thiết có một ma trận khả nghịch. Làm sao ông ấy hiểu được điều đó?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$A$$ và $$B$$ là các ma trận thực cỡ $$2023 \times 2024$$. Biết rằng các hàng của $$A$$ trực giao với các hàng của $$B$$ (đối với tích vô hướng chuẩn trong $$\mathbb{R}^{2024}$$), còn các cột của $$A$$ trực giao với các cột của $$B$$ (đối với tích vô hướng chuẩn trong $$\mathbb{R}^{2023}$$). Có thể khẳng định rằng $$\operatorname{rk}(A + B) = \operatorname{rk} A + \operatorname{rk} B$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Chứng minh rằng nếu $$A^{2024} = E$$, trong đó $$A$$ là một ma trận thực cỡ một trăm nhân một trăm, thì $$\chi_A(1) \geqslant 0,$$ trong đó $$\chi_A(x)$$ là đa thức đặc trưng của ma trận $$A$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Với những nhóm hữu hạn $$G$$ nào thì đại số nhóm phức $$\mathbb{C}[G]$$ được sinh bởi một phần tử?
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Chứng minh rằng trong một nhóm hữu hạn thỏa mãn đồng nhất thức $$x^6 = 1$$, số phần tử cấp 6 so sánh được với không hoặc với hai theo môđun 6.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Ta gọi một vành $$R$$ là *không có tai* nếu số các nghiệm phân biệt trong $$R$$ của mỗi đa thức khác không thuộc $$R[x]$$ không vượt quá bậc của nó. Với những $$n$$ nào thì vành các số dư $$\mathbb{Z}_n$$ là không có tai?
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Có đúng là trong không gian vectơ (trên trường các số hữu tỉ) $$\mathbb{Q}[x]$$ các toán tử $$h \mapsto hf$$ và $$h \mapsto hg$$, trong đó $$f$$ và $$g$$ là các đa thức cố định bậc dương, đồng dạng khi và chỉ khi $$\deg f = \deg g$$?
</div>


## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: A. M. Maksaev.*

**Đáp.** Khẳng định đúng khi và chỉ khi trường có nhiều hơn hai phần tử.

(Thực ra ngầm hiểu rằng bài toán xét trên trường số thực; điều này đã được nói bằng lời tại kỳ Olympic.)

**Lời giải.** Giả sử ma trận $$A$$ suy biến, còn $$\varphi \colon \mathrm{M}_n(F) \to \mathrm{M}_n(F)$$ là một ánh xạ tuyến tính giữ nguyên định thức của các ma trận không suy biến.

$$
\lvert \varphi(A - xE)\rvert = \lvert A - xE \rvert, \quad \text{nếu } \lvert A - xE \rvert \text{ khác không}.
$$

Cả vế trái lẫn vế phải của đẳng thức này đều là các đa thức theo $$x$$ (vế trái là như vậy vì ánh xạ $$\varphi$$ tuyến tính).

Nếu trường $$F$$ vô hạn thì hai đa thức này bằng nhau tại vô hạn điểm. Do đó chúng bằng nhau như hai đa thức, tức là giá trị của chúng cũng bằng nhau tại $$x$$ bằng không, đó chính là điều cần chứng minh.

Với trường hữu hạn, lập luận như vậy không dùng được; tuy nhiên trong trường hợp này chỉ cần chứng minh rằng toán tử $$\varphi$$ không suy biến (tức là song ánh).

Giả sử $$\ker \varphi \ni A \neq 0$$. Ma trận $$A$$ phải suy biến, vì toán tử $$\varphi$$ giữ nguyên định thức của các ma trận không suy biến.

**Bài tập 1.** Hai ma trận vuông $$A$$ và $$B$$ có cùng hạng và cùng định thức khi và chỉ khi $$A = SBT$$ với một số ma trận $$S$$ và $$T$$ sao cho $$\lvert ST \rvert = 1$$.

Bài tập này cho thấy có thể coi ma trận $$A$$ là ma trận đường chéo:

$$
A = \operatorname{diag}(1, \ldots, 1, 0, \ldots, 0), \quad \text{trong đó có } k > 0 \text{ số một và } n - k \text{ số không}
$$

(vì với $$\lvert ST \rvert = 1$$, toán tử $$X \mapsto \varphi(SXT)$$ cũng giữ nguyên định thức của các ma trận không suy biến, và tính song ánh của nó tương đương với tính song ánh của toán tử $$\varphi$$). Bây giờ lấy ma trận

$$
C = \operatorname{diag}\Bigl(D, \underbrace{1, \ldots, 1}_{n - k \text{ số một}}\Bigr), \quad \text{trong đó } D \text{ là ma trận cỡ } k \times k \text{ có đa thức đặc trưng } (-1)^k x^k + \delta.
$$

Ở đây ta dùng việc tồn tại một ma trận có đa thức đặc trưng cho trước bất kỳ (với hệ số cao nhất đúng).

**Bài tập 2.** Hãy viết tường minh một ma trận $$D$$ như vậy.

Bây giờ chọn $$\delta \in F$$ sao cho $$\delta \neq 0 \neq (-1)^k + \delta$$ (điều này làm được nếu $$\lvert F \rvert > 2$$). Khi đó các ma trận $$C$$ và $$C - A$$ không suy biến và có định thức khác nhau: $$\lvert C \rvert = \delta \neq (-1)^k + \delta = \lvert C - A \rvert$$, nhưng $$\varphi(C - A) = \varphi(C) - \varphi(A) = \varphi(C)$$, tức là toán tử $$\varphi$$ không giữ nguyên định thức của mọi ma trận không suy biến. Mâu thuẫn này kết thúc chứng minh trong trường hợp $$\lvert F \rvert > 2$$.

Còn nếu $$F = \mathbb{Z}_2$$ thì khẳng định sai. Đây là một ví dụ về toán tử khác thường như vậy:

$$
\varphi \colon \begin{pmatrix} a & b \\ c & d \end{pmatrix} \mapsto \begin{pmatrix} b + d & b \\ b & d \end{pmatrix}.
$$

(Định thức của ma trận bên phải là $$b^2 + d^2 + bd = b + d + bd$$, chỉ bằng không khi $$b = d = 0$$.)
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: A. M. Maksaev.*

**Lời giải.** Xét $$k = n^2$$ ma trận độc lập tuyến tính $$A_1, \ldots, A_k \in G$$ và đa thức $$f(x_1, \ldots, x_k) = \det\bigl(\sum x_j A_j\bigr) \in \mathbb{C}[x_1, \ldots, x_k]$$. Đa thức này khác không (vì theo giả thiết $$\bigl\{ \sum x_j A_j \mid x_j \in \mathbb{C} \bigr\} = \mathrm{M}_n(\mathbb{C})$$). Còn lại phải thiết lập sự kiện sau:

*một đa thức khác không $$f \in \mathbb{C}[x_1, \ldots, x_k]$$ nhận giá trị khác không tại một số giá trị nguyên của các biến.*

Chứng minh bằng quy nạp theo $$k$$. Giả sử $$f(x_1, \ldots, x_k) = f_0 + f_1 x_k + \ldots + f_m x_k^m$$. Vì $$f \neq 0$$, một trong các đa thức $$f_j \in \mathbb{C}[x_1, \ldots, x_{k-1}]$$ khác không. Khi đó theo giả thiết quy nạp $$f_j(a_1, \ldots, a_{k-1}) \neq 0$$ với một số số nguyên $$a_i$$. Do đó đa thức $$f(a_1, \ldots, a_{k-1}, x_k) \in \mathbb{C}[x_k]$$ khác không, và vì thế nó nhận giá trị khác không tại một điểm nguyên $$a_k$$ nào đó (vì theo định lý Bézout, số nghiệm của một đa thức khác không một biến là hữu hạn). Vậy bộ $$\bigl(a_1, \ldots, a_{k-1}, a_k\bigr) \in \mathbb{Z}^k$$ là bộ cần tìm.
</details>

<details markdown="1">
<summary>Bài 3 và Bài 4</summary>

Bản lời giải chính thức không trình bày lời giải cho hai bài này mà chỉ dẫn nguồn.

Bài 3 được mượn từ bài báo https://doi.org/10.4153/CMB-1972-082-8. Lời giải cũng có ở đó.

Bài 4 được mượn từ https://mathoverflow.net/q/370782/24165. Lời giải cũng có ở đó.

</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: A. E. Guterman, A. A. Klyachko, O. V. Markova và M. A. Khrystik.*

**Lời giải.** Với tất cả các nhóm giao hoán và chỉ với chúng.

Nếu đại số nhóm được sinh bởi một phần tử thì nó giao hoán, và do đó nhóm phải giao hoán. Chiều ngược lại như sau: nếu nhóm $$G$$ hữu hạn và giao hoán thì đại số nhóm của nó, như đã biết, đẳng cấu với tổng trực tiếp của các trường $$\mathbb{C}$$ (đẳng cấu $$\mathbb{C}[G] \to \mathbb{C} \oplus \ldots \oplus \mathbb{C}$$ có dạng $$g \mapsto \bigl(\varphi_1(g), \varphi_2(g), \ldots\bigr)$$, trong đó $$\varphi_k \colon G \to \mathbb{C}^*$$ là các biểu diễn bất khả quy (một chiều) của nhóm $$G$$). Tổng trực tiếp $$\mathbb{C} \oplus \ldots \oplus \mathbb{C}$$ hiển nhiên được sinh (chẳng hạn) bởi phần tử $$(1, 2, 3, \ldots)$$, vì với các số phức bất kỳ $$b_1, \ldots, b_n$$ luôn tìm được đa thức $$f \in \mathbb{C}[x]$$ sao cho $$f(1) = b_1, \ldots, f(n) = b_n$$.

Có thể tìm hiểu kỹ hơn về chủ đề này ở đây:

[GMKh22] A. Guterman, O. Markova, M. Khrystik, On the lengths of group algebras of finite abelian groups in the semi-simple case, Journal of Algebra and Its Applications, 21:07, 2250140 (https://doi.org/10.1142/S0219498822501407).
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Nếu không có phần tử cấp ba thì hiển nhiên cũng không có phần tử cấp sáu, nên trong trường hợp đó không cần chứng minh gì.

Bây giờ xét tác động liên hợp của một nhóm con $$H$$ cấp ba lên tập các nhóm con tuần hoàn cấp sáu. Độ dài mỗi quỹ đạo bằng ba hoặc bằng một. Trong nhóm tuần hoàn cấp sáu có đúng hai phần tử cấp sáu. Vì vậy, số phần tử cấp sáu nằm trong các nhóm con tuần hoàn cấp sáu không được nhóm con $$H$$ chuẩn hóa thì chia hết cho sáu.

Còn lại phải xét xem có bao nhiêu phần tử cấp sáu nằm trong các nhóm con tuần hoàn cấp sáu được nhóm con $$H$$ chuẩn hóa. Thực ra tất cả các phần tử này đều giao hoán với $$H$$, vì nhóm tuần hoàn cấp sáu không có tự đẳng cấu cấp ba.

Như vậy, phép quy nạp hiển nhiên theo cấp của nhóm đưa bài toán về bài toán sau:

*trong một nhóm hữu hạn $$G$$ thỏa mãn đồng nhất thức $$x^6 = 1$$, mọi phần tử cấp ba đều giao hoán với mọi phần tử cấp sáu; cần chứng minh rằng số phần tử cấp sáu so sánh được với không hoặc với hai theo môđun sáu.*

Hiển nhiên có thể coi rằng

- nhóm được sinh bởi các phần tử cấp sáu;
- do đó, mọi phần tử cấp ba đều nằm trong tâm;
- nghĩa là, nhóm con Sylow 3 là nhóm con trung tâm (vì mọi phần tử khác đơn vị của nó đều có cấp ba);
- nhóm con Sylow 2 giao hoán (vì nó thỏa mãn đồng nhất thức $$x^2 = 1$$);
- nhưng nhóm $$G$$ là tích của nhóm con Sylow 2 và nhóm con Sylow 3 (vì giao của hai nhóm con này là tầm thường, còn tích các cấp của chúng bằng $$\lvert G \rvert$$);
- do đó, $$G \simeq \mathbb{Z}_3 \oplus \ldots \oplus \mathbb{Z}_3 \oplus \mathbb{Z}_2 \oplus \ldots \oplus \mathbb{Z}_2$$.

Và khi đó

$$\begin{gathered}\text{số phần tử cấp sáu} \\ = \text{số phần tử cấp ba} \cdot \text{số phần tử cấp hai} \end{gathered}$$

$$
= (3^n - 1) \cdot (2^m - 1) \equiv 2 \cdot (3 \text{ hoặc } 1) \pmod 6.
$$
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Với các số $$n$$ nguyên tố và chỉ với chúng.

Nếu $$n$$ nguyên tố thì $$\mathbb{Z}_n$$ là một trường, nên định lý Bézout đúng. Còn nếu $$n = kl$$ không nguyên tố thì đa thức tuyến tính $$kx$$ có $$k > 1$$ nghiệm.

**Bài tập.** Với những $$n$$ nào thì số nghiệm của mọi đa thức $$f \in \mathbb{Z}_n[x]$$ có hệ số cao nhất bằng 1 không vượt quá bậc của đa thức $$f$$?
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Đúng. Giả sử đa thức $$f$$ có bậc $$n$$. Xét cơ sở sau trong không gian $$\mathbb{Q}[x]$$:

$$
1, x, x^2, \ldots, x^{n-1}, f, xf, x^2 f, \ldots, x^{n-1} f, f^2, xf^2, \ldots
$$

(Rõ ràng đây là một cơ sở.)

Toán tử $$S'$$ dịch chuyển mỗi vectơ trong cơ sở này, biến mỗi vectơ cơ sở thành vectơ tiếp theo, đồng dạng với toán tử $$S$$ nhân với $$x$$, vì toán tử $$S$$ tác động bằng cách dịch chuyển các tọa độ trong cơ sở chuẩn $$1, x, x^2, \ldots$$. Do đó, toán tử $$(S')^n$$ đồng dạng với toán tử $$S^n$$. Còn lại chỉ cần nhận xét rằng $$S'(h) = fh$$ và $$S(h) = x^n h$$ với mọi $$h \in \mathbb{Q}[x]$$.
</details>

*Ghi chú.* Lời giải được dịch từ tệp lời giải chính thức resh2324.pdf (“Решение некоторых задач”, 4 trang). Trong tệp đó, bài 3 được phát biểu với các ma trận cỡ $$5 \times 7$$, còn trên đề thi là cỡ $$2023 \times 2024$$.

<p class="mp-credit">Nguồn: «Шестнадцатая студенческая олимпиада по алгебре, мехмат МГУ», 22 марта 2024 года, đề thi và lời giải, trang của Bộ môn Đại số cao cấp: halgebra.math.msu.ru/Olympiad/. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
