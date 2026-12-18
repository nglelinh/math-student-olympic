---
layout: page
title: "Olympic Đại số sinh viên lần thứ XIV trên Mechmat MGU, 7/12/2019"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2019/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2019</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài, kèm lời giải
      <br><span lang="ru">Четырнадцатая студенческая олимпиада по алгебре на мехмате МГУ, 7 декабря 2019 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi gồm 8 bài. Bản lời giải in lại đề của từng bài, ghi người đề xuất bài, rồi trình bày lời giải.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Ta gọi một phần tử của một ma trận vuông là *phần tử quan trọng* nếu có thể thay đổi định thức của ma trận đó bằng cách chỉ thay đổi phần tử này.

a) Có tồn tại ma trận thực cỡ $$100 \times 100$$ chứa đúng hai phần tử quan trọng không?

b) Có bao nhiêu ma trận cỡ $$6 \times 6$$ trên $$\mathbb{Z}_2$$ ($$= \mathbb{F}_2$$) chứa đúng năm phần tử quan trọng?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Ta gọi là *căn của một hoán vị* tất cả các hoán vị mà bình phương bằng hoán vị đã cho.

a) Với những số tự nhiên $$k$$ nào thì tồn tại một hoán vị (trong một nhóm đối xứng hữu hạn $$S_n$$ nào đó) sao cho từ nó có đúng $$k$$ căn khác nhau?

b) Có đúng là đối với mọi hoán vị trong $$S_n$$, số căn của nó không vượt quá số căn của hoán vị đồng nhất không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Tập hợp tất cả các giá trị của một đa thức hai biến với hệ số thực có thể là tập hợp tất cả các số dương không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Sinh viên Dvorechkin khẳng định rằng các vectơ thực $$v_1, \ldots, v_k$$ là độc lập tuyến tính nếu từ đẳng thức $$\sum \lambda_i v_i = 0$$ (trong đó $$\lambda_i \in \mathbb{R}$$) suy ra $$\sum \lambda_i = 0$$. Có thể có một tập hữu hạn gồm các vectơ chứa ít cơ sở hơn số $$\mathbb{D}$$-cơ sở (tức là các tập con độc lập tuyến tính theo nghĩa của Dvorechkin và cực đại theo quan hệ bao hàm) không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Chứng minh rằng số các nhóm hữu hạn không đẳng cấu, chứa ít hơn một triệu lớp liên hợp, là hữu hạn.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Chứng minh rằng trong mỗi nhóm hữu hạn không đơn vị đều có một phần tử không liên hợp với bình phương của nó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Chứng minh rằng một ma trận khả nghịch $$A$$ đồng dạng (trong $$\mathbf{GL}_n(\mathbb{R})$$) với một ma trận trực giao khi và chỉ khi $$A^m = E$$ với một số tự nhiên $$m$$ nào đó. Khẳng định tương tự cho các ma trận có phần tử hữu tỉ có đúng không? ($$E$$ là ma trận đơn vị.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Có tồn tại một tập vô hạn gồm các ma trận vuông thực khả nghịch sao cho tổng của hai ma trận khác nhau bất kỳ trong tập đó là ma trận suy biến không?
</div>


## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: A. L. Kanunnikov và A. A. Klyachko.*

**Lời giải.** a) Có (với mọi kích thước, bắt đầu từ hai nhân hai):

$$
\begin{pmatrix}
\boxed{0} & \boxed{0} & 0 & 0 & 0 & 0 \\
1 & 1 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 0 \\
0 & 0 & 0 & 0 & 0 & 1
\end{pmatrix}.
$$

<figure class="thtt-fig">
  <img src="{{ '/public/mechmat-mgu/figures/alg2019-bai1-ma-tran.svg' | relative_url }}" alt="Bài 1a — ma trận cỡ 6 × 6 có đúng hai phần tử quan trọng, hai số 0 ở hàng đầu được đóng khung">
  <figcaption>Ma trận trong lời giải bài 1a (vẽ lại theo bản gốc); hai số 0 được đóng khung là hai phần tử quan trọng.</figcaption>
