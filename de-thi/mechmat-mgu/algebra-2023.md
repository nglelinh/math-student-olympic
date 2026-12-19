---
layout: page
title: "Olympic Đại số sinh viên lần thứ XV trên Mechmat MGU, 8/4/2023"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2023/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2023</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài, kèm lời giải
      <br><span lang="ru">Пятнадцатая студенческая олимпиада по алгебре на мехмате МГУ, 8 апреля 2023 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Đề thi gồm 8 bài, trong đó bài 4 có hai ý a) và b). Bản lời giải in lại đề của từng bài, ghi người đề xuất hoặc nguồn của bài, rồi trình bày lời giải.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Chứng minh rằng tích của một trăm phép chuyển vị bất kỳ (theo thứ tự bất kỳ) sinh ra nhóm đối xứng $$S_{101}$$ là một chu trình độ dài 101.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Xét một bảng sudoku, tức là một ma trận $$9 \times 9$$ trong đó

- mỗi dòng chứa (được sắp xếp lại theo một thứ tự nào đó) các số $$1, 2, \ldots, 9$$ (mỗi số một lần);
- mỗi cột chứa (được sắp xếp lại theo một thứ tự nào đó) các số $$1, 2, \ldots, 9$$ (mỗi số một lần);
- nếu chia ma trận này thành 9 ma trận $$3 \times 3$$ thì mỗi ma trận $$3 \times 3$$ chứa các số $$1, 2, \ldots, 9$$ (mỗi số một lần).

Chứng minh rằng định thức của ma trận $$9 \times 9$$ đó chia hết cho 405.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Có đúng không rằng hai ma trận vuông thực $$A$$ và $$B$$ cùng cỡ bằng nhau khi và chỉ khi với mọi ma trận $$X$$ cùng cỡ, từ đẳng thức $$\det(A + X) = 0$$ suy ra đẳng thức $$\det(B + X) = 0$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho một cặp ma trận khả nghịch

a) thực

b) phức

