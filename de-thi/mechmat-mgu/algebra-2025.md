---
layout: page
title: "Olympic Đại số sinh viên lần thứ XVII trên Mechmat MGU, 15/4/2025"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2025/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2025</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài, kèm lời giải
      <br><span lang="ru">Семнадцатая студенческая олимпиада по алгебре, Мехмат МГУ, 15 апреля 2025 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Đề thi gồm 8 bài. Bản lời giải in lại đề của từng bài, ghi tên người đề xuất hoặc nguồn của bài, rồi trình bày lời giải.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Ta gọi một không gian con tuyến tính trong không gian các ma trận vuông là *không suy biến* nếu mọi ma trận chứa trong nó, trừ ma trận không, đều không suy biến. Tìm số chiều lớn nhất của một không gian con không suy biến trong không gian

a) các ma trận $$n \times n$$ phức,

b) các ma trận $$4 \times 4$$ thực,

c) các ma trận $$n \times n$$ hữu tỉ.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Ma trận thực không suy biến $$A$$ cỡ ba nhân ba thỏa mãn $$\operatorname{tr}(A^k) = 0$$ với vô hạn số tự nhiên $$k$$. Có thể khẳng định rằng $$A^n$$ là ma trận vô hướng với một số tự nhiên $$n$$ nào đó hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Chứng minh rằng tích $$7 \cdot 77 \cdot 777 \cdot 7777 \cdot \ldots$$ ($$n \geqslant 1$$ thừa số) không bao giờ là bình phương của một số nguyên.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Chứng minh rằng đa thức $$f(x) + i$$ có một nghiệm đơn (tức là có bội một) trong $$\mathbb{C}$$, nếu $$f(x) \in \mathbb{R}[x]$$ và $$f$$ không phải là hằng.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Chứng minh rằng nếu tập hợp tất cả các bình phương của các phần tử của một trường là một trường con thực sự, thì đặc số của trường bằng hai.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Chứng minh rằng một tự đẳng cấu cấp hai của một nhóm Abel khác nhóm đơn vị luôn có một nhóm con cyclic bất biến khác nhóm đơn vị.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Chứng minh rằng trong mỗi nhóm hữu hạn không giải được đều tìm được một nhóm con không đẳng cấu với bất kỳ nhóm con chuẩn tắc nào.
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Chứng minh rằng trên trường hai phần tử, một nhóm Abel hữu hạn có

a) biểu diễn bất khả quy hai chiều khi và chỉ khi cấp của nó chia hết cho 3,

b) biểu diễn bất khả quy bốn chiều khi và chỉ khi cấp của nó chia hết cho 5.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Artyom Maksimovich Maksaev.*

**Lời giải.** a) Giả sử $$U$$ là một không gian không suy biến có số chiều không nhỏ hơn 2. Gọi $$A, B$$ là hai ma trận không tỉ lệ trong $$U$$. Xét $$C = AB^{-1}$$. Khi đó tồn tại $$\lambda \in \mathbb{C}$$ sao cho $$\det(C - \lambda E) = 0$$. Ta được $$\det(A - \lambda B) = \det((C - \lambda E)B) = \det(C - \lambda E)\det B = 0$$. Mâu thuẫn với việc $$A - \lambda B \in U$$.

Một không gian không suy biến một chiều, chẳng hạn, là $$\{\lambda E \mid \lambda \in \mathbb{C}\}$$.

b) Giả sử trong không gian các ma trận $$n \times n$$ trên một trường nào đó có một không gian con số chiều không nhỏ hơn $$n + 1$$. Xét một cơ sở $$\{A_1, \ldots, A_m\}$$ của không gian con này. Vì $$m > n$$, các dòng đầu tiên của các ma trận đó phụ thuộc tuyến tính theo bổ đề cơ bản về sự phụ thuộc tuyến tính. Xét một tổ hợp tuyến tính không tầm thường của các dòng đầu tiên bằng không. Khi đó tổ hợp tuyến tính của các ma trận với các hệ số tương ứng sẽ suy biến, vì dòng đầu tiên của nó bằng không. Mặt khác, ma trận này là một tổ hợp tuyến tính không tầm thường của các phần tử cơ sở, và do đó khác không. Vậy không gian con đó không phải là không suy biến.

