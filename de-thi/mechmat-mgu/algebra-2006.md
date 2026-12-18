---
layout: page
title: "Olympic Đại số sinh viên lần thứ I, Mechmat MGU, 8/12/2006"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2006/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2006</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài
      <br><span lang="ru">Первая студенческая олимпиада по алгебре, мехмат МГУ, 8 декабря 2006 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi gồm 8 bài. Tệp lời giải của bộ môn (“Решения задач первой олимпиады”, 5 trang) có cả đề bài lẫn lời giải của cả 8 bài, kèm một số bài tập và nhận xét.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Trong nhóm $$S_n$$, các phần tử cấp chẵn hay các phần tử cấp lẻ nhiều hơn?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Sinh viên D. được giao về nhà giải tất cả các hệ gồm năm phương trình tuyến tính năm ẩn trên trường có năm phần tử (tổng cộng $$5^{30}$$ hệ). Có bao nhiêu hệ trong số đó là hệ tương thích? Có bao nhiêu hệ xác định?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$F$$ là một trường, $$\mathrm{M}_n(F)$$ là không gian các ma trận cỡ $$n \times n$$ trên $$F$$, và $$T \colon \mathrm{M}_n(F) \to \mathrm{M}_n(F)$$ là một ánh xạ tuyến tính sao cho $$\det(A) = \det(T(A))$$ với mọi $$A \in \mathrm{M}_n(F)$$. Chứng minh rằng ánh xạ $$T$$ khả nghịch.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Sinh viên D. gọi một ma trận vuông thực $$A$$ là *khả nghịch trên thực tế* nếu tồn tại một ma trận $$B$$ sao cho các phần tử của ma trận $$C = AB$$ khác các phần tử tương ứng của ma trận đơn vị không quá $$10^{-10}$$:

$$
\lvert c_{ij} - \delta_{ij} \rvert \leqslant \frac{1}{10000000000} \quad \text{với mọi } i, j.
$$

Có tồn tại những ma trận khả nghịch trên thực tế nhưng không khả nghịch không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$f(x_1, \ldots, x_n)$$ là một đa thức thuần nhất bậc $$k$$ với hệ số phức. Chứng minh rằng với một số tự nhiên $$m$$ nào đó, tồn tại các đa thức tuyến tính $$L_j = \sum_{i=1}^{n} a_{ij} x_i$$, $$j = 1, \ldots, m$$, $$a_{ij} \in \mathbb{C}$$, sao cho

$$
f(x_1, \ldots, x_n) = L_1^k + \cdots + L_m^k.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Sinh viên D. gọi một trường là *đóng đại số trên thực tế* nếu trong trường đó mọi đa thức bậc dương không vượt quá 10000000000 đều có nghiệm. Một trường đóng đại số trên thực tế có thể

a) là trường hữu hạn không?

b) không đóng đại số không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Giả sử một nhóm hữu hạn $$G$$ tác động bắc cầu trên một tập hữu hạn $$X$$ có nhiều hơn một phần tử. Có thể xảy ra việc mỗi phần tử của nhóm $$G$$ đều có điểm bất động trong $$X$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Với những số tự nhiên $$n$$ nào thì tồn tại một nhóm gồm $$n$$ phần tử có đúng bốn nhóm con Sylow (khác đơn vị)?
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: A. E. Guterman.*

**Lời giải.** Với $$n = 2, 3$$ dễ kiểm tra rằng số hoán vị cấp chẵn và số hoán vị cấp lẻ bằng nhau. Giả sử $$n \geqslant 4$$. Nhận xét rằng mọi hoán vị lẻ đều có cấp chẵn: thật vậy, một hoán vị lẻ với số mũ lẻ là hoán vị lẻ, nên không thể bằng hoán vị đồng nhất, vốn là hoán vị chẵn. Ngoài ra, tồn tại những hoán vị chẵn có cấp chẵn, chẳng hạn $$(12)(34)$$. Vì số hoán vị chẵn và số hoán vị lẻ bằng nhau, từ đó suy ra rằng với $$n \geqslant 4$$ số hoán vị cấp chẵn nhiều hơn.

**Bài tập.** Trong $$S_n$$, hoán vị nào nhiều hơn: những hoán vị là bình phương hay những hoán vị không phải là bình phương?
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Đặt

