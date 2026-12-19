---
layout: page
title: "Olympic Đại số sinh viên lần thứ III, Mechmat MGU, 14/11/2008"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2008/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2008</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài
      <br><span lang="ru">Третья студенческая олимпиада по алгебре, мехмат МГУ, 14 ноября 2008 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi gồm 8 bài. Tệp lời giải của bộ môn (“Решения задач третьей олимпиады”, 9 trang) có cả đề bài lẫn lời giải đầy đủ của cả 8 bài, kèm các bổ đề, định lý, bài tập, chú thích và hình minh họa.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Biến đổi tổng $$\frac{1}{1} + \frac{1}{2} + \cdots + \frac{1}{1200}$$ thành phân số $$\frac{m}{n}$$. Chứng minh rằng $$m$$ chia hết cho $$1201$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Trong một căn phòng có hình dạng hình hộp chữ nhật (hình bình hành khối), các con gián bò qua lại. Vào lúc nửa đêm, mỗi con gián bò sang một trong bốn mặt kề với mặt mà nó đang đứng (chẳng hạn, tất cả các con gián đang ở trên sàn đều bò lên các bức tường); sao cho kết quả là số con gián trên mỗi mặt vẫn không đổi. Trong bài toán này có 24 ẩn số: số con gián bò từ mỗi mặt sang từng mặt kề với nó. Hỏi bài toán này có bao nhiêu nghiệm độc lập tuyến tính? Hãy tìm một hệ nghiệm cơ bản.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Một ma trận được gọi là *ma phương* (*магическая*) nếu tổng các phần tử của nó trên mọi hàng, mọi cột, cũng như trên đường chéo chính và đường chéo phụ đều bằng nhau. Hãy tìm số chiều của không gian các ma trận ma phương.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Chứng minh rằng bất đẳng thức

$$
\operatorname{rk}(MEX - MAT) > \operatorname{rk}(BMK),
$$

trong đó $$A, B, E, K, M, T, X$$ là các ma trận ẩn cỡ $$3 \times 3$$ trên trường có 101 phần tử, có nhiều nghiệm hơn bất đẳng thức ngặt ngược lại.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$f_1, \ldots, f_n$$ và $$g_1, \ldots, g_n$$ là các đa thức thực một biến sao cho $$\sum_{i=1}^{n} f_i g_i = 0$$. Chứng minh rằng tồn tại các đa thức $$h_2, \ldots, h_n$$ sao cho

$$
g_1 = h_2 \frac{f_2}{\gcd(f_1, f_2)} + \cdots + h_n \frac{f_n}{\gcd(f_1, f_n)}.
$$

Khẳng định tương tự có đúng cho đa thức hai biến không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Ta gọi một nhóm giao hoán hữu hạn là *cân bằng* (*уравновешенная*) nếu tổng tất cả các phần tử của nó bằng không. Trong các nhóm giao hoán có cấp $$\leqslant 2008$$, nhóm cân bằng hay nhóm không cân bằng nhiều hơn?
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Hãy giúp phó giáo sư N. E. Normalnyi chứng minh kết quả quan trọng sau:

*Định lý 3.* Nếu một nhóm chứa đúng 3 nhóm con không chuẩn tắc, thì cấp của nó chia hết cho 3.

Có thể thay các số ba ở đây bằng số hai không? Còn số bốn thì sao?
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Chứng minh rằng với các ma trận thực $$A$$, phép kéo theo sau luôn đúng:

$$
A^{2008} = A^{\top} \implies A^{2010} = A.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Yu. G. Prokhorov.*

**Lời giải.** Chỉ cần chứng minh khẳng định cho phân số tối giản $$\frac{m}{n}$$. Nhận xét rằng $$1201$$ là số nguyên tố. Vì vậy vành $$\mathbb{Z}_{1201}$$ là một trường. Trong trường này ta có đẳng thức $$\frac{1}{1} + \frac{1}{2} + \cdots + \frac{1}{1200} = \frac{m}{n}$$ (mẫu số $$n$$ không chia hết cho $$1201$$). Ở vế trái, các mẫu số quét qua toàn bộ các phần tử khác không của trường. Do đó tất cả các số hạng của tổng này đều phân biệt và cũng quét qua toàn bộ các phần tử khác không của trường. Suy ra tổng này bằng không trong $$\mathbb{Z}_{1201}$$.

**Bài tập 1.** Chứng minh rằng $$m$$ thậm chí còn chia hết cho $$1201^2$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Trong bài toán có sáu phương trình tuyến tính thuần nhất biểu thị sự không đổi của số con gián trên mỗi mặt. Một trong các phương trình này là hệ quả của các phương trình còn lại. Thật vậy, nếu biết số con gián trên mọi mặt trừ trần nhà là không đổi, thì số con gián trên trần nhà cũng không đổi vì tổng số con gián không thay đổi khi bò. (Chính xác hơn, tổng cả sáu phương trình bằng phương trình không.) Đây là phụ thuộc duy nhất giữa các phương trình, tức là bất kỳ 5 phương trình nào trong số 6 phương trình đều độc lập. Để chứng minh điều đó, chỉ cần chỉ ra các tình huống thỏa mãn mọi phương trình trừ hai phương trình (tùy ý). Nói cách khác, ta cần xây dựng các ví dụ khi số con gián trên mỗi mặt, trừ đúng hai mặt đó, là không đổi. Nếu nói về hai mặt kề nhau, chẳng hạn sàn nhà và một bức tường, thì có thể xét tình huống: trong phòng chỉ có một con gián, nó ở trên sàn rồi bò lên tường. Khi đó số con gián trên mọi mặt trừ sàn và tường đó không đổi. Còn nếu nói về hai mặt đối diện, chẳng hạn sàn nhà và trần nhà, thì tình huống phù hợp là: trong phòng chỉ có hai con gián, một ở sàn, một ở tường; lúc nửa đêm con gián từ sàn bò lên bức tường đó, còn con gián từ tường bò lên trần nhà. Khi đó số con gián trên mọi mặt trừ sàn và trần nhà không đổi.

Như vậy, số chiều của không gian nghiệm bằng mười chín ($$24 - 5$$). Bây giờ ta xây dựng 19 nghiệm độc lập tuyến tính. Với mỗi cạnh trong mười hai cạnh $$e$$ của hình hộp chữ nhật, xét nghiệm đơn giản nhất sau:

