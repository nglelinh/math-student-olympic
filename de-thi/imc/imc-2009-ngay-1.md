---
layout: page
title: "IMC 2009, ngày thi thứ nhất (25–30/7/2009, Budapest)"
lang: vi
permalink: /de-thi/imc/imc-2009-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2009, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 25–30/7/2009, Budapest, Hungary &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Giả sử $$f$$ và $$g$$ là các hàm thực trên đường thẳng thực và $$f(r) \leqslant g(r)$$ với mọi số hữu tỉ $$r$$. Điều đó có suy ra $$f(x) \leqslant g(x)$$ với mọi số thực $$x$$ không, nếu

a) $$f$$ và $$g$$ không giảm?

b) $$f$$ và $$g$$ liên tục?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$A$$, $$B$$ và $$C$$ là các ma trận vuông thực cùng cỡ, và giả sử $$A$$ khả nghịch. Chứng minh rằng nếu $$(A - B)C = BA^{-1}$$, thì $$C(A - B) = A^{-1}B$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Trong một thị trấn, cứ hai cư dân không phải bạn của nhau thì có chung một người bạn, và không có ai là bạn của tất cả những người còn lại. Đánh số các cư dân từ $$1$$ đến $$n$$ và gọi $$a_i$$ là số người bạn của cư dân thứ $$i$$. Giả sử rằng $$\sum_{i=1}^n a_i^2 = n^2 - n$$. Gọi $$k$$ là số cư dân nhỏ nhất (ít nhất bằng ba) có thể xếp ngồi quanh một bàn tròn sao cho hai người ngồi cạnh nhau bất kỳ đều là bạn của nhau. Xác định tất cả các giá trị có thể của $$k$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$p(z) = a_0 + a_1 z + a_2 z^2 + \cdots + a_n z^n$$ là một đa thức phức. Giả sử $$1 = c_0 \geqslant c_1 \geqslant \cdots \geqslant c_n \geqslant 0$$ là một dãy số thực lồi (tức là $$2c_k \leqslant c_{k-1} + c_{k+1}$$ với mọi $$k = 1, 2, \ldots, n - 1$$), và xét đa thức

$$
q(z) = c_0 a_0 + c_1 a_1 z + c_2 a_2 z^2 + \cdots + c_n a_n z^n.
$$

Chứng minh rằng

$$
\max_{\lvert z \rvert \leqslant 1} \lvert q(z) \rvert \leqslant \max_{\lvert z \rvert \leqslant 1} \lvert p(z) \rvert.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$n$$ là một số nguyên dương. Một *đơn hình $$n$$ chiều* ($$n$$-simplex) trong $$\mathbb{R}^n$$ được cho bởi $$n + 1$$ điểm $$P_0, P_1, \ldots, P_n$$, gọi là các *đỉnh* của nó, không cùng nằm trên một siêu phẳng. Với mỗi đơn hình $$n$$ chiều $$S$$, ta ký hiệu $$v(S)$$ là thể tích của $$S$$, và viết $$C(S)$$ là tâm của mặt cầu duy nhất đi qua tất cả các đỉnh của $$S$$.

Giả sử $$P$$ là một điểm nằm bên trong một đơn hình $$n$$ chiều $$S$$. Gọi $$S_i$$ là đơn hình $$n$$ chiều thu được từ $$S$$ bằng cách thay đỉnh thứ $$i$$ bởi $$P$$. Chứng minh rằng

$$
v(S_0) C(S_0) + v(S_1) C(S_1) + \cdots + v(S_n) C(S_n) = v(S) C(S).
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** a) Không. Phản ví dụ: có thể chọn $$f$$ và $$g$$ lần lượt là hàm đặc trưng của $$[\sqrt{3}, \infty)$$ và $$(\sqrt{3}, \infty)$$.