- $$b_k$$ là số bộ có thứ tự gồm $$k$$ vectơ độc lập tuyến tính trong $$\mathbb{Z}_5^5$$;
- $$b'_k$$ là số bộ có thứ tự gồm $$k$$ vectơ độc lập tuyến tính trong $$\mathbb{Z}_5^k$$;
- $$p_k$$ là số không gian con số chiều $$k$$ trong $$\mathbb{Z}_5^5$$;
- $$R_V$$ là số ma trận trong $$\mathrm{M}_5(\mathbb{Z}_5)$$ mà bao tuyến tính của các cột sinh ra không gian con $$V$$ trong $$\mathbb{Z}_5^5$$;
- $$r_k$$ là số ma trận hạng $$k$$ trong $$\mathrm{M}_5(\mathbb{Z}_5)$$;
- $$s_k$$ là số hệ tương thích, hạng $$k$$, gồm năm phương trình tuyến tính năm ẩn trên $$\mathbb{Z}_5$$.

Khi đó

$$
b_k = \prod_{i=0}^{k-1} (5^5 - 5^i).
$$

(Ở đây và về sau, tích của một tập rỗng các thừa số được coi là bằng một.)

Thật vậy, vectơ thứ nhất của một bộ độc lập tuyến tính có thể là vectơ khác không bất kỳ ($$5^5 - 1$$ khả năng); vectơ thứ hai (khi vectơ thứ nhất khác không đã cố định) có thể là vectơ bất kỳ không cùng phương với vectơ thứ nhất ($$5^5 - 5$$ khả năng); v.v.

Tương tự,

$$
b'_k = \prod_{i=0}^{k-1} (5^k - 5^i).
$$

Một không gian con số chiều $$k$$ trong $$\mathbb{Z}_5^5$$ được xác định duy nhất bởi một cơ sở của nó, và mỗi không gian như vậy có $$b'_k$$ cơ sở khác nhau. Vì vậy $$p_k = \frac{b_k}{b'_k}$$. (Hãy chú ý tính đối ngẫu: $$p_k = p_{5-k}$$. Bạn có thể chứng minh điều này từ những “lập luận chung” không?)

Rõ ràng đại lượng $$R_V$$ chỉ phụ thuộc vào số chiều của không gian $$V$$. Vì vậy, chọn $$V$$ là bao tuyến tính của $$k$$ vectơ đầu tiên của cơ sở chuẩn trong $$\mathbb{Z}_5^5$$, ta thấy $$R_V$$ là số ma trận mà $$k = \dim V$$ hàng đầu tiên độc lập tuyến tính, còn các hàng còn lại bằng không. Tức là $$R_V = b_{\dim V}$$.

Do đó $$r_k = p_k b_k$$.

Ngoài ra, một hệ mà ma trận hệ số có hạng $$k$$ là tương thích khi và chỉ khi cột các số hạng tự do nằm trong bao tuyến tính của các cột của ma trận hệ số, tức là ta có $$5^k$$ khả năng để chọn các số hạng tự do. Do đó $$s_k = 5^k r_k$$.

Cộng tất cả lại và thay vào, ta được **đáp số**:

$$
\text{số hệ tương thích} = \sum_{k=0}^{5} s_k = \sum_{k=0}^{5} \prod_{i=0}^{k-1} \frac{(5^5 - 5^i)^2}{(5^k - 5^i)},
$$

$$
\text{số hệ xác định} = s_5 = 5^5 \lvert \mathbf{GL}_5(\mathbb{Z}_5) \rvert = 5^5 \prod_{i=0}^{4} (5^5 - 5^i).
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: A. E. Guterman.* Xem thêm bài báo M. Marcus, B. Moyls, “Linear transformations on algebras of matrices”, Can. J. Math, vol. 11 (1959), 61–66.

**Lời giải.** Giả sử tồn tại một ma trận $$A \neq 0$$ sao cho $$T(A) = 0$$. Vì $$\det(A) = \det(T(A)) = \det(0) = 0$$, ta có: $$A$$ là ma trận suy biến. Gọi $$r = \operatorname{rk}(A)$$ là hạng của ma trận $$A$$. Khi đó tồn tại một ma trận $$B$$ sao cho $$A + B$$ là ma trận không suy biến và $$\operatorname{rk}(B) = n - r < n$$. Do đó $$\det(T(B)) = \det(B) = 0$$. Từ đây ta có

$$
0 = \det(T(B)) = \det(T(B) + T(A)) = \det(T(B + A)) = \det(B + A) \neq 0
$$

— mâu thuẫn. Như vậy, toán tử tuyến tính $$T$$ trên một không gian hữu hạn chiều là đơn ánh, và do đó khả nghịch.