- $$D_e$$: *trong phòng chỉ có hai con gián ở hai mặt được phân cách bởi cạnh $$e$$; lúc nửa đêm hai con gián này đổi chỗ cho nhau.*

Ngoài ra, với mỗi đỉnh trong tám đỉnh $$v$$ của hình hộp chữ nhật, xét nghiệm tiếp theo phức tạp hơn một chút:

- $$T_v$$: *trong phòng chỉ có ba con gián ở ba mặt kề với đỉnh $$v$$; lúc nửa đêm ba con gián này đổi chỗ cho nhau theo chu trình, theo chiều kim đồng hồ (nếu nhìn từ bên trong căn phòng).*

Hai mươi nghiệm này tất nhiên phụ thuộc tuyến tính: $$\sum_e D_e = \sum_v T_v$$. Ta sẽ chứng minh rằng đây là sự phụ thuộc duy nhất, tức là nếu

$$
\sum_e \lambda_e D_e + \sum_v \mu_v T_v = 0 \quad \text{với 20 số } \lambda_e \text{ và } \mu_v \text{ nào đó,} \tag{*}
$$

thì tất cả các $$\lambda_e$$ bằng nhau, tất cả các $$\mu_v$$ bằng nhau và $$\lambda_e = -\mu_v$$. Từ đó hiển nhiên suy ra bất kỳ 19 nghiệm nào trong 20 nghiệm của ta đều độc lập tuyến tính và do đó lập thành một hệ nghiệm cơ bản.

Tập trung vào một cạnh $$e$$ nào đó. Không mất tính tổng quát, coi cạnh này ngăn cách sàn nhà với bức tường phía bắc. Ký hiệu đầu tây của cạnh là $$w$$, đầu đông là $$u$$ (trong tệp gốc có Hình 1 minh họa cạnh $$e$$ giữa tường phía bắc và sàn nhà với hai đầu $$w, u$$, hai chu trình $$T_w, T_u$$ và phép đổi chỗ $$D_e$$). Với mỗi nghiệm $$s$$, gán số $$y_e(s)$$ là số con gián bò lên tường phía bắc qua cạnh $$e$$. (Đại lượng này là một trong 24 ẩn số ban đầu.) Khi đó $$y_e(D_e) = 1$$ và $$y_e(T_u) = 1$$, còn với 18 nghiệm còn lại thì $$y_e$$ bằng không.

Bây giờ áp dụng hàm $$y_e(\cdot)$$ vào cả hai vế của đẳng thức $$(*)$$, ta nhận được $$\mu_u = -\lambda_e$$. Vì lý do tương tự, $$\mu_w = -\lambda_e$$ (đặc biệt, $$\mu_u = \mu_w$$). Do cạnh $$e$$ tùy ý và đồ thị tạo bởi các cạnh của hình hộp chữ nhật liên thông, suy ra $$\mu_v = -\lambda_e$$ với mọi đỉnh $$v$$ và mọi cạnh $$e$$, điều phải chứng minh.

**Bài tập.** Giải bài toán tương tự cho một khối đa diện lồi tùy ý. Những hiệu ứng mới nào xuất hiện trên các khối đa diện không lồi?
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: A. E. Guterman.* Xem thêm bài báo Arno Van Den Essen, “Magic Squares and Linear Algebra”, *American Mathematical Monthly*, vol. 97, No. 1 (1990), 60–62.

**Đáp số.**
- Với $$n = 1$$ và $$n = 2$$, số chiều bằng $$1$$.
- Với $$n \geqslant 3$$, trong trường hợp tổng quát số chiều bằng $$n^2 - 2n$$.
- Có đúng một ngoại lệ: $$n = 4$$, $$\operatorname{char} \mathbb{F} = 2$$. Khi đó số chiều bằng $$9$$, tức là $$n^2 - 2n + 1$$.

**Lời giải 1.** Đưa vào các ký hiệu sau. Cho:
- $$\mathbb{F}$$ là trường cơ sở;
- $$\mathbb{F}^n$$ là không gian tuyến tính $$n$$-chiều trên $$\mathbb{F}$$;
- $$M_n(\mathbb{F})$$ là tập hợp các ma trận $$n \times n$$ với hệ số trong $$\mathbb{F}$$;
- $$E$$ là ma trận đơn vị;
- $$J$$ là ma trận có các số 1 trên đường chéo phụ và tất cả các phần tử còn lại bằng 0;
- $$C_i$$ là ma trận có cột thứ $$i$$ gồm toàn số 1 và các phần tử còn lại bằng 0;
- $$R_i$$ là ma trận có hàng thứ $$i$$ gồm toàn số 1 và các phần tử còn lại bằng 0;
- $$\langle A, B \rangle = \operatorname{tr}(AB^{\top})$$ với $$A, B \in M_n(\mathbb{F})$$, trong đó $$B^{\top}$$ là ma trận chuyển vị;
- $$\mathcal{M}_n \subset M_n(\mathbb{F})$$ là không gian các ma trận ma phương $$n \times n$$.

Với các ký hiệu trên, điều kiện ma phương được viết lại như sau: *ma trận $$A \in M_n(\mathbb{F})$$ là ma phương khi và chỉ khi với mọi $$i, j = 1, \ldots, n$$ ta có*

$$
\langle C_i, A \rangle = \langle R_j, A \rangle = \langle E, A \rangle = \langle J, A \rangle.
$$

Dễ thấy rằng với mọi hằng số $$c \in \mathbb{F}$$, điều kiện $$\langle R_n, A \rangle = c$$ suy ra từ các điều kiện

$$
\langle C_i, A \rangle = \langle R_j, A \rangle = \langle E, A \rangle = \langle J, A \rangle = c,
$$

trong đó $$i = 1, \ldots, n$$; $$j = 1, \ldots, n - 1$$.

Như vậy, ma trận $$A \in M_n(\mathbb{F})$$ là ma phương khi và chỉ khi với mọi $$i = 1, \ldots, n$$; $$j = 1, \ldots, n - 1$$ ta có

$$
\langle C_i, A \rangle = \langle R_j, A \rangle = \langle E, A \rangle = \langle J, A \rangle. \tag{1}
$$

Trong định lý 1, ta sẽ đưa hệ này về hệ thuần nhất và tính số chiều của không gian nghiệm dưới dạng hiệu giữa số ẩn và hạng của ma trận hệ số.

Trước hết ta chứng minh rằng ngoại trừ hai trường hợp (sẽ xét riêng trong bổ đề 2), ma trận mà các hàng là các vectơ $$C_i, R_j, E, J$$ có hạng cực đại, tức là các hàng của nó độc lập tuyến tính trong $$\mathbb{F}^{n^2}$$.