$$A$$ và $$B$$ cỡ $$2023 \times 2023$$. Có phải lúc nào cũng có thể đồng thời đưa $$A$$ và $$B$$ về dạng tam giác trên bằng các phép biến đổi sơ cấp trên dòng và cột trên trường tương ứng hay không? (Đồng thời nghĩa là cùng một phép biến đổi được áp dụng cho cả hai ma trận đã cho.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Ta ký hiệu $$[G : H]$$ là chỉ số của nhóm con $$H$$ trong nhóm $$G$$. Cho $$H_1$$ và $$H_2$$ là hai nhóm con của nhóm $$G$$. Biết rằng $$[G : H_1] = [G : H_2] = n$$ và $$[G : H_1 \cap H_2] = n(n - 1)$$. Chứng minh rằng các nhóm con $$H_1$$ và $$H_2$$ liên hợp với nhau.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Chứng minh rằng hạt nhân của mọi đồng cấu từ một nhóm hữu hạn $$G$$ vào nhóm hai phần tử chứa không ít hơn một nửa số lớp liên hợp của nhóm $$G$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Có thể có một vành kết hợp có đơn vị chứa đúng năm phần tử khả nghịch hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Cho các đa thức $$f_1, \ldots, f_{100} \in \mathbb{C}[x]$$ đôi một không tỉ lệ. Điều đó có kéo theo rằng với một số tự nhiên $$n$$ nào đó, các đa thức $$f_1^n, \ldots, f_{100}^n$$ độc lập tuyến tính hay không?
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Lấy một tập gồm một trăm phép chuyển vị $$\tau_1, \ldots, \tau_{100}$$ sinh ra $$S_{101}$$. Xét đồ thị có 101 đỉnh và các cạnh nối $$i$$ với $$j$$ nếu $$\tau_k = (ij)$$. Đồ thị này phải liên thông. Nếu không, có thể chia các số $$\{1, 2, \ldots, 101\}$$ thành hai tập con khác rỗng, không giao nhau $$M$$ và $$N$$ sao cho mỗi phép chuyển vị đổi chỗ hai phần tử của $$M$$ hoặc hai phần tử của $$N$$. Khi đó mọi phép thế phải ánh xạ các phần tử của $$M$$ vào các phần tử của $$M$$, điều này không đúng. Do đó trong đồ thị liên thông này có 101 đỉnh và 100 cạnh, tức là nó là một cây. Tiếp theo, bài toán suy ra từ khẳng định sau.

<div class="textbook-theorem" markdown="1">
**Khẳng định.** Cho một cây trên tập đỉnh $$M \subseteq \{1, 2, \ldots, n\}$$. Tích theo thứ tự bất kỳ của các phép chuyển vị ứng với các cạnh của cây này là một chu trình trên tập $$M$$.
</div>

<div class="textbook-proof" markdown="1">
**Chứng minh.** Ta chứng minh bằng quy nạp theo số đỉnh. Cơ sở quy nạp: hai đỉnh. Chỉ có một phép chuyển vị, đó là chu trình độ dài 2. Bước quy nạp. Giả sử ta có tích các phép chuyển vị và gọi $$\tau$$ là phép chuyển vị cuối cùng. Cây bỏ đi cạnh ứng với $$\tau$$ là hợp của 2 cây: một cây trên tập $$M_1$$, cây kia trên tập $$M_2$$, trong đó $$M_1 \cup M_2 = M$$ và $$M_1 \cap M_2 = \varnothing$$. Theo giả thiết quy nạp, tích các phép chuyển vị trong mỗi cây đó là một chu trình trên tập $$M_1$$ và $$M_2$$ tương ứng. Thứ tự nhân các phép chuyển vị từ các cây khác nhau không quan trọng, vì các phép thế hoán vị các phần tử của các tập không giao nhau thì giao hoán với nhau. Tiếp theo, tích của 2 chu trình trên các tập $$M_1$$ và $$M_2$$ với phép chuyển vị nối một phần tử của mỗi tập trong hai tập này là một chu trình. Thật vậy, có thể đánh số các phần tử sao cho chu trình thứ nhất là $$(a_1, \ldots, a_k)$$, chu trình thứ hai là $$(b_1, \ldots, b_m)$$ và phép chuyển vị là $$(a_1, b_1)$$. Ta được

$$
(a_1, b_1) \circ (b_1, \ldots, b_m) \circ (a_1, \ldots, a_k) = (a_1, \ldots, a_k, b_1, \ldots, b_m).
$$
</div>
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: M. E. Lipatov.*

**Lời giải.** Cộng tất cả các dòng vào dòng cuối. Khi đó định thức không thay đổi. Dòng cuối trở thành gồm toàn các số 45. Đưa số này ra ngoài định thức, dòng cuối gồm toàn số 1. Cộng tất cả các cột vào cột cuối. Cột cuối gồm các số 45 và số cuối là 9. Do đó định thức chia hết cho 9. Định thức ban đầu lớn gấp 45 lần, tức là chia hết cho 405.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: A. E. Guterman.*

**Lời giải.** Đúng. Ta nói rằng 2 ma trận $$A$$ và $$B$$ có quan hệ $$R$$ nếu chúng thỏa mãn điều kiện đã cho, tức là từ đẳng thức $$\det(A + X) = 0$$ suy ra đẳng thức $$\det(B + X) = 0$$. Trong trường hợp này ta nói $$R(A, B) = 1$$, còn nếu không thì $$R(A, B) = 0$$. (Quan hệ $$R$$ có thể không đối xứng.) Rõ ràng $$R(A, B) = R(A + C, B + C)$$. Lấy $$C = -A$$. Khi đó $$R(A, B) = R(0, B - A)$$. Giả sử hạng của $$B - A$$ bằng $$k > 0$$. Xét các dòng cơ sở của ma trận này. Giả sử đó là các dòng số $$j_1, \ldots, j_k$$. Bổ sung chúng thành một cơ sở sao cho các dòng đã cho đứng trong cơ sở này ở các vị trí $$j_1, \ldots, j_k$$. Đặt các vectơ cơ sở còn lại vào các vị trí tương ứng làm các dòng của ma trận $$D$$, đồng thời các dòng của ma trận $$D$$ có số $$j_1, \ldots, j_k$$ gồm toàn số không. Khi đó ma trận $$D$$ có hạng $$n - k$$ sao cho $$D + B - A$$ là ma trận không suy biến. Ở đây $$n$$ là cỡ của các ma trận. Do đó, nếu $$B - A \neq 0$$ thì $$R(A, B) = R(0, B - A) = 0$$. Điều này chứng minh rằng $$R(A, B) = 1$$ khi và chỉ khi $$A = B$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: A. M. Maksaev.*

**Lời giải.** Xét ma trận $$M = AB^{-1}$$. Khi thực hiện đồng thời các phép biến đổi sơ cấp trên dòng, ta có phép thay $$A \to PA$$ và $$B \to PB$$, trong đó $$P$$ là ma trận của phép biến đổi sơ cấp. Khi thực hiện đồng thời các phép biến đổi sơ cấp trên cột, ta có phép thay $$A \to AQ$$ và $$B \to BQ$$, trong đó $$Q$$ là ma trận của phép biến đổi sơ cấp. Kết quả của nhiều phép biến đổi đồng thời trên dòng và cột là phép thay $$A \to CAD$$ và $$B \to CBD$$ với một số ma trận không suy biến $$C$$ và $$D$$. Khi đó $$M \to CMC^{-1}$$.

a) Giả sử ban đầu ma trận $$M$$ có một giá trị riêng phức. Chẳng hạn, ma trận $$\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$$ có các giá trị riêng $$i$$ và $$-i$$. Khi đó ma trận $$M$$ không thể đưa về dạng tam giác trong một cơ sở thực. Nhưng nếu các ma trận $$A' = CAD$$ và $$B' = CBD$$ là tam giác trên, thì ma trận $$M' = CMC^{-1} = A'B'^{-1}$$ cũng là tam giác trên. Ta gặp mâu thuẫn. Do đó không thể đồng thời đưa $$A$$ và $$B$$ về dạng tam giác trên bằng các phép biến đổi sơ cấp trên dòng và cột.