**Bài tập 1.** Hãy thử chứng minh định lý Frobenius sau: với mọi ánh xạ tuyến tính $$T$$ từ không gian các ma trận vuông phức vào chính nó mà giữ nguyên định thức, tồn tại các ma trận $$A$$ và $$B$$ sao cho hoặc $$T(X) = AXB$$ với mọi ma trận $$X$$, hoặc $$T(X) = AX^{\top} B$$ với mọi ma trận $$X$$.

**Bài tập 2.** Chứng minh rằng nếu một ánh xạ tuyến tính giữ nguyên định thức thì nó giữ nguyên hạng.

**Bài tập 3.** Chứng minh rằng nếu một toán tử tuyến tính khả nghịch trên không gian các ma trận trên một trường đóng đại số biến một tập đại số $$S$$ thành chính nó (tức là một tập được xác định dưới dạng tập nghiệm của một hệ phương trình đa thức nào đó), thì toán tử đó là song ánh trên tập $$S$$.

**Bài tập 4.** Hãy đưa ra ví dụ về một toán tử tuyến tính không khả nghịch trên không gian các ma trận thực mà biến các ma trận khả nghịch thành các ma trận khả nghịch.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Có, tồn tại. Ma trận

$$
A = E - 10^{-10} \begin{pmatrix} 1 & 1 & \ldots & 1 \\ 1 & 1 & \ldots & 1 \\ \ldots & \ldots & \ldots & \ldots \\ 1 & 1 & \ldots & 1 \end{pmatrix}
$$

cỡ $$10^{10} \times 10^{10}$$ là khả nghịch trên thực tế (có thể lấy ma trận đơn vị làm ma trận “nghịch đảo trên thực tế” $$B$$), nhưng không khả nghịch, vì nó suy biến: tổng các hàng bằng không.

**Bài tập.** Chứng minh rằng mọi ma trận khả nghịch trên thực tế có cỡ nhỏ hơn $$10^{10}$$ đều khả nghịch.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: I. V. Arzhantsev.*

**Lời giải.** Xét trường hợp $$n = 2$$. Tính các hệ số bằng nhị thức Newton và dùng định thức Vandermonde, dễ chứng minh rằng các đa thức $$x_1^k, (x_1 + x_2)^k, \ldots, (x_1 + kx_2)^k$$ độc lập tuyến tính và do đó lập thành một cơ sở của không gian các đa thức thuần nhất bậc $$k$$ theo các biến $$x_1$$ và $$x_2$$. Điều này có nghĩa là với một đa thức thuần nhất $$f(x_1, x_2)$$ bậc $$k$$ bất kỳ, tồn tại các số phức $$\alpha_0, \ldots, \alpha_k$$ sao cho

$$
f(x_1, x_2) = \alpha_0 x_1^k + \cdots + \alpha_k (x_1 + kx_2)^k = (\beta_0 x_1)^k + \cdots + \bigl(\beta_k (x_1 + kx_2)\bigr)^k,
$$

trong đó $$\beta_i^k = \alpha_i$$.

Với $$n > 2$$ ta quy nạp theo $$n$$. Chỉ cần chứng minh rằng mọi đơn thức $$x_1^{i_1} x_2^{i_2} \ldots x_n^{i_n}$$ bậc $$k$$ đều biểu diễn được dưới dạng cần tìm. Có thể coi $$i_1 \geqslant 1$$. Theo giả thiết quy nạp, đơn thức $$x_2^{i_2} \ldots x_n^{i_n}$$ biểu diễn được dưới dạng $$S_1^{k - i_1} + \cdots + S_m^{k - i_1}$$, trong đó $$S_j$$ là các đa thức tuyến tính theo $$x_2, \ldots, x_n$$. Còn lại nhận xét rằng, lại theo giả thiết quy nạp, đa thức $$x_1^{i_1} S_j^{k - i_1}$$ biểu diễn được dưới dạng tổng các lũy thừa bậc $$k$$ của các đa thức tuyến tính theo $$x_1$$ và $$S_j$$.

**Bài tập.** Hãy tìm một cận trên cho số số hạng $$m$$.