b) Có. Theo giả thiết, $$g - f$$ liên tục trên toàn bộ đường thẳng thực và không âm trên tập số hữu tỉ. Vì mọi số thực đều có thể thu được như giới hạn của một dãy số hữu tỉ, ta suy ra $$g - f$$ không âm trên toàn bộ đường thẳng thực.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Một phép tính trực tiếp cho thấy $$(A - B)C = BA^{-1}$$ tương đương với $$AC - BC - BA^{-1} + AA^{-1} = I$$, trong đó $$I$$ là ma trận đơn vị. Điều này tương đương với $$(A - B)(C + A^{-1}) = I$$. Do đó $$(A - B)^{-1} = C + A^{-1}$$, nghĩa là $$(C + A^{-1})(A - B) = I$$ cũng đúng. Khai triển đẳng thức này ta được điều phải chứng minh.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Định nghĩa đồ thị đơn vô hướng $$G$$ sao cho các đỉnh của $$G$$ là các cư dân của thị trấn và các cạnh của $$G$$ là các mối quan hệ bạn bè giữa các cư dân. Đặt $$V(G) = \{v_1, v_2, \ldots, v_n\}$$ là tập đỉnh của $$G$$; $$a_i$$ là bậc của $$v_i$$ với mọi $$i$$. Gọi $$E(G)$$ là tập cạnh của $$G$$. Theo ngôn ngữ này, bài toán yêu cầu xác định độ dài $$k$$ của chu trình ngắn nhất trong $$G$$.

Ta đếm số đường đi (walk) có độ dài $$2$$ trong $$G$$, tức là các bộ ba có thứ tự $$(v_i, v_j, v_l)$$ các đỉnh với $$v_i v_j, v_j v_l \in E(G)$$ (cho phép $$i = l$$). Với mỗi $$j$$ cố định, số bộ ba như vậy rõ ràng là $$a_j^2$$, nên tổng số là $$\sum_{i=1}^n a_i^2 = n^2 - n$$.

Bây giờ ta chỉ ra tồn tại một đơn ánh $$f$$ từ tập các cặp đỉnh phân biệt có thứ tự vào tập các đường đi độ dài $$2$$ này. Với $$v_i v_j \notin E(G)$$, đặt $$f(v_i, v_j) = (v_i, v_l, v_j)$$ với một chỉ số $$l$$ tùy ý sao cho $$v_i v_l, v_l v_j \in E(G)$$. Với $$v_i v_j \in E(G)$$, đặt $$f(v_i, v_j) = (v_i, v_j, v_i)$$. Ánh xạ $$f$$ là đơn ánh vì với $$i \neq l$$, bộ ba $$(v_i, v_j, v_l)$$ chỉ có thể là ảnh của $$(v_i, v_l)$$, còn với $$i = l$$, nó chỉ có thể là ảnh của $$(v_i, v_j)$$.

Vì số cặp đỉnh phân biệt có thứ tự là $$n^2 - n$$, ta có $$\sum_{i=1}^n a_i^2 \geqslant n^2 - n$$. Dấu bằng xảy ra khi và chỉ khi $$f$$ là song ánh, tức là với mọi $$i, j$$ có $$v_i v_j \notin E(G)$$ tồn tại duy nhất một $$l$$ sao cho $$v_i v_l, v_l v_j \in E(G)$$, và với mọi $$i, j$$ có $$v_i v_j \in E(G)$$ không tồn tại $$l$$ nào như vậy. Nói cách khác, khi và chỉ khi $$G$$ không chứa $$C_3$$ cũng không chứa $$C_4$$ (các chu trình độ dài $$3$$ hoặc $$4$$), tức là $$G$$ hoặc là một rừng (đồ thị không có chu trình) hoặc độ dài chu trình ngắn nhất của nó ít nhất là $$5$$.

Dễ kiểm tra rằng nếu hai đỉnh bất kỳ của một rừng được nối với nhau bởi một đường đi độ dài nhiều nhất là $$2$$, thì rừng đó là một hình sao (một đỉnh nối với tất cả các đỉnh còn lại bằng một cạnh). Nhưng $$G$$ có $$n$$ đỉnh và không có đỉnh nào có bậc $$n - 1$$. Do đó $$G$$ không phải là rừng, nên nó có chu trình. Mặt khác, nếu độ dài của một chu trình $$C$$ trong $$G$$ ít nhất là $$6$$, thì tồn tại hai đỉnh trên $$C$$ sao cho cả hai cung của $$C$$ nối chúng đều có độ dài lớn hơn $$2$$. Khi đó tồn tại một đường đi nối chúng ngắn hơn cả hai cung đó. Thay một trong hai cung bằng đường đi này, ta được một chu trình đóng ngắn hơn $$C$$. Do đó độ dài của chu trình ngắn nhất là $$5$$.

