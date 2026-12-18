---
layout: page
title: "Olympic Đại số sinh viên lần thứ XII trên Mechmat MGU, 8/12/2017"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2017/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2017</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài, kèm lời giải
      <br><span lang="ru">Двенадцатая студенческая олимпиада по алгебре на мехмате МГУ, 8 декабря 2017 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi gồm 8 bài. Bản lời giải in lại đề của từng bài, ghi người đề xuất bài, rồi trình bày lời giải.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Có đúng là mọi ma trận phức cỡ $$100 \times 100$$ đều có thể phân tích thành tích của một ma trận tam giác trên và một ma trận tam giác dưới không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Chứng minh rằng nếu trong một vành kết hợp có đơn vị có đúng 2017 ước của không, thì phần tử $$2 = 1 + 1$$ hoặc là một trong các ước đó, hoặc bằng không. Hãy đưa ra một ví dụ về vành như vậy. (Ta không coi không là ước của không.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Ở lối vào một căn hầm chứa kho báu có một ổ khóa mã: 25 nút, mỗi hàng 5 nút (“ma trận nút” $$5 \times 5$$). Các nút sáng màu đỏ hoặc màu xanh lá; khi nhấn một nút thì màu của nút đó, cũng như màu của tất cả các nút nằm cùng cột và cùng hàng với nó, bị đổi. Ổ khóa chỉ mở khi tất cả các nút đều sáng màu xanh lá.

Có đúng là nếu có thể mở được ổ khóa với một tổ hợp ban đầu nào đó của các nút đỏ và xanh lá, thì cũng có thể mở được nó với ít hơn hai mươi bốn lần nhấn không? Thế còn ít hơn hai mươi lần?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Chứng minh rằng số $$1^{2017} + 2^{2017} + \ldots + 2016^{2017}$$ chia hết cho $$2017^2$$. Số đó có chia hết cho $$2017^3$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Có bao nhiêu số $$n \in \mathbb{N}$$ sao cho trong $$\mathbf{GL}_n(\mathbb{Q})$$ tất cả các nghiệm khác đơn vị của phương trình $$X^{2017} = E$$ đều đồng dạng với nhau? ($$E$$ là ma trận đơn vị.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Chứng minh rằng nếu ánh xạ $$x \mapsto x^3$$ là một tự đẳng cấu của nhóm thì nhóm đó giao hoán. Khẳng định tương tự cho ánh xạ $$x \mapsto x^{-3}$$ có đúng không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Tìm cấp nhỏ nhất của một nhóm $$G$$ sao cho

a) $$G' \ne \{1\}$$;

b) $$G'' \ne \{1\}$$;

