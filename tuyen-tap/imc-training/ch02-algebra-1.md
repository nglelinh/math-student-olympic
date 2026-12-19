---
layout: page
title: "Chương 2: Đại số I — Tài liệu ôn luyện IMC"
lang: vi
permalink: /tuyen-tap/imc-training/ch02-algebra-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">Tài liệu ôn luyện IMC</a> / <strong>Chương 2: Đại số I</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chương 2 &middot; Trang 15–20
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Đại số về bản chất là ngành nghiên cứu về nhóm, vành, môđun và các đối tượng liên quan. Kiến thức cơ bản về nhóm là không thể thiếu tại kỳ thi IMC, đồng thời một số khái niệm lý thuyết vành nhẹ nhàng cũng thường rất hữu ích. Trong tài liệu này, chúng ta tập trung vào hai ứng dụng chính của đại số: lý thuyết số và nghiên cứu đa thức cùng các vành mô tả số học của chúng. Chương này nhằm xây dựng một nền tảng vững chắc về đại số trừu tượng làm cơ sở cho mọi khái niệm sau đó.

## 2.1 Lý thuyết nhóm

Một *nhóm* là một tập hợp được trang bị một phép toán hai ngôi có tính kết hợp, có phần tử đơn vị và mỗi phần tử đều có phần tử nghịch đảo. Nếu phép toán này giao hoán, ta nói nhóm đó là nhóm *abel* (hay nhóm giao hoán). Có nhiều cách ký hiệu phần tử đơn vị; đôi khi dùng chữ $$e$$, nhưng khi nhóm được viết theo lối nhân ta thường viết $$1$$. Đối với ký hiệu cộng (thường dùng cho nhóm abel), $$0$$ là phổ biến nhất. Kết quả sau là nền tảng trong lý thuyết nhóm.

**Mệnh đề 2.1.** (Lagrange) *Cho $$G$$ là một nhóm hữu hạn và ký hiệu $$n = \#G$$. Khi đó với mọi $$g \in G$$, ta có $$g^n = 1$$. Tương tự, với mọi nhóm con $$H$$, ta có $$\#G = [G : H] \cdot \#H$$.*

Kết quả tiếp theo đôi khi cũng rất hữu ích.

**Mệnh đề 2.2.** (Cauchy) *Cho $$G$$ là một nhóm hữu hạn và $$p \mid \#G$$ (với $$p$$ là số nguyên tố). Khi đó tồn tại phần tử $$g \in G \setminus \{1\}$$ sao cho $$g^p = 1$$.*

Một trong những họ nhóm quan trọng nhất cần nắm vững là họ các *nhóm đối xứng*, ký hiệu $$S_n$$. Đây là nhóm tất cả các hoán vị của một tập gồm $$n$$ phần tử và có lực lượng $$n!$$. Hơn nữa, nó có ánh xạ dấu tự nhiên $$S_n \to \{\pm 1\}$$ hé lộ thêm cấu trúc bên trong. Hạt nhân của ánh xạ này được ký hiệu là $$A_n$$ và là nhóm con gồm tất cả các hoán vị chẵn. Một lớp liên hợp trong nhóm $$G$$ được định nghĩa là một quỹ đạo dưới tác động liên hợp của $$G$$ lên chính nó. Với định nghĩa này, ta dễ dàng chứng minh bổ đề sau.

**Bổ đề 2.3.** *Kích thước của mỗi lớp liên hợp phải chia hết cấp của nhóm.*

Tâm $$Z(G)$$ của một nhóm $$G$$ được định nghĩa là tập hợp các phần tử giao hoán với mọi phần tử khác của $$G$$. Rõ ràng, $$Z(G) = G$$ khi và chỉ khi $$G$$ là nhóm abel.

**Bổ đề 2.4.** *Cho $$G$$ là một nhóm hữu hạn có cấp $$p^k$$ với $$p$$ là số nguyên tố và $$k \geqslant 1$$. Khi đó tâm của $$G$$ là không tầm thường.*

Nhóm con giao hoán tử $$[G, G] \subset G$$ là nhóm con sinh bởi mọi biểu thức dạng $$ghg^{-1}h^{-1}$$ với $$g, h \in G$$. Nhóm thương $$G/[G, G]$$ luôn là nhóm abel và $$[G, G]$$ là nhóm con nhỏ nhất có tính chất này. Một sự kiện thú vị là $$[S_n, S_n] = A_n$$.