Như vậy, một không gian con không suy biến trong các ma trận thực $$4 \times 4$$ không thể có số chiều lớn hơn 4. Một ví dụ về không gian không suy biến số chiều 4 là không gian sau:

$$
\left\{ \begin{pmatrix} a & -b & -c & -d \\ b & a & -d & c \\ c & d & a & -b \\ d & -c & b & a \end{pmatrix} \right\}.
$$

Dễ thấy rằng mọi dòng của ma trận này đôi một trực giao và có độ dài $$\sqrt{a^2 + b^2 + c^2 + d^2}$$. Do đó, nếu ma trận khác không thì nó không suy biến.

c) Theo điều đã chứng minh ở ý b), số chiều của một không gian con không suy biến không thể lớn hơn $$n$$.

Xét trường $$K$$ là một mở rộng bậc $$n$$ của $$\mathbb{Q}$$. Chẳng hạn, trường $$\mathbb{Q}[x]/(x^n + 2)$$ là như vậy. (Đa thức $$x^n + 2$$ bất khả quy trên $$\mathbb{Q}$$ theo tiêu chuẩn Eisenstein.) Chọn trong $$K$$ một cơ sở trên $$\mathbb{Q}$$. Trong ví dụ đang xét, một cơ sở chẳng hạn là $$1, x, \ldots, x^{n-1}$$. Cho $$h \in K$$ là một phần tử khác không. Xét ánh xạ $$\varphi_h : K \to K$$, $$\varphi_h(g) = hg$$. Rõ ràng $$\varphi_h$$ là một toán tử tuyến tính trên $$\mathbb{Q}$$. Đồng thời $$\varphi_{h^{-1}} = \varphi_h^{-1}$$. Dễ thấy rằng $$\Psi : K \to \mathrm{GL}(\mathbb{Q}^n)$$, $$h \mapsto \varphi_h$$ là một đồng cấu. Ảnh của nó gồm các toán tử tuyến tính không suy biến. Nếu $$h \in \ker \Psi$$ thì $$hg = g$$ với mọi $$g \in K$$, nghĩa là $$h = 1$$. Như vậy $$\Psi$$ là một phép nhúng. Do đó số chiều của ảnh của $$\Psi$$ trên $$\mathbb{Q}$$ bằng số chiều của $$K$$, tức là $$n$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Anton Aleksandrovich Klyachko.*

**Lời giải.** Có, có thể. Gọi $$a, b, c \in \mathbb{C}$$ là các giá trị riêng của ma trận $$A$$. Khi đó $$u_k = \operatorname{tr}(A^k) = a^k + b^k + c^k$$ là một dãy truy hồi tuyến tính, tức là số hạng thứ $$k$$ (với $$k$$ đủ lớn) được biểu diễn tuyến tính qua $$d$$ số hạng trước đó: $$u_k = a_1 u_{k-1} + \cdots + a_d u_{k-d}$$, trong đó $$d$$ và $$a_i$$ không phụ thuộc $$k$$ (trong trường hợp này $$d = 3$$, còn $$a_i$$ được xác định bởi đẳng thức $$x^3 - a_1 x^2 - a_2 x - a_3 = (x - a)(x - b)(x - c)$$).

<div class="textbook-theorem" markdown="1">
**Định lý (Định lý Skolem–Mahler–Lech).** Nếu $$u_1, u_2, \ldots$$ là một dãy truy hồi tuyến tính các số phức, thì tập hợp các số không của nó $$\{k \in \mathbb{N} \mid u_k = 0\}$$ là hợp của một tập hữu hạn và hữu hạn cấp số cộng.
</div>

Vì trong trường hợp này tập hợp các số không là vô hạn, ta có một cấp số cộng các số không: $$a^{l + kj} + b^{l + kj} + c^{l + kj} = 0$$ với mọi $$k$$ (và với một số $$l$$ và $$j$$ cố định). Vì ma trận thực, ta có thể coi $$c \in \mathbb{R}$$ và $$b = \bar a$$ (rõ ràng cả ba giá trị riêng không thể đều thực). Hơn nữa, thay ma trận $$A$$ bằng $$\frac{1}{c}A$$, ta đưa về trường hợp $$c = 1$$ và được $$a^{l+kj} + \bar a^{l+kj} + 1 = 0$$. Nếu $$a$$ không phải là căn của đơn vị, thì đẳng thức này không thể đúng với mọi $$k$$ (bài tập). Do đó $$a^n = 1$$ và $$A^n = E$$.

