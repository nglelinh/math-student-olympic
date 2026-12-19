---
layout: page
title: "Olympic Đại số sinh viên lần thứ VII, Mechmat MGU, 6/12/2012"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2012/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2012</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài
      <br><span lang="ru">Седьмая студенческая олимпиада по алгебре, мехмат МГУ, 6 декабря 2012 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi gồm 8 bài. Tệp lời giải của bộ môn (“Решения задач седьмой олимпиады по алгебре”, 4 trang) có đầy đủ đề bài và lời giải chính thức của cả 8 bài, kèm các bài tập, nhận xét và chú thích.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Chứng minh rằng một ma trận vuông trên một trường suy biến khi và chỉ khi có thể phân tích nó thành tích của một số ma trận vuông mà tích của chúng theo một thứ tự khác bằng ma trận không.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Một số sinh viên trao đổi phao thi với nhau. Đã xảy ra một trăm lượt đổi “một lấy một” và cuối cùng tất cả các phao thi đều quay về chủ ban đầu. Hỏi một phao thi riêng lẻ có thể đã qua tay tối đa bao nhiêu người?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Chứng minh rằng với hai phần tử $$a$$ và $$b$$ bất kỳ của một nhóm hữu hạn $$G$$, số

$$
\lvert G \rvert + \frac{\lvert G \rvert}{\lvert \langle a \rangle \rvert} + \frac{\lvert G \rvert}{\lvert \langle b \rangle \rvert} + \frac{\lvert G \rvert}{\lvert \langle ab \rangle \rvert}
$$

là số chẵn.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Chứng minh rằng với mọi tập con khác rỗng $$X$$ của một nhóm hữu hạn $$G$$, tập hợp

$$
X^{\lvert G \rvert} = \{x_1 x_2 \ldots x_{\lvert G \rvert} \mid x_i \in X\}
$$

là một nhóm con.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Hai đa thức có hệ số cao nhất bằng $$1$$ có thể biến thành cùng một đa thức bằng phép nâng lên lũy thừa ($$f^k = g^l$$) khi và chỉ khi chúng có thể nhận được từ cùng một đa thức bằng phép nâng lên lũy thừa ($$f = h^i,\, g = h^j$$). Với những $$n$$ nào thì điều này đúng cho mọi cặp đa thức trong $$\mathbb{Z}_n[x]$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$V$$ là một không gian tuyến tính gồm các ma trận lũy linh cỡ $$3 \times 3$$ trên trường số phức. Số chiều (phức) của nó có thể bằng a) $$3$$, b) $$4$$, c) $$8$$ hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Cho $$A$$ là một vành kết hợp giao hoán có đơn vị, trong đó $$a + a = 0$$ và $$a^2 = a$$ với mọi $$a \in A$$, và $$M$$ là một ma trận cỡ $$n \times n$$ trên vành này có định thức bằng $$1$$. Chứng minh rằng ma trận $$M$$ có cấp hữu hạn (tức là $$M^k = E$$ với một số tự nhiên $$k$$ nào đó).
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Chứng minh rằng không một tự đẳng cấu nào của một nhóm hữu hạn không abel có thể biến quá ba phần tư số phần tử của nhóm thành phần tử nghịch đảo của chúng.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Một chiều là hiển nhiên: định thức của tích các ma trận vuông bằng tích các định thức của chúng và do đó không phụ thuộc vào thứ tự các thừa số.

Bây giờ ta chứng minh rằng mọi ma trận suy biến $$A$$ đều phân tích được thành tích như vậy. Bằng các phép biến đổi sơ cấp hàng và cột, bất kỳ ma trận nào cũng có thể đưa về dạng ma trận đường chéo gồm các số $$0$$ và $$1$$ trên đường chéo chính. Ma trận $$A$$ suy biến nên trong các phần tử trên đường chéo của ma trận thu được có ít nhất một số $$0$$; dễ thấy ta có thể đặt số $$0$$ đó vào bất kỳ vị trí đường chéo nào. Vì các phép biến đổi sơ cấp tương ứng với việc nhân với các ma trận không suy biến, ta có các phân tích sau

