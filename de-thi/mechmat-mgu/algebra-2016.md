---
layout: page
title: "Olympic Đại số sinh viên lần thứ XI trên Mechmat MGU, 7/12/2016"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2016/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2016</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài
      <br><span lang="ru">Одиннадцатая студенческая олимпиада по алгебре на мехмате МГУ, 7 декабря 2016 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi gồm 8 bài. Tệp lời giải chính thức của bộ môn (2 trang) ghi rõ: «Một số lời giải thuộc về các tác giả, một phần lời giải do Ivan Mitrofanov gửi đến, xin trân trọng cảm ơn anh.» Có lời giải đầy đủ cho **Bài 1, 2, 3, 4, 5, 7**; các bài **6** và **8** trong tệp gốc ghi «Скоро появится.» (*Sẽ sớm được đăng.*), trong đó Bài 8 kèm thêm một bài tập.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Ta gọi một ma trận vuông là *hoàn toàn khả nghịch* nếu mọi định thức con của nó đều khác không. Có đúng không rằng với mọi số tự nhiên $$n$$ đều tồn tại một ma trận thực $$n \times n$$ hoàn toàn khả nghịch?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Chứng minh rằng hai tập con sau đây của nhóm đối xứng $$S_{100}$$ không giao nhau:

$$
\{\mathcal{C}\mathcal{T}\mathcal{Y}\mathcal{D}\mathcal{E}\mathcal{H}\mathcal{T} \mid \mathcal{C}, \mathcal{D}, \mathcal{E}, \mathcal{H}, \mathcal{T}, \mathcal{Y} \text{ — các phép chuyển vị}\}
$$

và

$$
\{\text{ПРЕП}\Omega\Delta \mid \Delta, \text{Е}, \text{П}, \text{Р}, \Omega \text{ — các phép chuyển vị}\}.
$$

Tập nào có nhiều phần tử hơn?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Chứng minh rằng mọi đa thức $$a_0 + \ldots + a_{100} x^{100}$$ bậc $$100$$ có tất cả các hệ số $$a_0, \ldots, a_{100}$$ là số nguyên lẻ đều bất khả quy trên trường số hữu tỉ.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Ta gọi *độ tuần hoàn* (*tsiklichnost'*) của một nhóm là tổng các cấp của tất cả các nhóm con tuần hoàn của nó. Các tính toán trên siêu máy tính đã cho thấy tất cả $$49\,487\,365\,422$$ nhóm cấp $$1024$$ đều có cùng độ tuần hoàn. Có lời giải thích hợp lý nào cho sự trùng hợp thần bí này không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Ma trận

$$
\begin{pmatrix}
11\sin 11 & 12\sin 21 & 13\sin 31 & 14\sin 41 & 15\sin 51 \\
21\sin 12 & 22\sin 22 & 23\sin 32 & 24\sin 42 & 25\sin 52 \\
31\sin 13 & 32\sin 23 & 33\sin 33 & 34\sin 43 & 35\sin 53 \\
41\sin 14 & 42\sin 24 & 43\sin 34 & 44\sin 44 & 45\sin 54 \\
51\sin 15 & 52\sin 25 & 53\sin 35 & 54\sin 45 & 55\sin 55
\end{pmatrix}
$$

có khả nghịch không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Chứng minh rằng nếu:

a) trong một nhóm nào đó tất cả các nhóm con thực sự khác đơn vị đều đẳng cấu với nhau, thì số lượng các nhóm con này hoặc là vô hạn, hoặc bằng một trong các số: $$0, 1, 3, 4, 6, 8, 12, 14, 18, 20, 24, 30, 32, 38, 42, 44, 48, 54, 60, \ldots$$ Hãy tìm số hạng tiếp theo của dãy tăng này.

b) trong một vành kết hợp có đơn vị nào đó tất cả các vành con thực sự khác không đều đẳng cấu với nhau, thì số lượng các vành con này chỉ có thể là không, một hoặc ba.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Các ma trận thực $$A, B$$ có hạng $$2017$$, kích thước $$4034 \times 4034$$ và thỏa mãn các điều kiện $$A^2 = A$$ và $$B^2 = 0$$. Chứng minh rằng $$AB \neq BA$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Chứng minh rằng đối với một trường vô hạn, cả nhóm cộng lẫn nhóm nhân đều không thể hữu hạn sinh.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: A. M. Mazhuga.*