**Nhận xét.** Chúng tôi thừa nhận rằng lời giải này (và tương ứng, bài toán này) có phần vượt ra ngoài phạm vi sơ cấp được giả định ở kỳ Olympic. Thực tế, chúng tôi đã tính bài này là đã giải cho những thí sinh hiểu rằng câu hỏi được đưa về câu hỏi sau:

"Có tồn tại các số thực $$\varphi$$ và $$\varepsilon \notin \{\pm 1, 0\}$$ sao cho $$2\cos k\varphi = -\varepsilon^k$$ với vô hạn số nguyên $$k$$ hay không?"

Lời giải trình bày ở trên thực chất thuộc về Jean Abou Samra.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Xét số dư khi chia cho 4. Với mọi thừa số trừ thừa số đầu tiên, số dư đó bằng 1, còn với thừa số đầu tiên bằng 3. Do đó số dư khi chia tích cho 4 bằng 3. Nhưng một số chính phương không thể có số dư 3 khi chia cho 4.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Nhận xét rằng nếu $$g(x) = f(x) + i$$ có nghiệm $$z$$ thì $$\bar z$$ không phải là nghiệm của $$g$$. Thật vậy, $$g(\bar z) = f(\bar z) + i = \overline{f(z)} + i = \overline{-i} + i = 2i$$. Các nghiệm bội của $$g$$ là các nghiệm chung của $$g$$ và $$g' = f'$$. Đồng thời mỗi nghiệm của $$g'$$ có một nghiệm liên hợp cùng bội. Do đó $$\deg \gcd(g, g') \leqslant \frac{\deg g'}{2} < \frac{\deg g}{2}$$. Mặt khác, giả sử mọi nghiệm của $$g$$ đều là nghiệm bội. Khi đó bội của chúng trong $$\gcd(g, g')$$ nhỏ hơn 1. Do đó một nghiệm bội $$m$$ trong $$g$$ đóng góp vào bậc của $$\gcd(g, g')$$ một lượng $$m - 1 \geqslant \frac{m}{2}$$. Từ đó $$\deg \gcd(g, g') \geqslant \frac{\deg g}{2}$$. Mâu thuẫn.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Anton Aleksandrovich Klyachko.*

**Lời giải.** Giả sử trong trường $$F$$ có đặc số khác 2, các bình phương lập thành một trường con $$K \subsetneq F$$. Khi đó tồn tại $$x \in F \setminus K$$. Ta có $$1 = 1^2 \in K$$, và do đó $$2 = 1 + 1 \in K$$. Vì đặc số của $$F$$ khác 2, ta được $$2 \neq 0$$. Đồng thời $$(x + 1)^2 - x^2 - 1^2 = 2x \in K$$. Vì $$2x \in K$$ và $$2 \in K$$ là phần tử khác không, thương của chúng $$\frac{2x}{2} = x \in K$$. Mâu thuẫn.
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: Anton Aleksandrovich Klyachko.*

**Lời giải.** Xét một phần tử khác không $$a$$ (nhóm viết theo lối cộng). Gọi $$\varphi$$ là tự đẳng cấu trong đề bài. Khi đó nếu $$\varphi(a) = a$$ thì $$\varphi(\langle a \rangle) = \langle a \rangle$$. Nếu không, $$\varphi(a) = b \neq a$$. Khi đó $$\varphi(b - a) = \varphi(b) - \varphi(a) = \varphi^2(a) - b = a - b$$. Do đó $$\varphi(\langle a - b \rangle) = \langle a - b \rangle$$.
</details>

<details markdown="1">
<summary>Bài 7</summary>