**Bổ đề 1.** *Cho $$n \geqslant 3$$. Khi đó các vectơ $$C_1, \ldots, C_n, R_1, \ldots, R_{n-1}, E, J$$ độc lập tuyến tính trong không gian $$\mathbb{F}^{n^2}$$ ngoại trừ hai trường hợp:*

*A) $$n = 3$$ và $$\operatorname{char} \mathbb{F} = 3$$, hoặc*

*Б) $$n = 4$$ và $$\operatorname{char} \mathbb{F} = 2$$.*

*Chứng minh.* Giả sử tồn tại các hằng số $$\alpha_1, \ldots, \alpha_n, \beta_1, \ldots, \beta_{n-1}, \gamma, \delta$$ sao cho

$$
\alpha_1 C_1 + \cdots + \alpha_n C_n + \beta_1 R_1 + \cdots + \beta_{n-1} R_{n-1} + \gamma E + \delta J = 0.
$$

Để tiện ký hiệu, ta xem các vectơ này như ma trận. Đặt

$$
X = (x_{i,j}) = \alpha_1 C_1 + \cdots + \alpha_n C_n + \beta_1 R_1 + \cdots + \beta_{n-1} R_{n-1} + \gamma E + \delta J = 0 \in M_n(\mathbb{F}).
$$

1. Xét các phần tử $$x_{n,2}, \ldots, x_{n,n-1}$$. Đẳng thức $$x_{n,2} = \cdots = x_{n,n-1} = 0$$ kéo theo $$\alpha_2 = \cdots = \alpha_{n-1} = 0$$.
2. Khi đó từ $$x_{1,2} = 0$$ suy ra $$\beta_1 = 0$$.
3. Khi đó từ $$x_{1,1} = x_{n,1} = x_{n,n} = 0$$ suy ra $$\alpha_1 + \gamma = \alpha_1 + \delta = \alpha_n + \gamma$$, từ đó $$\alpha_1 = \alpha_n = -\gamma = -\delta$$. Xét các trường hợp con:
   - a) Nếu $$\alpha_1 = 0$$, thì $$\alpha_n = -\gamma = -\delta = 0$$, do đó $$\beta_2 = \cdots = \beta_{n-1} = 0$$, vì các vectơ $$R_2, \ldots, R_{n-1}$$ độc lập tuyến tính.
   - b) Nếu $$\alpha_1 \neq 0$$, chia cho số khác không này, không mất tính tổng quát ta giả sử $$\alpha_1 = 1$$, từ đó theo mục 3 ta có $$\alpha_n = 1$$, $$\gamma = \delta = -1$$. *(Lưu ý: bản gốc ghi nhầm «по п. 2».)*
     - b.1) Nếu $$n > 4$$, xét các phần tử $$x_{2,2}$$ và $$x_{2,3}$$ ta được: (i) từ $$x_{2,2} = 0$$ suy ra $$\beta_2 - 1 = 0$$, tức là $$\beta_2 = 1$$; và (ii) từ $$x_{2,3} = 0$$ suy ra $$\beta_2 = 0$$, mâu thuẫn với (i). Vậy khi $$n > 4$$ trường hợp b) không xảy ra.
     - b.2) Nếu $$n = 4$$, từ $$x_{2,1} = 0$$ suy ra $$\beta_1 = -1$$, còn từ $$x_{2,2} = 0$$ suy ra $$\beta_2 = 1$$ — mâu thuẫn vì theo giả thiết $$\operatorname{char} \mathbb{F} \neq 2$$, nên trường hợp b) lại không xảy ra.
     - b.3) Nếu $$n = 3$$, hàng thứ hai của ma trận $$X$$ có dạng $$(\beta_2 + 1, \beta_2 - 2, \beta_2 + 1)$$. Vì $$X = 0$$, điều này lại mâu thuẫn với việc $$\operatorname{char} \mathbb{F} \neq 3$$.

Như vậy, trường hợp b) không bao giờ xảy ra, tức là các vectơ độc lập tuyến tính. $$\square$$

Ta xét ma trận hệ số của hệ $$(1)$$ trong hai trường hợp còn lại.

**Bổ đề 2.**
1. *Cho $$n = 3$$ và $$\operatorname{char} \mathbb{F} = 3$$. Khi đó $$C_1, C_2, C_3, R_1, R_2, E$$ độc lập tuyến tính trên $$\mathbb{F}$$ và $$J = C_1 + C_3 - E - R_2$$.*
2. *Cho $$n = 4$$ và $$\operatorname{char} \mathbb{F} = 2$$. Khi đó $$C_1, C_2, C_3, C_4, R_1, R_2, R_3, E$$ độc lập tuyến tính trên $$\mathbb{F}$$ và $$J = C_1 + C_4 + E + R_2 + R_3$$.*

*Chứng minh xin dành cho bạn đọc như một bài tập không khó.* $$\square$$

**Định lý 1.** *Cho $$n \geqslant 3$$. Khi đó $$\dim \mathcal{M}_n = n^2 - 2n$$ ngoại trừ trường hợp $$n = 4$$, $$\operatorname{char} \mathbb{F} = 2$$. Trong trường hợp $$\operatorname{char} \mathbb{F} = 2$$ (và $$n = 4$$), số chiều $$\dim \mathcal{M}_4 = 9$$ ($$= n^2 - 2n + 1$$).*

*Chứng minh.* *Trường hợp 1.* Trước hết xét các trường hợp $$n > 4$$, hoặc $$n = 4$$ và $$\operatorname{char} \mathbb{F} \neq 2$$, hoặc $$n = 3$$ và $$\operatorname{char} \mathbb{F} \neq 3$$.

Đặt $$B_i = C_i$$ ($$i = 1, \ldots, n$$), $$B_{n+j} = R_j$$ ($$j = 1, \ldots, n - 1$$), $$B_{2n} = E$$, $$B_{2n+1} = J$$. Đặt $$D_k = B_k - B_{k+1}$$ ($$k = 1, \ldots, 2n$$). *(Lưu ý: bản gốc in nhầm chỉ số là $$B_{j+n}$$ và ở dòng dưới ghi nhầm trường hợp là «$$n = 4$$, $$\operatorname{char} \mathbb{F} = 2$$» bị thiếu chữ $$n = 4$$ trong phát biểu định lý.)*