$$
A = P_1 A_1 Q_1 = \ldots = P_n A_n Q_n,
$$

trong đó các ma trận $$P_i$$ và $$Q_i$$ không suy biến, còn $$A_i$$ là ma trận đường chéo gồm $$0$$ và $$1$$ với phần tử thứ $$i$$ trên đường chéo chính bằng $$0$$. Vì $$A_i^2 = A_i$$, ta nhận được

$$
A = P_1 A_1 Q_1 = P_1 A_1^n Q_1 = P_1 \bigl(P_1^{-1} A Q_1^{-1}\bigr)^n Q_1 = P_1 \left(\prod_{i=1}^{n} P_1^{-1} P_i A_i Q_i Q_1^{-1}\right) Q_1.
$$

Tích gồm $$(5n + 2)$$ ma trận này sau khi hoán vị các thừa số sẽ trở thành bằng không, bởi vì $$\prod A_i = 0$$.

**Bài tập.** Chứng minh rằng bất kỳ ma trận suy biến nào cũng có thể phân tích thành tích một số ma trận mà tích của chúng theo *thứ tự ngược lại* bằng ma trận không.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: A. A. Klyachko.*

**Đáp số.** Trong tay $$51$$ sinh viên, tính cả người chủ ban đầu (tức là qua $$102$$ bàn tay :).

**Lời giải.** Rõ ràng đánh giá trên đạt được. Hãy tưởng tượng sinh viên $$A$$ đổi phao thi $$a$$ của mình lấy phao thi $$b$$ của sinh viên $$B$$ rồi lập tức đổi ngược lại, sau đó đổi chính phao thi $$a$$ đó lấy phao thi $$c$$ của sinh viên $$C$$ rồi lại đổi ngược lại, v.v. Sau một trăm lượt đổi, mọi phao thi đều quay về chủ ban đầu, trong khi phao thi $$a$$ đã kịp đi qua tay năm mươi mốt sinh viên.

Bây giờ ta chứng minh rằng không phao thi nào có thể qua tay nhiều hơn năm mươi mốt sinh viên. Sẽ thuận tiện hơn nếu chứng minh khẳng định hơi tổng quát hơn sau: *nếu đã xảy ra $$l$$ lượt đổi và tất cả phao thi đều quay về chủ ban đầu, thì không phao thi nào có thể qua tay nhiều hơn $$(l/2 + 1)$$ sinh viên.*

Nếu có hai sinh viên đổi với nhau nhiều hơn một lần, ta có thể gộp hai sinh viên này thành một; khi đó số lượt đổi giảm đi ít nhất hai (vì tự đổi với chính mình là vô nghĩa), còn số sinh viên mà phao thi đang xét đã đi qua giảm đi không quá một. Điều này cho phép áp dụng giả thiết quy nạp.

Còn lại xét trường hợp không có hai sinh viên nào đổi với nhau quá một lần. Khi đó mỗi phao thi đều qua tay ít nhất ba sinh viên. Tuy nhiên tổng độ dài các đường đi của tất cả các phao thi bằng hai lần số lượt đổi. Nghĩa là nếu có một phao thi qua tay nhiều hơn $$s$$ sinh viên, thì

$$
2l > s + 3(s - 1), \quad \text{vì số lượng phao thi không thể ít hơn } s.
$$

Từ đó $$s < (2l + 3)/4 = l/2 + 3/4 < l/2 + 1$$, điều phải chứng minh.

**Bài tập 1.** Chứng minh rằng trong nhóm đối xứng $$S_n$$, sự phân tích phép thế đồng nhất thành tích $$k$$ phép chuyển vị (không nhất thiết phân biệt) sinh ra $$S_n$$ là duy nhất sai khác một số hữu hạn “phép hoán vị không giao hoán các thừa số”, tức là hai phân tích như vậy bất kỳ đều có thể nhận được từ nhau qua hữu hạn các phép biến đổi dạng