**Lời giải.** Có, tồn tại. Mỗi định thức con của ma trận là một đa thức khác không theo các phần tử của ma trận. Do đó, tích của tất cả các định thức con cũng là một đa thức khác không. Suy ra (nếu trường là vô hạn) sẽ tìm được một điểm mà tại đó đa thức này không triệt tiêu.

**Bài tập.** Hãy chỉ ra một ma trận như vậy một cách tường minh.

**Bài tập.** Chứng minh rằng trên mọi trường vô hạn đều tồn tại một ma trận $$2017 \times 2017$$ mà tất cả các định thức con cấp nhỏ hơn một trăm đều khác không, còn tất cả các định thức con cấp một trăm (và lớn hơn) đều bằng không.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Tập thứ nhất có nhiều phần tử hơn. Ta sẽ dùng nhận xét sau: nếu $$a$$ và $$b$$ là các phép chuyển vị thì $$aba$$ cũng là phép chuyển vị, hơn nữa nếu $$a$$ cố định còn $$b$$ chạy qua mọi giá trị thì $$aba$$ cũng chạy qua mọi phép chuyển vị.

Ta có $$\mathcal{C}\mathcal{T}\mathcal{Y}\mathcal{D}\mathcal{E}\mathcal{H}\mathcal{T} = \mathcal{C}(\mathcal{T}\mathcal{Y}\mathcal{T})(\mathcal{T}\mathcal{D}\mathcal{T})(\mathcal{T}\mathcal{E}\mathcal{T})(\mathcal{T}\mathcal{H}\mathcal{T})$$, do đó tập thứ nhất gồm tất cả các tích có thể có của năm phép chuyển vị.

Tương tự, $$\text{ПРЕП}\Omega\Delta = (\text{ПРП})(\text{ПЕП})\Omega\Delta$$, do đó tập thứ hai gồm tất cả các tích có thể có của bốn phép chuyển vị.

Ta chứng minh tập thứ nhất có nhiều phần tử hơn. Có một ánh xạ từ tập thứ hai vào tập thứ nhất: $$x \mapsto x \cdot (1\,2)$$. Rõ ràng ánh xạ này đơn ánh. Cũng rõ rằng nó không toàn ánh, vì hoán vị $$\sigma = (3\,4)(5\,6)(7\,8)(9\,10)(11\,12)$$ không nằm trong ảnh, do hoán vị

$$
\sigma \cdot (1\,2) = (1\,2)(3\,4)(5\,6)(7\,8)(9\,10)(11\,12)
$$

không phân tích được thành tích của bốn phép chuyển vị.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: E. B. Vinberg.*

**Lời giải.** Ta dùng bổ đề Gauss nổi tiếng (xem, chẳng hạn, sách bài tập của chúng tôi do Kostrikin chủ biên):

> *một đa thức hệ số nguyên bất khả quy trên trường số hữu tỉ khi và chỉ khi nó bất khả quy trên vành số nguyên.*

Vậy ta chứng minh tính bất khả quy trên $$\mathbb{Z}$$. Ta chứng minh đa thức $$f(x) = 1 + x + x^2 + \ldots + x^{100} \in \mathbb{Z}_2[x]$$ bất khả quy trên $$\mathbb{Z}_2$$, từ đó mọi điều sẽ suy ra. Nhận xét rằng $$f(x) = \frac{x^{101} - 1}{x - 1}$$. Các nghiệm của đa thức này trong bao đóng đại số của trường hai phần tử chính là tất cả các căn bậc một trăm lẻ một của đơn vị, trừ chính đơn vị. Tức là các nghiệm của $$f$$ cùng với đơn vị lập thành một nhóm cấp $$101$$. Nhóm này được sinh bởi bất kỳ nghiệm nào của đa thức $$f$$, vì số $$101$$ là số nguyên tố. Do đó, mọi mở rộng của trường $$\mathbb{Z}_2$$ chứa ít nhất một nghiệm của $$f$$ đều chứa tất cả các nghiệm của $$f$$. Điều này có nghĩa là tất cả các nhân tử bất khả quy của đa thức $$f$$ đều có cùng bậc $$k$$ (là ước của $$100$$), trường phân rã của đa thức $$f$$ có số chiều $$k$$ trên $$\mathbb{Z}_2$$, và $$101$$ chia hết $$2^k - 1$$.