</figure>


b) Đáp số cũng là: $$72 \cdot 31 \cdot 30 \cdot 28 \cdot 24 \cdot 16$$. Để tin điều này, trước hết ta chứng minh khẳng định sau.

**Khẳng định 1.** *Cho ma trận $$A \in \mathrm{M}_n(K)$$, trong đó $$K$$ là một trường và $$n \geqslant 3$$, chứa đúng $$p$$ phần tử quan trọng, với $$p$$ là một số nguyên tố sao cho $$p < n$$. Khi đó $$\operatorname{rank} A = n - 1$$, trong ma trận $$A$$ có một hàng không hoặc một cột không, và tất cả các phần tử quan trọng nằm trong hàng đó (trong cột đó).*

**Chứng minh.** Vì như $$p < n$$, nên trong $$A$$ có một hàng gồm các phần tử không quan trọng. Hàng này tương ứng với một hàng của ma trận phụ hợp $$\hat{A}$$ (gồm các phần bù đại số của các phần tử của ma trận $$A$$), và hàng đó bằng không, vì $$\operatorname{rank} \hat{A} < n$$. Do đó, $$\operatorname{rank} A = n - 1$$ (nếu các phần bù đại số bằng không), từ đó $$\operatorname{rank} \hat{A} = 1$$. Số các phần tử quan trọng của ma trận phụ hợp bằng một số nguyên tố lẻ, nên nó nằm hẳn trong một hàng hoặc trong một cột (nếu không thì đã có hai hàng hoặc hai cột không chứa phần tử không, và hai hàng hoặc hai cột như vậy là bội của nhau). Nếu không giảm tổng quát, ta có thể coi rằng chúng nằm trong hàng thứ nhất (hàng này phải là hàng khác không và không chứa số không).

Gạch bỏ hàng thứ nhất của ma trận $$A$$ và $$i$$-cột của nó với $$i = 1, \ldots, n$$, ta được tất cả các phần phụ cấp $$n - 1$$ khác không (vì trong hàng thứ $$i$$ đã có một phần tử quan trọng). Do đó chỉ có một cơ sở hàng của ma trận $$A$$, đó là tất cả các hàng trừ hàng thứ nhất. Từ đó suy ra hàng thứ nhất là hàng không, và khẳng định được chứng minh.

Giả sử $$K = \mathbb{Z}_2$$ và $$n = p + 1$$ trong các điều kiện của khẳng định 1. Ta đếm số ma trận như vậy. Vị trí của các phần tử quan trọng được chọn theo $$2(p + 1)^2$$ cách: số thứ tự của hàng hoặc của cột ($$2(p + 1)$$ cách) và số thứ tự của phần tử duy nhất không quan trọng trong hàng/cột đã chọn ($$p + 1$$ cách). Gọi $$a_{11}, \ldots, a_{1p}$$ là các phần tử quan trọng và $$\overline{A}$$ là ma trận thu được từ $$A$$ bằng cách xóa hàng thứ nhất, $$a_{1}, \ldots, a_{p+1}$$ là các cột của ma trận $$\overline{A}$$. Khi đó $$\operatorname{rank}\,(a_{1}, \ldots, a_{p+1}) \setminus \{a_i\} = p$$ với mọi $$i = 1, \ldots, p$$ và $$\operatorname{rank}\,\{a_{1}, \ldots, a_p\} = p - 1$$. Điều này tương đương với việc:

1) các cột $$a_{2}, \ldots, a_{p+1}$$ độc lập tuyến tính;

2) cột $$a_{1}$$ được biểu diễn qua $$a_{2}, \ldots, a_p$$, nhưng không được biểu diễn qua một số cột ít hơn, tức là, với điều kiện 1, $$a_{1} \ne 0$$, nên $$K = \mathbb{Z}_2$$, $$a_{1} = a_{2} + \ldots + a_p$$.