Dễ thấy hệ phương trình $$(1)$$ tương đương với hệ phương trình

$$
\langle D_i, A \rangle = 0 \qquad (i = 1, \ldots, 2n).
$$

Theo bổ đề 1, các vectơ $$D_1, \ldots, D_{2n}$$ độc lập tuyến tính trên $$\mathbb{F}$$. Khi đó theo định lý về số chiều của không gian nghiệm của hệ phương trình tuyến tính thuần nhất, số chiều của không gian ma trận ma phương bằng hiệu giữa số ẩn ($$n^2$$ hệ số của ma trận) và hạng của ma trận hệ số, tức là $$n^2 - 2n$$.

*Trường hợp 2.* Xét trường hợp $$n = 3$$ và $$\operatorname{char} \mathbb{F} = 3$$. Thay $$J = C_1 + C_3 - E - R_2$$ vào hệ $$(1)$$, ta được $$\langle J, A \rangle = 0$$. Khi đó hệ $$(1)$$ chuyển về dạng:

$$
\langle C_1, A \rangle = \langle C_2, A \rangle = \langle C_3, A \rangle = \langle R_1, A \rangle = \langle R_2, A \rangle = \langle E, A \rangle = 0.
$$

Ở đây có 6 phương trình và chúng độc lập tuyến tính theo bổ đề 2.1. Từ đó $$\dim \mathcal{M}_3 = 9 - 6 = 3 = n^2 - 2n$$. *(Lưu ý: bản gốc in nhầm $$\dim \mathcal{M}_n$$ thay vì $$\dim \mathcal{M}_3$$.)*

*Trường hợp 3.* Xét trường hợp $$n = 4$$ và $$\operatorname{char} \mathbb{F} = 2$$. Vì $$J = C_1 + C_4 + E + R_2 + R_3$$ theo bổ đề 2.2, kiểm tra trực tiếp cho thấy đại lượng $$\langle J, A \rangle$$ có thể tùy ý trong $$\mathbb{F}$$. Như trong trường hợp 1, đặt $$B_i = C_i$$ ($$i = 1, \ldots, 4$$), $$B_{4+j} = C_j$$ (tức là $$R_j$$, $$j = 1, 2, 3$$), $$B_8 = E$$ và $$D_i = B_{i+1} - B_i$$ ($$i = 1, \ldots, 7$$). Các vectơ $$D_i$$ độc lập tuyến tính theo bổ đề 2.2. Từ đó $$\dim \mathcal{M}_4 = 16 - 7 = 9$$. $$\square$$

**Lời giải 2.** Ta gọi một ma trận ma phương là *$$c$$-ma phương* nếu các tổng nói trên bằng $$c$$.

**Bổ đề 3.** *Trên trường $$\mathbb{F}$$, mọi ma trận ma phương $$n \times n$$ đều là $$0$$-ma phương khi và chỉ khi hoặc $$n = \operatorname{char} \mathbb{F} = 2$$, hoặc $$n = \operatorname{char} \mathbb{F} = 3$$.*

*Chứng minh.* Dưới đây là các ví dụ về ma trận $$1$$-ma phương:

<div style="overflow-x:auto" markdown="1">

$$
\left(\begin{array}{cccccccccccccccc}
\mathbf{1}&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0\\
0&0&\mathbf{1}&0&0&0&0&0&0&0&0&0&0&0&0&0\\
0&0&0&0&\mathbf{1}&0&0&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&0&\mathbf{1}&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&0&0&0&\mathbf{1}&0&0&0&0&0&0&0\\
0&0&0&0&0&0&0&0&0&0&\mathbf{1}&0&0&0&0&0\\
0&0&0&0&0&0&0&0&0&0&0&0&\mathbf{1}&0&0&0\\
0&0&0&0&0&0&0&0&0&0&0&0&0&0&\mathbf{1}&0\\
0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&\mathbf{1}\\
0&\mathbf{1}&0&0&0&0&0&0&0&0&0&0&0&0&0&0\\
0&0&0&\mathbf{1}&0&0&0&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&\mathbf{1}&0&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&0&0&\mathbf{1}&0&0&0&0&0&0&0&0\\
0&0&0&0&0&0&0&0&0&\mathbf{1}&0&0&0&0&0&0\\
0&0&0&0&0&0&0&0&0&0&0&\mathbf{1}&0&0&0&0\\
0&0&0&0&0&0&0&0&0&0&0&0&0&\mathbf{1}&0&0
\end{array}\right),
$$

</div>

*(Chú thích: ma trận mẫu trên là ví dụ minh họa từ tệp gốc cho $$n$$ chẵn $$> 3$$; tương tự, tệp gốc đưa ra ví dụ cỡ $$16 \times 16$$ cho $$n$$ lẻ $$> 3$$ — xem bản PDF gốc để đối chiếu chính xác vị trí các số 1 in đậm — cùng hai ma trận cỡ nhỏ dưới đây:)*

$$
\frac{1}{3} \begin{pmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{pmatrix}, \qquad \frac{1}{2} \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}.
$$

Ví dụ thứ nhất dùng được cho mọi trường và mọi số chẵn $$n > 3$$ *(chú thích gốc: có thể đặt các quân cờ trên bàn cờ sao cho trên mỗi hàng ngang, mỗi cột dọc và mỗi trong hai đường chéo chính có đúng một quân cờ không?)*, ví dụ thứ hai cho mọi trường và mọi số lẻ $$n > 3$$, ví dụ thứ ba phù hợp khi $$n = 3 \neq \operatorname{char} \mathbb{F}$$, và ví dụ thứ tư khi $$n = 2 \neq \operatorname{char} \mathbb{F}$$.

Trong hai trường hợp ngoại lệ còn lại, mọi ma trận ma phương đều là $$0$$-ma phương, nhờ các đồng nhất thức sau đúng với mọi ma trận $$X$$:

$$
\begin{aligned}
\text{nếu } n = 2, \quad &\text{thì } J = R_1 + C_1 - 2x_{11}, \\
\text{nếu } n = 3, \quad &\text{thì } 2J = R_1 + R_3 + 2C_2 + 2E - 3(x_{12} + x_{32}).
\end{aligned} \tag{2}
$$

Ở đây và về sau các ký hiệu $$R_i, C_i, E$$ và $$J$$ chỉ tổng các phần tử của hàng thứ $$i$$, cột thứ $$i$$, đường chéo chính và đường chéo phụ tương ứng. $$\square$$

