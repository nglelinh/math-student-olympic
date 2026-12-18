---
layout: smo_article
title: "Olympic Toán sinh viên Khoa Toán – Cơ MGU các năm 2010–2011"
title_ru: "Студенческие олимпиады мехмата МГУ 2010–2011 гг."
authors: "I. V. Arzhantsev, V. I. Bogachev, A. I. Garber, A. A. Zaslavsky, V. Yu. Protasov, A. B. Skopenkov"
issue: 16
year: 2012
pages: "214–227"
article_slug: "mp16-mechmat-mgu-2010-2011"
lang: vi
permalink: /tap-chi/matpros/mp16-mechmat-mgu-2010-2011/
---

Chúng tôi đưa ra đề của các vòng chung kết Olympic Khoa Toán – Cơ MGU các năm 2010 và 2011, cũng như trận đấu toán (matboy) giữa đội giảng viên và đội sinh viên năm thứ nhất của Khoa Toán – Cơ MGU (kèm chỉ dẫn, lời giải và nhận xét).[^1] Vòng chung kết năm 2011 được tổ chức chung với hội thi sinh viên năm 2011, nên có sinh viên của Trường Kinh tế bậc cao (HSE), MIPT và Đại học Tổng hợp Saint Petersburg tham dự. Phần mở đầu và đề của các kỳ trước được trình bày trong [1, 2]. Tên những người đoạt giải được nêu ở cuối bài.

Chúng tôi cảm ơn Khoa Toán – Cơ MGU, hội đồng bảo trợ của Khoa Toán – Cơ MGU và công ty "Aton" đã trao giải cho những người đoạt giải Olympic toàn khoa năm 2011 và hỗ trợ kinh phí cử đội tuyển của khoa dự Olympic quốc tế IMC. Việc bảo đảm về chuyên môn và phương pháp cho các hội thi sinh viên – các kỳ Olympic toàn khoa – vẫn cần được hỗ trợ tài chính.

## Olympic sinh viên toàn khoa năm 2010

<div class="textbook-statement" markdown="1">
**Bài 2010-1.** Cho $$f \colon [0, 1] \to [0, 1]$$ và $$g \colon [0, 1] \to [0, 1]$$ là các hàm liên tục thỏa mãn $$f(g(x)) = g(f(x))$$ với mọi $$x \in [0, 1]$$. Giả sử $$g$$ khả vi liên tục trên $$(0, 1)$$ và $$g'(x) \leqslant 1$$ với $$x \in (0, 1)$$. Chứng minh rằng tồn tại điểm $$t \in [0, 1]$$ sao cho $$f(t) = g(t) = t$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2010-2.** Cho các vectơ $$v_1, \ldots, v_n \in \mathbb{R}^k$$. Ký hiệu $$(v_1, \ldots, v_n)$$ là ma trận cỡ $$k \times n$$ lập từ các tọa độ của chúng. Chứng minh rằng tồn tại $$m$$ và $$w_1, \ldots, w_n \in \mathbb{R}^m$$ thỏa mãn hai điều kiện sau:

(i) $$(w_1, \ldots, w_n)(v_1, \ldots, v_n)^T = 0 \in \mathbb{R}^{mk}$$;

(ii) với mọi $$l$$ và mọi phần tử $$u_1, \ldots, u_n \in \mathbb{R}^l$$ sao cho

$$
(u_1, \ldots, u_n)(v_1, \ldots, v_n)^T = 0 \in \mathbb{R}^{lk},
$$

tồn tại ánh xạ tuyến tính $$T \colon \mathbb{R}^m \to \mathbb{R}^l$$ sao cho $$T(w_i) = u_i$$ với mọi $$i = 1, \ldots, n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2010-3.** Cho $$A = (a_{ij})$$ là ma trận vuông cỡ $$n \times n$$ với các phần tử thực. Giả sử với mọi tập con $$I \subseteq \{1, \ldots, n\}$$, ma trận $$A_I := (a_{ks})_{k, s \in I}$$ thỏa mãn $$A_I^n = 0$$. Chứng minh rằng có thể biến ma trận $$A$$ thành ma trận tam giác trên có các số 0 trên đường chéo chính bằng một số hữu hạn các phép biến đổi sau: trước hết đổi chỗ hai hàng của ma trận, sau đó đổi chỗ hai cột có cùng chỉ số như vậy.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2010-4.** Cho hình chóp $$SABC$$. Xét các mặt cầu $$X$$ nội tiếp góc tam diện đỉnh $$S$$. Tìm quỹ tích giao điểm của ba mặt phẳng tiếp xúc với $$X$$, lần lượt đi qua các đường thẳng $$AB$$, $$BC$$ và $$CA$$, và không chứa các mặt của hình chóp. ($$S, A, B, C$$ cố định, còn $$X$$ thay đổi.)
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp16-2010-4-chop.svg' | relative_url }}" alt="Bài 2010-4 — hình chóp SABC và mặt cầu nội tiếp góc tam diện">
  <figcaption>Hình bổ sung: hình chóp $SABC$ và một mặt cầu nội tiếp góc tam diện đỉnh $S$ (bản gốc không có hình).</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Bài 2010-5.** Với những giá trị nào của

(a) $$n$$ lẻ &nbsp;&nbsp; (b) $$n$$ chẵn

có thể tô màu các đỉnh của hình lập phương $$n$$ chiều bằng $$n$$ màu sao cho với mọi đỉnh, $$n$$ đỉnh kề với nó có các màu khác nhau?
</div>

## Olympic sinh viên toàn khoa năm 2011

<div class="textbook-statement" markdown="1">
**Bài 2011-1.** Hàm $$f \colon (0, 1) \to (0, +\infty)$$ có tính chất sau:

$$
\frac{f(x)}{f(y)} \leqslant 1 + \frac{x}{y} \qquad \text{với mọi } x, y \in (0, 1).
$$

Chứng minh rằng tồn tại giới hạn hữu hạn $$\displaystyle\lim_{x \to 0} f(x)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2011-2.** Cho $$G$$ là đồ thị liên thông (vô hướng) với $$n$$ đỉnh $$1, 2, \ldots, n$$, $$n \geqslant 3$$. Với mỗi cặp cạnh $$ij$$, $$jk$$ (có chung một đỉnh), lấy các chu trình $$(ijk)$$ và $$(ikj)$$. Chứng minh rằng các chu trình đã lấy sinh ra toàn bộ nhóm con các hoán vị chẵn.