c) $$G''' \ne \{1\}$$;

d) $$G''\cdots' \ne \{1\}$$ (lấy nhóm con giao hoán tử 82 lần).

(Ký hiệu $$X'$$ là nhóm con giao hoán tử của nhóm $$X$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Chứng minh rằng trong một nhóm hữu hạn mà hai phần tử giao hoán bất kỳ có cấp 2017 đều liên hợp với nhau, thì tất cả các phần tử cấp 2017 đều liên hợp với nhau.
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/mechmat-mgu/figures/alg2017-bai3-ma-tran-nut.svg' | relative_url }}" alt="Bài 3 — ma trận nút 5 × 5, nhấn một nút làm đổi màu nút đó và các nút cùng hàng, cùng cột">
  <figcaption>Hình bổ sung: ma trận nút $5 \times 5$; nút được nhấn (viền đậm) và các nút cùng hàng, cùng cột với nó bị đổi màu (bản gốc không có hình).</figcaption>
</figure>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Trong tích của một ma trận tam giác trên và một ma trận tam giác dưới, phần tử ở góc dưới bên phải là tích của các phần tử tương ứng của hai ma trận đó. Vì vậy, một ma trận suy biến $$A$$ có $$a_{100,100} = 0$$ không thể phân tích thành tích như vậy.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: A. N. Vasilyev.*

**Lời giải.** Nếu $$x$$ là một ước của không thì $$-x$$ cũng là một ước của không. Vì vậy các ước của không được chia thành từng cặp gồm các phần tử đối nhau, nhưng số ước của không là số lẻ, nên một ước nào đó bằng phần đối của chính nó, tức là $$x = -x$$ đối với một ước của không $$x$$. Do đó $$2x = 0$$ và hai hoặc bằng không, hoặc là một ước của không.

Một ví dụ về vành như vậy là $$\mathbb{Z}_{4034} \simeq \mathbb{Z}_2 \oplus \mathbb{Z}_{2017}$$.


*Bài tập.* Có ví dụ nào mà trong đó $$2 = 0$$ không?
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: D. D. Kiselev.*

**Lời giải.** Cả hai câu hỏi đều có câu trả lời khẳng định. Theo ngôn ngữ khoa học thì đây là bài toán đánh giá hạng của một ma trận $$25 \times 25$$ trên trường hai phần tử, gồm các ảnh hưởng của việc nhấn nút thứ $$j$$ lên nút thứ $$i$$.

Nhưng có một lời giải kiểu trẻ con (do một sinh viên kể lại). Rõ ràng các lần nhấn giao hoán với nhau và không nút nào cần nhấn hai lần. Gọi $$k$$ là số lần nhấn cần thiết nhỏ nhất. Ta đưa ra một cách mở khóa khác:

- trước hết nhấn $$25 - k$$ nút còn lại, khi đó tất cả các nút sẽ chuyển sang màu đỏ (vì nhấn cả hai mươi lăm nút làm đảo màu tất cả các nút);
- sau đó nhấn năm nút ở hàng đầu tiên. Việc này cũng đảo màu tất cả các nút, nên ma trận sẽ trở thành màu xanh lá.

Ta được bất đẳng thức $$k \leqslant 25 - k + 5$$. Do đó $$k \leqslant 15$$.


*Bài tập.* Dù sao cũng hãy tính hạng của ma trận $$25 \times 25$$ đó.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: D. D. Kiselev.*

**Lời giải.** Số đó không chia hết cho lập phương. Đặt $$p = 2017$$. Ta tính mọi thứ trong $$\mathbb{Z}_{p^3}$$:

$$
\sum_{x=1}^{p-1} x^p = \sum_{x=1}^{(p-1)/2} \left(x^p + (p - x)^p\right) = \sum_{x=1}^{(p-1)/2} p^2 x^{p-1} = \sum_{x=1}^{(p-1)/2} p^2 = p^2 (p - 1)/2.
$$

Đẳng thức áp chót suy ra từ $$x^{p-1} \equiv 1 \pmod p$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Về hình thức, câu trả lời đúng là như sau: $$2 \cdot 2016 - 1 = 4031$$. Ta đề nghị không hạ thấp mức độ đánh giá đặc biệt cho câu trả lời 2016. Vấn đề là khi $$n < 2016$$ thì không có nghiệm, còn khi $$n = 2016, 2017, \ldots, 2 \cdot 2016 - 1$$ thì nghiệm là duy nhất sai khác một phép đồng dạng.

Rõ ràng toán tử này nửa đơn. Các giá trị riêng của nó (trên $$\mathbb{C}$$) phải là các căn bậc 2017 của đơn vị. Nếu có một căn khác đơn vị, thì tất cả các căn còn lại (với cùng số bội) cũng là giá trị riêng, vì 2017 là số nguyên tố và đa thức chia đường tròn $$\frac{x^{2017} - 1}{x - 1}$$ bất khả quy trên $$\mathbb{Q}$$. Từ đó suy ra tất cả:

- với $$n$$ lớn, có thể làm cho tất cả các căn khác đơn vị thành các giá trị riêng bội, và cũng có một khả năng khác là cho chúng làm các giá trị riêng đơn, còn đơn vị làm giá trị riêng có số bội lớn;
- còn khi $$n = 2017, \ldots, 2 \cdot 2016 - 1$$ thì không có lựa chọn khác: ta phải cho các căn khác đơn vị làm các giá trị riêng đơn, còn $$n - 2016$$ giá trị riêng còn lại làm đơn vị.


*Bài tập.* Hãy đưa ra một cách tường minh ví dụ về hai nghiệm không đồng dạng của phương trình này (với $$n$$ lớn).
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: A. A. Klyachko.*\*

**Lời giải.** Phép nâng lên lũy thừa ba là một đồng cấu, do đó phép nâng lên bình phương là một phản đồng cấu:

$$
(xy)^3 = x^3 y^3 \Rightarrow (yx)^2 = x^2 y^2.
$$

Như vậy phép nâng lên lũy thừa bốn là một đồng cấu (vì $$2 \cdot 2 = 4$$). Do đó phép nâng lên lũy thừa ba là một phản tự đẳng cấu: $$(xy)^4 = x^4 y^4 \Rightarrow (yx)^3 = x^3 y^3$$. Vậy phép nâng lên lũy thừa ba vừa là tự đẳng cấu vừa là phản tự đẳng cấu. Điều đó có nghĩa là nhóm giao hoán.

Đối với phép nâng lên lũy thừa âm ba, khẳng định tương tự không đúng: hãy lấy $$Q_8$$ hoặc $$D_4$$.


*Bài tập.* Chứng minh rằng khẳng định tương tự cho phép nâng lên lũy thừa $$n$$ đúng khi và chỉ khi $$n \in \{-1, 0, 2, 3\}$$.

\* Thực ra điều này được chứng minh ở đây: N. F. Trotter, Groups in which raising to a power is an automorphism, Canad. Math. Bull. 8 (1965), 825–827.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Các đáp số như sau: a) 6 ($$S_3$$); b) 24 ($$S_4$$); c) 60 ($$A_5$$); d) 60 ($$A_5$$). Bài toán giải được bằng cách duyệt không khó, nếu biết các sự kiện chuẩn (nhóm cấp $$p^2$$ là giao hoán, v.v.), cũng như điều sau:

nhóm thương theo nhóm con giao hoán tử của một $$p$$-nhóm hữu hạn không giao hoán không thể là nhóm cyclic (hãy chứng minh!).
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Mỗi phần tử cấp 2017 nằm trong một 2017-nhóm con Sylow nào đó. Tất cả các 2017-nhóm con Sylow đều liên hợp với nhau. Mỗi 2017-nhóm con Sylow có tâm không tầm thường (nếu bản thân nó không tầm thường), và do đó tâm này chứa một phần tử cấp 2017. Từ đó suy ra điều phải chứng minh.
</details>

<p class="mp-credit">Nguồn: «Двенадцатая студенческая олимпиада по алгебре на мехмате МГУ», 8 декабря 2017 года, đề thi và lời giải, trang của Bộ môn Đại số cao cấp: halgebra.math.msu.ru/Olympiad/. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