Bổ đề này cho thấy số chiều của không gian ma trận ma phương lớn hơn số chiều của không gian ma trận $$0$$-ma phương đúng 1 đơn vị, trừ các trường hợp $$n = \operatorname{char} \mathbb{F} = 2$$ và $$n = \operatorname{char} \mathbb{F} = 3$$ (trong đó hai số chiều bằng nhau). Về sau ta giả sử $$n > 2$$; các trường hợp một chiều và hai chiều là tầm thường và dành cho bạn đọc.

Các điều kiện $$0$$-ma phương $$R_i = 0$$, $$C_i = 0$$, $$E = 0$$ và $$J = 0$$ tạo thành một hệ gồm $$2n + 2$$ phương trình tuyến tính thuần nhất. Giữa các phương trình này có một phụ thuộc tuyến tính hiển nhiên: $$\sum R_i = \sum C_i$$. Để chứng minh không có phụ thuộc nào khác, chỉ cần xây dựng các ma trận $$\mathbf{E}$$, $$\mathbf{J}$$ và $$\mathbf{S}_{ij}$$ sao cho:
- $$\mathbf{E}$$ thỏa mãn mọi phương trình, trừ $$E = 0$$;
- $$\mathbf{J}$$ thỏa mãn mọi phương trình, trừ $$J = 0$$;
- $$\mathbf{S}_{ij}$$ thỏa mãn mọi phương trình, trừ $$R_i = 0$$ và $$C_j = 0$$.

Xây dựng được ma trận $$\mathbf{E}$$, ta chứng minh rằng phương trình $$E = 0$$ không suy ra từ các phương trình còn lại, tức là không có sự phụ thuộc nào giữa các phương trình chứa phương trình này. Ma trận $$\mathbf{J}$$ có ý nghĩa tương tự. Còn nếu ta xây dựng được các ma trận $$\mathbf{S}_{ij}$$, ta chứng minh rằng mọi sự phụ thuộc chứa $$R_i$$ thì cũng chứa $$C_j$$; kết hợp với đẳng thức $$\sum R_i = \sum C_i$$, ta thu được rằng $$R_i$$ và $$C_j$$ xuất hiện trong mọi sự phụ thuộc với các hệ số đối nhau. Từ đó suy ra $$\sum R_i = \sum C_i$$ là sự phụ thuộc duy nhất (sai khác một hằng số tỷ lệ).

Các ví dụ về ma trận $$\mathbf{E}$$ là: ma trận cỡ $$n \times n$$ (minh họa ở cỡ $$16 \times 16$$ trong bản gốc) có khối góc trên trái $$2 \times 3$$ bằng $$\begin{pmatrix} 1 & 0 & -1 \\ -1 & 0 & 1 \end{pmatrix}$$ và tất cả các phần tử còn lại bằng $$0$$ (dùng cho mọi trường khi $$n > 4$$); cùng với

$$
\frac{1}{4}\begin{pmatrix} 1 & -1 & 0 & 0 \\ -1 & 1 & 0 & 0 \\ 0 & 0 & 1 & -1 \\ 0 & 0 & -1 & 1 \end{pmatrix}, \qquad \frac{1}{3}\begin{pmatrix} 1 & 0 & -1 \\ -1 & 1 & 0 \\ 0 & -1 & 1 \end{pmatrix}.
$$

Ví dụ thứ nhất dùng cho mọi trường khi $$n > 4$$, ví dụ thứ hai khi $$n = 4$$ và $$\operatorname{char} \mathbb{F} \neq 2$$, ví dụ thứ ba khi $$n = 3 \neq \operatorname{char} \mathbb{F}$$. Trong trường hợp $$n = 3 = \operatorname{char} F$$ các ví dụ như vậy không thể tồn tại do đồng nhất thức $$(2)$$. Trong trường hợp $$n = 4$$ và $$\operatorname{char} \mathbb{F} = 2$$ cũng không thể xây dựng ví dụ tương tự do đồng nhất thức sau đúng với mọi ma trận $$X$$:

$$
\text{nếu } n = 4, \quad \text{thì } E = R_2 + R_3 + C_1 + C_4 + J - 2(x_{14} + x_{21} + x_{23} + x_{24} + x_{31} + x_{32} + x_{34} + x_{41}).
$$

Các ma trận $$\mathbf{J}$$ được xây dựng tương tự (bạn sẽ thấy chúng nếu quay cuốn sách này một góc $$\frac{\pi}{2}$$), còn các ví dụ về ma trận $$\mathbf{S}_{ij}$$ có thể nhận được hoàn toàn miễn phí:

$$
\mathbf{S}_{ij} = \begin{cases}
E_{ij} \text{ (ma trận đơn vị cơ sở)}, & \text{nếu } i \neq j \neq n - i + 1; \\
E_{ij} - \mathbf{E}, & \text{nếu } i = j \neq n - i + 1; \\
E_{ij} - \mathbf{J}, & \text{nếu } i \neq j = n - i + 1; \\
E_{ij} - \mathbf{E} - \mathbf{J}, & \text{nếu } i = j = n - i + 1.
\end{cases}
$$

Như vậy, trong mọi trường hợp trừ $$n = 3 = \operatorname{char} \mathbb{F}$$ và $$n = 4 = 2\operatorname{char} \mathbb{F}$$, không gian ma trận $$0$$-ma phương được xác định bởi hệ $$2n + 1$$ phương trình tuyến tính thuần nhất độc lập của $$n^2$$ ẩn và do đó số chiều của không gian này bằng $$n^2 - 2n - 1$$. Số chiều của không gian tất cả các ma trận ma phương trong các tình huống này, như đã lưu ý, lớn hơn 1 đơn vị. Hai trường hợp ngoại lệ xin dành cho bạn đọc.

**Bài tập 1.** Một ma trận gọi là *bán ma phương* nếu tổng các phần tử trên mỗi hàng và mỗi cột bằng nhau. Hãy tìm số chiều của không gian các ma trận bán ma phương. Chứng minh rằng các ma trận bán ma phương, khác với ma trận ma phương, tạo thành một đại số. Hãy tìm một hệ sinh cực tiểu của đại số này.

**Bài tập 2.** Chứng minh rằng trong mọi ma trận vuông $$A$$ cấp lớn hơn hai trên trường đặc số không, có thể thay đổi (một cách duy nhất) hàng cuối cùng, cột cuối cùng và phần tử $$a_{11}$$ để thu được một ma trận ma phương.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Ý tưởng chứng minh là ma trận $$EX - AT$$ ít khi suy biến hơn ma trận $$BK$$. Từ “ma trận” ở đây và về sau chỉ ma trận $$3 \times 3$$ trên trường có một trăm linh một phần tử.