b) Đưa ma trận $$M$$ về dạng Jordan bằng phép liên hợp với một ma trận $$C$$. Sau đó đưa ma trận $$CB$$ về dạng tam giác bằng các phép biến đổi sơ cấp trên cột. Khi đó ma trận $$M$$ không thay đổi. Với các ma trận mới $$A'$$ và $$B'$$, ta có $$B'$$ và $$M' = A'B'^{-1}$$ là tam giác trên, và do đó ma trận $$A' = A'B'^{-1}B'$$ cũng là tam giác trên.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: I. I. Bogdanov và A. D. Matushkin.*

**Lời giải.** Rõ ràng $$H_1 \cap H_2$$ là nhóm con của $$H_1$$ và của $$H_2$$. Hơn nữa

$$
[H_1 : H_1 \cap H_2] = [H_2 : H_1 \cap H_2] = n - 1.
$$

Xét tập hợp các tích từng cặp $$S = H_1H_2$$. Cho $$s = h_1h_2 \in S$$. Khi đó $$sH_2 = h_1H_2 \subseteq S$$. Cho $$s' = h_1'h_2' \in S$$. Khi đó $$s'H_2 = sH_2$$ tương đương với $$h_1H_2 = h_1'H_2$$, tức là $$h_1'^{-1}h_1 \in H_2$$. Nhưng $$h_1'^{-1}h_1 \in H_1$$. Do đó $$s'H_2 = sH_2$$ tương đương với $$h_1'^{-1}h_1 \in H_1 \cap H_2$$, tức là $$h_1(H_1 \cap H_2) = h_1'(H_1 \cap H_2)$$. Từ đó suy ra $$S$$ gồm $$n - 1$$ lớp ghép trái theo $$H_2$$. Nhưng tổng cộng có $$n$$ lớp ghép trái theo $$H_2$$. Do đó $$G \setminus S = gH_2$$ với mọi $$g \in G \setminus S$$. Tương tự, $$G \setminus S = H_1g$$. Tức là $$gH_2 = H_1g$$, nghĩa là $$H_1 = gH_2g^{-1}$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Xét đồng cấu $$\varphi : G \to (\{\pm 1\}, \cdot)$$. Có thể hiểu nó như một đặc trưng phức một chiều của nhóm $$G$$. Gọi $$\psi$$ là đặc trưng của biểu diễn của $$G$$ trên đại số nhóm $$\mathbb{C}G$$ bằng các phép liên hợp. Dễ thấy $$\psi(g) = \lvert Z(g)\rvert $$ là cấp của tâm hóa tử. Thật vậy, ma trận của biểu diễn này là ma trận của phép thế các phần tử của nhóm bằng phép liên hợp với phần tử $$g$$, còn vết của nó là số phần tử bất động đối với phép thế này. Ta dùng việc cấp của lớp liên hợp $$\lvert C(g)\rvert $$ bằng $$\lvert C(g)\rvert  = \frac{\lvert G\rvert }{\lvert Z(g)\rvert }$$. Ta được