Cuối cùng, ta phải lưu ý rằng tồn tại ít nhất một đồ thị $$G$$ thỏa mãn các tính chất đã cho — chẳng hạn chính chu trình $$C_5$$ thỏa mãn các điều kiện. Vậy $$5$$ là giá trị duy nhất có thể của $$k$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Các đa thức $$p$$ và $$q$$ chỉnh hình trên toàn mặt phẳng phức, nên theo nguyên lý cực đại, $$\max_{\lvert z \rvert \leqslant 1} \lvert q(z) \rvert = \max_{\lvert z \rvert = 1} \lvert q(z) \rvert$$, và tương tự đối với $$p$$. Ký hiệu $$M_f = \max_{\lvert z \rvert = 1} \lvert f(z) \rvert$$ với mọi hàm chỉnh hình $$f$$. Do đó chỉ cần chứng minh $$M_q \leqslant M_p$$.

Trước hết, lưu ý rằng ta có thể giả sử $$c_n = 0$$. Thật vậy, nếu $$c_n = 1$$ thì $$p = q$$ và khẳng định là hiển nhiên; ngược lại, $$q(z) = c_n p(z) + (1 - c_n) r(z)$$, trong đó $$r(z) = \sum_{j=0}^n \frac{c_j - c_n}{1 - c_n} a_j z^j$$. Dãy $$c'_j = \frac{c_j - c_n}{1 - c_n}$$ cũng thỏa mãn các điều kiện đã cho (nó là một biến đổi tuyến tính dương của dãy $$c_n$$ với $$c'_0 = 1$$), và có thêm $$c'_n = 0$$, nên ta thu được $$M_r \leqslant M_p$$. Điều đó là đủ vì $$M_q = \lvert q(z_0) \rvert \leqslant c_n \lvert p(z_0) \rvert + (1 - c_n) \lvert r(z_0) \rvert \leqslant c_n M_p + (1 - c_n) M_r \leqslant M_p$$.

Sử dụng công thức Cauchy, ta có thể biểu diễn các hệ số $$a_j$$ của $$p$$ qua các giá trị của nó trên đường tròn định hướng dương $$S = \{\lvert z \rvert = 1\}$$:

$$
a_j = \frac{1}{2\pi i} \int_S \frac{p(z)}{z^{j+1}} \,\mathrm{d}z = \frac{1}{2\pi} \int_S \frac{p(z)}{z^j} \lvert \mathrm{d}z \rvert
$$

với $$0 \leqslant j \leqslant n$$, và với các $$j$$ khác thì

$$
\int_S \frac{p(z)}{z^j} \lvert \mathrm{d}z \rvert = 0.
$$

Sử dụng các đẳng thức này để thu được một công thức mới cho $$q$$, chỉ dùng các giá trị của $$p$$ trên $$S$$:

$$
2\pi \cdot q(w) = \sum_{j=0}^n c_j \left(\int_S p(z) z^{-j} \lvert \mathrm{d}z \rvert\right) w^j.
$$

Ta có thể đổi thứ tự lấy tổng và lấy tích phân (các điều kiện đủ hiển nhiên được thỏa mãn):

$$
2\pi \cdot q(w) = \int_S \left(\sum_{j=0}^n c_j (w/z)^j\right) p(z) \lvert \mathrm{d}z \rvert.
$$

Sẽ rất tiện nếu nhân tích phân (tổng trong ngoặc) là số thực. Điều này dễ dàng đạt được — với $$-n \leqslant j \leqslant -1$$, ta có thể cộng thêm các số hạng liên hợp vì theo nhận xét trên chúng đều bằng $$0$$:

$$
2\pi \cdot q(w) = \sum_{j=0}^n c_j \left(\int_S p(z) z^{-j} \lvert \mathrm{d}z \rvert\right) w^j = \sum_{j=-n}^n c_{\lvert j \rvert} \left(\int_S p(z) z^{-j} \lvert \mathrm{d}z \rvert\right) w^j,
$$

$$
2\pi \cdot q(w) = \int_S \left(\sum_{j=-n}^n c_{\lvert j \rvert} (w/z)^j\right) p(z) \lvert \mathrm{d}z \rvert = \int_S K(w/z) p(z) \lvert \mathrm{d}z \rvert,
$$

trong đó

$$
K(u) = \sum_{j=-n}^n c_{\lvert j \rvert} u^j = c_0 + 2 \sum_{j=1}^n c_j \operatorname{Re}(u^j)
$$

với $$u \in S$$.