Ta sẽ dùng thuật ngữ xác suất, nhưng người đọc không cần bất kỳ kiến thức lý thuyết xác suất nào. Xác suất để tích hai ma trận suy biến chỉ cần hiểu là tỷ số giữa số cặp ma trận $$(A, B)$$ sao cho $$\lvert AB \rvert = 0$$ và tổng số cặp ma trận (tức là $$101^{18}$$).

**Xác suất để một ma trận ngẫu nhiên suy biến là bao nhiêu?** Xác suất $$a$$ này rất nhỏ. Thật vậy, số ma trận không suy biến được cho bởi công thức

$$
\lvert \mathbf{GL}_3(\mathbb{Z}_{101}) \rvert = (101^3 - 1)(101^3 - 101)(101^3 - 101^2),
$$

vì hàng thứ nhất của ma trận không suy biến có thể là bất kỳ hàng khác không nào ($$101^3 - 1$$ khả năng); khi hàng thứ nhất đã chọn, hàng thứ hai có thể là bất kỳ hàng nào không tỷ lệ với hàng thứ nhất ($$101^3 - 101$$ khả năng); khi hai hàng đầu đã chọn, hàng thứ ba có thể là bất kỳ hàng nào không là tổ hợp tuyến tính của hai hàng đầu ($$101^3 - 101^2$$ khả năng). Do đó xác suất để một ma trận ngẫu nhiên không suy biến rất lớn:

$$
1 - a = \frac{\lvert \mathbf{GL}_3(\mathbb{Z}_{101}) \rvert}{101^9} = \frac{(101^3 - 1)(101^3 - 101)(101^3 - 101^2)}{101^9} = \left(1 - \frac{1}{101^3}\right)\left(1 - \frac{1}{101^2}\right)\left(1 - \frac{1}{101}\right) > \left(\frac{99}{100}\right)^3 \gg \frac{5}{6}.
$$

Thử nghiệm trên máy tính cho thấy thực tế $$a < 0{,}01$$, nhưng đối với ta chỉ cần đánh giá tay $$a < \frac{1}{6}$$ là đủ.

**Xác suất để tích của hai ma trận ngẫu nhiên suy biến là bao nhiêu?** Tích hai ma trận không suy biến khi và chỉ khi từng thừa số đều không suy biến. Do đó xác suất $$b$$ ta cần tìm tính được theo công thức

$$
b = 1 - (1 - a)^2 = 2a - a^2.
$$

**Xác suất để ma trận $$AB - CD$$ suy biến là bao nhiêu?** Với xác suất $$c$$ này không khó có đánh giá

$$
c < a + a^2.
$$

Thật vậy, ta tách $$c$$ thành tổng ba số hạng: $$c = c_1 + c_2 + c_3$$, trong đó:
- $$c_1$$ là xác suất để $$\lvert AB - CD \rvert = 0$$ và $$\lvert A \rvert \neq 0$$;
- $$c_2$$ là xác suất để $$\lvert AB - CD \rvert = 0$$, $$\lvert A \rvert = 0$$ và $$\lvert C \rvert \neq 0$$;
- $$c_3$$ là xác suất để $$\lvert AB - CD \rvert = 0$$, $$\lvert A \rvert = 0$$ và $$\lvert C \rvert = 0$$.

Ta tìm $$c_1$$. Nhân với ma trận không suy biến $$A^{-1}$$, ta thấy $$c_1$$ trùng với xác suất để $$\lvert B - A^{-1} CD \rvert = 0$$ và $$\lvert A \rvert \neq 0$$. Suy ra

$$
c_1 = a(1 - a).
$$

(Bạn hiểu tại sao không? *Chú thích gốc:* Vì giữa hai tập hợp các bộ bốn ma trận $$\{(A, B, C, D) : \lvert B - A^{-1}CD \rvert = 0,\ \lvert A \rvert \neq 0\}$$ và $$\{(A, B, C, D) : \lvert B \rvert = 0,\ \lvert A \rvert \neq 0\}$$ có tương ứng song ánh $$(A, B, C, D) \mapsto (A, B - A^{-1}CD, C, D)$$, và xác suất rơi vào tập thứ hai hiển nhiên bằng $$a(1 - a)$$.)

Tương tự ta tìm $$c_2$$. Nhân với ma trận không suy biến $$C^{-1}$$, ta thấy $$c_2$$ trùng với xác suất để $$\lvert C^{-1}AB - D \rvert = 0$$, $$\lvert A \rvert = 0$$ và $$\lvert C \rvert \neq 0$$. Suy ra

$$
c_2 = a^2(1 - a)
$$

vì cùng lý do đó.

Còn về xác suất $$c_3$$, ta không cần quá chi li mà chỉ cần nói $$c_3$$ không vượt quá xác suất để cả $$A$$ và $$C$$ đồng thời suy biến, tức là $$c_3 \leqslant a^2$$.

Tổng kết lại, xác suất suy biến chung của ma trận $$AB - CD$$ được đánh giá như sau:

$$
c = c_1 + c_2 + c_3 \leqslant a(1 - a) + a^2(1 - a) + a^2 = a + a^2 - a^3 < a + a^2.
$$

Được trang bị những kiến thức này, ta bắt tay vào giải bài toán. Để bất đẳng thức $$\operatorname{rk}(MEX - MAT) > \operatorname{rk}(BMK)$$ xảy ra, chỉ cần các ma trận $$M$$ và $$EX - AT$$ không suy biến, còn ma trận $$BK$$ suy biến. Do đó xác suất xảy ra bất đẳng thức này không nhỏ hơn

$$
(1 - a)(1 - c)b > (1 - a)(1 - a - a^2)(2a - a^2) = a(1 - a - a^2)(1 - a)(2 - a).
$$

Để bất đẳng thức ngặt ngược lại cho hạng xảy ra, nhất thiết ma trận $$EX - AT$$ phải suy biến (vì nếu ngược lại thì $$\operatorname{rk}(MEX - MAT) = \operatorname{rk}(M) \geqslant \operatorname{rk}(BMK)$$). Do đó xác suất xảy ra bất đẳng thức không mong muốn nhỏ hơn $$c$$, tức là nhỏ hơn

$$
a + a^2 = a(1 + a).
$$