**Lời giải.** Gọi $$G$$ là nhóm đã cho và $$\lvert G\rvert  = p_1^{\alpha_1} \ldots p_k^{\alpha_k}$$ là phân tích thành các thừa số nguyên tố. Gọi $$H_1, \ldots, H_k$$ là các nhóm con Sylow. Nếu với mỗi $$i$$ nhóm con $$H_i$$ là chuẩn tắc, thì $$G = H_1 \times \ldots \times H_k$$ (bài tập chuẩn). Nhưng vì mỗi $$H_i$$ giải được, nên $$G$$ cũng giải được. Do đó tồn tại $$H_j$$ không phải là nhóm con chuẩn tắc. Nhưng mọi nhóm con $$H$$ đẳng cấu với $$H_j$$ đều có $$p_j^{\alpha_j}$$ phần tử, do đó nó cũng là nhóm con Sylow và liên hợp với $$H_j$$. Tức là $$H$$ không chuẩn tắc.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: Anton Aleksandrovich Klyachko.*

**Lời giải.** a) Nhóm $$\mathrm{GL}_2(\mathbb{F}_2)$$ có 6 phần tử và không giao hoán, vì

$$
\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix} \neq \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}.
$$

Do đó $$\mathrm{GL}_2(\mathbb{F}_2) \cong S_3$$. Nếu cấp của nhóm $$G$$ không chia hết cho 3, thì với mọi đồng cấu $$\rho : G \to \mathrm{GL}_2(\mathbb{F}_2)$$, ảnh không chứa phần tử cấp 3. Do đó hoặc $$\operatorname{Im}\rho = \left\{\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}\right\}$$, hoặc $$\operatorname{Im}\rho \cong \mathbb{Z}_2$$. Trong cả hai trường hợp biểu diễn $$\rho$$ không thể bất khả quy.

Còn nếu $$\lvert G\rvert $$ chia hết cho 3, vì $$G$$ là nhóm Abel, tồn tại một đồng cấu từ $$G$$ lên $$\mathbb{Z}_3$$. Chỉ còn phải chứng minh rằng tồn tại biểu diễn bất khả quy hai chiều của nhóm $$\mathbb{Z}_3$$ trên $$\mathbb{F}_2$$. Xét biểu diễn $$\rho$$ sau:

$$
\rho(0) = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \quad \rho(1) = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}, \quad \rho(2) = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}.
$$

Dễ thấy nó bất khả quy. (Lưu ý rằng biểu diễn này nhận được từ phân tích biểu diễn đơn thức ba chiều của $$\mathbb{Z}_3$$ thành các biểu diễn bất khả quy.)

b) Nếu $$\lvert G\rvert $$ chia hết cho 5, vì $$G$$ là nhóm Abel, tồn tại một đồng cấu từ $$G$$ lên $$\mathbb{Z}_5$$. Ta đưa ra một biểu diễn bất khả quy bốn chiều của nhóm $$\mathbb{Z}_5$$ trên $$\mathbb{F}_2$$ [bản gốc viết $$\mathbb{Z}_3$$]. Xét biểu diễn $$\rho$$ sau:

$$
\rho(0) = \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}, \quad
\rho(1) = \begin{pmatrix} 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 1 \end{pmatrix}, \quad
\rho(2) = \begin{pmatrix} 0 & 0 & 1 & 1 \\ 0 & 0 & 1 & 0 \\ 1 & 0 & 1 & 0 \\ 0 & 1 & 1 & 0 \end{pmatrix},
$$

$$
\rho(3) = \begin{pmatrix} 0 & 1 & 1 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 1 & 0 & 0 \\ 1 & 1 & 0 & 0 \end{pmatrix}, \quad
\rho(4) = \begin{pmatrix} 1 & 1 & 0 & 0 \\ 1 & 0 & 1 & 0 \\ 1 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \end{pmatrix}.
$$

Ta chứng minh biểu diễn này bất khả quy. Vì $$\operatorname{char} \mathbb{F}_2 = 2$$ không chia hết 5, định lý Maschke áp dụng được. Do đó nếu biểu diễn khả quy thì tồn tại một không gian con bất biến 1 chiều hoặc 2 chiều. Dễ thấy không có vectơ khác không nào bất động, và do đó không có không gian con bất biến 1 chiều. Còn nếu có một không gian con bất biến 2 chiều nhưng không có không gian con bất biến 1 chiều, thì ta được một biểu diễn bất khả quy 2 chiều của nhóm $$\mathbb{Z}_5$$ trên trường $$\mathbb{F}_2$$. Nhưng, như đã xác lập ở ý a), $$\mathrm{GL}_2(\mathbb{F}_2) \cong S_3$$. Do đó mọi đồng cấu $$\mathbb{Z}_5 \to \mathrm{GL}_2(\mathbb{F}_2)$$ đều tầm thường.