Ta xét hàm $$K(u)$$. Đây là một hàm thực. Lại từ công thức Cauchy, $$\int_S K(u) \lvert \mathrm{d}u \rvert = 2\pi c_0 = 2\pi$$. Nếu $$\int_S \lvert K(u) \rvert \lvert \mathrm{d}u \rvert = 2\pi$$ vẫn đúng (lấy giá trị tuyệt đối không làm tăng tích phân), thì với mọi $$w$$:

$$
2\pi \lvert q(w) \rvert = \left\lvert \int_S K(w/z) p(z) \lvert \mathrm{d}z \rvert \right\rvert \leqslant \int_S \lvert K(w/z) \rvert \cdot \lvert p(z) \rvert \lvert \mathrm{d}z \rvert \leqslant M_p \int_S \lvert K(u) \rvert \lvert \mathrm{d}u \rvert = 2\pi M_p;
$$

điều này sẽ kết thúc chứng minh. Do đó chỉ cần chứng minh $$\int_S \lvert K(u) \rvert \lvert \mathrm{d}u \rvert = \int_S K(u) \lvert \mathrm{d}u \rvert$$, tức là $$K$$ không âm.

Bây giờ ta phân tích $$K$$ thành một tổng bằng cách dùng các điều kiện đã cho của các số $$c_j$$ (kể cả $$c_n = 0$$). Đặt $$d_k = c_{k-1} - 2c_k + c_{k+1}$$ với $$k = 1, \ldots, n$$ (quy ước $$c_{n+1} = 0$$); ta biết rằng $$d_k \geqslant 0$$. Đặt $$F_k(u) = \sum_{j=-k+1}^{k-1} (k - \lvert j \rvert) u^j$$. Khi đó $$K(u) = \sum_{k=1}^n d_k F_k(u)$$ bằng quy nạp đơn giản (biểu diễn hình học: phần dưới đồ thị gấp khúc $$c_{\lvert j \rvert}$$ được phân rã thành tổng các tam giác có dạng $$d_k F_k$$). Do đó chỉ cần chứng minh rằng $$F_k(u)$$ là số thực và $$F_k(u) \geqslant 0$$ với $$u \in S$$. Điều này khá quen thuộc (vì $$\frac{F_k}{k}$$ là nhân Fejér) và rất dễ chứng minh:

$$
\begin{aligned}
F_k(u) &= (1 + u + u^2 + \cdots + u^{k-1})(1 + u^{-1} + u^{-2} + \cdots + u^{-(k-1)}) \\
&= (1 + u + u^2 + \cdots + u^{k-1}) \overline{(1 + u + u^2 + \cdots + u^{k-1})} \\
&= \lvert 1 + u + u^2 + \cdots + u^{k-1} \rvert^2 \geqslant 0.
\end{aligned}
$$

Điều này hoàn tất chứng minh.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*(Ghi chú: trong lời giải chính thức dưới đây, tâm mặt cầu ngoại tiếp được ký hiệu là $$O(S)$$, tức là $$C(S)$$ trong đề bài.)*

**Lời giải 1.** Ta sẽ chứng minh bằng quy nạp theo $$n$$, bắt đầu từ $$n = 1$$. Trong trường hợp đó ta có một đoạn thẳng $$[a, b]$$ với một điểm $$p \in (a, b)$$, và ta cần kiểm tra

$$
(b - p) \frac{b + p}{2} + (p - a) \frac{p + a}{2} = (b - a) \frac{b + a}{2},
$$

điều này hiển nhiên đúng.

Bây giờ giả sử kết quả đúng với $$n - 1$$ và chứng minh cho $$n$$. Ta cần chứng minh rằng điểm

$$
X = \sum_{j=0}^n \frac{v(S_j)}{v(S)} O(S_j)
$$

cách đều tất cả các điểm $$P_0, P_1, \ldots, P_n$$. Lấy $$i \in \{0, 1, 2, \ldots, n\}$$ và định nghĩa các tập $$M_i = \{P_0, P_1, \ldots, P_{i-1}, P_{i+1}, \ldots, P_n\}$$. Tập tất cả các điểm cách đều mọi điểm trong $$M_i$$ là một đường thẳng $$h_i$$ vuông góc với siêu phẳng $$E_i$$ xác định bởi các điểm trong $$M_i$$. Ta sẽ chứng minh rằng $$X$$ nằm trên mọi $$h_i$$. Để làm vậy, cố định một chỉ số $$i$$ và nhận xét rằng