Còn lại nhận xét rằng

$$
1 + a < (1 - a - a^2)(1 - a)(2 - a) = 2 - 5a + 2a^2 + 2a^3 - a^4
$$

hay tương đương,

$$
1 - 6a + 2a^2 + 2a^3 - a^4 > 0.
$$

*(Lưu ý: bản gốc in nhầm số hạng $$-6a$$ thành $$-6$$ ở dòng công thức, nhưng dòng ngay sau viết đúng là $$1 - 6a$$.)*

Vế trái ở đây lớn hơn $$1 - 6a$$, nên mọi thứ đều ổn khi $$a < \frac{1}{6}$$.

**Bài tập.** Hãy nghiên cứu bài toán tương tự trên một trường hữu hạn tùy ý. Biết đâu trên các trường rất nhỏ những người bạn của chúng ta có thể thắng được ta?
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: E. S. Golod.*

**Lời giải 1.** Trước hết ta chứng minh $$g_1$$ chia hết cho $$d = \gcd\left(\frac{f_i}{(f_1, f_i)},\ i = 2, \ldots, n\right)$$, và để làm điều đó ta chứng minh $$g_1$$ chia hết cho $$p^k$$ — lũy thừa lớn nhất của đa thức bất khả quy $$p$$ nằm trong ước chung lớn nhất nói trên. Nếu $$k = 0$$ thì không có gì phải chứng minh. Giả sử $$k > 0$$ và $$p$$ có mặt trong $$f_i$$ với bội $$k_i$$. Khi đó $$k_i > k_1$$ với mọi $$i \geqslant 2$$ và

$$
k = \min\{k_i - k_1,\ i = 2, \ldots, n\}.
$$

Vậy,

$$
f_1 g_1 = -\sum_{i=2}^{n} f_i g_i \implies \left(\frac{f_1}{p^{k_1}}\right) g_1 = -\sum_{i=2}^{n} \left(\frac{f_i}{p^{k_1}}\right) g_i = -\sum_{i=2}^{n} \left(\frac{f_i}{p^{k_i}}\right) p^{k_i - k_1} g_i \implies p^k \mid g_1.
$$

Vì $$d$$ biểu diễn được dưới dạng

$$
d = \sum_{i=2}^{n} u_i \frac{f_i}{(f_1, f_i)}
$$

với một số đa thức $$u_i$$ nào đó, nên $$g_1$$ cũng biểu diễn được dưới dạng yêu cầu.

Đối với đa thức hai biến thì khẳng định này sai: chọn

$$
f_1 = x + y, \qquad f_2 = x, \qquad f_3 = y.
$$

Khi đó $$f_1 - f_2 - f_3 = 0$$ và $$(f_1, f_2) = (f_1, f_3) = 1$$, nhưng $$1 \neq h_2 x + h_3 y$$.

**Lời giải 2.** Ta trình bày thêm một lời giải nữa dựa trên thao tác với iđêan trong vành đa thức. Cho $$F$$ là một trường, $$I$$ là một iđêan trong $$F[x]$$ và $$f$$ là một đa thức. *Iđêan phân số* (thương iđêan) $$I : f$$ được định nghĩa là iđêan $$\{g \in F[x] \mid fg \in I\}$$. Bài toán có thể phát biểu lại thành: *chứng minh rằng iđêan phân số $$(f_2, \ldots, f_n) : f_1$$ nằm trong iđêan $$\left(\frac{f_2}{(f_1, f_2)}, \ldots, \frac{f_n}{(f_1, f_n)}\right)$$.*

**Bài tập 1.** Chứng minh rằng $$(g) : f = \left(\frac{g}{(f, g)}\right)$$.

Gọi $$h$$ là ước chung lớn nhất của các đa thức $$f_2, \ldots, f_n$$. Khi đó

$$
(f_2, \ldots, f_n) : f_1 = (h) : f_1 = \left(\frac{h}{(f_1, h)}\right) = \left(\frac{f_2}{(f_1, h)}, \ldots, \frac{f_n}{(f_1, h)}\right) \subset \left(\frac{f_2}{(f_1, f_2)}, \ldots, \frac{f_n}{(f_1, f_n)}\right),
$$

vì $$(f_1, h) \mid (f_1, f_k)$$.

**Bài tập 2.** Chứng minh rằng bao hàm thức cuối cùng giữa các iđêan thực chất là đẳng thức.

**Bài tập 3.** Giả sử iđêan $$I \cap (g)$$ được sinh bởi các đa thức $$p_1, \ldots, p_s$$. Hãy tìm một hệ sinh của iđêan $$I : g$$.

**Bài tập 4.** Cho $$I, J$$ là các iđêan trong $$F[x_1, \ldots, x_m]$$. *Thương của hai iđêan* $$I : J$$ là iđêan

$$
\{g \in F[x_1, \ldots, x_m] \mid fg \in I\ \forall f \in J\}.
$$

Chứng minh các đẳng thức sau:

$$
\left(\bigcap_{i=1}^{r} I_i\right) : J = \bigcap_{i=1}^{r} (I_i : J), \qquad I : \left(\sum_{i=1}^{r} J_i\right) = \bigcap_{i=1}^{r} (I : J_i), \qquad (I : J) : K = I : JK.
$$
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Trong lời giải bài toán này, để cho ngắn gọn ta gọi các nhóm giao hoán hữu hạn đơn giản là *nhóm*. Số nhóm cân bằng nhiều hơn hẳn. Thật vậy,

$$
\sum_{g \in G} g = \sum_{g \in G} (-g) = -\sum_{g \in G} g, \qquad \text{suy ra} \qquad 2 \sum_{g \in G} g = 0.
$$

Do đó, *mọi nhóm cấp lẻ đều cân bằng*, còn các nhóm cấp chẵn trở thành cân bằng sau khi cộng thêm nhóm cấp hai:

$$
\sum_{x \in \mathbb{Z}_2 \oplus G} x = \sum_{a \in \mathbb{Z}_2, g \in G} (a, g) = \left(\lvert G \rvert,\ 2 \sum_{g \in G} g\right) = (0, 0).
$$

Vì vậy, với mỗi nhóm không cân bằng $$G$$ có cấp $$\leqslant 2008$$, ta có thể cho tương ứng với một nhóm cân bằng $$f(G)$$ có cấp $$\leqslant 2008$$ theo quy tắc