**Nhận xét.** Bài toán này có thể xem là một phiên bản đại số của bài toán Waring trong lý thuyết số. Bài toán đó khẳng định rằng mỗi số tự nhiên có thể biểu diễn dưới dạng tổng của $$k$$ số hạng, mỗi số hạng là lũy thừa bậc $$n$$ của một số nguyên không âm, trong đó số $$k$$ chỉ phụ thuộc vào $$n$$. Một trường hợp riêng của khẳng định này là định lý Lagrange về việc biểu diễn các số dưới dạng tổng của bốn bình phương. (Xem, chẳng hạn, cuốn sách của A. Ya. Khinchin “Ba viên ngọc của lý thuyết số”, bản in lần 2, Moskva – Leningrad, 1948.)
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Một trường $$F$$ đóng đại số trên thực tế không thể là trường hữu hạn. Thật vậy, xét đa thức $$f(x) = x^2 - x$$. Đa thức này biến hai phần tử thành một: $$f(0) = f(1)$$. Do đó, trong trường hợp trường hữu hạn, có một phần tử $$c \in F$$ nào đó không phải là ảnh của phần tử nào: $$c \notin f(F)$$. Tức là đa thức bậc hai $$f(x) - c$$ không có nghiệm và trường không đóng đại số trên thực tế. Thực ra, hầu như mọi giáo trình đại số đều chứng minh rằng trên mỗi trường hữu hạn có đa thức bất khả quy bậc dương bất kỳ.

Bây giờ ta xây dựng một trường đóng đại số trên thực tế nhưng không đóng đại số. Lấy một số nguyên tố $$p > 10000000000$$ (hãy đưa ra ví dụ về một số như vậy! — đây là một câu nói đùa). Xét trường con cực đại (theo quan hệ bao hàm) $$P$$ của trường số phức, chứa số $$\pi$$ và tất cả các căn bậc $$p$$ của đơn vị, nhưng không chứa $$\sqrt[p]{\pi}$$. Ở đây ký hiệu $$\pi$$ chỉ một số siêu việt bất kỳ (chẳng hạn tỉ số giữa chu vi đường tròn và đường kính của nó). Sự tồn tại của một trường con cực đại như vậy có vẻ hiển nhiên, nhưng để chứng minh chặt chẽ cần đến tiên đề chọn (chính xác hơn, điều này suy ra ngay từ bổ đề Zorn).

Đa thức $$f(x) = x^p - \pi$$ bất khả quy trên trường $$P$$. Thật vậy, trên trường số phức đa thức $$f$$ phân tích thành:

$$
f(x) = \bigl(x - \sqrt[p]{\pi}\bigr)\bigl(x - \varepsilon \sqrt[p]{\pi}\bigr)\bigl(x - \varepsilon^2 \sqrt[p]{\pi}\bigr) \ldots \bigl(x - \varepsilon^{p-1} \sqrt[p]{\pi}\bigr),
$$

trong đó $$\varepsilon$$ là một căn nguyên thủy bậc $$p$$ của đơn vị.

Do đó, nếu đa thức $$f$$ khả quy trên trường $$P$$:

$$
x^p - \pi = (x^k + a_1 x^{k-1} + \ldots)(x^{p-k} + \ldots), \qquad \text{với } 0 < k < p,
$$

thì (theo định lý Viète) tổng của một số, nhưng không phải tất cả, các nghiệm của đa thức $$f$$ nằm trong $$P$$:

$$
\sqrt[p]{\pi} \sum_{j=1}^{k} \varepsilon^{s_j} = -a_1 \in P.
$$

Tức là

$$
\text{hoặc } \sqrt[p]{\pi} \in P, \qquad \text{hoặc } \sum_{j=1}^{k} \varepsilon^{s_j} = 0.
$$

Điều thứ nhất không thể đúng theo định nghĩa của trường $$P$$, còn điều thứ hai đơn giản là sai: tổng của một số, nhưng không phải tất cả, các căn bậc $$p$$ của đơn vị với $$p$$ nguyên tố không thể bằng không. (Hãy chứng minh!) Mâu thuẫn thu được cho thấy đa thức $$f$$ bất khả quy trên $$P$$. Nói cách khác, các số

$$
1, \sqrt[p]{\pi}, \sqrt[p]{\pi^2}, \ldots, \sqrt[p]{\pi^{p-1}}
$$

độc lập tuyến tính trên $$P$$.