## 2.2 Tác động nhóm và nhóm con

Các nhóm con chuẩn tắc $$N$$ của nhóm $$G$$ chính là những nhóm con có thể viết dưới dạng $$N = \ker(f)$$ với một đồng cấu nhóm $$f : G \to H$$ nào đó. Theo định nghĩa, chúng bất biến dưới tác động liên hợp bởi mọi phần tử của $$G$$.

Định lý đẳng cấu quan trọng nhất phát biểu rằng $$G/N \cong \operatorname{im}(f)$$. Nếu $$H \subset G$$ là một nhóm con, ta cũng có $$H/(H \cap N) \cong HN/N$$. Cuối cùng, nếu $$N_1 \subset N_2 \subset G$$ đều là các nhóm con chuẩn tắc thì $$(G/N_1)/(N_2/N_1) \cong G/N_2$$.

Tóm gọn lại, một tác động của nhóm $$G$$ lên tập $$X$$ được cho bởi một đồng cấu $$G \to S(X)$$, trong đó $$S(X)$$ là nhóm các hoán vị của $$X$$. Điều này có thể dùng để chứng minh sự tồn tại của nhóm con chuẩn tắc lớn khi chỉ biết một nhóm con lớn.

**Mệnh đề 2.5.** *Cho $$G$$ là một nhóm và $$H \subset G$$ là một nhóm con có chỉ số $$[G : H] = n$$. Khi đó tồn tại một nhóm con chuẩn tắc $$N$$ của $$G$$ nằm trong $$H$$ sao cho $$[G : N] \mid n!$$.*

Mệnh đề này có thể dùng để suy ra tính chuẩn tắc của một số nhóm con.

**Bổ đề 2.6.** *Cho $$G$$ là một nhóm hữu hạn và $$H \subset G$$ là một nhóm con sao cho $$\#H$$ và $$([G : H] - 1)!$$ nguyên tố cùng nhau. Khi đó $$H$$ là nhóm con chuẩn tắc. Đặc biệt, nếu $$[G : H]$$ là ước nguyên tố nhỏ nhất của $$\#G$$ thì $$H$$ là chuẩn tắc.*

Nếu một nhóm hữu hạn $$G$$ tác động lên một tập hữu hạn $$X$$, ta ký hiệu $$Gx$$ là quỹ đạo của $$x \in X$$ và $$G_x$$ là nhóm con ổn định (stabiliser) của $$x$$. Khi đó $$\#Gx = [G : G_x]$$, và do đó

$$\#X = \sum_{x \in \operatorname{orb}(X)} [G : G_x].$$

**Định lý 2.7.** (Burnside) *Cho nhóm hữu hạn $$G$$ tác động lên tập hữu hạn $$X$$ và ký hiệu $$\operatorname{Fix}(g)$$ là số điểm bất động của phần tử $$g \in G$$ trên $$X$$. Nếu $$\#X/G$$ là số quỹ đạo, ta có*

$$\#X/G = \frac{1}{\#G} \sum_{g \in G} \#\operatorname{Fix}(g).$$

Đôi khi việc xét các nhóm con Sylow của một nhóm hữu hạn rất hữu ích.

**Định lý 2.8.** (Sylow) *Cho $$G$$ là một nhóm hữu hạn và $$p$$ là số nguyên tố sao cho $$p^k \mid \#G$$ với $$k \geqslant 1$$. Khi đó $$G$$ chứa một nhóm con cấp $$p^k$$. Nếu $$k$$ được chọn lớn nhất có thể, mỗi nhóm con như vậy gọi là một $$p$$-nhóm con Sylow của $$G$$. Hai $$p$$-nhóm con Sylow bất kỳ đều liên hợp trong $$G$$. Nếu $$s_p$$ là số $$p$$-nhóm con Sylow thì $$s_p \equiv 1 \pmod{p}$$ và $$s_p \mid \#G$$. Cuối cùng, một $$p$$-nhóm con Sylow là chuẩn tắc khi và chỉ khi nó là duy nhất.*

## 2.3 Lý thuyết vành

Một *vành* là một nhóm abel được trang bị phép nhân có tính kết hợp và phân phối đối với phép cộng. Thông thường người ta cũng giả sử vành có phần tử đơn vị $$1$$ đối với phép nhân. Vành chứa một số loại phần tử đặc biệt:

- Ta nói $$a \in R$$ là một *phần tử khả nghịch* (đơn vị) nếu tồn tại $$b \in R$$ sao cho $$ab = ba = 1$$. Tập con các phần tử khả nghịch của $$R$$ thường ký hiệu là $$R^\times$$ và lập thành một nhóm. Lưu ý rằng nói chung một phần tử có thể có nghịch đảo trái nhưng không có nghịch đảo phải, và ngược lại.
- Phần tử $$a \in R$$ là một *ước của không* nếu tồn tại $$b \in R$$ (khác không) sao cho $$ab = 0$$ hoặc $$ba = 0$$.
- Phần tử $$a \in R$$ là *lũy đẳng* nếu $$a^2 = a$$.
- Phần tử $$a \in R$$ là *lũy linh* nếu $$a^n = 0$$ với một số nguyên $$n \geqslant 1$$ nào đó.

Từ đây trở đi ta giả sử mọi vành đều là vành giao hoán. Nếu $$R$$ không có ước của không (khác không), ta nói $$R$$ là một *miền nguyên*. Nếu $$R^\times = R \setminus \{0\}$$, ta nói $$R$$ là một *trường*.

Một *iđêan* $$I \subset R$$ là một $$R$$-môđun con của $$R$$; nói cách khác, $$I$$ là một nhóm abel con và $$ri \in I$$ với mọi $$r \in R, i \in I$$. Các iđêan chính là những hạt nhân khả dĩ của các đồng cấu vành. Ta nói iđêan $$I$$ là *nguyên tố* nếu $$ab \in I$$ kéo theo $$a \in I$$ hoặc $$b \in I$$. Một iđêan được gọi là *cực đại* nếu không có iđêan thực sự nào của $$R$$ chứa nó.

**Bổ đề 2.9.** *Một iđêan $$I \subset R$$ là nguyên tố khi và chỉ khi $$R/I$$ là một miền nguyên. Tương tự, $$I$$ là cực đại khi và chỉ khi $$R/I$$ là một trường.*

Ta nói một iđêan là *chính* nếu nó có dạng $$aR$$ với $$a \in R$$ nào đó. Nếu mọi iđêan trong một miền nguyên $$R$$ đều là iđêan chính, ta nói $$R$$ là một *miền iđêan chính* (PID). Ta có kết quả sau về cấu trúc của các môđun trên những vành như vậy.

**Định lý 2.10.** *Cho $$R$$ là một miền iđêan chính và $$M$$ là một $$R$$-môđun hữu hạn sinh. Khi đó tồn tại số nguyên $$n$$ và các iđêan khác không $$I_1, \ldots, I_k$$ của $$R$$ sao cho*

$$M \cong R^n \oplus R/I_1 \oplus \cdots \oplus R/I_k.$$

Vì $$\mathbb{Z}$$ là một miền iđêan chính và nhóm abel chính là $$\mathbb{Z}$$-môđun, ta suy ra hệ quả sau.

**Hệ quả 2.11.** *Cho $$A$$ là một nhóm abel hữu hạn. Khi đó tồn tại các số nguyên tố $$p_1, \ldots, p_k$$ và các số nguyên dương $$e_1, \ldots, e_k$$ sao cho*

$$A \cong \mathbb{Z}/p_1^{e_1}\mathbb{Z} \times \cdots \times \mathbb{Z}/p_k^{e_k}\mathbb{Z}.$$

## 2.4 Ví dụ

**Ví dụ 2.12.** Cho $$S$$ là một tập hợp với phép toán hai ngôi $$*$$ sao cho $$x * (y * x) = y$$ với mọi $$x, y \in S$$. Chứng minh rằng với mọi $$a, b \in S$$, cả hai phương trình $$a * x = b$$ và $$x * a = b$$ đều có nghiệm duy nhất trong $$S$$.

**Lời giải:** Ta khẳng định rằng $$x = b * a$$ là nghiệm duy nhất của phương trình $$a * x = b$$. Thật vậy, giá trị này thỏa mãn vì $$a * (b * a) = b$$ theo giả thiết. Giả sử $$x \in S$$ là một nghiệm bất kỳ của $$a * x = b$$. Khi đó ta cũng có $$a = x * (a * x) = x * b$$. Tiếp theo, ta suy ra $$b * a = b * (x * b) = x$$. Phương trình còn lại dành cho bạn đọc. $$\triangle$$