$$
f(G) = \begin{cases} 2G, & \text{nếu } \lvert 2G \rvert \text{ lẻ}; \\ 2G \oplus \mathbb{Z}_2, & \text{nếu } \lvert 2G \rvert \text{ chẵn}. \end{cases} \qquad \text{Ở đây } 2G := \{2g \mid g \in G\}.
$$

Từ tính duy nhất của phân tích thành tổng trực tiếp các nhóm cyclic nguyên sơ (cấp lũy thừa nguyên tố) suy ra một nhóm không cân bằng $$G$$ được khôi phục duy nhất từ nhóm $$2G$$: nếu $$2G \simeq H$$ và $$\lvert G \rvert \geqslant \lvert H \rvert$$, thì $$G \simeq H \oplus \mathbb{Z}_2 \oplus \cdots \oplus \mathbb{Z}_2$$, nhưng khi đó chỉ có thể có đúng một trong các nhóm này là không cân bằng (nếu $$G \not\simeq H$$). Vậy ánh xạ $$f$$ là đơn ánh và số nhóm không cân bằng không lớn hơn số nhóm cân bằng. Còn lại nhận xét rằng các nhóm cấp 2008 (đều cân bằng) không nằm trong ảnh của ánh xạ $$f$$, vì nếu $$\lvert 2G \rvert = 2008$$ thì $$\lvert G \rvert$$ hoặc bằng 2008 (và khi đó $$G$$ cân bằng), hoặc quá lớn.

**Bài tập 1.** Hãy phát biểu và chứng minh một tiêu chuẩn cân bằng bằng ngôn ngữ phân tích thành tổng trực tiếp các nhóm cyclic nguyên sơ.

**Bài tập 2.** Chứng minh rằng $$\mathbb{Z}_2 \times G \simeq \mathbb{Z}_2 \times H \implies G \simeq H$$ với mọi nhóm hữu hạn $$G$$ và $$H$$, không nhất thiết giao hoán. Hơn nữa, $$\mathbb{Z}_2$$ ở đây cũng có thể thay bằng một nhóm hữu hạn bất kỳ (định lý Remak–Schmidt).
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Xét tác động của nhóm lên tập hợp tất cả các nhóm con của nó bằng phép liên hợp. Quỹ đạo của một nhóm con không chuẩn tắc không thể gồm một điểm. Do đó, trong điều kiện của định lý 3, cả ba nhóm con không chuẩn tắc đều liên hợp với nhau. Suy ra nhóm chuẩn hóa (tức là nhóm ổn định của tác động này) của mỗi nhóm con trong số đó có chỉ số 3, và vì vậy 3 chia hết cấp của nhóm. Trong trường hợp có đúng hai nhóm con không chuẩn tắc, tình huống hoàn toàn tương tự.

Với số bốn thì mọi chuyện hơi phức tạp hơn. Có thể xảy ra trường hợp tập bốn nhóm con không chuẩn tắc bị phân hoạch thành hai quỹ đạo độ dài hai. Giả sử cấp của nhóm không chia hết cho bốn. Nhóm chuẩn hóa của mỗi nhóm con trong bốn nhóm con không chuẩn tắc có chỉ số 2; suy ra cả bốn nhóm chuẩn hóa trùng nhau, vì giao của hai nhóm con phân biệt có chỉ số 2 sẽ có chỉ số 4. (Hãy chứng minh!) Cấp của nhóm chuẩn hóa chung $$N$$ này là lẻ (nếu không thì cấp của nhóm sẽ chia hết cho 4). Cấp của mọi phần tử $$y$$ không nằm trong $$N$$ là chẵn (bạn có hiểu tại sao không?). Do đó một lũy thừa nào đó $$y^k = x \notin N$$ có cấp 2. Suy ra $$G = N \cup xN$$. Nhưng nhóm con $$N$$ chuẩn hóa mọi thứ, và đặc biệt chuẩn hóa nhóm con cyclic $$\langle x \rangle$$ cấp 2, điều này có nghĩa là $$x$$ là phần tử trung tâm và do đó cũng chuẩn hóa mọi thứ, tức là nằm trong $$N$$. Mâu thuẫn này cho thấy định lý 4 giả định của phó giáo sư N. E. Normalnyi cũng đúng.

**Bài tập 1.** Có tồn tại các nhóm được nói đến trong bài toán này không, tức là các nhóm chứa đúng 2, 3 hoặc 4 nhóm con không chuẩn tắc?

**Bài tập 2.** Bạn nghĩ gì về định lý 5 tương lai của phó giáo sư N. E. Normalnyi?
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Giả sử ma trận thực $$A$$ thỏa mãn phương trình $$A^{2008} = A^{\top}$$. Lấy chuyển vị đẳng thức này, ta nhận được $$(A^{\top})^{2008} = A$$, và do đó $$A^{2008^2} = A$$. Như vậy, đa thức triệt tiêu $$x^{2008^2} - x$$ của toán tử $$\mathcal{A}$$ tương ứng không có nghiệm bội, và do đó toán tử này chéo hóa được (trên $$\mathbb{C}$$).

Nhân đẳng thức ban đầu $$A^{2008} = A^{\top}$$ với $$A$$, ta đi đến kết luận $$A^{2009} = A^{\top} A$$. Ở vế phải là ma trận của một toán tử đối xứng xác định không âm. Suy ra các lũy thừa bậc 2009 của các giá trị riêng của toán tử $$\mathcal{A}$$ là thực và không âm. Vì các giá trị riêng $$\lambda_k$$ này là nghiệm của đa thức triệt tiêu $$x^{2008^2} - x$$, ta thấy $$\lambda_k^{2009} \in \{0, 1\}$$. Do đó $$\lambda_k^{2010} = \lambda_k$$ và $$A^{2010} = A$$ (vì $$\mathcal{A}$$ chéo hóa được).

**Bài tập.** Chứng minh rằng không gian trên đó toán tử trong bài toán này tác động được phân tích thành tổng trực tiếp của hai không gian con $$\mathcal{A}$$-bất biến trực giao với nhau: trên một không gian $$\mathcal{A}$$ tác động như toán tử trực giao, còn trên không gian kia — như toán tử không.
</details>

<p class="mp-credit">Nguồn: «Решения задач третьей олимпиады», Olympic Đại số sinh viên lần thứ III, 14 ноября 2008 года, đề thi và lời giải, trang của Bộ môn Đại số cao cấp: <a href="http://halgebra.math.msu.ru/Olympiad/">http://halgebra.math.msu.ru/Olympiad/</a>. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
