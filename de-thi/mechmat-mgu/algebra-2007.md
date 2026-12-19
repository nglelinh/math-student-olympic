---
layout: page
title: "Olympic Đại số sinh viên lần thứ II, Mechmat MGU, 26/11/2007"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2007/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2007</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài
      <br><span lang="ru">Вторая студенческая олимпиада по алгебре, мехмат МГУ, 26 ноября 2007 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi gồm 8 bài. Tệp lời giải của bộ môn (“Решения задач второй олимпиады”, 7 trang) có cả đề bài lẫn lời giải đầy đủ của cả 8 bài, kèm các bổ đề, bài tập, chú thích và tài liệu tham khảo.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$P$$ là một ma trận vuông trên trường số hữu tỷ $$\mathbb{Q}$$. Chứng minh rằng $$P$$ có tính chất $$P^2 = P$$ khi và chỉ khi $$\operatorname{rk} P = \operatorname{tr} P$$ và $$\operatorname{rk}(E - P) = \operatorname{tr}(E - P)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Sinh viên D. quyết định nâng tất cả các ma trận cỡ $$17 \times 17$$ trên trường có mười bảy phần tử lên lũy thừa một trăm, cộng các kết quả lại và xem được gì. Nhưng đúng lúc đó máy tính của sinh viên bị hỏng. Hãy giúp cậu ấy.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Sau khi chấm một trăm bài kiểm tra đại số, phó giáo sư L. I. Neinyi phát hiện ra rằng từ các điểm thu được không thể lập thành một ma trận không suy biến. Phó giáo sư rất buồn, sửa một con điểm 1 thành điểm 2, lập từ các điểm đó một ma trận có định thức bằng một trăm sáu mươi hai, yên tâm và đi ngủ. Các sinh viên đã nhận được những điểm nào? (Trên lý thuyết, các điểm có thể là: 1, 2, 3, 4 và 5.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$\mathbb{K}$$ là một trường tùy ý. Chứng minh rằng mọi đại số con của đại số $$\mathbb{K}[x]$$ đều hữu hạn sinh, tức là ảnh đồng cấu của đại số đa thức hữu hạn biến. Khẳng định tương tự có đúng cho mọi đại số con của $$\mathbb{K}[x, y]$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$w$$ là một từ vô hạn trên bảng chữ cái nhị phân $$\{0, 1\}$$. *Độ phức tạp* của từ đó là hàm $$c_w \colon \mathbb{N} \to \mathbb{N}$$, được định nghĩa bởi $$c_w(n) =$$ số từ con khác nhau của $$w$$ có độ dài $$n$$. (Từ con là một dãy các ký tự đứng liên tiếp trong từ $$w$$.)

(1) Chứng minh rằng từ $$w$$ bắt đầu từ một vị trí nào đó trở đi là tuần hoàn khi và chỉ khi $$c_w(n) \leqslant n$$ với một số $$n \geqslant 1$$ nào đó.

(2) Hãy xây dựng một từ sao cho $$c_w(n) = n + 1$$ với mọi $$n = 1, 2, \ldots$$, và từ đó không trở thành tuần hoàn kể từ bất kỳ vị trí nào.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Ta gọi một vành giao hoán kết hợp có đơn vị là *vành tá* (*дюжинное*) nếu mọi ánh xạ từ vành đó vào chính nó đều cho bởi một đa thức bậc 12 trên vành đó. Hãy mô tả tất cả các vành tá.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Cho nhóm $$G$$ và hai số nguyên tố cùng nhau $$m$$ và $$n$$ sao cho $$x^n y^n = y^n x^n$$ và $$x^m y^m = y^m x^m$$ với mọi $$x, y \in G$$. Chứng minh rằng nhóm $$G$$ là nhóm giao hoán (abel).
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Một nhóm hữu hạn tác động lên một tập hợp sao cho mọi phần tử khác đơn vị của nó đều có duy nhất một điểm bất động. Chứng minh rằng điểm đó là giống nhau đối với mọi phần tử của nhóm.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: A. E. Guterman.*

**Lời giải 1.** *Điều kiện cần.* Giả sử $$P = P^2$$. Khi đó $$P$$ xác định phép chiếu lên không gian con $$\operatorname{Im} P$$ dọc theo không gian con $$\operatorname{Ker} P$$. Do đó $$\operatorname{rk} P = \dim \operatorname{Im} P$$ và hạn chế $$P\vert_{\operatorname{Im} P}$$ là toán tử đồng nhất trên không gian $$\operatorname{Im} P$$. Suy ra

$$
\operatorname{tr} P = \operatorname{tr}(P\vert_{\operatorname{Im} P}) = \dim \operatorname{Im} P = \operatorname{rk} P.
$$

Cũng từ $$P = P^2$$ suy ra $$(E - P)^2 = E - P - P + P^2 = E - P$$, và do đó theo điều vừa chứng minh, đẳng thức thứ hai cũng đúng.

*Điều kiện đủ.* Giả sử $$\operatorname{rk} P = \operatorname{tr} P$$ và $$\operatorname{rk}(E - P) = \operatorname{tr}(E - P)$$. Khi đó

$$
\operatorname{rk}(E - P) = \operatorname{tr}(E - P) = n - \operatorname{tr} P = n - \operatorname{rk} P,
$$

trong đó $$n$$ là cỡ của ma trận. Suy ra

$$
\dim \operatorname{Ker} P + \dim \operatorname{Ker}(E - P) = n.
$$

Hiển nhiên $$\operatorname{Ker} P \cap \operatorname{Ker}(E - P) = \{0\}$$, từ đó

$$
\mathbb{Q}^n = \operatorname{Ker} P \oplus \operatorname{Ker}(E - P).
$$

Với mọi vectơ $$x \in \operatorname{Ker}(E - P)$$, ta có $$(E - P)x = 0$$, tức là $$x = Px$$, do đó $$P$$ tác động đồng nhất lên $$\operatorname{Ker}(E - P)$$. Vậy $$P$$ là toán tử chiếu dọc theo $$\operatorname{Ker} P$$ lên $$\operatorname{Ker}(E - P) = \operatorname{Im} P$$. Do đó $$P = P^2$$.

**Lời giải 2.** Ta trình bày một chứng minh bằng ma trận chỉ sử dụng kiến thức học kỳ I (đặc biệt, không dùng phép tổng trực tiếp và tương ứng giữa ma trận với toán tử).

**Bổ đề 1** (*«Начала алгебры»* — A. V. Mikhalev, A. A. Mikhalev, *Начала алгебры. Часть 1*, Moskva: Internet-universitet informatsionnykh tekhnologiy, 2005, định lý 9.16.13, tr. 223). *Cho $$\mathbb{K}$$ là một trường tùy ý, $$A \in M_{m,n}(\mathbb{K})$$, $$\operatorname{rk} A = r > 0$$. Khi đó tồn tại các ma trận $$B \in M_{m,r}(\mathbb{K})$$ và $$C \in M_{r,n}(\mathbb{K})$$, $$\operatorname{rk} B = \operatorname{rk} C = r$$, sao cho $$A = BC$$.*

*Chứng minh.* Giả sử $$\operatorname{rk} A = r$$. Ký hiệu $$A_{i_1}, \ldots, A_{i_r}$$ là một hệ con độc lập tuyến tính cực đại trong hệ các hàng $$A_1, \ldots, A_m$$ của ma trận $$A$$. Khi đó tồn tại các phần tử $$\beta_{ij} \in \mathbb{K}$$ sao cho

$$
A_i = \beta_{i1} A_{i_1} + \cdots + \beta_{ir} A_{i_r}, \qquad 1 \leqslant i \leqslant m.
$$

Xét ma trận $$B \in M_{m,r}(\mathbb{K})$$, $$B = (\beta_{ij})$$, và ma trận $$C \in M_{r,n}(\mathbb{K})$$, trong đó hàng thứ $$j$$ là $$C_j = A_{i_j}$$, $$j = 1, \ldots, r$$. Khi đó $$A = BC$$. Điều kiện $$\operatorname{rk} B = \operatorname{rk} C = r$$ thỏa mãn nhờ bất đẳng thức $$\operatorname{rk}(BC) \leqslant \min\{\operatorname{rk} B, \operatorname{rk} C\}$$. $$\square$$

**Bổ đề 2.** *Cho $$\mathbb{K}$$ là một trường tùy ý, $$P \in M_n(\mathbb{K})$$, $$\operatorname{rk} P = r$$. Ta chứng minh rằng $$P^2 = P$$ khi và chỉ khi tồn tại các ma trận $$B \in M_{n,r}(\mathbb{K})$$, $$C \in M_{r,n}(\mathbb{K})$$, $$\operatorname{rk} B = \operatorname{rk} C = r$$, sao cho $$P = BC$$ và $$CB = E_r$$ là ma trận đơn vị cỡ $$r \times r$$.*

*Chứng minh.* *Điều kiện đủ:* $$P^2 = BCBC = BE_r C = BC = P$$.

*Điều kiện cần:* $$\operatorname{rk} P = r$$. Do đó, theo bổ đề 1, tồn tại các ma trận $$B \in M_{n,r}(\mathbb{K})$$ và $$C \in M_{r,n}(\mathbb{K})$$, $$\operatorname{rk} B = \operatorname{rk} C = r$$, sao cho $$P = BC$$. Vì $$B$$ và $$C$$ là các ma trận hạng đầy đủ, tồn tại các ma trận $$(B^{\top} B)^{-1}$$ và $$(CC^{\top})^{-1}$$. Theo giả thiết $$P^2 = P$$, tức là $$BCBC = BC$$. Nhân đẳng thức này bên trái với $$(B^{\top} B)^{-1} B^{\top}$$ và bên phải với $$C^{\top}(CC^{\top})^{-1}$$, ta có

$$
(B^{\top} B)^{-1} B^{\top} \cdot BCBC \cdot C^{\top}(CC^{\top})^{-1} = (B^{\top} B)^{-1} B^{\top} \cdot BC \cdot C^{\top}(CC^{\top})^{-1},
$$

từ đó $$CB = E_r \cdot E_r = E_r$$. Bổ đề được chứng minh. $$\square$$

Đặt $$\operatorname{rk} P = r$$. Gọi $$E \in M_n(\mathbb{K})$$ là ma trận đơn vị. Nếu $$r = 0$$ thì khẳng định là tầm thường. Sau đây ta coi $$r > 0$$.

*Điều kiện cần.*
1. Ta chứng minh rằng nếu $$P = P^2$$ thì $$\operatorname{rk} P = \operatorname{tr} P$$. Biểu diễn $$P$$ dưới dạng $$P = BC$$, trong đó $$CB = E_r$$ theo bổ đề 2. Khi đó

$$
\operatorname{tr} P = \operatorname{tr}(BC) = \operatorname{tr}(CB) = \operatorname{tr} E_r = r = \operatorname{rk} P.
$$

2. Ta chứng minh rằng nếu $$P = P^2$$ thì $$(E - P)^2 = E - P$$. Vì $$P^2 = P$$, ta có

$$
(E - P)^2 = E - P - P + P^2 = E - P.
$$

3. Ta chứng minh rằng nếu $$P = P^2$$ thì $$\operatorname{rk} P = \operatorname{tr} P$$ và $$\operatorname{rk}(E - P) = \operatorname{tr}(E - P)$$. Theo mục 2, $$(E - P)^2 = E - P$$, phần còn lại suy ra từ mục 1.

*Điều kiện đủ:* ta chứng minh rằng nếu $$\operatorname{rk} P = \operatorname{tr} P$$ và $$\operatorname{rk}(E - P) = \operatorname{tr}(E - P)$$ thì $$P = P^2$$. Theo giả thiết ta có

$$
\operatorname{rk}(E - P) = \operatorname{tr}(E - P) = n - \operatorname{tr} P = n - \operatorname{rk} P.
$$

Dùng bổ đề 1, viết $$P = BC$$ và $$E - P = DG$$, trong đó $$B \in M_{n,r}(\mathbb{K})$$, $$C \in M_{r,n}(\mathbb{K})$$, $$\operatorname{rk} B = \operatorname{rk} C = r$$ và $$D \in M_{n,s}(\mathbb{K})$$, $$G \in M_{s,n}(\mathbb{K})$$, $$\operatorname{rk} D = \operatorname{rk} G = s = n - r$$. Khi đó

$$
E = P + (E - P) = BC + DG = RS,
$$

trong đó $$R = (B \mid D) \in M_n(\mathbb{K})$$, $$S = \begin{pmatrix} C \\ G \end{pmatrix} \in M_n(\mathbb{K})$$ là các ma trận ghép của $$B, D$$ và $$C, G$$ tương ứng; tức là $$R$$ và $$S$$ nghịch đảo nhau:

$$
\begin{pmatrix} C \\ G \end{pmatrix} (B \mid D) = \begin{pmatrix} E_r & 0 \\ 0 & E_s \end{pmatrix}.
$$

Suy ra $$CB = E_r$$, từ đó $$P^2 = P$$ theo bổ đề 2.

*(Lưu ý: trong tệp lời giải gốc ghi «по лемме 1», thực tế là áp dụng bổ đề 2.)*

**Lời giải 3.** Ta đưa ra chứng minh sử dụng dạng chuẩn Jordan.

Theo định lý về dạng chuẩn Jordan, tồn tại ma trận $$S \in \mathbf{GL}_n(\mathbb{C})$$ sao cho $$J_P = SPS^{-1}$$, trong đó $$J_P \in M_n(\mathbb{C})$$ là dạng chuẩn Jordan của ma trận $$P \in M_n(\mathbb{Q}) \subseteq M_n(\mathbb{C})$$.

*Điều kiện cần.* $$P = P^2$$, do đó $$q(x) = x(x - 1)$$ là đa thức triệt tiêu của ma trận $$P$$. Khi đó các giá trị riêng của nó thuộc tập $$\{0, 1\}$$ và mọi khối Jordan đều có cỡ 1, tức là $$J_P$$ là ma trận đường chéo với các phần tử 0 và 1 trên đường chéo chính. Suy ra

$$
\operatorname{rk} J_P = \operatorname{tr} J_P \quad \text{và} \quad \operatorname{rk}(E - J_P) = \operatorname{tr}(E - J_P),
$$

từ đó

$$
\operatorname{rk} P = \operatorname{tr} P \quad \text{và} \quad \operatorname{rk}(E - P) = \operatorname{tr}(E - P).
$$

*Điều kiện đủ.* Giả sử ma trận $$J_P$$ chứa $$k_0 \geqslant 0$$ khối Jordan ứng với giá trị riêng $$0$$, và $$k_1 \geqslant 0$$ khối Jordan ứng với giá trị riêng $$1$$. Khi đó

$$
\operatorname{rk} P = \operatorname{rk} J_P = n - k_0, \qquad \operatorname{rk}(E - P) = \operatorname{rk}(E - J_P) = n - k_1.
$$

Từ giả thiết suy ra $$\operatorname{tr} P = n - k_0$$, $$\operatorname{tr}(E - P) = n - k_1$$. Mặt khác, $$\operatorname{tr} P + \operatorname{tr}(E - P) = \operatorname{tr} E = n$$. Do đó $$k_0 + k_1 = n$$. Như vậy, mọi khối Jordan đều có cỡ 1 và ma trận $$P$$ không có giá trị riêng nào ngoài 0 và 1. Khi đó, sai khác một phép hoán vị hàng và cột,

$$
J_P = \operatorname{diag}\{\underbrace{1, \ldots, 1}_{k_1}, \underbrace{0, \ldots, 0}_{k_0}\}.
$$

Do đó $$J_P^2 = J_P$$, từ đó $$P^2 = P$$.

**Bài tập 1.** Với những điều kiện nào đặt lên trường cơ sở thì khẳng định vẫn còn đúng?

**Bài tập 2.** Như ta đã thấy, vết và hạng của một phép chiếu bằng nhau. Hãy nêu ví dụ các toán tử tuyến tính khác có hai bất biến này trùng nhau.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải 1.** Ta cộng riêng từng nhóm các ma trận tỷ lệ với nhau:

$$
\sum_{A \in M_{17}(\mathbb{Z}_{17})} A^{100} = 0^{100} + \sum_{i=1}^{l} \bigl(A_i^{100} + (2A_i)^{100} + (3A_i)^{100} + \cdots + (16A_i)^{100}\bigr) = (1^{100} + 2^{100} + \cdots + 16^{100}) \sum_{i=1}^{l} A_i^{100},
$$

trong đó $$l$$ là số ma trận khác không đôi một không tỷ lệ với nhau (tức là $$l = \frac{17^{17^2} - 1}{17 - 1}$$). Nhớ lại rằng nhóm nhân của một trường hữu hạn là nhóm cyclic, ta có trong $$\mathbb{Z}_{17}$$:

$$
1^{100} + 2^{100} + \cdots + 16^{100} = 1 + a^{100} + a^{200} + a^{300} + \cdots + a^{1500},
$$

trong đó $$a$$ là một phần tử sinh của nhóm $$\mathbb{Z}_{17}^*$$ (chẳng hạn có thể lấy $$a = 3$$). Lấy tổng cấp số nhân này, ta thấy

$$
1 + a^{100} + a^{200} + a^{300} + \cdots + a^{1500} = \frac{a^{1600} - 1}{a^{100} - 1} = \frac{0}{\text{khác } 0} = 0.
$$

Như vậy, tổng mà sinh viên D. quan tâm bằng ma trận không.

**Lời giải 2.** Nhân mỗi ma trận $$A \in M_{17}(\mathbb{Z}_{17})$$ với một phần tử sinh $$a$$ của nhóm $$\mathbb{Z}_{17}^*$$. Một mặt, tổng lũy thừa bậc một trăm của tất cả các ma trận không đổi (các số hạng chỉ bị hoán vị cho nhau); mặt khác, tổng này bị nhân với $$a^{100} \neq 1$$. Từ đó suy ra ma trận mà sinh viên D. quan tâm là ma trận không.

**Bài tập.** Điều gì sẽ xảy ra nếu thay số 100 trong bài toán này bằng số 80?
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Trước hết ta chứng minh một bổ đề.

**Bổ đề 1.** *Từ một bộ các số dương $$a_1, \ldots, a_{n^2}$$ không thể lập thành một ma trận không suy biến khi và chỉ khi có một số xuất hiện trong bộ này nhiều hơn $$n^2 - n + 1$$ lần.*

*Chứng minh.* Nếu số $$a$$ xuất hiện trong một ma trận $$n \times n$$ nhiều hơn $$n^2 - n + 1$$ lần, thì mọi phần tử của ít nhất hai hàng của ma trận này đều bằng $$a$$, do đó ma trận suy biến vì có hai hàng giống nhau.

Ta chứng minh chiều ngược lại. Giả sử không có số nào xuất hiện trong bộ nhiều hơn $$n^2 - n + 1$$ lần. Ta sắp xếp các phần tử của ma trận $$A$$ sao cho mỗi hàng, trừ có thể hàng thứ nhất, chứa ít nhất hai phần tử khác nhau.

Dùng quy nạp theo $$n$$, ta có thể coi rằng định thức con $$M_{n,n}$$ của ma trận $$A$$ khác không, do đó $$n - 1$$ hàng đầu tiên của ma trận độc lập tuyến tính. Nếu toàn bộ ma trận suy biến thì hàng cuối cùng biểu diễn tuyến tính qua các hàng còn lại. Ta dùng sự kiện đơn giản quen thuộc sau:

*mọi hoán vị của một hàng $$(x_1, \ldots, x_n)$$ sinh ra toàn bộ không gian vectơ số học $$F^n$$, nếu $$\sum x_i \neq 0$$ và không phải mọi $$x_i$$ đều bằng nhau.* (Hãy chứng minh! *Chú thích gốc:* nói cách khác, biểu diễn $$n$$-chiều tự nhiên của nhóm đối xứng $$\mathbf{S}_n$$ chứa đúng hai biểu diễn con thực sự khác không.)

Từ đó suy ra một hoán vị nào đó của hàng cuối cùng của ma trận không nằm trong bao tuyến tính của $$n - 1$$ hàng đầu tiên, và do đó ma trận tương ứng không suy biến. Bổ đề được chứng minh. $$\square$$

Từ bổ đề này và giả thiết bài toán suy ra rằng ban đầu phó giáo sư L. I. Neinyi đã cho đúng 92 điểm 1, và ta đi đến tình huống sau: ma trận $$A$$ cỡ $$10 \times 10$$ gồm 91 số 1 và 9 phần tử còn lại $$z_1, \ldots, z_9$$ thuộc tập $$\{2, 3, 4, 5\}$$ và $$\det A = 162$$. Từ tính không suy biến của ma trận này suy ra trong mỗi hàng, trừ một hàng, và trong mỗi cột, trừ một cột, có đúng một phần tử khác 1. Hoán vị các hàng và cột sao cho các phần tử khác 1 nằm trên đường chéo chính, còn hàng gồm toàn số 1 nằm ở cuối cùng (khi đó chỉ có thể đổi dấu định thức). Trừ hàng cuối khỏi tất cả các hàng khác, ta được ma trận tam giác mà trên đường chéo chính là các số $$z_1 - 1, \ldots, z_9 - 1, 1$$. Như vậy, $$162 = 3^4 \cdot 2 = \det A = \pm(z_1 - 1)\ldots(z_9 - 1)$$, tức là trong các $$z_i$$ có bốn số 4, một số 3 và bốn số 2. Các điểm còn lại là điểm 1.

*(Đáp số: 91 điểm 1, 4 điểm 2, 1 điểm 3, 4 điểm 4 — sau khi phó giáo sư đã sửa một điểm 1 thành điểm 2; ban đầu trước khi sửa có 92 điểm 1, 3 điểm 2, 1 điểm 3, 4 điểm 4.)*

**Bài tập.** Từ những bộ $$n^2$$ số phức nào có thể lập thành một ma trận không suy biến? Hãy tìm điều kiện cần và đủ. (Đáp số không hoàn toàn hiển nhiên.)
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: I. V. Arzhantsev.*

**Lời giải.** *Bước 1.* Cho $$P$$ là một tập con khác rỗng của tập các số nguyên không âm $$\mathbb{N}_0$$ sao cho $$a + b \in P$$ với mọi $$a, b \in P$$. Ta chứng minh rằng tồn tại các số $$a_1, \ldots, a_m \in P$$ sao cho mọi phần tử của $$P$$ đều nhận được bằng cách cộng (có thể lặp lại) các số này. Nói cách khác, ta chứng minh mọi nửa nhóm con của $$\mathbb{N}_0$$ đều hữu hạn sinh.

Gọi $$D$$ là tập các số tự nhiên chia hết mọi số thuộc $$P$$. Rõ ràng $$1 \in D$$ và với mỗi $$a \in P$$ mọi phần tử của $$D$$ không vượt quá $$a$$. Gọi $$d$$ là phần tử lớn nhất của $$D$$. Khi đó tồn tại một bộ hữu hạn các số $$b_1, \ldots, b_n$$ trong $$P$$ có ước chung lớn nhất bằng $$d$$. Suy ra tồn tại các số nguyên $$u_1, \ldots, u_n$$ sao cho $$u_1 b_1 + \cdots + u_n b_n = d$$. Cộng thêm vào đẳng thức này các đẳng thức $$(-b_i)b_1 + b_1 b_i = 0$$, ta thu được biểu diễn $$u_{11} b_1 + \cdots + u_{1n} b_n = d$$, trong đó $$u_{11} < 0$$, $$u_{12} > 0, \ldots, u_{1n} > 0$$. Tương tự ta có thể thu được các đẳng thức $$u_{i1} b_1 + \cdots + u_{in} b_n = d$$, trong đó hệ số âm duy nhất là $$u_{ii}$$. Gọi $$U$$ là số lớn nhất trong các số $$-u_{11}, \ldots, -u_{nn}$$. Khi đó $$Ub_1 + \cdots + Ub_n = md$$ với một số tự nhiên $$m$$ nào đó. Tiếp theo, $$(U + u_{11})b_1 + \cdots + (U + u_{1n})b_n = (m + 1)d$$. Trong biểu diễn này có một hệ số (giả sử thứ $$j$$) lớn hơn $$U$$. Cộng thêm vào nó $$u_{j1} b_1 + \cdots + u_{jn} b_n = d$$, ta thu được biểu diễn cho $$(m + 2)d$$, v.v. Như vậy đã chứng minh rằng mọi số lớn hơn $$md$$ và chia hết cho $$d$$ đều biểu diễn được thành tổng các số $$b_1, \ldots, b_n$$. Còn lại, để lấy các số $$a_1, \ldots, a_m$$ ta lấy thêm tất cả các phần tử của tập $$P$$ nhỏ hơn $$md$$. (Các số $$b_1, \ldots, b_n$$ cũng được đưa vào đó.)

*Bước 2.* Cho $$A$$ là một đại số con của $$\mathbb{K}[x]$$, $$P := \{\deg f \mid f \in A\}$$ và $$a_1, \ldots, a_m$$ là bộ số trong $$P$$ đã xây dựng ở bước trước. Cố định các phần tử $$f_i \in A$$, $$\deg(f_i) = a_i$$, và ta chứng minh rằng ảnh của đồng cấu

$$
\mathbb{K}[T_1, \ldots, T_m] \to \mathbb{K}[x], \qquad T_i \mapsto f_i
$$

chính là đại số con $$A$$. Để làm vậy, chỉ cần chứng minh rằng mọi phần tử của $$A$$ đều biểu diễn được qua các đa thức $$1, f_1, \ldots, f_m$$. Ta chứng minh điều này bằng quy nạp theo bậc. Với đa thức bậc không thì khẳng định hiển nhiên đúng. Tiếp theo, với mọi $$F \in A$$, bậc $$\deg F$$ của nó bằng $$k_1 a_1 + \cdots + k_m a_m$$ với một số nguyên không âm $$k_1, \ldots, k_m$$ nào đó. Do đó, nếu lấy $$F$$ trừ đi đa thức $$f_1^{k_1} \ldots f_m^{k_m}$$ với một hệ số thích hợp thì sẽ thu được đa thức có bậc nhỏ hơn, và ta có thể áp dụng giả thiết quy nạp cho nó.

*Bước 3.* Cuối cùng, xét đại số con $$A$$ trong $$\mathbb{K}[x, y]$$ gồm các đa thức mà mọi hạng tử khác hạng tử tự do đều chia hết cho $$x$$. Giả sử nó được sinh bởi các đa thức

$$
f_1(x, y), \ldots, f_m(x, y).
$$

Gọi $$M$$ là giá trị lớn nhất của các tỷ số $$\frac{j}{i}$$ xét trên mọi đơn thức $$\alpha x^i y^j$$ (với $$i + j > 0$$, $$0 \neq \alpha \in \mathbb{K}$$) có mặt trong $$f_1, \ldots, f_m$$. Khi đó đa thức $$xy^{M+1}$$ thuộc $$A$$ nhưng không biểu diễn được qua $$f_1, \ldots, f_m$$. Mâu thuẫn.

**Bài tập.** Cho $$\mathbb{K}$$ là một trường tùy ý và $$A$$ là một đại số giao hoán kết hợp hữu hạn sinh trên $$\mathbb{K}$$, có đơn vị và không có ước của không. Chứng minh rằng mọi đại số con của $$A$$ đều hữu hạn sinh khi và chỉ khi hai phần tử bất kỳ của $$A$$ đều phụ thuộc đại số.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: M. V. Zaitsev.* Để biết thêm chi tiết về bài toán này, xem sách Lothaire, M. (2002). *Algebraic Combinatorics on Words*. Cambridge UK: Cambridge University Press.

**Lời giải.**

**Phần 1.** Giả sử từ $$w$$ trở thành tuần hoàn kể từ vị trí thứ $$k$$ và độ dài chu kỳ bằng $$m$$. Khi đó hiển nhiên $$c_w(k + m) \leqslant k + m$$.

Ngược lại, giả sử $$c_w(n) \leqslant n$$. Nếu từ chỉ gồm toàn số 0 hoặc toàn số 1 thì nó tất nhiên tuần hoàn. Trong trường hợp ngược lại, $$c_w(1) = 2$$. Nhận xét rằng hàm $$c_w$$ không giảm. Trước hết ta chứng minh rằng với một số $$s \geqslant 1$$ nào đó thì $$c_w(s) = c_w(s + 1)$$. Thật vậy, nếu $$c_w(k - 1) < c_w(k)$$ với mọi $$k = \overline{1, n}$$, thì ta gặp mâu thuẫn:

$$
c_w(n) \geqslant c_w(n - 1) + 1 \geqslant \cdots \geqslant c_w(1) + n - 1 = n + 1.
$$

Vậy giả sử $$r = c_w(s) = c_w(s + 1)$$. Gọi $$u_1, \ldots, u_r$$ là tất cả các từ con của $$w$$ có độ dài $$s$$. Khi đó mỗi từ độ dài $$s + 1$$ nhận được từ một và chỉ một từ trong bộ này bằng cách viết thêm ký tự 0 hoặc 1. Nói cách khác, sau mỗi từ $$u_i$$ chỉ có thể đi tiếp một ký tự duy nhất tương ứng với từ đó. Gọi $$v_k$$ là từ con của $$w$$ có độ dài $$s$$ bắt đầu từ vị trí $$k$$. Rõ ràng $$v_k \in \{u_1, \ldots, u_r\}$$ và $$v_{k+1}$$ được xác định duy nhất bởi giá trị của $$v_k$$. Khi đó $$\{v_k\}$$ kể từ một thời điểm nào đó trở đi trở thành dãy tuần hoàn. Suy ra chính từ $$w$$ cũng tuần hoàn kể từ một thời điểm nào đó.

**Phần 2.** Nhận xét rằng do phần thứ nhất của bài toán, chỉ cần xây dựng một từ $$w$$ sao cho $$c_w(n) = n + 1$$ với mọi $$n \in \mathbb{N}$$. Những từ như vậy được gọi là *từ Sturm*.

Ta gọi một từ con $$u$$ của từ $$w$$ là *đặc biệt* nếu $$w$$ có các từ con $$u0$$ và $$u1$$.

**Bài tập 1.** Từ $$w$$ là từ Sturm khi và chỉ khi với mỗi $$n \geqslant 0$$ nó có đúng một từ con đặc biệt độ dài $$n$$.

Ta sẽ xây dựng từ gọi là *từ Fibonacci*, vốn là một từ Sturm.

Định nghĩa hàm $$\varphi$$ từ bảng chữ cái $$\{0, 1\}$$ vào tập hợp mọi từ:

$$
\varphi(x) = \begin{cases} 01, & x = 0; \\ 0, & x = 1. \end{cases}
$$

Mở rộng hàm này theo từng ký tự lên mọi từ. Xét dãy các từ $$f_n = \varphi^n(0)$$, $$n \geqslant 0$$. Nhận xét rằng

$$
f_0 = 0, \qquad f_1 = 01, \qquad f_{n+2} = f_{n+1} f_n,
$$

tức là mỗi từ là tiền tố của mọi từ tiếp theo. Để tiện, ta cũng quy ước $$f_{-1} = 1$$. Gọi $$f$$ là từ vô hạn nhận được từ $$f_0, f_1, \ldots$$ «ở giới hạn» (có thể nói ký tự thứ $$k$$ của từ $$f$$ là ký tự thứ $$k$$ của từ $$f_k$$). Độ dài của các từ $$f_k$$ tạo thành dãy số Fibonacci, vì thế mà có tên là từ $$f$$. Các ký tự đầu tiên của từ này là:

$$
f = 0100101001001010010100100101001001\ldots.
$$

Vì $$f = \varphi(f)$$, nên $$f$$ phân tách thành các từ con dạng $$01$$ và $$0$$. Do đó $$11$$ không phải từ con của $$f$$ và $$c_f(2) = 3$$. Từ $$000$$ cũng không phải từ con của $$\varphi(f)$$, vì nếu trái lại thì nó sẽ là tiền tố của một từ $$\varphi(x)$$ nào đó với từ con $$x$$ của $$f$$, và từ con $$x$$ này phải bắt đầu bằng $$11$$.

Ta chứng minh rằng $$f$$ có đúng một từ con đặc biệt cho mỗi độ dài.

*Bước 1.* Ta chứng minh rằng không với từ $$x$$ nào cả hai từ $$0x0$$ và $$1x1$$ cùng đồng thời là từ con của $$f$$. Điều này hiển nhiên nếu độ dài của $$x$$ bằng 0 hoặc 1. Ta dùng quy nạp theo độ dài. Giả sử $$0x0$$ và $$1x1$$ là các từ con của $$f$$. Khi đó $$x$$ phải bắt đầu và kết thúc bằng số 0: $$x = 0y0$$ với một từ $$y$$ nào đó. Vì $$00y00$$ và $$10y01$$ phải là các từ con của $$\varphi(x)$$, nên phải tồn tại từ con $$z$$ của $$f$$ sao cho $$\varphi(z) = 0y$$. Hơn nữa, $$00y0 = \varphi(1z1)$$ và $$010y01 = \varphi(0z0)$$. Ta gặp mâu thuẫn vì với từ $$z$$ ngắn hơn, các từ con $$1z1$$ và $$0z0$$ đều nằm trong $$f$$.

*Bước 2.* Ta chứng minh rằng $$f$$ có không quá một từ con đặc biệt cho mỗi độ dài. Giả sử ngược lại: gọi $$u$$ và $$v$$ là hai từ con đặc biệt khác nhau của $$f$$ cùng độ dài. Gọi $$x$$ là hậu tố chung lớn nhất của hai từ con này. Khi đó $$0x0$$, $$0x1$$, $$1x0$$ và $$1x1$$ là các từ con của $$f$$, điều này không thể xảy ra.

**Bài tập 2.** Ký hiệu $$\widetilde{u}$$ là từ viết bằng các ký tự của $$u$$ theo thứ tự ngược lại. Chứng minh rằng $$\varphi(\widetilde{u})0 = 0\widetilde{\varphi(u)}$$.

*Bước 3.* Ta xây dựng các từ con đặc biệt trong $$f$$ có dạng $$\widetilde{f_n}$$. Ta chứng minh bằng quy nạp rằng với $$n \geqslant 2$$, từ $$f_{n+2}$$ có thể biểu diễn dưới dạng

$$
f_{n+2} = g_n \widetilde{f_n} \widetilde{f_n} t_n,
$$

trong đó $$g_2 = \varepsilon$$ là từ rỗng, $$g_n = f_{n-3}\ldots f_1 f_0$$ với $$n \geqslant 2$$ và

$$
t_n = \begin{cases} 01, & \text{nếu } n \text{ lẻ}, \\ 10, & \text{nếu } n \text{ chẵn}. \end{cases}
$$

Thật vậy, $$f_4 = \varepsilon(010)(010)10$$ và $$f_5 = 0(10010)(10010)01$$. Tiếp theo, từ bài tập 2 suy ra rằng

$$
\varphi(\widetilde{f_n} t_n) = \varphi(\widetilde{f_n}) \varphi(t_n) = \varphi(\widetilde{f_n}) 0 t_{n+1} = 0 \widetilde{f_{n+1}} t_{n+1}.
$$

Vì $$\varphi(g_n)0 = g_{n+1}$$, ta thu được

$$
f_{n+3} = \varphi(f_{n+2}) = \varphi(g_n)\varphi(\widetilde{f_n})\varphi(\widetilde{f_n} t_n) = \varphi(g_n)\varphi(\widetilde{f_n}) 0 \widetilde{f_{n+1}} t_{n+1} = \varphi(g_n) 0 \widetilde{\varphi(f_n)} \widetilde{f_{n+1}} t_{n+1} = g_{n+1} \widetilde{f_{n+1}} \widetilde{f_{n+1}} t_{n+1}.
$$

Nhận xét rằng ký tự đầu tiên của $$\widetilde{f_n}$$ khác với ký tự đầu tiên của $$t_n$$. Do đó $$\widetilde{f_n}$$ là một từ con đặc biệt trong $$f$$. Mọi hậu tố của một từ con đặc biệt đều là đặc biệt, vì vậy trong $$f$$ tồn tại các từ con đặc biệt có độ dài bất kỳ.
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Ta lưu ý ngay rằng vành không có thể gọi là vành có đơn vị, nhưng không thể gọi là vành tá vì lý do hình thức. (Bạn có hiểu tại sao không?)

Cho $$R$$ là một vành tá. Đặc biệt, ánh xạ

$$
\delta(a) = \begin{cases} 1, & \text{nếu } a \neq 0, \\ 0, & \text{nếu } a = 0 \end{cases}
$$

được cho bởi một đa thức $$f(x) = \sum_{i=0}^{12} c_i x^i$$ nào đó, trong đó $$c_i \in R$$. Khi đó $$f(0) = c_0 = 0$$ và với mỗi $$b \neq 0$$:

$$
f(b) = b \sum_{i=1}^{12} c_i b^{i-1} = 1,
$$

từ đó suy ra mọi phần tử khác không $$b \in R$$ đều khả nghịch, tức là $$R$$ là một trường.

Một trường chứa nhiều hơn mười hai phần tử không thể là vành tá, vì trong một vành tá hàm không được cho bởi đa thức bậc mười hai, còn số nghiệm của một đa thức khác không trên một trường không vượt quá bậc của nó.

Mặt khác, mọi trường $$F = \{a_1, \ldots, a_q\}$$ chứa không quá mười hai phần tử đều là vành tá. Thật vậy, theo định lý nội suy Lagrange, mọi ánh xạ $$\varphi \colon F \to F$$ đều được cho bởi một đa thức $$f(x)$$ có bậc không vượt quá $$q - 1$$, và đa thức bậc mười hai

$$
g(x) = f(x) + x^{12-q}(x - a_1)(x - a_2)\ldots(x - a_q)
$$

xác định cùng ánh xạ $$\varphi$$ đó.

Như vậy, các vành tá chính là các trường chứa không quá mười hai phần tử, tức là $$\mathbb{F}_2, \mathbb{F}_3, \mathbb{F}_4, \mathbb{F}_5, \mathbb{F}_7, \mathbb{F}_8, \mathbb{F}_9$$ và $$\mathbb{F}_{11}$$.

**Bài tập.** Chứng minh rằng có thể bỏ điều kiện có đơn vị trong bài toán này mà không làm thay đổi đáp số. (Buồn cười nhất là điều kiện giao hoán cũng có thể bỏ mà không làm thay đổi đáp số, nhưng khi đó sẽ thành một bài toán dành cho nghiên cứu sinh!)
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: A. Yu. Olshansky.*

**Lời giải.** Vì tất cả các lũy thừa bậc $$n$$ của các phần tử trong $$G$$ đều giao hoán với nhau, chúng sinh ra một nhóm con giao hoán $$G^n$$, hơn nữa là nhóm con chuẩn tắc trong $$G$$. Gọi $$G^m$$ là nhóm con chuẩn tắc giao hoán sinh bởi tất cả các lũy thừa bậc $$m$$ trong $$G$$. Do $$m$$ và $$n$$ nguyên tố cùng nhau, tồn tại các số nguyên $$u$$ và $$v$$ sao cho $$um + vn = 1$$. Do đó $$x = (x^u)^m (x^v)^n$$ với mọi $$x \in G$$, tức là $$G = G^m G^n$$. Giao $$Z = G^m \cap G^n$$ nằm trong tâm của nhóm $$G$$ (giao hoán theo từng phần tử với cả $$G^m$$ lẫn $$G^n$$). Nó chứa mọi giao hoán tử $$[g, h]$$, với $$g \in G^m$$, $$h \in G^n$$. Vì vậy nhóm thương $$G/Z$$, được sinh bởi các ảnh giao hoán theo từng phần tử của các nhóm con giao hoán $$G^m$$ và $$G^n$$, là nhóm giao hoán.

Với mọi $$x, y \in G$$, ta biến đổi $$x^n y^n$$ bằng cách «chuyển» từng phần tử $$y$$ sang bên trái, tức là mỗi lần thay $$xy$$ bằng $$yxz$$ (với $$z \in Z$$) và đẩy mỗi $$z$$ về cuối tích bên phải nhờ tính thuộc tâm của nó.

Sau $$n^2$$ bước ta thu được $$y^n x^n z^{n^2}$$. Vì $$x^n y^n = y^n x^n$$, ta nhận được $$z^{n^2} = 1$$. Nhưng hoàn toàn tương tự $$z^{m^2} = 1$$. Và vì $$n^2$$ và $$m^2$$ nguyên tố cùng nhau, nên $$z = 1$$. Vậy $$xy = yx$$ với mọi $$x, y \in G$$, điều phải chứng minh.

**Bài tập.** Chứng minh rằng tồn tại một nhóm hữu hạn không giao hoán trong đó mọi lũy thừa bậc 2007 của các phần tử giao hoán với nhau và mọi lũy thừa bậc 99 của các phần tử giao hoán với nhau; tuy nhiên mọi nhóm hữu hạn có tính chất này đều là nhóm giải được.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: A. A. Klyachko.* Ta mượn bài toán này từ một bài báo của M. Forester và C. Rourke (Max Forester, Colin Rourke, “The adjunction problem over torsion-free groups”, arXiv:math/0412274, Lemma 2; xem thêm “A fixed point theorem and relative asphericity”, *Enseign. Math.* 51 (2005), 231–237, Lemma 2.2), trong đó nó đóng vai trò một bổ đề kỹ thuật.

**Lời giải.** Tập hợp các phần tử khác đơn vị của nhóm $$G$$ được phân hoạch thành hợp rời của các nhóm ổn định của các điểm thuộc tập $$X$$:

$$
G \setminus \{1\} = \coprod_{x \in X} \bigl(\operatorname{St}(x) \setminus \{1\}\bigr).
$$

Tập hợp các nhóm ổn định khác đơn vị của các điểm lại được phân hoạch thành các lớp các nhóm con liên hợp. Nói cách khác, cùng một lớp gồm các nhóm ổn định của các điểm trên cùng một quỹ đạo. Số nhóm ổn định trong mỗi lớp như vậy bằng số điểm trên quỹ đạo tương ứng $$Gx_i$$, tức là bằng chỉ số của nhóm ổn định $$\operatorname{St}(x_i)$$. Từ đó ta thu được:

$$
\lvert G \rvert - 1 = \sum_{i=1}^{n} \frac{\lvert G \rvert}{\lvert \operatorname{St}(x_i) \rvert} \bigl(\lvert \operatorname{St}(x_i) \rvert - 1\bigr) = \lvert G \rvert \sum_{i=1}^{n} \left(1 - \frac{1}{\lvert \operatorname{St}(x_i) \rvert}\right),
$$

trong đó $$n$$ là số quỹ đạo. Mỗi số hạng khác không trong tổng cuối cùng không nhỏ hơn $$\frac{1}{2}$$, do đó số các số hạng như vậy không thể lớn hơn một. Nếu tất cả các số hạng đều bằng không thì nhóm tầm thường và không có gì phải chứng minh. Suy ra

$$
\lvert G \rvert - 1 = \lvert G \rvert \left(1 - \frac{1}{\lvert \operatorname{St}(x_i) \rvert}\right) = \lvert G \rvert - \frac{\lvert G \rvert}{\lvert \operatorname{St}(x_i) \rvert},
$$

trong đó $$i$$ là chỉ số của số hạng khác không duy nhất, và $$G = \operatorname{St}(x_i)$$, điều phải chứng minh.

**Bài tập 1.** Chứng minh rằng trong bài toán này không thể bỏ điều kiện hữu hạn của nhóm.

**Bài tập 2.** Có tồn tại một nhóm hữu hạn phân tích được thành hợp của các nhóm con thực sự đôi một giao nhau tầm thường và trùng với nhóm chuẩn hóa của chính nó không?
</details>

<p class="mp-credit">Nguồn: «Решения задач второй олимпиады», Olympic Đại số sinh viên lần thứ II, 26 ноября 2007 года, đề thi và lời giải, trang của Bộ môn Đại số cao cấp: <a href="http://halgebra.math.msu.ru/Olympiad/">http://halgebra.math.msu.ru/Olympiad/</a>. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