(Nhắc lại rằng chu trình $$(abc)$$ là hoán vị của tập $$\{1, 2, \ldots, n\}$$ biến $$a$$ thành $$b$$, $$b$$ thành $$c$$, $$c$$ thành $$a$$ và giữ nguyên mọi phần tử khác.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 2011-3.** Hàm liên tục $$h \colon [1, +\infty) \to [1, +\infty)$$ tăng ngặt và toàn ánh. Chứng minh rằng

$$
\int_1^{+\infty} \frac{h(t)}{t^2}\, dt = 1 + \int_1^{+\infty} \frac{1}{h^{-1}(s)}\, ds,
$$

nếu ít nhất một trong hai tích phân là hữu hạn.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2011-4.** Cho $$M, N$$ và $$A$$ là các điểm trong khác nhau của một hình cầu trong không gian ba chiều, giới hạn bởi mặt cầu $$\Sigma$$. Các đường thẳng $$AM$$ và $$AN$$ vuông góc với đường kính của mặt cầu $$\Sigma$$ đi qua $$A$$. Hai mặt cầu khác nhau $$\Sigma_1$$ và $$\Sigma_2$$ tiếp xúc với mặt cầu $$\Sigma$$ và đi qua $$M, N, A$$. Chứng minh rằng bán kính của mặt cầu $$\Sigma$$ bằng tổng bán kính của các mặt cầu $$\Sigma_1$$ và $$\Sigma_2$$.
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp16-2011-4-mat-cau.svg' | relative_url }}" alt="Bài 2011-4 — mặt cầu và các mặt cầu đi qua ba điểm">
  <figcaption>Hình bổ sung: thiết diện qua mặt phẳng chứa ba điểm $A$, $M$, $N$; đường tròn lớn của mặt cầu $\Sigma$ và các đường tròn của hai mặt cầu đi qua $A$, $M$, $N$ (bản gốc không có hình).</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Bài 2011-5.** Cho $$A$$ là ma trận $$n \times n$$ với các phần tử thực. Ma trận $$H = (A + A^T)/2$$ xác định dương. Chứng minh rằng $$\det H \leqslant \det A$$.
</div>

## Các bài của trận đấu toán

<div class="textbook-statement" markdown="1">
**Bài MB-1.** Với những $$N > 1$$ và $$K > 1$$ nào thì các chu trình $$(1, 2, \ldots, N)$$ và $$(N, N + 1, \ldots, N + K - 1)$$ sinh ra toàn bộ nhóm các hoán vị của tập gồm $$N + K - 1$$ phần tử?
</div>

<div class="textbook-statement" markdown="1">
**Bài MB-2.** Có tồn tại hàm khác hằng $$f \colon [0, 1] \to \mathbb{R}$$ có đạo hàm hữu hạn tại mọi điểm, và đạo hàm đó bằng không trên một tập trù mật nào đó hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài MB-3.** Một elip có các tiêu điểm $$F_1$$ và $$F_2$$ tiếp xúc trong tại hai điểm với đường tròn tâm $$O$$ bán kính $$r$$. Chứng minh rằng tâm sai của elip bằng $$OF_1/r$$.
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp16-mb3-elip.svg' | relative_url }}" alt="Bài MB-3 — elip tiếp xúc trong với đường tròn">
  <figcaption>Hình bổ sung: elip có hai tiêu điểm $F_1$, $F_2$ tiếp xúc trong với đường tròn tâm $O$ (bản gốc không có hình).</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Bài MB-4.** Cho $$x_i, y_i$$ là các số thực, với $$i \in \mathbb{Z}/(2r+1)\mathbb{Z}$$, $$r \geqslant 1$$. Giả sử

$$
\sum_{i=1}^{2r+1} x_i = \sum_{i=1}^{2r+1} y_i = 0 \quad \text{và} \quad \Delta_{i,j} := x_i y_j - x_j y_i \geqslant 0 \ \text{ khi } j \in \{i+1, \ldots, i+r\}.
$$

Khi đó

$$
3 \sum_{\substack{1 \leqslant i \leqslant r, \\ r+1 \leqslant j \leqslant 2r, \\ j \in \{i+1, \ldots, i+r\}}} \Delta_{i,j} \leqslant \sum_{\substack{1 \leqslant i \leqslant 2r+1, \\ j \in \{i+1, \ldots, i+r\}}} \Delta_{i,j}.
$$

(Trong trận đấu toán, bài này được ra với $$r = 8$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài MB-5.** Có tồn tại đa thức $$P$$ với hệ số nguyên sao cho $$\lvert P(x) - 10^{-1} \rvert < 10^{-4}$$ với mọi $$x \in [2/25;\, 3/25]$$ hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài MB-6.** Trên mặt phẳng cho một đa giác lồi bị chặn và một tam giác. Mỗi đường thẳng chứa một cạnh của tam giác chia đôi diện tích của đa giác. Chứng minh rằng diện tích của tam giác không vượt quá một phần tư diện tích của đa giác.
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp16-mb6-da-giac-tam-giac.svg' | relative_url }}" alt="Bài MB-6 — đa giác lồi và tam giác">
  <figcaption>Hình bổ sung: đa giác lồi và tam giác có các cạnh kéo dài chia đôi diện tích đa giác (bản gốc không có hình).</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Bài MB-7.** Chứng minh rằng nếu $$n$$ nguyên tố cùng nhau với $$\varphi(n)$$ thì mọi nhóm có $$n$$ phần tử đều là nhóm cyclic. Ở đây $$\varphi(n)$$ là số các số từ 1 đến $$n$$ nguyên tố cùng nhau với $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài MB-8.** Trên mặt cầu cho một họ hữu hạn $$A$$ gồm các đường tròn đôi một không giao nhau và một họ $$B$$ gồm cũng ngần ấy đường tròn đôi một không giao nhau. Có nhất thiết tồn tại hai đa diện $$f, g \subset \mathbb{R}^3$$, đồng phôi với mặt cầu, sao cho $$f \cap g$$ là hợp của các đường gấp khúc đóng không tự cắt, tạo thành họ $$A$$ trên $$f$$ và họ $$B$$ trên $$g$$ hay không?

*Ghi chú.* Các đường tròn trong các họ không được đánh số. Ở đây đa diện được hiểu là mặt của nó, không phải phần trong. Các đa diện $$f$$ và $$g$$ không tự cắt và không nhất thiết lồi. Một đa diện được gọi là đồng phôi với mặt cầu nếu mọi đường gấp khúc đóng nằm trên mặt của nó chia đa diện thành hai phần. Giao $$f \cap g$$ được hiểu theo nghĩa tập hợp, không đặt điều kiện hoành giao nào. Hợp $$f \cap g$$ của các đường gấp khúc đóng không tự cắt tạo thành họ $$A$$ trên $$f$$ nếu tồn tại song ánh giữa các thành phần liên thông của phần bù $$f - (f \cap g) = f - g$$ và các thành phần liên thông của phần bù $$S^2 - A$$, sao cho hai thành phần trong $$f - g$$ kề với một đường tròn thuộc $$f \cap g$$ khi và chỉ khi các thành phần tương ứng trong $$S^2 - A$$ kề với đường tròn thuộc $$A$$.
</div>

## Lời giải và nhận xét cho Olympic toàn khoa năm 2010

<details markdown="1">
<summary>Bài 2010-1</summary>

Nếu $$g(a) = a$$ và $$g(b) = b$$, $$a \leqslant b$$, thì $$g(s) = s$$ với mọi $$s \in [a, b]$$, vì nếu $$g(s) < s$$ thì $$g(b) < b$$ khi $$b > s$$ do $$g' \leqslant 1$$. Vì $$f(g) = g(f)$$ nên $$f([a, b]) \subset [a, b]$$, do đó tồn tại $$t \in [a, b]$$ với $$f(t) = t$$.
</details>

<details markdown="1">
<summary>Bài 2010-2</summary>

Điều kiện $$x(v_1, \ldots, v_n)^T = 0 \in \mathbb{R}^k$$ đối với vectơ hàng $$x \in \mathbb{R}^n$$ là một hệ phương trình tuyến tính với ma trận $$(v_1, \ldots, v_n)^T$$. Lấy các vectơ cột $$w_1, \ldots, w_n \in \mathbb{R}^m$$ sao cho các hàng của ma trận $$(w_1, \ldots, w_n)$$ sinh ra không gian nghiệm của hệ này. Khi đó các điều kiện (i) và (ii) hiển nhiên được thỏa mãn. (Để chứng minh tính chất (ii), nhận xét rằng điều kiện "$$T(w_i) = u_i$$ với mọi $$i = 1, 2, \ldots, n$$" tương đương với điều kiện "$$(u_1, \ldots, u_n) = T'(w_1, \ldots, w_n)$$" đối với ma trận $$T'$$ cỡ $$l \times m$$ của ánh xạ tuyến tính $$T$$.)

*Nhận xét.* Phép chuyển từ ma trận của hệ sang ma trận của một hệ nghiệm cơ bản của nó (tức là từ bộ $$v_1, \ldots, v_n$$ sang bộ $$w_1, \ldots, w_n$$) được gọi là phép biến đổi tuyến tính Gale, xem chẳng hạn [6].

*Cách phát biểu của tác giả.* Cho $$v_1, \ldots, v_n$$ là các phần tử của không gian vectơ $$V$$. Chứng minh rằng tìm được không gian vectơ $$W$$ và các phần tử $$w_1, \ldots, w_n \in W$$ sao cho

(i) $$v_1 \otimes w_1 + \cdots + v_n \otimes w_n = 0$$ trong $$V \otimes W$$;

(ii) với mọi không gian vectơ $$U$$ và mọi phần tử $$u_1, \ldots, u_n \in U$$ sao cho $$v_1 \otimes u_1 + \cdots + v_n \otimes u_n = 0$$ trong $$V \otimes U$$, tìm được ánh xạ tuyến tính $$\varphi \colon W \to U$$ sao cho $$\varphi(w_i) = u_i$$, $$i = 1, \ldots, n$$.

*Lời giải của tác giả.* Có thể coi $$V = \langle v_1, \ldots, v_n \rangle$$. Xét không gian tuyến tính $$W_1$$ với cơ sở $$e_1, \ldots, e_n$$, và nhúng vào nó không gian đối ngẫu $$V^*$$:

$$
\imath \colon V^* \to W_1, \qquad l \mapsto l(v_1) e_1 + \cdots + l(v_n) e_n.
$$

Xét không gian thương $$W := W_1 / \imath(V^*)$$ và phép chiếu $$p \colon W_1 \to W$$. Đặt $$w_i := p(e_i)$$. Để kiểm tra tính chất (i), chỉ cần nhận xét rằng điều kiện $$v_1 \otimes w_1 + \cdots + v_n \otimes w_n = 0$$ trong $$V \otimes W$$ tương đương với việc $$l(v_1) w_1 + \cdots + l(v_n) w_n = 0$$ trong $$W$$ với mọi hàm $$l \in V^*$$. Để kiểm tra tính chất (ii), xác định ánh xạ tuyến tính $$\psi \colon W_1 \to U$$ bởi các điều kiện $$\psi(e_i) = u_i$$. Để kiểm tra rằng ánh xạ $$\psi$$ cảm sinh ánh xạ $$\varphi \colon W \to U$$, chỉ cần chứng tỏ $$\psi(\imath(V^*)) = 0$$. Điều này suy ra từ việc $$v_1 \otimes u_1 + \cdots + v_n \otimes u_n = 0$$ trong $$V \otimes U$$.
</details>

<details markdown="1">
<summary>Bài 2010-3</summary>

Từ ma trận $$A$$ dựng một đồ thị có hướng trên $$n$$ đỉnh, trong đó mũi tên từ đỉnh $$i$$ đến đỉnh $$j$$ được vẽ khi và chỉ khi $$a_{ij} \neq 0$$. Chỉ cần chứng tỏ rằng đồ thị này không có chu trình có hướng. Dùng quy nạp theo $$n$$. Giả sử có một chu trình có hướng. Khi đó theo giả thiết quy nạp, nó có độ dài $$n$$. Sự có mặt của một mũi tên nằm ngoài chu trình này dẫn đến một chu trình có hướng có độ dài nhỏ hơn. Vậy đồ thị của ta là một chu trình có hướng đơn, và khi đó định thức của ma trận $$A$$ khác không, mâu thuẫn.
</details>

<details markdown="1">
<summary>Bài 2010-4</summary>

**Đáp số.** Một hyperbol nằm trong mặt phẳng vuông góc với $$ABC$$ và đi qua đường thẳng gồm các điểm cách đều các mặt của góc tam diện $$SABC$$. Các tiêu điểm của hyperbol là các giao điểm của các tiếp tuyến với mặt cầu trong mặt phẳng này với $$ABC$$.

*Lời giải.* Trước hết xét bài toán tương tự trên mặt phẳng. Giả sử từ các điểm $$P$$, $$Q$$ kẻ các tiếp tuyến, khác các cạnh của góc, tới đường tròn nội tiếp góc $$POQ$$. Khi đó, nếu $$R$$ là giao điểm của các tiếp tuyến này, thì dễ thấy $$\lvert PR - QR \rvert = \lvert PO - QO \rvert$$. Do đó khi bán kính của đường tròn thay đổi, điểm $$R$$ sẽ chuyển động trên một hyperbol có các tiêu điểm $$P$$, $$Q$$ và đi qua $$O$$.

Trở lại bài toán ban đầu, nhận xét rằng cực của mặt phẳng $$ABC$$ đối với mặt cầu nội tiếp, đỉnh của góc tam diện và giao điểm của các mặt phẳng tiếp xúc thứ hai nằm trên một đường thẳng, hơn nữa giao điểm của đường thẳng này với mặt phẳng $$ABC$$ là điểm thứ tư điều hòa của ba điểm đó. Vậy nếu tập các cực là một đường cônic thì tập các giao điểm cũng vậy. Nhưng mọi cực đều nằm trong mặt phẳng đi qua đường nối tâm các mặt cầu và vuông góc với $$ABC$$. Như vậy bài toán được đưa về bài toán tương tự trên mặt phẳng, và ta nhận được đáp số nêu trên. Cũng lưu ý rằng lập luận này tổng quát hóa được cho số chiều bất kỳ.
</details>

<details markdown="1">
<summary>Bài 2010-5</summary>

**(a) Đáp số.** Không có giá trị nào.

*Lời giải.* Lấy tất cả các đỉnh có tọa độ gồm hai số 1 và $$n - 2$$ số 0, cùng với đỉnh có mọi tọa độ bằng 0. Tổng cộng lấy $$\binom{n}{2} + 1$$ đỉnh. Trong số $$\lfloor n/2 \rfloor + 1$$ đỉnh bất kỳ luôn có hai đỉnh nối với nhau bằng một cạnh. Vậy số màu cần thiết cho cách tô màu như vậy không nhỏ hơn $$\left\lceil \dfrac{\binom{n}{2} + 1}{\lfloor n/2 \rfloor} \right\rceil = n + 1$$.

**(b) Đáp số.** Khi $$n = 2^k$$.

*Chứng minh điều kiện cần.* Từ mỗi đỉnh màu thứ nhất hoặc màu thứ hai có đúng một cạnh nối một đỉnh màu thứ nhất với một đỉnh màu thứ hai. Số các cạnh như vậy bằng cả số đỉnh màu thứ nhất lẫn số đỉnh màu thứ hai. Do đó mọi màu có số lượng bằng nhau. Khi đó $$2^n$$ chia hết cho $$n$$. Vậy $$n = 2^k$$.

*Dựng ví dụ tô màu cho $$n = 2^k$$.* Đánh số các màu bằng các bộ có thứ tự gồm các số 0 và 1 có độ dài $$k$$. Tô đỉnh

$$
(a_1, a_2, \ldots, a_n), \quad \text{trong đó } a_s \in \{0, 1\}, \text{ bằng màu } a_1 \overline{1} \oplus a_2 \overline{2} \oplus \ldots \oplus a_n \overline{n},
$$

trong đó $$\overline{s}$$ là bộ ứng với cách viết nhị phân của số $$s$$, và $$\oplus$$ là phép cộng theo môđun 2 (thực chất là cộng các bộ $$\overline{s}$$ mà $$a_s = 1$$).

Chứng minh rằng cách tô màu này thỏa mãn điều kiện của bài toán. Xét đỉnh $$(a_1, a_2, \ldots, a_n)$$. Giả sử các đỉnh kề của nó $$(a_1, a_2, \ldots, a_i \oplus 1, \ldots, a_n)$$ và $$(a_1, a_2, \ldots, a_j \oplus 1, \ldots, a_n)$$ có cùng màu. Khi đó

$$
a_1 \overline{1} \oplus a_2 \overline{2} \oplus \ldots \oplus a_n \overline{n} \oplus \overline{i} = a_1 \overline{1} \oplus a_2 \overline{2} \oplus \ldots \oplus a_n \overline{n} \oplus \overline{j}.
$$

Do đó $$\overline{i} = \overline{j}$$. Vậy $$i = j$$. Như vậy cách tô màu đã nêu thỏa mãn điều kiện của bài toán.
</details>

## Lời giải và nhận xét cho Olympic toàn khoa năm 2011

<details markdown="1">
<summary>Bài 2011-1</summary>

Cố định $$y \in (0, 1)$$ tùy ý. Với mọi $$x \in (0, y)$$ ta có $$f(x) \leqslant \left(1 + \dfrac{x}{y}\right) f(y) \leqslant 2f(y)$$. Do đó hàm $$f(x)$$ bị chặn trên khoảng $$(0, y)$$. Nếu nó không có giới hạn khi $$x \to 0$$ thì tìm được các dãy $$\{a_k\}$$ và $$\{b_k\}$$ dần tới không, sao cho tồn tại các giới hạn $$a := \lim_{k \to \infty} f(a_k) \neq \lim_{k \to \infty} f(b_k) =: b$$. Cố định $$n$$ tùy ý. Với mọi $$k$$ ta có $$f(a_k) \leqslant \left(1 + \dfrac{a_k}{b_n}\right) f(b_n)$$. Qua giới hạn khi $$k \to \infty$$ ta được $$a \leqslant f(b_n)$$, rồi qua giới hạn khi $$n \to \infty$$ ta được $$a \leqslant b$$. Tương tự $$b \leqslant a$$, suy ra $$a = b$$, mâu thuẫn với giả thiết.
</details>

<details markdown="1">
<summary>Bài 2011-2</summary>

Chỉ cần chứng minh khẳng định cho các cây. Với cây, khẳng định được chứng minh bằng quy nạp, bỏ đi một đỉnh treo. Một lời giải khác được trình bày trong [5].
</details>

<details markdown="1">
<summary>Bài 2011-3</summary>

**Lời giải thứ nhất.** Nếu hàm $$h$$ khả vi liên tục trên $$[1, R]$$ và tăng ngặt, thì phép đổi biến $$t = h^{-1}(s)$$ và tích phân từng phần cho

$$
\int_1^R \frac{1}{h^{-1}(s)}\, ds = \int_1^{h^{-1}(R)} \frac{h'(t)}{t}\, dt = \int_1^{h^{-1}(R)} \frac{h(t)}{t^2}\, dt - 1 + \frac{R}{h^{-1}(R)}. \tag{1}
$$

Đẳng thức này vẫn đúng khi không giả thiết khả vi liên tục, vì có thể lấy các hàm trơn tăng

$$
h_n(t) = \int_0^1 h\Bigl(t + \frac{s}{n}\Bigr) \varrho(s)\, ds,
$$

trong đó $$\varrho$$ là hàm trơn có giá nằm trong $$[0, 1]$$ và có tích phân bằng 1, và với $$t > T$$ ta đặt $$h(t) = h(T)$$. Các hàm này hội tụ đều về $$h$$ trên $$[1, R]$$, tăng ngặt, và $$h_n^{-1}(s) \to h^{-1}(s)$$ khi $$s \in (0, T]$$ (với $$s \in (0, T]$$ cố định, các giá trị $$h_n^{-1}(s)$$ xác định khi $$n$$ đủ lớn). Thật vậy, nếu $$h_{n_k}^{-1}(s) \to y$$ thì $$s = h_{n_k}\bigl(h_{n_k}^{-1}(s)\bigr) \to h(y)$$, tức là $$y = h^{-1}(s)$$. Như vậy (1) đúng với các điều kiện của ta.

Nếu tích phân của hàm $$h(t)/t^2$$ hữu hạn thì tìm được dãy $$t_n \to \infty$$ sao cho $$h(t_n)/t_n \to 0$$. Vậy $$R_n = h(t_n) \to \infty$$, $$R_n / h^{-1}(R_n) \to 0$$, suy ra điều cần chứng minh. Điều này cũng đúng nếu tích phân của hàm $$1/h^{-1}(s)$$ hữu hạn.

**Lời giải thứ hai.** Giả sử tích phân của hàm $$f(s) = 1/h^{-1}(s)$$ hữu hạn. Khi đó tích phân của $$f$$ trên $$[1, +\infty)$$ bằng diện tích dưới đồ thị của $$f$$. Theo định lý Fubini, diện tích này bằng tích phân theo $$t \in (0, 1)$$ của độ dài tập

$$
P_t = \{u \geqslant 1 : f(u) \leqslant t\} = [1, h(t^{-1})],
$$

vì $$f(1) = 1$$, $$f(u) \to 0$$ khi $$u \to \infty$$. Độ dài của tập $$P_t$$ bằng $$h(t^{-1}) - 1$$. Cuối cùng, phép đổi biến $$u = t^{-1}$$ cho

$$
\int_0^1 h(t^{-1})\, dt = \int_1^{\infty} h(u) u^{-2}\, du.
$$

Trường hợp tích phân của hàm $$h(t) t^{-2}$$ hữu hạn được xét tương tự.
</details>

<details markdown="1">
<summary>Bài 2011-4</summary>

Cho $$O$$ là tâm mặt cầu ngoài, còn $$O_1, O_2$$ là tâm các mặt cầu trong, $$M_1, M_2$$ là các tiếp điểm ($$M_i$$ nằm trên mặt cầu tâm $$O_i$$, $$i = 1, 2$$). Từ giả thiết suy ra rằng đoạn $$OA$$ vuông góc với mặt phẳng chứa các điểm chung của hai mặt cầu trong, do đó song song với đường thẳng $$O_1O_2$$. Cắt bằng mặt phẳng đi qua các điểm $$O, O_1, O_2$$. Mặt phẳng này chứa các tiếp điểm $$M_1, M_2$$ và điểm $$A$$. Ta được hai đường tròn tâm $$O_1, O_2$$ cắt nhau tại điểm $$A$$ và tiếp xúc trong tại các điểm $$M_1, M_2$$ với đường tròn tâm $$O$$. Cần chứng minh rằng bán kính $$R$$ của đường tròn ngoài bằng tổng bán kính $$R_1 + R_2$$ của các đường tròn trong.

Ký hiệu $$f(X) := XO_1 - XO_2$$. Cho $$B$$ là giao điểm thứ hai của các đường tròn trong. Lấy trên đường thẳng $$OA$$ điểm $$C$$ sao cho $$O_1O_2AC$$ là hình thang cân. Khi đó $$O_1BO_2C$$ là hình bình hành, suy ra $$CO_1 = R_2$$, $$CO_2 = R_1$$, do đó $$f(C) = CO_1 - CO_2 = R_2 - R_1$$. Từ sự tiếp xúc của các đường tròn ta kết luận $$OO_1 + R_1 = OO_2 + R_2 = R$$, suy ra $$f(O) = OO_1 - OO_2 = R_2 - R_1$$. Vì hàm $$f(X)$$ đơn điệu ngặt trên đường thẳng $$OA$$, nên phương trình $$f(C) = R_2 - R_1$$ có không quá một nghiệm $$C \in OA$$. Do đó $$C = O$$, suy ra $$OO_1 = R_2$$, và vì thế $$R_2 + R_1 = R$$.

*Ghi chú.* Tâm của đường tròn lớn trong mặt cắt chính là "điểm hai người đi xe đạp" của hai đường tròn nhỏ [7]. Điểm này có nhiều tính chất thú vị (chỉ riêng trong Olympic quốc tế dành cho học sinh, các bài toán có điểm này xuất hiện theo cách này hay cách khác đã có ít nhất ba lần).
</details>

<details markdown="1">
<summary>Bài 2011-5</summary>

**Lời giải thứ nhất.** Vì $$H$$ xác định dương nên $$H = D^2$$ với một ma trận xác định dương $$D$$ nào đó. Ký hiệu $$W := (A - A^T)/2$$. Khi đó $$A = H + W = D(I + D^{-1} W D^{-1})D$$. Vì $$W$$ phản đối xứng nên $$C := D^{-1} W D^{-1}$$ cũng phản đối xứng. Do đó khẳng định của bài toán suy ra từ bổ đề sau.

<div class="textbook-lemma" markdown="1">
**Bổ đề.** Nếu ma trận thực $$C$$ phản đối xứng thì $$\det(E + C) \geqslant 1$$, trong đó $$E$$ là ma trận đơn vị.

*Chứng minh.* Các giá trị riêng của ma trận $$C$$ chia thành các cặp $$(it, -it)$$ với $$t$$ thực. Với mỗi $$t$$ như vậy ta có $$(1 + it)(1 - it) \geqslant 1$$. Nhân theo mọi $$t$$ (kể cả bội) ta được điều cần chứng minh. ∎
</div>

**Lời giải thứ hai.** Ta coi các ma trận $$A$$ và $$H$$ là ma trận của các dạng toàn phương $$A$$ và $$H$$ tương ứng. Do ma trận $$H$$ xác định dương, tồn tại cơ sở mà trong đó dạng $$H$$ có ma trận đơn vị $$E$$, tức là $$E = C^T H C$$ với một ma trận không suy biến $$C$$ nào đó. Ma trận của dạng $$A$$ trong cơ sở này có dạng $$B = C^T A C$$. Vì $$\det H = (\det C)^{-2}$$ và $$\det A = \det B \, (\det C)^{-2}$$, nên chỉ cần chứng minh $$\det B \geqslant 1$$.

Vì $$H = \dfrac{A + A^T}{2}$$ nên $$E = \dfrac{B + B^T}{2}$$. Do đó ma trận $$B$$ biểu diễn được dưới dạng $$B = E + B'$$, trong đó $$B'$$ là ma trận phản đối xứng. Các giá trị riêng của ma trận $$B'$$ thuần ảo. Vậy các giá trị riêng của ma trận $$B$$ có dạng $$1 + ti$$, và các giá trị riêng phức chia thành các cặp liên hợp $$1 \pm ti$$, có tích bằng $$1 + t^2 > 1$$. Định thức của ma trận $$B$$ bằng tích các giá trị riêng của nó, các giá trị này bằng 1 hoặc chia thành các cặp có tích lớn hơn 1. Tức là $$\det B \geqslant 1$$.

**Phác thảo lời giải thứ ba** (lời giải này gặp trong bài làm của nhiều sinh viên). Đưa $$H$$ về dạng đường chéo. Sau đó $$A$$ được biểu diễn thành tổng của $$H$$ và một ma trận phản đối xứng. Tiếp theo viết định thức của $$A$$ thành tổng theo các hoán vị (các đường chéo suy rộng). Gom các hoán vị thành các nhóm có cùng các phần tử bất động. Khi đó tích các phần tử đường chéo tương ứng của ma trận $$H$$ sẽ được nhân với một định thức con của ma trận phản đối xứng, định thức con này không âm. Còn với hoán vị đồng nhất thì được đúng $$\det H$$.

**Phác thảo lời giải thứ tư.** Chứng minh bằng quy nạp cho ma trận $$H$$ xác định không âm. Đưa $$H$$ về dạng đường chéo. Khi đó $$\det A$$ và $$\det H$$ phụ thuộc tuyến tính vào phần tử đường chéo $$a_{11}$$ và hệ số trong $$\det A$$ không nhỏ hơn theo giả thiết quy nạp. Vậy chỉ cần chứng minh cho $$a_{11} = 0$$. Tương tự, chỉ cần xét trường hợp mọi phần tử đường chéo của ma trận $$A$$ bằng không. Vì $$H$$ là ma trận đường chéo nên trong trường hợp này $$H = 0$$ và $$A$$ phản đối xứng. Mà định thức của ma trận phản đối xứng không âm, điều này dễ thấy từ dạng chính tắc của nó.
</details>

## Lời giải và nhận xét cho trận đấu toán

<details markdown="1">
<summary>Bài MB-1</summary>

**Đáp số:** khi $$NK$$ chẵn. Chứng minh xem trong [4, 5].
</details>

<details markdown="1">
<summary>Bài MB-2</summary>

**Đáp số:** có, tồn tại.

Định nghĩa hàm $$g \colon [0, 1] \to \mathbb{R}$$ bằng công thức $$g(x) = \displaystyle\sum_{n=0}^{\infty} 2^{-n} (x - r_n)^{1/3}$$, trong đó $$\{r_n\}$$ là tất cả các số hữu tỉ trong $$[0, 1]$$. Hàm này liên tục và tăng ngặt. Hàm $$f$$ cần tìm là hàm ngược của nó (sai khác một phép biến đổi miền xác định). Để chứng minh, đơn giản nhất là trước hết kiểm tra rằng $$g$$ có đạo hàm hữu hạn tại mọi điểm mà chuỗi hình thức gồm các đạo hàm của các số hạng hội tụ, và có đạo hàm vô hạn tại các điểm còn lại, đặc biệt tại mọi $$r_n$$. Sau đó kiểm tra rằng $$f$$ khả vi (với đạo hàm hữu hạn) và $$f'(g(r_n)) = 0$$ với mọi $$n$$.
</details>

<details markdown="1">
<summary>Bài MB-3</summary>

Cho $$P$$ là một trong các tiếp điểm. Ý chính của lời giải: tứ giác $$OF_1PF_2$$ nội tiếp. Sau đó có thể thu được hệ thức cần tìm bằng nhiều cách từ sự đồng dạng của các tam giác.

Chứng minh tính nội tiếp. Đường thẳng $$PO$$ là phân giác của góc $$F_1PF_2$$. Từ đó, vì $$OF_1 = OF_2$$ và các điểm $$F_1, F_2$$ không đối xứng nhau qua $$PO$$, suy ra tứ giác $$OF_1PF_2$$ nội tiếp, tức là $$\angle OF_1F_2 = \angle OPF_2 = \angle F_1PO$$.

Do đó tam giác $$OF_1P$$ đồng dạng với tam giác $$OKF_1$$, trong đó $$K$$ là giao điểm của $$OP$$ với $$F_1F_2$$. Tương tự, các tam giác $$OF_2P$$ và $$OKF_2$$ đồng dạng. Do đó

$$
\frac{OF_1}{r} = \frac{OF_1}{OP} = \frac{F_1K}{F_1P} = \frac{F_2K}{F_2P} = \frac{F_1F_2}{F_1P + F_2P}.
$$
</details>

<details markdown="1">
<summary>Bài MB-4</summary>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp16-hinh1.svg' | relative_url }}" alt="Hình 1 — minh họa hình học của bài toán">
  <figcaption>Hình 1: minh họa hình học của bài toán MB-4.</figcaption>
</figure>

Viết lại điều kiện của bài toán dưới dạng vectơ. Hệ tọa độ là hệ Descartes và ta coi mọi vectơ đều đặt từ gốc tọa độ. Đặt $$a_p := (x_p, y_p)$$, khi đó $$\Delta_{p,q} = x_p y_q - x_q y_p$$ là diện tích có hướng của hình bình hành dựng trên các vectơ $$a_p$$ và $$a_q$$. Biết rằng $$\displaystyle\sum_{i=1}^{2r+1} a_i = 0$$ và các hướng của các vectơ đi ngược chiều kim đồng hồ, hơn nữa nếu kẻ đường thẳng qua vectơ khác không $$a_i$$ thì các vectơ $$a_{i+1}, \ldots, a_{i+r}$$ nằm về một phía của nó, còn các vectơ $$a_{i-1}, \ldots, a_{i-r}$$ nằm về phía kia (đây chính là điều kiện $$\Delta_{i,j}$$ không âm khi $$j = i + 1, \ldots, i + r$$). Lưu ý rằng trong mỗi vế của bất đẳng thức đã cho là tổng của một số diện tích không âm $$\Delta_{p,q}$$, và hàm diện tích có hướng $$S(u, v)$$ của một cặp vectơ là song tuyến tính và phản đối xứng.

Bây giờ chuyển sang giải bài toán bằng quy nạp theo $$r$$. Cơ sở quy nạp $$r = 1$$, khi đó có ba vectơ và khẳng định được kiểm tra trực tiếp. Cho $$r > 1$$. Có ba trường hợp:

**(1) Trong số các vectơ đã cho có một vectơ bằng không $$a_{i_0} = 0$$ và $$i_0 \neq 2r + 1$$.** Khi đó bỏ vectơ này đi, và thay các vectơ $$a_{i_0 + r}$$ và $$a_{i_0 - r}$$ bằng tổng của chúng. Bộ thu được có $$2r - 1$$ vectơ thỏa mãn điều kiện của bài toán. Khi đó vế trái của bất đẳng thức không đổi, vì cặp vectơ $$a_{i_0 + r}$$ và $$a_{i_0 - r}$$ không bị đường thẳng nào có hướng $$a_i$$ với $$i \neq i_0$$ tách ra. Vế phải của bất đẳng thức không tăng, vì trong đó mất đi số hạng dạng $$\Delta_{i_0 + r,\, i_0 + r + 1}$$, còn mọi số hạng khác có chứa các vectơ $$a_{i_0 + r}$$ hoặc $$a_{i_0 - r}$$ được ghép thành từng cặp nhờ tính song tuyến tính của diện tích có hướng.

**(2) Tìm được $$i_0 \neq r + 1,\, 2r + 1$$ sao cho các vectơ $$a_{i_0}$$ và $$a_{i_0 + r}$$ ngược hướng.** Khi đó thay một trong hai vectơ này bằng tổng của chúng, còn vectơ kia thay bằng vectơ không; lại có $$2r - 1$$ vectơ và mọi điều kiện của bài toán được thỏa mãn. Khi đó vế trái của bất đẳng thức giảm đi $$3\lvert S(x, a_{i_0} + a_{i_0+1} + \ldots + a_{i_0+r}) \rvert$$, còn vế phải giảm đi $$4\lvert S(x, a_{i_0} + a_{i_0+1} + \ldots + a_{i_0+r}) \rvert$$, tức là hiệu giữa vế phải và vế trái không tăng, và ta chuyển về trường hợp (1).

**(3) Hai vectơ bất kỳ $$a_i$$ và $$a_j$$ với $$i, j \neq 2r + 1$$ độc lập tuyến tính.** Bắt đầu di chuyển đầu mút của vectơ $$a_{2r}$$ dọc theo vectơ $$a_r$$ và đồng thời giảm vectơ $$a_r$$, giữ cho tổng của tất cả các vectơ bằng không, chừng nào điều kiện độc lập tuyến tính từng đôi còn được giữ. Điều kiện này bị vi phạm hoặc khi vectơ $$a_r$$ trở thành vectơ không (trường hợp (1)), hoặc khi vectơ $$a_{2r}$$ trở nên ngược hướng với vectơ $$a_{r-1}$$ (trường hợp (2)). Do đó còn phải chứng tỏ rằng khi di chuyển như vậy, hiệu giữa vế phải và vế trái không tăng. Giả sử ta thay đổi mỗi vectơ trong hai vectơ đó một lượng $$y$$, khi đó vế trái giảm đi $$3\lvert S(y, a_r + a_{r+1} + \ldots + a_{2r}) \rvert$$, còn vế phải giảm đi $$4\lvert S(y, a_r + a_{r+1} + \ldots + a_{2r}) \rvert$$, tức là hiệu cần xét không tăng.

Như vậy khẳng định quy nạp đã được chứng minh.

*Ghi chú.* Tỷ số của các tổng này không chỉ không nhỏ hơn 3 mà còn không lớn hơn 4. Hằng số 3 là tối ưu, còn 4 thì không. Bài toán này nảy sinh từ một vấn đề về các bộ ngoại lệ trong các phạm trù dẫn xuất của các stack toric Fano.
</details>

<details markdown="1">
<summary>Bài MB-5</summary>

**Đáp số:** có, tồn tại. Có thể lấy $$P(x) = \bigl((10x - 1)^5 + 1\bigr)/10$$. Dễ kiểm tra rằng đa thức này thỏa mãn điều kiện.

*Ghi chú.* Có thể nghĩ ra lời giải như sau. Tìm $$P$$ dưới dạng $$Q/10$$, trong đó $$Q$$ thỏa mãn điều kiện $$\lvert Q(x) - 1 \rvert < 0{,}001$$ và các hệ số của đa thức $$Q$$ chia hết cho 10. Tìm đa thức $$Q$$ dưới dạng $$Q(x) = (10x - 1)^n$$ với $$n$$ lẻ. Viết điều kiện về $$x$$ dưới dạng $$\lvert 10x - 1 \rvert < 0{,}2$$. Do đó chỉ cần lấy $$n$$ sao cho $$(0{,}2)^n < 0{,}001$$.
</details>

<details markdown="1">
<summary>Bài MB-6</summary>

Cho $$M$$ là đa giác đã cho có diện tích $$S_M$$, $$A_1A_2A_3$$ là tam giác đã cho có diện tích $$S$$. Từ điều kiện suy ra rằng mỗi đỉnh của tam giác nằm trong $$M$$.

(Thật vậy, giả sử ngược lại, một đỉnh $$A_1$$ nào đó nằm ngoài đa giác. Khi đó do đa giác lồi, các đường thẳng $$A_1A_2$$ và $$A_1A_3$$ chia nó thành ba phần. Theo điều kiện, diện tích của hai phần "ngoài cùng" trong các phần này bằng nửa diện tích của đa giác. Do đó diện tích của phần "ở giữa" bằng không. Mâu thuẫn.)

Với $$i = 1, 2, 3$$, ký hiệu $$S_i$$ là diện tích phần giao của đa giác với góc đối đỉnh với góc $$A_i$$ của tam giác, còn $$q_i$$ là diện tích phần giao của $$M$$ với hình vô hạn giới hạn bởi cạnh của tam giác đối diện đỉnh $$A_i$$ và phần kéo dài của hai cạnh kia. Vì cả $$A_1A_2$$ lẫn $$A_1A_3$$ đều chia đôi diện tích của đa giác $$M$$, nên $$S_i = S + q_i \geqslant S$$. Do đó $$S_M \geqslant S + S_1 + S_2 + S_3 \geqslant 4S$$.

*Ghi chú.* Đánh giá $$1/4$$ không tối ưu. Khẳng định tương tự của bài toán không đúng với các hình không lồi. Trong lời giải cần tính lồi để tam giác nằm trong hình. Với hình không lồi, tam giác có thể không giao với hình chút nào. Phản ví dụ sau cho dạng tương tự của bài 6 với các hình không lồi, do V. Yu. Protasov nghĩ ra, dựa trên điều đó.

Lấy thất giác đều $$A_1 \ldots A_7$$. Bỏ cạnh $$A_1A_7$$, ta được đường gấp khúc sáu đoạn. Mỗi đường thẳng $$A_1A_4$$, $$A_2A_5$$ và $$A_4A_7$$ chia đôi chu vi của đường gấp khúc này. Thay mỗi cạnh của đường gấp khúc đã cho bằng một dải chữ nhật hẹp có chiều rộng $$h > 0$$. Ta được đa giác 14 cạnh không lồi $$M$$ (đó là "đường gấp khúc" sáu đoạn mà "mỗi cạnh có độ dày"). Khi $$h \to 0$$, diện tích của đa giác 14 cạnh $$M$$ dần tới không, còn các tỷ số mà mỗi đường thẳng $$A_1A_4$$, $$A_2A_5$$ và $$A_4A_7$$ chia diện tích của đa giác 14 cạnh $$M$$ thì dần tới $$1/2$$. Do đó ảnh của các đường thẳng này qua một phép tịnh tiến song song nhỏ chia đôi diện tích của đa giác 14 cạnh $$M$$. Qua phép tịnh tiến đó, diện tích $$S$$ của tam giác tạo bởi các đường thẳng này thay đổi ít. Do đó với $$h$$ nhỏ, diện tích này sẽ lớn hơn diện tích của đa giác 14 cạnh $$M$$.
</details>

<details markdown="1">
<summary>Bài MB-7</summary>

Xem [3].
</details>

<details markdown="1">
<summary>Bài MB-8</summary>

Các tác giả chưa biết lời giải của bài toán này. Xem thêm [8].
</details>

## Thông tin về những người đoạt giải

Những người đoạt giải các vòng chung kết: A. Antropov (2011), N. Ardinartsev (2011), A. Balitsky (2011), I. Bazhov (2010 và 2011), A. Berdnikov (2011), V. Bragin (2010), E. Gorinov (2010 và 2011), S. Grigoriev (2010 và 2011), R. Devyatov (2010), F. Ivlev (2011), G. Kalachev (2011), M. Karpukhin (2010), V. Karpushin (2010), I. Klimovitsky (2011), E. Klochkov (2011), P. Mishchenko (2011), V. Mokin (2011), V. Naumov (2010), V. Nemiro (2011), A. Oblakova (2010), V. Omelyanenko (2011), A. Ploskonosov (2011), D. Rudenko (2011), A. Savchik (2010), K. Tyshchuk (2011), O. Tsarkov (2011), V. Shmarov (2010 và 2011).

Thành phần đội tuyển dự Olympic quốc tế:

- 2010: V. Arutyunov (giải ba), I. Bazhov (giải nhất), V. Bragin (không tham dự vì chưa có hộ chiếu), E. Gorinov (giải nhất), R. Devyatov (giải nhất), V. Shmarov (giải nhất).
- 2011: A. Berdnikov (giải nhất), E. Gorinov (giải nhất), F. Ivlev (giải nhì), V. Mokin (giải nhì), A. Oblakova (giải ba), V. Omelyanenko (giải nhất), O. Tsarkov (giải ba), V. Shmarov (giải nhất). Không tham dự vì lý do kỹ thuật (chưa có hộ chiếu hoặc chưa liên lạc kịp): S. Grigoriev, A. Antropov, G. Kalachev, V. Bragin.

Trong bảng xếp hạng đồng đội không chính thức, đội tuyển đạt vị trí thứ II năm 2010 và vị trí thứ VI năm 2011. Trưởng đoàn: M. P. Zapletin, K. V. Semenov và N. A. Tolmachev.

Trận đấu toán diễn ra vào ngày Pythagoras 30.11.2010. Trận đấu do hội sinh viên đứng đầu là A. Popov tổ chức. Đội sinh viên năm thứ nhất gồm A. Berdnikov, F. Ivlev, N. Medved, A. Menshchikov, V. Mokin và V. Omelyanenko, còn đội giảng viên gồm A. Gaifullin, S. Gaifullin, A. Garber, V. Galatenko và O. German. Ban giám khảo: A. Skopenkov và N. Tolmachev. Đội sinh viên năm thứ nhất thắng.

## Chú thích

[^1]: Những người đề xuất các bài và các lời giải được trình bày (người đề xuất không nhất thiết là tác giả): I. Arzhantsev (2010-2, 3), V. Bogachev (2010-1, 2011-3, 5, MB-2, MB-5), V. Bragin (2010-5), S. Gaifullin (2010-3), A. Garber (MB-4, 2011-5), I. Grigoriev (2011-2, MB-1), A. Efimov (MB-4), A. Zaslavsky (2010-4, MB-3), F. Ivlev (MB-6), A. Klyachko (MB-7), S. Lando (MB-8), N. Nazarenko (MB-6), F. Petrov (2011-5), A. Peshnin (2010-3), V. Protasov (2011-1, 4, MB-6), A. Raigorodsky (2010-5), A. Skopenkov (MB-1, MB-7, MB-8). Các bài 2011-4 và 2011-5 được lấy từ sách. Tất cả các đề đều do V. I. Bogachev soạn.

## Tài liệu tham khảo

1. I. V. Arzhantsev, V. I. Bogachev, A. A. Zaslavsky, V. Yu. Protasov, A. M. Raigorodsky, A. B. Skopenkov. «Студенческие олимпиады мехмата МГУ» // *Математическое просвещение*, loạt 3, số 14, 2010, trang 225–234.
2. V. I. Bogachev, A. M. Raigorodsky, A. B. Skopenkov, N. A. Tolmachev. «Студенческие олимпиады и межкафедральный семинар на мехмате Московского государственного университета» // *Математическое просвещение*, loạt 3, số 12, 2008, trang 205–222.
3. V. Bragin, A. Klyachko, A. Skopenkov. *Когда любая группа из $$n$$ элементов циклическая?* 2011. arXiv:1108.5406v2.
4. I. Grigoriev. *Порождение перестановок транспозициями «длинных циклов»*.
5. I. Grigoriev. *Порождение перестановок циклами длины 3*. Bản thảo chưa công bố.
6. T. Oda, H. S. Park. *Linear Gale transforms and Gel'fand-Kapranov-Zelevinskij decompositions* // Tohoku Math. J. (2) 43 (1991), trang 375–399.
7. V. Yu. Protasov. «О двух велосипедистах и вишнёвой косточке» // *Квант*, 2008, № 3, trang 41–45.
8. A. Rukhovich. *On intersection of two embedded spheres in 3-space*. 2010. arXiv:1012.0925v5.

<p class="mp-credit">Nguồn: I. V. Arzhantsev, V. I. Bogachev, A. I. Garber, A. A. Zaslavsky, V. Yu. Protasov, A. B. Skopenkov, «Студенческие олимпиады мехмата МГУ 2010–2011 гг.», <em>Математическое просвещение</em> (Khai sáng Toán học), loạt 3, số 16, năm 2012, trang 214–227. MCCME. Bản dịch tiếng Việt.</p>