**Ví dụ 2.13.** *(IMC 2018)* Có tồn tại một trường sao cho nhóm nhân của nó đẳng cấu với nhóm cộng của nó hay không?

**Lời giải:** Gọi $$k$$ là một trường như vậy và $$f : k^\times \to k$$ là một đẳng cấu. Lưu ý rằng

$$2f(-1) = f((-1)^2) = f(1) = 0.$$

Vì $$f(-1) \neq 0$$ và $$k$$ là một trường, điều này suy ra $$2 = 0$$, tức là trường $$k$$ có đặc số $$2$$. Nhưng khi đó với mọi $$x \in k^\times$$, ta có

$$f(x^2) = 2f(x) = 0 = f(1),$$

nên $$x^2 = 1$$ với mọi $$x \in k$$. Một lần nữa vì $$k$$ là trường, điều này kéo theo $$x = \pm 1$$. Tuy nhiên khi đó $$k$$ phải là $$\mathbb{F}_2$$ hoặc $$\mathbb{F}_3$$, nhưng vì lý do lực lượng, các trường này không có đẳng cấu $$f$$ như vậy. Do đó, không tồn tại trường nào như thế. $$\triangle$$

## 2.5 Bài tập

**Bài 2.1.** Cho $$*$$ là một phép toán trên tập $$G$$ thỏa mãn các tiên đề bên trái của nhóm; tức là $$*$$ kết hợp, tồn tại đơn vị trái $$e \in G$$ sao cho $$e * g = g$$ với mọi $$g \in G$$, và với mỗi $$g \in G$$ tồn tại nghịch đảo trái $$g_L$$ sao cho $$g_L * g = e$$. Chứng minh rằng $$g_L$$ cũng là nghịch đảo phải của $$g$$ và $$e$$ cũng là đơn vị phải.

**Bài 2.2.** Cho $$S$$ là một tập hợp với phép toán hai ngôi $$*$$. Giả sử với mọi $$a, b \in S$$, ta có $$(a * b) * a = b$$. Chứng minh rằng khi đó $$a * (b * a) = b$$ với mọi $$a, b \in S$$.

**Bài 2.3.** ($$\ast$$) Cho $$S \subset \mathbb{R}$$ là một tập đóng đối với phép nhân. Ta viết $$S = T \cup U$$ với $$T \cap U = \varnothing$$. Giả sử rằng với mọi $$a, b, c \in T$$ thì $$abc \in T$$, và với mọi $$a, b, c \in U$$ thì $$abc \in U$$. Chứng minh rằng ít nhất một trong hai tập $$T$$ và $$U$$ cũng đóng đối với phép nhân.

**Bài 2.4.** Cho $$*$$ là một phép toán hai ngôi trên tập $$S$$ sao cho với mọi $$x, y \in S$$, ta có $$x * (x * y) = y$$ và $$(y * x) * x = y$$. Chứng minh rằng $$*$$ có tính giao hoán. Phép toán này có nhất thiết phải kết hợp không?

**Bài 2.5.** ($$\ast$$) Cho $$S$$ là một tập hợp và $$*$$ là một phép toán hai ngôi trên $$S$$ thỏa mãn $$x * x = x$$ và $$(x * y) * z = (y * z) * x$$ với mọi $$x, y, z \in S$$. Chứng minh rằng $$*$$ vừa giao hoán vừa kết hợp.

**Bài 2.6.** ($$\ast$$) Cho $$*$$ là một phép toán hai ngôi kết hợp trên tập $$S$$ sao cho $$a * b = b * a$$ khi và chỉ khi $$a = b$$. Chứng minh rằng $$a * (b * c) = a * c$$ với mọi $$a, b, c \in S$$. Bạn có thể nêu một ví dụ về phép toán như vậy không?

**Bài 2.7.** ($$\ast$$) Cho $$*$$ là một phép toán hai ngôi trên $$\mathbb{R}$$ sao cho $$(a * b) * c = a + b + c$$ với mọi $$a, b, c \in \mathbb{R}$$. Chứng minh rằng $$a * b = a + b$$ với mọi $$a, b \in \mathbb{R}$$.

**Bài 2.8.** Cho $$*$$ và $$\star$$ là hai phép toán hai ngôi trên tập $$S$$ với các phần tử đơn vị tương ứng là $$e$$ và $$f$$, thỏa mãn

$$(x \star y) * (u \star v) = (x * u) \star (y * v)$$