Như vậy, số các ma trận suy biến như thế bằng $$\lvert \mathbf{GL}_p(\mathbb{Z}_2)\rvert $$. Đáp số cuối cùng:

$$
2(p + 1)^2\,\lvert \mathbf{GL}_p(\mathbb{Z}_2)\rvert  = 2(p + 1)^2 (2^p - 1)(2^p - 2) \ldots (2^p - 2^{p-1}).
$$

Còn lại là thay $$p = 5$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: S. A. Gaifullin.*

**Lời giải.** Ở câu a) đáp số là tập $$\{1\} \cup 2\mathbb{N}$$. Đơn vị hiển nhiên là số căn của hoán vị đồng nhất trong $$S_2$$. Còn số chẵn $$2k$$ là số căn của tích hai chu trình độc lập độ dài $$k$$ trong $$S_{2k}$$:

$$
(1\ 2\ \ldots\ k)(k + 1\ k + 2\ \ldots\ 2k).
$$

Thật vậy, tất cả các căn của tích này là các chu trình sau đây có độ dài $$2k$$:

$$
(1\ k + 1\ 2\ k + 2\ \ldots\ k\ 2k),\ (1\ k + 2\ 2\ k + 3\ \ldots\ k\ k + 1),\ (1\ k + 3\ 2\ k + 4\ \ldots\ k\ k + 2),\ \ldots,\ (1\ 2k\ 2\ k + 1\ \ldots\ k\ 2k - 1).
$$

Bây giờ ta chứng minh rằng

*một số lẻ lớn hơn đơn vị không thể là số căn của một phần tử $$g$$ nào đó trong một nhóm $$G$$.*

Thật vậy, nếu tất cả các căn đều giao hoán với $$g$$, thì có một phần tử $$c$$ trong tâm của bộ phận hóa $$C(g)$$ của phần tử $$g$$. Nếu thứ tự của nhóm $$C(g)$$ là lẻ, thì từ một phần tử bất kỳ của nhóm này căn được lấy một cách duy nhất. Nếu $$\lvert C(g)\rvert $$ là chẵn, thì theo bổ đề Cauchy (hay theo định lý Sylow, nếu muốn) trong $$C(g)$$ có một phần tử $$d$$ cấp hai.\*) Điều này cho phép xây dựng ánh xạ $$f$$ sau đây trên tập $$\sqrt{g} \stackrel{\text{def}}{=} \{x \in G \mid x^2 = g\}$$ các căn của $$g$$ vào chính nó:

$$
f(x) = \begin{cases} dxd^{-1}, & \text{nếu } dx \ne xd; \\ dx, & \text{nếu } dx = xd. \end{cases}
$$

Rõ ràng đây là một phép đối hợp, tức là $$f(f(x)) = x$$ luôn đúng, và nó không có điểm bất động, tức là $$f(x)$$ không bao giờ bằng $$x$$. Từ đó suy ra số phần tử của tập $$\sqrt{g}$$ là chẵn.

Ở câu b) đáp số là **Có**. Điều này suy ra ngay từ sự kiện sau.

**Sự kiện.** *Với mọi hoán vị $$\sigma \in S_n$$, ánh xạ $$f\colon (i_1\ i_2\ \ldots)(j_1\ j_2\ \ldots) \ldots \mapsto (i_1\ i_2)(j_1\ j_2) \ldots$$, trong đó $$i_1 = \min\{i_s\}$$, $$j_1 = \min\{j_s\}$$, $$\ldots$$, là một ánh xạ đơn ánh từ $$\sqrt{\sigma}$$ vào $$\sqrt{e}$$.*

**Chứng minh.** Nếu $$\alpha^2 = \sigma$$ và $$f(\alpha) = (i_1\ i_2)(j_1\ j_2) \ldots$$, thì hoán vị $$\alpha$$ nhất thiết có dạng