$$
X = \frac{v(S_i)}{v(S)} O(S_i) + \frac{v(S) - v(S_i)}{v(S)} \cdot \underbrace{\sum_{j \neq i} \frac{v(S_j)}{v(S) - v(S_i)} O(S_j)}_{Y}
$$

và $$O(S_i)$$ nằm trên $$h_i$$, nên chỉ cần chứng minh $$Y$$ nằm trên $$h_i$$.

Một ánh xạ $$f : \mathbb{R}_{>0} \to \mathbb{R}^n$$ được gọi là *afin* nếu tồn tại các điểm $$A, B \in \mathbb{R}^n$$ sao cho $$f(\lambda) = \lambda A + (1 - \lambda) B$$. Xét tia $$g$$ bắt đầu từ $$P_i$$ và đi qua $$P$$. Với $$\lambda > 0$$, đặt $$P_\lambda = (1 - \lambda) P + \lambda P_i$$, sao cho $$P_\lambda$$ là một hàm afin mô tả các điểm của $$g$$. Với mỗi $$\lambda$$, gọi $$S_j^\lambda$$ là đơn hình $$n$$ chiều thu được từ $$S$$ bằng cách thay đỉnh thứ $$j$$ bởi $$P_\lambda$$. Điểm $$O(S_j^\lambda)$$ là giao điểm của đường thẳng cố định $$h_j$$ với siêu phẳng vuông góc với $$g$$ và đi qua trung điểm đoạn thẳng $$\overline{P_i P_\lambda}$$, vốn được cho bởi một hàm afin. Điều này suy ra $$O(S_j^\lambda)$$ cũng là một hàm afin. Viết $$\varphi_j = \frac{v(S_j)}{v(S) - v(S_i)}$$, khi đó

$$
Y_\lambda = \sum_{j \neq i} \varphi_j O(S_j^\lambda)
$$

là một hàm afin. Ta muốn chứng minh $$Y_\lambda \in h_i$$ với mọi $$\lambda$$ (sau đó chọn $$\lambda = 1$$ ta được điều phải chứng minh). Chỉ cần chứng minh điều này cho hai giá trị phân biệt của $$\lambda$$.

Gọi $$Z$$ là giao điểm của $$g$$ với mặt cầu đi qua các đỉnh của $$S$$; khi đó $$Z = P_\lambda$$ với một $$\lambda > 0$$ thích hợp, và ta có $$O(S_j^\lambda) = O(S)$$ với mọi $$j$$, nên $$Y_\lambda = O(S) \in h_i$$. Bây giờ gọi $$Q$$ là giao điểm của $$g$$ với siêu phẳng $$E_i$$; khi đó $$Q = P_\lambda$$ với một $$\lambda > 0$$ nào đó, và $$Q$$ khác $$Z$$. Định nghĩa $$T$$ là đơn hình $$(n - 1)$$ chiều có tập đỉnh $$M_i$$, và gọi $$T_j$$ là đơn hình $$(n - 1)$$ chiều thu được từ $$T$$ bằng cách thay đỉnh $$P_j$$ bởi $$Q$$. Nếu viết $$v'$$ cho thể tích của các đơn hình $$(n - 1)$$ chiều trong siêu phẳng $$E_i$$, thì

$$
\frac{v'(T_j)}{v'(T)} = \frac{v(S_j^\lambda)}{v(S)} = \frac{v(S_j^\lambda)}{\sum_{k \neq i} v(S_k^\lambda)} = \frac{\lambda v(S_j)}{\sum_{k \neq i} \lambda v(S_k)} = \frac{v(S_j)}{v(S) - v(S_i)} = \varphi_j.
$$

Nếu $$p$$ là phép chiếu vuông góc lên $$E_i$$ thì $$p(O(S_j^\lambda)) = O(T_j)$$, nên $$p(Y_\lambda) = \sum_{j \neq i} \varphi_j O(T_j)$$ bằng $$O(T)$$ theo giả thiết quy nạp, suy ra $$Y_\lambda \in p^{-1}(O(T)) = h_i$$, và ta có điều phải chứng minh.

**Lời giải 2.** Với $$n = 1$$, khẳng định được kiểm tra dễ dàng.