với mọi $$x, y, u, v \in S$$. Chứng minh rằng $$e = f$$, $$* = \star$$ và cả hai phép toán đều giao hoán.

**Bài 2.9.** Cho $$*$$ là một phép toán hai ngôi trên tập $$S$$ sao cho tồn tại $$e \in S$$ với tính chất $$x * e = x$$ với mọi $$x \in S$$, và thỏa mãn $$(x * y) * z = (z * x) * y$$ với mọi $$x, y, z \in S$$. Chứng minh rằng $$*$$ vừa kết hợp vừa giao hoán.

**Bài 2.10.** ($$\ast$$) Cho $$*$$ là một phép toán hai ngôi trên $$\mathbb{Q}$$ vừa kết hợp vừa giao hoán, thỏa mãn $$0 * 0 = 0$$ và $$(a + c) * (b + c) = a * b + c$$ với mọi $$a, b, c \in \mathbb{Q}$$. Chứng minh rằng hoặc $$a * b = \max(a, b)$$ với mọi $$a, b \in \mathbb{Q}$$, hoặc $$a * b = \min(a, b)$$ với mọi $$a, b \in \mathbb{Q}$$.

## 2.6 Bài toán IMC

**Bài 2.11.** (1996) Cho $$G$$ là nhóm con của $$GL_2(\mathbb{R})$$ sinh bởi hai ma trận

$$\begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix} \quad \text{và} \quad \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}.$$

Gọi $$H$$ là tập gồm các ma trận trong $$G$$ có cả hai phần tử trên đường chéo chính đều bằng $$1$$. Chứng minh rằng $$H$$ là một nhóm con abel của $$G$$, nhưng $$H$$ không hữu hạn sinh.

**Bài 2.12.** (1998) Chứng minh rằng với $$n \in \{3, 5\}$$ và mọi hoán vị $$\pi_1 \in S_n$$, tồn tại hoán vị $$\pi_2 \in S_n$$ sao cho $$\pi_1$$ và $$\pi_2$$ cùng sinh ra toàn bộ nhóm $$S_n$$. Mệnh đề này có đúng cho $$S_4$$ không?

**Bài 2.13.** (1999) Giả sử trong một vành $$R$$ (không nhất thiết giao hoán) không có đơn vị $$1$$, bình phương của mọi phần tử đều bằng $$0$$. Chứng minh rằng $$abc + abc = 0$$ với mọi $$a, b, c \in R$$.

**Bài 2.14.** (2000) Cho $$R$$ là một vành (không nhất thiết giao hoán) có đặc số không. Cho $$e, f$$ và $$g$$ là các phần tử lũy đẳng của $$R$$ thỏa mãn $$e + f + g = 0$$. Chứng minh rằng $$e = f = g = 0$$.

**Bài 2.15.** (2001) Cho $$r, s, t$$ là các số nguyên đôi một nguyên tố cùng nhau. Cho $$G$$ là một nhóm abel và $$a, b \in G$$ sao cho $$a^r = b^s = (ab)^t = 1$$. Chứng minh rằng $$a = b = 1$$. Kết luận này có còn đúng nếu $$G$$ không nhất thiết abel không?

**Bài 2.16.** (2003) Cho $$a_1, \ldots, a_{51}$$ là các phần tử khác không của một trường. Ta đồng thời thay thế mỗi phần tử bằng tổng của $$50$$ phần tử còn lại, thu được một dãy mới $$b_1, \ldots, b_{51}$$. Nếu dãy mới là một hoán vị của dãy ban đầu, đặc số của trường có thể là bao nhiêu?

**Bài 2.17.** (2005) ($$\ast$$) Với mọi nhóm $$G$$ và $$m \in \mathbb{N}$$, gọi $$G(m) \subset G$$ là nhóm con sinh bởi các lũy thừa bậc $$m$$ của các phần tử trong $$G$$. Giả sử $$G(m)$$ và $$G(n)$$ là các nhóm giao hoán. Chứng minh rằng $$G(\gcd(m, n))$$ cũng giao hoán.

**Bài 2.18.** (2005) ($$\ast$$) Chứng minh rằng với mọi $$r \in \mathbb{Q}(\sqrt{7})$$, tồn tại một ma trận $$\begin{pmatrix} a & b \\ c & d \end{pmatrix} \in SL_2(\mathbb{Z}) \setminus \{\pm 1\}$$ sao cho $$ar + b = r(cr + d)$$.