$$
\bigl(i_1\ i_2\ \sigma(i_1)\ \sigma(i_2)\ \sigma^2(i_1)\ \sigma^2(i_2)\ \sigma^3(i_1)\ \sigma^3(i_2)\ \ldots\bigr)\bigl(j_1\ j_2\ \sigma(j_1)\ \sigma(j_2)\ \sigma^2(j_1)\ \sigma^2(j_2)\ \sigma^3(j_1)\ \sigma^3(j_2)\ \ldots\bigr) \ldots
$$

**Một lời giải khác cho câu a)** (dẫn đến việc đếm tường minh số căn của một hoán vị). Với $$\sigma \in S_n$$ ta ký hiệu $$\sqrt{\sigma} = \{\tau \in S_n \mid \tau^2 = \sigma\}$$. Gọi $$f(m, i)$$ là số căn của các hoán vị thuộc $$m$$ chu trình độc lập có độ dài $$i$$.

1. Nếu $$\tau$$ là một chu trình độ dài lẻ $$2j - 1$$, thì $$\tau^2$$ là một chu trình cùng độ dài, và $$\tau$$ được khôi phục duy nhất từ $$\tau^2$$: $$\tau = (\tau^2)^j$$. Vì các chu trình độ dài chẵn không phải là bình phương, nên

$$
f(1, i) = \begin{cases} 0 & \text{nếu } i \text{ chẵn} \\ 1 & \text{nếu } i \text{ lẻ}. \end{cases} \tag{1}
$$

2. Nếu $$\tau$$ là một chu trình độ dài chẵn $$2j$$, thì $$\tau^2$$ là tích của hai chu trình độ dài $$j$$, và bình phương của đúng $$j$$ chu trình cho $$\tau^2 = (p_1 \ldots p_j)(q_1 \ldots q_j)$$: $$(p_1 q_{i+1} p_2 q_{i+2} \ldots p_j q_{i+j})$$, $$i \in \mathbb{Z}_j$$. Ngoài ra, khi $$j$$ lẻ thì bình phương còn bằng $$\tau^2$$ của một hoán vị nữa là $$\tau^2\colon \sqrt{(p_1 \ldots p_j)}\sqrt{(q_1 \ldots q_j)}$$. Như vậy,

$$
f(2, i) = f(1, i) + i. \tag{2}
$$

3. Gọi $$\sigma = c_1 \ldots c_m$$, trong đó $$c_1, \ldots, c_m$$ là các chu trình độc lập độ dài $$i$$, và $$\tau^2 = \sigma$$. Khi đó hoặc $$c_1$$ là bình phương của một chu trình nào đó trong $$\tau$$ (điều này chỉ có thể khi $$i$$ lẻ), khi đó $$\tau \in \sqrt{c_1}\sqrt{c_2 \ldots c_m}$$, hoặc với một $$k = 2, \ldots, m$$ nào đó tích $$c_1 c_k$$ là bình phương của một chu trình $$C$$ nào đó trong $$\tau$$, khi đó $$\tau C^{-1} \in \sqrt{c_2 \ldots \hat{c}_k \ldots c_m}$$, và $$C$$ có thể chọn theo $$i$$ cách theo mục 2. Như vậy,

$$
f(m, i) = f(1, i)\, f(m - 1, i) + (m - 1) i \underbrace{f(m - 2, i)}_{1 \text{ nếu } m = 2}. \tag{3}
$$

4. Với một hoán vị bất kỳ $$\sigma$$ ta ký hiệu qua $$\sigma_i$$ hoán vị của tất cả các chu trình độc lập có độ dài $$i$$ trong phân tích của $$\sigma$$, và qua $$X_i$$ tập các phần tử của các chu trình đó. Ta nhấn mạnh rằng $$\sigma_i$$ được hiểu là hoán vị có miền xác định $$X_i$$, $$\{1, \ldots, n\} = X_1 \sqcup X_2 \sqcup \ldots$$, $$\lvert X_i\rvert  = m_i i$$. Vì khi lấy căn của $$\sigma$$ thì các chu trình thuộc các $$\sigma_i$$ khác nhau không trộn lẫn với nhau, nên