$$
\sum_{g \in G} \frac{1}{\vert C(g)\vert}\,\varphi(g) = \frac{1}{\vert G\vert}\sum_{g \in G} \vert Z(g)\vert\,\varphi(g) = \frac{1}{\vert G\vert}\sum_{g \in G} \psi(g)\,\varphi(g) \geqslant 0.
$$

Bất đẳng thức cuối đúng vì vế phải bằng số bội của biểu diễn bất khả quy có đặc trưng $$\varphi$$ trong biểu diễn có đặc trưng $$\psi$$. Nhưng tổng

$$
\sum_{g \in G} \frac{1}{\vert C(g)\vert}\,\varphi(g)
$$

bằng số lớp liên hợp nằm trong hạt nhân trừ đi số lớp liên hợp không nằm trong hạt nhân.

*Bản lời giải gốc dừng ở đây; từ bất đẳng thức trên suy ra ngay số lớp liên hợp nằm trong hạt nhân không ít hơn số lớp liên hợp nằm ngoài hạt nhân, tức là không ít hơn một nửa tổng số lớp liên hợp.*
</details>

<details markdown="1">
<summary>Bài 7</summary>

**Lời giải.** Không. Giả sử có thể. Khi đó nhóm các phần tử khả nghịch của vành của ta là $$\mathbb{Z}_5$$. Nếu $$-1 \neq 1$$ thì $$-1$$ là phần tử khả nghịch cấp 2, mâu thuẫn với điều trước. Do đó $$-1 = 1$$. Xét vành con sinh bởi các phần tử khả nghịch (hay cũng vậy, bởi một phần tử khác đơn vị trong chúng). Đó là một vành giao hoán, là vành thương của vành

$$
R = \mathbb{F}_2[x]/(x^5 - 1) \cong \mathbb{F}_2 \times \mathbb{F}_{16}.
$$

Vì vành thương có 5 phần tử khả nghịch, nó chứa $$\mathbb{F}_{16}$$. Nhưng $$\mathbb{F}_{16}$$ có 15 phần tử khả nghịch.
</details>

<details markdown="1">
<summary>Bài 8</summary>

**Lời giải.** Ta chứng minh rằng câu trả lời là "có".

<div class="textbook-theorem" markdown="1">
**Khẳng định.** Nếu hai bộ $$a_1, \ldots, a_k$$ và $$b_1, \ldots, b_k$$ các phần tử của một trường nào đó thỏa mãn $$\sum a_j^n = \sum b_j^n$$ với mọi số tự nhiên $$n$$, thì hai bộ này chỉ khác nhau bởi một phép hoán vị.
</div>