Giả sử $$n \geqslant 2$$. Ký hiệu $$O(S_j) - O(S)$$ là $$q_j$$ và $$P_j - P$$ là $$p_j$$. Với mọi $$j$$ và $$k$$ phân biệt trong $$\{0, \ldots, n\}$$, điểm $$O(S_j)$$ nằm trên một siêu phẳng vuông góc với $$p_k$$ và $$P_j$$ nằm trên một siêu phẳng vuông góc với $$q_k$$. Do đó ta có

$$
\begin{cases}
\langle p_i, q_j - q_k \rangle = 0 \\
\langle q_i, p_j - p_k \rangle = 0
\end{cases}
$$

với mọi $$j \neq i \neq k$$. Điều này có nghĩa giá trị $$\langle p_i, q_j \rangle$$ không phụ thuộc vào $$j$$ chừng nào $$j \neq i$$, ký hiệu giá trị này là $$\lambda_i$$. Tương tự, $$\langle q_i, p_j \rangle = \mu_i$$ với một số $$\mu_i$$ nào đó. Vì $$n \geqslant 2$$, các đẳng thức này suy ra tất cả các giá trị $$\lambda_i$$ và $$\mu_i$$ đều bằng nhau, đặc biệt $$\langle p_i, q_j \rangle = \langle p_j, q_i \rangle$$ với mọi $$i$$ và $$j$$.

Ta khẳng định rằng với các $$p_i$$ và $$q_i$$ như vậy, các thể tích

$$
V_j = \lvert \det(p_0, \ldots, p_{j-1}, p_{j+1}, \ldots, p_n) \rvert
$$

và

$$
W_j = \lvert \det(q_0, \ldots, q_{j-1}, q_{j+1}, \ldots, q_n) \rvert
$$

tỉ lệ với nhau. Thật vậy, trước hết giả sử $$p_0, \ldots, p_{n-1}$$ và $$q_0, \ldots, q_{n-1}$$ là các cơ sở của $$\mathbb{R}^n$$, khi đó ta có

$$
\begin{aligned}
V_j &= \frac{1}{\lvert \det(q_0, \ldots, q_{n-1}) \rvert} \left\lvert \det\Bigl((\langle p_k, q_l \rangle)_{\substack{k \neq j \\ l < n}}\Bigr) \right\rvert \\
&= \frac{1}{\lvert \det(q_0, \ldots, q_{n-1}) \rvert} \left\lvert \det\Bigl((\langle p_k, q_l \rangle)_{\substack{l \neq j \\ k < n}}\Bigr) \right\rvert = \left\lvert \frac{\det(p_0, \ldots, p_{n-1})}{\det(q_0, \ldots, q_{n-1})} \right\rvert W_j.
\end{aligned}
$$

Nếu giả thiết này không đúng sau bất kỳ phép đánh số lại nào của các vectơ $$p_i$$ và $$q_i$$, thì cả $$p_i$$ và $$q_i$$ đều sinh ra một không gian con có số chiều nhiều nhất $$n - 1$$ và tất cả các thể tích đều bằng $$0$$.

Cuối cùng, rõ ràng $$\sum q_j W_j / \det(q_0, \ldots, q_n) = 0$$: trọng số của $$q_j$$ là chiều cao từ $$0$$ đến siêu phẳng sinh bởi các vectơ $$q_k$$ còn lại chia cho chiều cao từ $$q_j$$ đến cùng siêu phẳng đó, nên tổng này song song với tất cả các mặt của đơn hình sinh bởi $$q_0, \ldots, q_n$$. Theo lập luận trên, ta có thể thay các trọng số bằng bộ trọng số tỉ lệ $$V_j / \det(p_0, \ldots, p_n)$$ và tổng vẫn bằng $$0$$. Tức là,

$$
\begin{aligned}
0 &= \sum q_j \frac{V_j}{\det(p_0, \ldots, p_n)} = \sum (O(S_j) - O(S)) \frac{v(S_j)}{v(S)} \\
&= \frac{1}{v(S)} \left(\sum O(S_j) v(S_j) - O(S) \sum v(S_j)\right) = \frac{1}{v(S)} \left(\sum O(S_j) v(S_j) - O(S) v(S)\right),
\end{aligned}
$$

đ.p.c.m.
</details>

<p class="mp-credit">Nguồn: IMC 2009, Budapest, Hungary, Day 1, July 25–30, 2009, Problems and Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