Ta chứng minh rằng trường $$P$$ đóng đại số trên thực tế. Xét trường $$P'$$ nhận được từ $$P$$ bằng cách ghép thêm nghiệm của một đa thức bất khả quy bậc nhỏ nào đó (không vượt quá 10000000000). Số chiều của trường $$P'$$, xem như không gian vectơ trên $$P$$, không vượt quá 10000000000. Do đó $$\sqrt[p]{\pi} \notin P'$$ (vì các số $$1, \sqrt[p]{\pi}, \sqrt[p]{\pi^2}, \ldots, \sqrt[p]{\pi^{p-1}}$$ độc lập tuyến tính). Vậy $$P' = P$$ theo tính chất cực đại của trường $$P$$. Ta thấy trường $$P$$ đóng đại số trên thực tế, nhưng không đóng đại số.

**Bài tập.** Có tồn tại một trường đóng đại số trên thực tế nhưng không đóng đại số, có đặc số dương không?
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: Yu. G. Prokhorov.* Xem Rose, J. S. (1978), A course on group theory, Cambridge UK: Cambridge University Press.

**Lời giải.** Giả sử có thể. Cấp của một quỹ đạo bằng chỉ số của nhóm ổn định, nên $$\lvert G \rvert = \lvert X \rvert \cdot \lvert \operatorname{St}(x_0) \rvert$$, trong đó $$x_0 \in X$$ là một điểm bất kỳ.

Mặt khác, theo giả thiết $$G = \bigcup_{x \in X} \operatorname{St}(x)$$ và do đó

$$
\lvert G \rvert < \sum_{x \in X} \lvert \operatorname{St}(x) \rvert = \lvert X \rvert \cdot \lvert \operatorname{St}(x_0) \rvert
$$

(bất đẳng thức là ngặt, vì phần tử đơn vị nằm trong mọi nhóm ổn định). Ta được mâu thuẫn.

**Nhận xét.** Lời giải của bài toán cũng suy ra từ công thức Burnside. (Xem, chẳng hạn, cuốn sách của E. B. Vinberg “Giáo trình đại số”, Moskva: MTsNMO, 2011.)

**Bài tập.** Chứng minh rằng không một nhóm hữu hạn nào có thể phân tích thành hợp của các nhóm con thực sự liên hợp với nhau.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: E. I. Bunina.*

**Lời giải.** Giả sử $$n = p_1^{k_1} p_2^{k_2} \ldots p_l^{k_l}$$ là phân tích của số $$n$$ thành thừa số nguyên tố. Khi đó $$l \leqslant 4$$, vì mỗi ước nguyên tố ứng với ít nhất một nhóm con Sylow.

Nếu $$l = 1$$ thì ta có một $$p$$-nhóm, nó chỉ có một nhóm con Sylow.

Giả sử $$l = 2$$. Khi đó $$n = p_1^{k_1} p_2^{k_2}$$, có ba nhóm con Sylow $$p_1$$ và một nhóm con Sylow $$p_2$$. Vậy 3 đồng dư với một theo môđun $$p_1$$, suy ra $$p_1 = 2$$. Tiếp theo, 3 chia hết $$p_2^{k_2}$$, suy ra $$p_2 = 3$$. Còn lại nhận xét rằng nhóm

$$
S_3 \times \mathbb{Z}_{2^{k_1 - 1}} \times \mathbb{Z}_{3^{k_2 - 1}}
$$

có ba nhóm con Sylow 2 và một nhóm con Sylow 3.

Nếu $$l = 3$$ thì với một $$i$$ nào đó tồn tại đúng hai nhóm con Sylow $$p_i$$, nhưng số 2 không đồng dư với một theo môđun $$p_i$$.

Cuối cùng, với $$l = 4$$ có thể lấy $$G$$ là một nhóm giao hoán cấp $$n$$.

**Đáp số.** $$n = p_1^{k_1} p_2^{k_2} p_3^{k_3} p_4^{k_4}$$ hoặc $$n = 2^{k_1} 3^{k_2}$$, trong đó $$p_1, p_2, p_3, p_4$$ là các số nguyên tố khác nhau, còn $$k_1, k_2, k_3, k_4$$ là các số tự nhiên.

**Bài tập 1.** Giải bài toán tương tự cho trường hợp năm nhóm con Sylow.

**Bài tập 2.** Với những số tự nhiên $$n$$ nào thì tồn tại một nhóm gồm $$n$$ phần tử có đúng bốn nhóm con mà cấp là lũy thừa của các số nguyên tố (có thể khác nhau)?
</details>

<p class="mp-credit">Nguồn: «Решения задач первой олимпиады», Olympic Đại số sinh viên lần thứ I, 8 декабря 2006 года, đề thi và lời giải, trang của Bộ môn Đại số cao cấp: halgebra.math.msu.ru/Olympiad/. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