<div class="textbook-proof" markdown="1">
**Chứng minh.** Một sự kiện đã biết là mọi đa thức đối xứng theo các biến $$x_1, \ldots, x_k$$ đều biểu diễn được qua các đa thức $$x_1^n + \cdots + x_k^n$$. Như vậy mọi đa thức đối xứng nhận cùng giá trị trên các bộ $$a_1, \ldots, a_k$$ và $$b_1, \ldots, b_k$$. Xét đa thức $$\prod_{i=1}^{k}(x - a_i)$$. Theo định lý Viète, các hệ số của nó là các đa thức đối xứng theo $$a_i$$, và do đó nó trùng với đa thức $$\prod_{i=1}^{k}(x - b_i)$$. Vậy các bộ nghiệm của hai đa thức này, kể cả bội, trùng nhau.
</div>

Xem các đa thức như các phần tử của trường các hàm hữu tỉ, ta được hệ quả.

<div class="textbook-theorem" markdown="1">
**Hệ quả.** Nếu hai bộ đa thức phức $$a_1, \ldots, a_k$$ và $$b_1, \ldots, b_k$$ theo các biến $$x_1, \ldots, x_m$$ thỏa mãn $$\sum a_j^n = \sum b_j^n$$ với mọi số tự nhiên $$n$$, thì hai bộ này chỉ khác nhau bởi một phép hoán vị.
</div>

Nếu các đa thức $$f_j^n$$ phụ thuộc tuyến tính với mọi $$n$$, thì các ma trận

$$
\begin{pmatrix} f_1(x_1)^n & \ldots & f_1(x_{100})^n \\ \vdots & \ddots & \vdots \\ f_{100}(x_1)^n & \ldots & f_{100}(x_{100})^n \end{pmatrix}
$$

suy biến với mọi $$n \in \mathbb{N}$$ và mọi $$x_j \in \mathbb{C}$$. Vì định thức của ma trận như vậy bằng không với mọi giá trị $$x_1, \ldots, x_{100}$$, nó cũng bằng không khi xem như một đa thức theo $$x_1, \ldots, x_{100}$$. Cho định thức của các ma trận này bằng không, ta được

$$
\sum_{\sigma \in A_{100}} \left(\prod_{i=1}^{100} f_i(x_{\sigma(i)})\right)^n = \sum_{\sigma \in S_{100} \setminus A_{100}} \left(\prod_{i=1}^{100} f_i(x_{\sigma(i)})\right)^n.
$$

Theo hệ quả, điều này có nghĩa là các bộ đa thức $$\left\{\prod_{i=1}^{100} f_i(x_{\sigma(i)}) \mid \sigma \in A_{100}\right\}$$ và $$\left\{\prod_{i=1}^{100} f_i(x_{\sigma(i)}) \mid \sigma \in S_{100} \setminus A_{100}\right\}$$ trùng nhau. Nói riêng, $$\prod_{i=1}^{100} f_i(x_i) = \prod_{i=1}^{100} f_i(x_{\delta(i)})$$ với một phép hoán vị $$\delta$$ không phải là phép đồng nhất (và thậm chí là phép hoán vị lẻ). Đây là đẳng thức các đa thức theo các biến $$x_1, \ldots, x_{100}$$. Cho $$\delta(i) = j \neq i$$. Khi đó thừa số duy nhất ở vế trái chứa $$x_j$$ là $$f_j(x_j)$$, còn ở vế phải là $$f_i(x_j)$$. Do đó $$f_i(x_j) = \lambda f_j(x_j)$$, tức là các đa thức $$f_i$$ và $$f_j$$ tỉ lệ.
</details>

<p class="mp-credit">Nguồn: «Пятнадцатая студенческая олимпиада по алгебре на мехмате МГУ», 8 апреля 2023 года, đề thi và lời giải, trang của Bộ môn Đại số cao cấp: halgebra.math.msu.ru/Olympiad/. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