$$
e = t_1 \ldots t_i t_{i+1} \ldots t_k \longrightarrow e = t_1 \ldots \underbrace{t_{i+1}}_{t'_i} \underbrace{(t_{i+1} t_i t_{i+1})}_{t'_{i+1}} \ldots t_k
$$

và các phép biến đổi ngược của chúng.

Đây là định lý Clebsch–Hurwitz. Về sự phát triển tiếp theo của chủ đề này và ứng dụng trong hình học đại số, xem bài báo của Vic. S. Kulikov (*Polugruppy razlozheniy na mnozhiteli i neprivodimye komponenty prostranstva Gurvitsa. II*, Izv. RAN. Ser. matem., 76:2 (2012), 151–160), xem thêm [http://arxiv.org/abs/1003.2953](http://arxiv.org/abs/1003.2953).
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: A. E. Mironov.*

**Lời giải.** Nếu cấp của nhóm là số lẻ thì không có gì phải chứng minh.

Giả sử $$\lvert G \rvert$$ chẵn. Phép nhúng $$G$$ vào $$S_{\lvert G \rvert}$$ theo định lý Cayley biến phần tử $$g$$ thành tích của $$\frac{\lvert G \rvert}{\lvert \langle g \rangle \rvert}$$ chu trình độc lập có độ dài $$\lvert \langle g \rangle \rvert$$. Nói riêng, $$g$$ là một phép thế lẻ khi và chỉ khi $$\lvert G \rvert$$ chẵn và $$\frac{\lvert G \rvert}{\lvert \langle g \rangle \rvert}$$ lẻ.

Trong ba phép thế $$a, b$$ và $$ab$$, luôn có hoặc không hoặc hai phép thế lẻ. Tức là trong tổng đang xét luôn có hoặc không hoặc hai số hạng lẻ (khi $$\lvert G \rvert$$ chẵn).
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Không rõ tác giả[^1].*

**Lời giải.** Lời giải dưới đây thuộc về Ilya Bogdanov[^2]; chúng tôi giữ lại hầu như nguyên vẹn.

Ta khẳng định rằng $$\lvert X^i \rvert \leqslant \lvert X^{i+1} \rvert$$ với mọi số tự nhiên $$i$$, và nếu $$\lvert X^i \rvert = \lvert X^{i+1} \rvert$$ thì $$\lvert X^{i+1} \rvert = \lvert X^{i+2} \rvert$$. Thật vậy, xét ánh xạ $$X^i \times X \to X^{i+1}$$, $$(b, x) \mapsto bx$$; nghịch ảnh đầy đủ của mọi phần tử có lực lượng không quá $$\lvert X \rvert$$, vì các tọa độ $$x$$ của các phần tử trong nghịch ảnh đó phải đôi một khác nhau. Như vậy $$\lvert X^i \rvert \cdot \lvert X \rvert \leqslant \lvert X^{i+1} \rvert \cdot \lvert X \rvert$$, tức là $$\lvert X^i \rvert \leqslant \lvert X^{i+1} \rvert$$, và $$\lvert X^{i+1} \rvert = \lvert X^i \rvert$$ khi và chỉ khi nghịch ảnh đầy đủ của mọi phần tử có lực lượng đúng bằng $$\lvert X \rvert$$, nói cách khác,

$$
bxy^{-1} \in X^i \quad \text{với mọi } b \in X^i \text{ và } x, y \in X.
$$

Từ điều này suy ra $$cxy^{-1} \in X^{i+1}$$ với mọi $$c \in X^{i+1}$$ và $$x, y \in X$$, do đó $$\lvert X^{i+1} \rvert = \lvert X^{i+2} \rvert$$.

Nếu $$\lvert X^n \rvert = n$$ (trong đó $$n = \lvert G \rvert$$), thì $$X^n = G$$ và không có gì phải chứng minh. Trong trường hợp ngược lại, $$\lvert X^i \rvert = \lvert X^{i+1} \rvert$$ với một $$i \leqslant n - 1$$ nào đó, và do đó $$\lvert X^i \rvert = \lvert X^{i+1} \rvert = \cdots = \lvert X^n \rvert = \cdots = \lvert X^{2n} \rvert$$. Vì $$X^n \subseteq X^{2n}$$ (do $$X^n \ni 1$$), ta suy ra $$X^n$$ là một nhóm con.

**Bài tập.** (I. Bogdanov.) Chứng minh rằng $$X^{\lvert G \rvert}$$ là một nhóm con chuẩn tắc trong $$\langle X \rangle$$, và nhóm thương tương ứng là nhóm tuần hoàn. Chứng minh thêm rằng đẳng thức $$\lvert X^i \rvert = \lvert X^{i+1} \rvert$$ tương đương với việc $$X^i$$ là một lớp ghép của nhóm $$\langle X \rangle$$ theo nhóm con $$X^{\lvert G \rvert}$$.

[^1]: Chúng tôi lấy bài toán này từ Mathoverflow ([http://mathoverflow.net/questions/109590](http://mathoverflow.net/questions/109590)), nơi một người dùng với biệt danh *katie* đăng tải. Tuy nhiên các bình luận viên lưu ý rằng một câu hỏi tương tự xuất hiện gần như đồng thời trên cùng trang web, nhưng cả hai không dẫn nguồn đến nhau hay đến nơi nào khác. Nếu ai biết nguồn gốc ban đầu, xin hãy báo cho chúng tôi.
[^2]: [http://mathoverflow.net/questions/109652](http://mathoverflow.net/questions/109652)
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: A. A. Klyachko.*

**Đáp số.** Điều này tương đương với việc $$n$$ không chia hết cho bình phương của bất kỳ số tự nhiên nào lớn hơn một.

**Lời giải.** Nếu $$n = p^k m$$, trong đó số nguyên tố $$p$$ không chia hết $$m$$ và $$k \geqslant 2$$, thì $$(x + p^{k-1} m)^p = x^p \pmod n$$, vì mọi hệ số nhị thức $$C_p^j$$ đều chia hết cho $$p$$ với $$0 < j < p$$. (Trong bản PDF gốc có lỗi đánh máy ghi $$C_p^k$$ và $$0 < k < p$$.) Điều này chứng minh một chiều, bởi vì các đa thức bậc một $$x + p^{k-1} m$$ và $$x$$ hiển nhiên không thể nhận được từ cùng một đa thức bằng phép nâng lên lũy thừa. Thật vậy, nếu ta có các đẳng thức $$h^i = x$$ và $$h^j = x + p^{k-1} m$$, thì một trong hai đa thức bậc một này phải chia hết đa thức kia, điều rõ ràng sai.

Bây giờ ta chứng minh chiều ngược lại. Giả sử có hai đa thức $$f$$ và $$g$$ có hệ số cao nhất bằng $$1$$ và $$f^k = g^l$$. Cần chứng minh tồn tại đa thức $$h$$ sao cho $$f = h^i$$ và $$g = h^j$$ với một số $$i$$ và $$j$$ nào đó.

Nhận xét rằng với đa thức trên một trường, điều này đúng nhờ tính duy nhất của sự phân tích thành nhân tử bất khả quy. Thật vậy, tính duy nhất của phân tích quy khẳng định về sự kiện sơ cấp sau: *nếu hai vectơ nguyên phụ thuộc tuyến tính trên $$\mathbb{Q}$$, thì chúng có thể nhận được từ cùng một vectơ nguyên bằng phép nhân với các số nguyên* (hãy chứng minh).

Tình huống tương tự xảy ra với đa thức trên tổng trực tiếp các trường, vì vành đa thức trên tổng trực tiếp các trường đẳng cấu với tổng trực tiếp các vành đa thức, và mọi đa thức mà tất cả các tọa độ (đa thức trên các trường) đều có hệ số cao nhất bằng $$1$$ phân tích duy nhất thành tích các đa thức có một tọa độ là đa thức bất khả quy (trên trường) có hệ số cao nhất bằng $$1$$, còn các tọa độ còn lại bằng $$1$$ (hãy chứng minh).

Còn lại nhận xét rằng theo định lý Trung Hoa về số dư, vành lớp thặng dư $$\mathbb{Z}_n$$ đẳng cấu với tổng trực tiếp các trường $$\left(\mathbb{Z}_n \simeq \bigoplus_{p \mid n} \mathbb{Z}_p\right)$$ nếu số $$n$$ không chia hết cho bình phương nào lớn hơn $$1$$.

**Bài tập 1.** Đáp số sẽ thay đổi thế nào nếu bỏ điều kiện về hệ số cao nhất?

**Bài tập 2.** Những đa thức nào trên tổng trực tiếp các trường là bất khả quy?
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: A. E. Guterman và O. V. Markova.*

**Đáp số.** a) có, b) không, c) không.

**Lời giải.** Không gian con đang xét không thể có số chiều $$8$$: số chiều đó bằng đúng số chiều của không gian lớn hơn gồm tất cả các ma trận có vết bằng $$0$$.

Số chiều $$3$$ đạt được với không gian $$\mathcal{T} = \langle E_{1,2}, E_{1,3}, E_{2,3} \rangle$$.

Ta chứng minh rằng số chiều lớn nhất của một không gian con $$V$$ các ma trận lũy linh phức cỡ $$3 \times 3$$ bằng $$3$$.

1. Nếu ma trận $$A$$ lũy linh thì vết của nó bằng $$0$$.
2. $$\operatorname{tr}(AB) = \operatorname{tr}(BA)$$.
3. Nếu các ma trận $$A, B$$ và $$A + B$$ lũy linh thì $$\operatorname{tr}(AB) = 0$$.
   Thật vậy, $$AB + BA = (A + B)^2 - A^2 - B^2$$, từ đó $$2\operatorname{tr}(AB) = \operatorname{tr}((A + B)^2) - \operatorname{tr}(A^2) - \operatorname{tr}(B^2) = 0$$ và $$\operatorname{tr}(AB) = 0$$.
4. Tồn tại phân tích $$V = V_1 \oplus V_2$$, trong đó $$V_1 = V \cap \mathcal{T}$$.
5. $$\operatorname{tr}(AB)$$ là hàm song tuyến tính đối xứng không suy biến ($$\operatorname{tr}(AE_{i,j}) = a_{j,i}$$) trên $$M_3(\mathbb{C})$$.
6. Với một không gian con tùy ý $$\mathcal{L} \subseteq M_3(\mathbb{C})$$, đặt
   $$
   \mathcal{L}^\perp = \{A \in M_3(\mathbb{C}) : \operatorname{tr}(AB) = 0 \; \forall B \in \mathcal{L}\}.
   $$
   Khi đó $$\dim \mathcal{L} + \dim \mathcal{L}^\perp = \dim M_3(\mathbb{C}) = 9$$.
7. Tính trực tiếp (từ 5) cho ta $$\mathcal{T}^\perp = \langle E_{1,1}, E_{1,2}, E_{1,3}, E_{2,2}, E_{2,3}, E_{3,3} \rangle$$.
8. $$V_2 \cap \mathcal{T}^\perp = \{0\}$$.
9. Với mọi ma trận $$A \in V_1, B \in V_2, C \in \mathcal{T}^\perp$$ ta có $$\operatorname{tr}(AB) = 0$$ theo điều đã chứng minh ở 3 và $$\operatorname{tr}(AC) = 0$$ vì $$V_1 \subseteq \mathcal{T}$$ (trong bản PDF gốc có lỗi đánh máy ghi $$V_2 \subseteq \mathcal{T}$$), từ đó $$B + C \in V_1^\perp$$ và do tính tùy ý khi chọn chúng nên $$V_2 \oplus \mathcal{T}^\perp \subseteq V_1^\perp$$.
10. Khi đó $$\dim V_2 + 6 = \dim V_2 + \dim \mathcal{T}^\perp \leqslant \dim V_1^\perp = 9 - \dim V_1$$, suy ra $$\dim V = \dim V_1 + \dim V_2 \leqslant 9 - 6 = 3$$.

Trong trường hợp tổng quát, số chiều của không gian $$V$$ bị chặn bởi số $$\frac{n(n-1)}{2}$$, trong đó $$n$$ là cấp của ma trận. Với các trường có đặc số khác $$2$$, chứng minh hoàn toàn tương tự, còn trường hợp tổng quát có thể tìm thấy trong [Ben Mathes, Matjaž Omladic, Heydar Radjavi, *Linear spaces of nilpotent matrices*, Linear Algebra Appl., 1991, V. 149, P. 215–225].
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: V. A. Bragin.*

**Lời giải.** Gọi $$b_1, b_2, \ldots, b_{n^2}$$ là các phần tử của ma trận. Khi đó nhận xét rằng vành con $$R$$ sinh bởi chúng gồm mọi đa thức theo các phần tử này. Nhưng tổng cộng chỉ có $$2^{n^2}$$ đơn thức khác nhau (mỗi biến có số mũ $$0$$ hoặc $$1$$), và hệ số trước mỗi đơn thức cũng chỉ là $$0$$ hoặc $$1$$. Vì vậy chỉ có hữu hạn đa thức. Tức là $$d = \lvert R \rvert < 2^{2^{n^2}}$$.

Rõ ràng các phần tử của mọi lũy thừa của $$M$$ đều nằm trong $$R$$, nên trong các lũy thừa của $$M$$ có không quá $$d^{n^2}$$ ma trận khác nhau. Từ đó suy ra $$M^k = M^l$$ với một cặp $$k > l$$ nào đó. Vì $$M$$ khả nghịch nên $$M^{k-l} = E$$.

**Bài tập.** Chứng minh rằng có thể bỏ giả thiết giao hoán, vì nó tự động suy ra từ các giả thiết còn lại.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: A. A. Klyachko[^3].*

**Lời giải.** Chứng minh dưới đây thuộc về P. R. Solis[^4].

Giả sử một tự đẳng cấu $$f$$ của nhóm $$G$$ biến nhiều hơn ba phần tư số phần tử của nó thành nghịch đảo. Đặt $$H = \{x \in G \mid f(x) = x^{-1}\}$$. Khi đó $$\lvert H \rvert > \frac{3}{4}\lvert G \rvert$$ và do đó $$\lvert H \cap hH \rvert > \frac{1}{2}\lvert G \rvert$$ với mọi $$h \in H$$. Nhưng các điều kiện $$h, x, hx \in H$$ có nghĩa là

$$
f(hx) = f(h)f(x) = h^{-1} x^{-1}, \qquad \text{mặt khác } f(hx) = (hx)^{-1} = x^{-1} h^{-1},
$$

tức là mọi phần tử $$h \in H$$ đều giao hoán với hơn một nửa số phần tử của nhóm $$G$$, và do đó giao hoán với mọi phần tử theo định lý Lagrange (vì tâm hóa tử của phần tử $$h$$ là một nhóm con). Còn lại nhận xét rằng nhóm con sinh bởi tập $$H$$ trùng với toàn bộ nhóm $$G$$, lại theo định lý Lagrange. Như vậy tất cả các phần tử của nhóm $$G$$ đều giao hoán với nhau, điều phải chứng minh.

**Bài tập.** Chứng minh rằng có vô số nhóm không abel sở hữu một tự đẳng cấu biến đúng ba phần tư số phần tử thành nghịch đảo, và tất cả các nhóm như vậy đều giải được.

[^3]: Bắt gặp câu hỏi này trên Mathoverflow ([http://mathoverflow.net/questions/38](http://mathoverflow.net/questions/38)), nhưng thực tế điều này đã được biết từ lâu, xem công trình của G. A. Miller năm 1929 [Proc. NAS 15:369–372].
[^4]: [http://mathoverflow.net/questions/48](http://mathoverflow.net/questions/48)
</details>

<p class="mp-credit">Nguồn: «Седьмая студенческая олимпиада по алгебре, 6 декабря 2012 года» và «Решения задач седьмой олимпиады по алгебре», trang của Bộ môn Đại số cao cấp: <a href="http://halgebra.math.msu.su/Olympiad/">http://halgebra.math.msu.su/Olympiad/</a>. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