Kiểm tra trực tiếp thấy cấp của $$2$$ trong $$\mathbb{Z}_{101}^*$$ bằng $$100$$. Do đó $$k = 100$$, điều phải chứng minh.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Bài toán này được lấy từ: <a href="http://mathoverflow.net/q/240337">http://mathoverflow.net/q/240337</a>.

Giả sử $$\lvert G \rvert = 1024$$. Với mỗi phần tử không tầm thường $$x$$ của nhóm $$G$$, ta viết lên bảng nhóm con $$\langle x \rangle$$ do nó sinh ra. Theo định lý Lagrange, mọi cấp đều là lũy thừa của hai. Nếu một nhóm con tuần hoàn có $$2^k$$ phần tử thì nó được viết lên bảng $$2^{k-1}$$ lần (vì trong $$\mathbb{Z}/2^k\mathbb{Z}$$ các phần tử sinh là tất cả các lớp thặng dư lẻ). Nghĩa là độ tuần hoàn bằng hai lần số phần tử không tầm thường cộng một (cho nhóm con tầm thường), tức là $$2047$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Ya. N. Shitov.*

**Lời giải.** Không. Giả sử phần tử $$(p, q)$$ của một ma trận được cho bởi công thức $$f(p)g(q)$$, trong đó $$f$$ và $$g$$ là một số hàm một biến; khi đó ma trận này là tích của một cột và một hàng, do đó hạng của nó không vượt quá một. Phần tử $$(p, q)$$ của ma trận trong đề bài (ký hiệu nó là $$A$$) được biểu diễn dưới dạng

$$
\begin{aligned}
A_{pq} &= (10p+q)\sin(10q+p) = (10p+q)\bigl(\sin(10q)\cos p + \cos(10q)\sin p\bigr), \quad \text{hoặc} \\
A_{pq} &= 10p\cos p\sin(10q) + 10p\sin p\cos(10q) + \cos p\sin(10q)q + \sin p\cos(10q)q.
\end{aligned}
$$

Như vậy, ma trận $$A$$ là tổng của bốn ma trận hạng $$1$$; do đó $$\operatorname{rank} A < 5$$ và ma trận $$A$$ không khả nghịch.
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Sẽ sớm được đăng. *(Bản gốc: «Скоро появится.»)*
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: Ya. N. Shitov.*

**Lời giải.** Không mất tính tổng quát, ta có thể coi cơ sở chính tắc gồm các vectơ riêng của ma trận $$A$$. Khi đó

$$
A = \begin{pmatrix} E & 0 \\ 0 & 0 \end{pmatrix}, \qquad B = \begin{pmatrix} B_1 & B_2 \\ B_3 & B_4 \end{pmatrix},
$$

trong đó tất cả các khối đều có kích thước $$2017 \times 2017$$. Giả sử khẳng định của bài toán sai; khi đó từ điều kiện $$AB = BA$$ ta thu được $$B_2 = B_3 = 0$$. Điều kiện $$B^2 = 0$$ bây giờ cho thấy $$B_1^2 = 0$$, $$B_4^2 = 0$$, và do đó hạng của các ma trận $$B_1$$ và $$B_4$$ không vượt quá một nửa kích thước của chúng.

Như vậy, $$\operatorname{rank} B = \operatorname{rank} B_1 + \operatorname{rank} B_4 \leqslant [2017/2] + [2017/2] = 2016$$, mâu thuẫn với giả thiết.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Sẽ sớm được đăng. *(Bản gốc: «Скоро появится.»)*

**Bài tập.** Chứng minh rằng một khẳng định mạnh hơn cũng đúng:

> *một trường vô hạn không thể hữu hạn sinh như một vành.*
</details>

<p class="mp-credit">Nguồn: «Одиннадцатая студенческая олимпиада по алгебре на мехмате МГУ», 7 декабря 2016 года, đề thi và lời giải, trang của Bộ môn Đại số cao cấp: <a href="http://halgebra.math.msu.ru/Olympiad/">http://halgebra.math.msu.ru/Olympiad/</a>. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