$$
\sqrt{\sigma} = \prod_i \sqrt{\sigma_i} \implies \lvert \sqrt{\sigma}\rvert  = \prod_i \lvert \sqrt{\sigma_i}\rvert  = \prod_i f(m_i, i).
$$

Từ (1), (2) và (3) ta được:

$$
f(2, i) = f(1, i) + i \,\vdots\, 2 \Rightarrow f(3, i) = f(1, i) f(2, i) + 2 i f(1, i) \,\vdots\, 2 \Longrightarrow f(m, i) \,\vdots\, 2 \text{ khi } m \geqslant 4.
$$

Mặt khác, $$f(1, 1) = 1$$ và $$f(2, 2) = 2j$$. Do đó, khi $$\sigma$$ chạy qua tất cả các hoán vị chẵn, $$\lvert \sqrt{\sigma}\rvert $$ chạy qua $$\{1\} \cup 2\mathbb{N}$$.

\* Với những ai chưa biết bổ đề Cauchy hay định lý Sylow, ta đề nghị tự chứng minh sự kiện sơ cấp sau: *nếu từ một hoán vị $$\sigma$$ lấy được căn theo nhiều cách, thì sẽ tìm được một hoán vị $$d$$ cấp hai giao hoán với hoán vị $$\sigma$$*. Ngay bên dưới có thể tìm thấy một lời giải khác của bài toán này.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: A. L. Kanunnikov.* (Bài toán cũ hơn. Một số phát triển của chủ đề này có thể tìm thấy ở đây: https://mathoverflow.net/q/38019/24165.)

**Lời giải.** Có: $$(1 - xy)^2 + x^2$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Không, không thể, vì

*mỗi $$\mathbb{D}$$-cơ sở chứa ít nhất một cơ sở; và mỗi cơ sở nằm trong đúng một $$\mathbb{D}$$-cơ sở.*

Cả hai khẳng định này suy ra từ việc tính độc lập tuyến tính được bảo toàn khi thêm vào một tập các vectơ $$(v_1, \ldots, v_k)$$ một vectơ được biểu diễn qua $$v_1, \ldots, v_k$$.

Để chứng minh khẳng định thứ hai, ta lấy một cơ sở bất kỳ $$B$$ trong tập vectơ $$X$$ và chứng minh rằng tập các vectơ có tổng các tọa độ bằng đơn vị $$D = \left\{ x \in X \ \mid  \ x = \sum_{b \in B} \lambda_{b,x} b,\ \sum_{b \in B} \lambda_{b,x} = 1  \right\}$$ là $$\mathbb{D}$$-cơ sở duy nhất của tập $$X$$ chứa $$B$$. Thật vậy, tập hợp $$D$$ là độc lập $$\mathbb{D}$$-tuyến tính: nếu $$\sum_{d \in D} \mu_d d = 0$$, thì $$\sum_{d \in D} \mu_d \lambda_{b,d} = 0$$ đối với mọi $$b \in B$$ và do đó,

$$
0 = \sum_{b \in B} \sum_{d \in D} \mu_d \lambda_{b,d} = \sum_{d \in D} \mu_d \sum_{b \in B} \lambda_{b,d} = \sum_{d \in D} \mu_d, \qquad \text{điều phải chứng minh}.
$$

Mặt khác, mọi tập vectơ độc lập $$\mathbb{D}$$-tuyến tính trong $$X$$ và chứa $$B$$ đều phải nằm trong $$D$$, vì nếu $$x = \sum_{b \in B} \lambda_{b,x} b$$ và $$\sum_{b \in B} \lambda_{b,x} 
e 1$$, thì đẳng thức $$x - \sum_{b \in B} \lambda_{b,x} b = 0$$ cho thấy mọi tập vectơ chứa $$B \cup \{x\}$$ đều phụ thuộc $$\mathbb{D}$$-tuyến tính.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: A. A. Klyachko.* (Thực ra sự kiện rộng hơn đã được biết đến từ lâu: https://groupprops.subwiki.org/wiki/There_are_finitely_many_finite_groups_with_bounded_number_of_conjugacy_classes.)

**Lời giải.** Nhóm $$G$$ được phân hoạch thành các lớp liên hợp, và lực lượng của mỗi lớp này là chỉ số của tâm hóa tử của một phần tử trong lớp đó: $$\lvert G\rvert  = \sum_{i=1}^{k} \lvert G\rvert /\lvert C(g_i)\rvert $$. Chia cho $$\lvert G\rvert $$, ta được phân tích đơn vị thành tổng các phân số Ai Cập: $$1 = \sum_{i=1}^{k} 1/n_i$$, trong đó $$n_i \in \mathbb{N}$$. Còn lại phải chứng minh rằng với $$k$$ cố định chỉ có hữu hạn phân tích như vậy (vì $$\max\bigl(\lvert G\rvert /\lvert C(g_i)\rvert \bigr) = \lvert C(e)\rvert  = \lvert G\rvert $$, và số nhóm có một cấp cho trước là hữu hạn). Bài toán học trò này dễ giải:

*với mọi $$k \in \mathbb{N}$$ cố định, mỗi số hữu tỉ chỉ cho phép hữu hạn cách phân tích thành tổng của $$k$$ phân số Ai Cập.*

Quy nạp theo $$k$$. Nếu ta có tất cả các phân tích có thể $$q = 1/n_1 + \ldots + 1/n_k$$, thì rõ ràng $$\min\{n_i\} \leqslant k/q$$. Do đó hiệu $$q - 1/\min\{n_i\}$$ chỉ nhận hữu hạn giá trị, mà mỗi giá trị có thể được phân tích thành tổng $$(k - 1)$$ phân số Ai Cập chỉ theo hữu hạn cách theo giả thiết quy nạp.
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Gọi $$p$$ là ước nguyên tố nhỏ nhất của cấp của nhóm $$G$$. Theo định lý Sylow (chính xác hơn là theo bổ đề Cauchy) có một phần tử $$g \in G$$ cấp $$p$$. Nếu nó liên hợp với $$g^2$$, thì phần tử liên hợp $$h$$ tác động được lên nhóm con tuần hoàn không tầm thường $$\langle g \rangle_p$$ và do đó, theo định lý về các đồng cấu, áp dụng cho ánh xạ $$\langle h \rangle \to \operatorname{Aut}\,\langle g \rangle$$, $$h^k \mapsto \bigl(x \mapsto h^k x h^{-k}\bigr)$$, nhóm thương không tầm thường của nhóm $$\langle h \rangle$$ được nhúng vào $$\operatorname{Aut} \mathbb{Z}_p$$, và $$\lvert \langle h \rangle\rvert $$ không nguyên tố cùng nhau với $$\lvert \operatorname{Aut} \mathbb{Z}_p\rvert  = \lvert \mathbb{Z}_p^*\rvert  = p - 1 < p$$, điều không thể xảy ra theo định lý Lagrange (vì $$p$$ nhỏ nhất).
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Ma trận thuộc $$\mathbf{GL}_n(\mathbb{R})$$

- đồng dạng với một ma trận trực giao khi và chỉ khi nó chéo hóa được trên $$\mathbb{C}$$ và mọi giá trị riêng của nó có môđun bằng đơn vị;
- có cấp hữu hạn theo phép nhân khi và chỉ khi nó chéo hóa được trên $$\mathbb{C}$$ và mọi giá trị riêng của nó là căn của đơn vị.

Như vậy, các ma trận cấp hữu hạn đồng dạng với các ma trận trực giao. Điều ngược lại không đúng với mọi ma trận thuộc $$\mathbf{GL}_n(\mathbb{Q})$$. Chẳng hạn, ta chứng minh rằng ma trận trực giao $$A = \frac{1}{5}\begin{pmatrix} 3 & -4 \\ 4 & 3 \end{pmatrix}$$ có cấp vô hạn. Thật vậy, nếu $$A^m = E$$ với $$m \in \mathbb{N}$$, thì đa thức triệt tiêu $$t^m - 1$$ của ma trận $$A$$ chia hết cho đa thức tối tiểu của nó $$t^2 - \frac{6}{5}t + 1$$, điều này không thể xảy ra theo sự kiện sau.

**Sự kiện.** *Mọi ước của một đa thức có hệ số nguyên và hệ số cao nhất bằng một, nếu ước đó có hệ số hữu tỉ và hệ số cao nhất bằng một, thì có hệ số nguyên.*

(Điều này dễ dàng suy ra từ định lý Gauss về tính nguyên thủy của tích các đa thức nguyên thủy.)

Ta chứng minh rằng các ma trận khả nghịch $$A$$ đồng dạng với một ma trận trực giao có cấp hữu hạn. Với mọi $$k \in \mathbb{N}$$ ta có:

$$
\chi_{A^k}(t) = \lvert tE - A^k\rvert  = (t - \lambda_1^k) \ldots (t - \lambda_n^k) \in \mathbb{Z}[t],\ \lvert \lambda_1\rvert  = \ldots = \lvert \lambda_n\rvert  = 1.
$$

Nhưng các đa thức bậc $$n$$ trên $$\mathbb{Z}$$ mà mọi nghiệm có môđun bằng 1 chỉ có hữu hạn, vì các hệ số của chúng bị chặn theo môđun bởi $$2^n$$, điều này suy ra từ công thức Viète và đánh giá

$$
\lvert x_1\rvert , \ldots, \lvert x_n\rvert  = 1 \Longrightarrow \left\lvert  \sum_{i_1 < \ldots < i_k} x_{i_1} \ldots x_{i_k} \right\rvert  \leqslant C_n^k \leqslant 2^n.
$$

Do đó, với mọi $$j = 1, \ldots, n$$ tập $$\{\lambda_j^k \mid k \in \mathbb{N}\}$$ hữu hạn, tức là $$\lambda_j$$ là căn của đơn vị.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: A. M. Maksaev.* (Đây là kết quả chính của bài báo [S. Akbari, M. Jamaali, S.A. Seyed Fakhari, The clique numbers of regular graphs of matrix algebras are finite, Linear Algebra Appl., 431 (2009), 1715–1718].)

**Lời giải.** Không. Gọi $$\{A_1, A_2, \ldots\}$$ là tập các ma trận cỡ $$n \times n$$ đang xét. Xét các đa thức nhiều biến thực $$\lvert A_i + X\rvert $$ (bậc $$n$$ theo $$n^2$$ biến độc lập là các phần tử của ma trận $$X$$). Các đa thức này đôi một độc lập tuyến tính: nếu $$\sum_i \lambda_i \lvert A_i + X\rvert  = 0$$ (với một đa thức nào đó), thì với mọi $$j$$ ta có $$0 = \sum_i \lambda_i \lvert A_i + A_j\rvert  = \lambda_j \lvert 2A_j\rvert $$, tức là $$\lambda_j = 0$$. Điều này có nghĩa là số các đa thức như vậy là hữu hạn và do đó số ma trận $$A_i$$ là hữu hạn.
</details>

<p class="mp-credit">Nguồn: «Четырнадцатая студенческая олимпиада по алгебре на мехмате МГУ», 7 декабря 2019 года, đề thi và lời giải, trang của Bộ môn Đại số cao cấp: halgebra.math.msu.ru/Olympiad/. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