**Bài 2.19.** (2007) Cho $$G$$ là một nhóm hữu hạn. Với các tập con tùy ý $$U, V, W \subset G$$, ký hiệu $$N_{UVW}$$ là số bộ ba $$(x, y, z) \in U \times V \times W$$ sao cho $$xyz = 1$$. Giả sử $$G$$ được phân hoạch thành ba tập $$A, B$$ và $$C$$. Chứng minh rằng $$N_{ABC} = N_{CBA}$$.

**Bài 2.20.** (2008) Có tồn tại một nhóm hữu hạn $$G$$ có nhóm con chuẩn tắc $$H$$ sao cho $$\#\operatorname{Aut}(H) > \#\operatorname{Aut}(G)$$ hay không?

**Bài 2.21.** (2010) Cho $$G$$ là một tập con của nhóm đối xứng $$S_n$$ sao cho với mọi $$\pi \in G \setminus \{1\}$$, tồn tại duy nhất một $$k$$ thỏa mãn $$\pi(k) = k$$. Chứng minh rằng $$k$$ này là như nhau với mọi $$\pi \in G \setminus \{1\}$$.

**Bài 2.22.** (2012) Cho số nguyên $$n > 1$$, hai người chơi $$A$$ và $$B$$ chơi trò chơi sau. Lần lượt từng người chọn một phần tử từ nhóm đối xứng $$S_n$$, với quy tắc cấm chọn lại phần tử đã được chọn trước đó. Trò chơi kết thúc khi các phần tử đã chọn sinh ra toàn bộ nhóm $$S_n$$. Người đi nước cuối cùng sẽ thua. Nếu $$A$$ đi trước, ai có chiến lược thắng?

**Bài 2.23.** (2012) ($$\ast$$) Cho số thực $$c \geqslant 1$$. Cho $$G$$ là một nhóm abel và $$A \subset G$$ là một tập hữu hạn thỏa mãn $$\lvert 2 * A \rvert \leqslant c \lvert A \rvert$$, trong đó với mọi số nguyên dương $$k$$, tập $$(k+1) * A := \{x + y \mid x \in k * A, y \in A\}$$ được định nghĩa quy nạp. Chứng minh rằng $$\lvert k * A \rvert \leqslant c^k \lvert A \rvert$$ với mọi $$k \in \mathbb{N}$$.

**Bài 2.24.** (2016) ($$\ast$$) Với mọi hoán vị $$\pi \in S_n$$, gọi $$\operatorname{inv}(\pi)$$ là số cặp $$1 \leqslant i < j \leqslant n$$ sao cho $$\pi(i) > \pi(j)$$. Gọi $$f(n)$$ là số hoán vị $$\pi \in S_n$$ sao cho $$\operatorname{inv}(\pi)$$ chia hết cho $$n + 1$$. Chứng minh rằng tồn tại vô hạn số nguyên tố $$p$$ sao cho $$p \cdot f(p - 1) > (p - 1)!$$ và vô hạn số nguyên tố $$p$$ sao cho $$p \cdot f(p - 1) < (p - 1)!$$.

**Bài 2.25.** (2016) Cho $$n$$ là một số nguyên dương và giả sử tồn tại hàm $$f : \mathbb{Z}/n\mathbb{Z} \to \mathbb{Z}/n\mathbb{Z}$$ thỏa mãn $$f(x) \neq x$$ nhưng $$f(f(x)) = x$$, và $$f(f(f(x + 1) + 1) + 1) = x$$ với mọi $$x \in \mathbb{Z}/n\mathbb{Z}$$. Chứng minh rằng $$n \equiv 2 \pmod{4}$$.

**Bài 2.26.** (2020) Cho $$G$$ là một nhóm và $$n \geqslant 2$$ là số nguyên. Cho $$H_1$$ và $$H_2$$ là các nhóm con của $$G$$ thỏa mãn $$[G : H_1] = [G : H_2] = n$$ và $$[G : (H_1 \cap H_2)] = n(n - 1)$$. Chứng minh rằng $$H_1$$ và $$H_2$$ liên hợp trong $$G$$.

**Bài 2.27.** (2021) Với số nguyên tố $$p$$, chứng minh rằng không tồn tại đơn cấu nhóm $$GL_2(\mathbb{Z}/p\mathbb{Z}) \to S_p$$.

</article>