Bây giờ ta chứng minh rằng điều kiện $$\lvert G\rvert $$ chia hết cho 5 là cần thiết để tồn tại biểu diễn bất khả quy $$\rho : G \to \mathrm{GL}_4(\mathbb{F}_2)$$. Ta có

$$
\vert\mathrm{GL}_4(\mathbb{F}_2)\vert = (2^4 - 1)(2^4 - 2)(2^4 - 4)(2^4 - 8) = 15 \cdot 14 \cdot 12 \cdot 8 = 2^6 \cdot 3^2 \cdot 5 \cdot 7.
$$

Vì $$G$$ giao hoán, ảnh của nó qua $$\rho$$ cũng giao hoán. Do đó, nếu toán tử $$\varphi$$ nằm trong ảnh của $$\rho$$, thì tập hợp các vectơ bất động đối với $$\varphi$$ là một không gian con bất biến (đối với toàn bộ ảnh của $$\rho$$). Chú ý rằng

$$
\vert\mathrm{GL}_3(\mathbb{F}_2)\vert = (2^3 - 1)(2^3 - 2)(2^3 - 4) = 2^3 \cdot 3 \cdot 7.
$$

Do đó $$\mathrm{GL}_3(\mathbb{F}_2)$$ có phần tử cấp 7. Vì nhóm cyclic cấp 7 trong $$\mathrm{GL}_4(\mathbb{F}_2)$$ là nhóm con Sylow, mọi phần tử cấp 7 của $$\mathrm{GL}_4(\mathbb{F}_2)$$ đều liên hợp với một phần tử của $$\mathrm{GL}_3(\mathbb{F}_2)$$, tức là có một vectơ bất động. Theo điều đã nói ở trên, điều này mâu thuẫn với tính bất khả quy của $$\rho$$. Do đó trong ảnh của $$\rho$$ không có phần tử cấp 7.

Nếu trong ảnh của $$\rho$$ có phần tử cấp $$2^k$$ thì ở đó có phần tử cấp 2. Gọi phần tử đó là $$\psi$$. Xét một vectơ khác không bất kỳ $$u$$. Đặt $$v = \psi(u)$$. Nếu $$v = u$$ thì ta đã tìm được một vectơ khác không bất động đối với $$\psi$$, mâu thuẫn với tính bất khả quy của $$\rho$$. Còn nếu $$v \neq u$$ thì $$u + v$$ là vectơ bất động đối với $$\psi$$. Như vậy, trong ảnh của $$\rho$$ không có phần tử cấp $$2^k$$.

Nếu ảnh của $$\rho$$ chứa phần tử cấp 5 thì cấp của ảnh của $$\rho$$ chia hết cho 5, và do đó cấp của $$G$$ cũng chia hết cho 5. Giả sử không phải như vậy. Khi đó trong ảnh của $$\rho$$ chỉ có các phần tử cấp $$3^k$$. Nhưng khi đó $$\rho(G)$$ nằm trong một 3-nhóm con Sylow của nhóm $$\mathrm{GL}_4(\mathbb{F}_2)$$. Tuy nhiên, có thể chỉ ra một 3-nhóm con Sylow của nhóm $$\mathrm{GL}_4(\mathbb{F}_2)$$: nó gồm các ma trận có dạng $$\begin{pmatrix} A & 0 \\ 0 & B \end{pmatrix}$$, trong đó $$A$$ và $$B$$ (độc lập với nhau) chạy qua tập hợp

$$
\begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}, \quad \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}, \quad \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}.
$$

Tập hợp ma trận này cho một biểu diễn khả quy. Vì mọi 3-nhóm con Sylow đều liên hợp, biểu diễn $$\rho$$ khả quy, mâu thuẫn.
</details>

<p class="mp-credit">Nguồn: «Семнадцатая студенческая олимпиада по алгебре, Мехмат МГУ», 15 апреля 2025 года, đề thi và lời giải, trang của Bộ môn Đại số cao cấp: halgebra.math.msu.ru/Olympiad/. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
