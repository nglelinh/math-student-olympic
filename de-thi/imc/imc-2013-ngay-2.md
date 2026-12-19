---
layout: page
title: "IMC 2013, ngày thi thứ hai (9/8/2013)"
lang: vi
permalink: /de-thi/imc/imc-2013-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2013, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 9/8/2013 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$z$$ là một số phức thỏa mãn $$\lvert z + 1 \rvert > 2$$. Chứng minh rằng $$\lvert z^3 + 1 \rvert > 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$p$$ và $$q$$ là hai số nguyên dương nguyên tố cùng nhau. Chứng minh rằng

$$
\sum_{k=0}^{pq-1} (-1)^{\lfloor k/p \rfloor + \lfloor k/q \rfloor} = \begin{cases} 0 & \text{nếu } pq \text{ chẵn,} \\ 1 & \text{nếu } pq \text{ lẻ.} \end{cases} \tag{∗}
$$

(Ở đây $$\lfloor x \rfloor$$ ký hiệu phần nguyên của $$x$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Giả sử $$v_1, \ldots, v_d$$ là các vectơ đơn vị trong $$\mathbb{R}^d$$. Chứng minh rằng tồn tại một vectơ đơn vị $$u$$ sao cho

$$
\lvert u \cdot v_i \rvert \le \frac{1}{\sqrt{d}}
$$

với mọi $$i = 1, 2, \ldots, d$$.

(Ở đây $$\cdot$$ ký hiệu tích vô hướng thông thường trên $$\mathbb{R}^d$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Có tồn tại hay không một tập vô hạn $$M$$ gồm các số nguyên dương sao cho với mọi $$a, b \in M$$ thỏa mãn $$a < b$$, tổng $$a + b$$ là số không có ước chính phương (square-free)?

(Một số nguyên dương được gọi là *không có ước chính phương* nếu không có số chính phương nào lớn hơn $$1$$ chia hết nó.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Xét một vòng cổ tròn gồm $$2013$$ hạt. Mỗi hạt được tô màu trắng hoặc xanh lá cây. Một cách tô màu vòng cổ được gọi là *tốt* nếu trong $$21$$ hạt liên tiếp bất kỳ có ít nhất một hạt xanh lá cây. Chứng minh rằng số cách tô màu tốt của vòng cổ là số lẻ.

(Hai cách tô màu khác nhau tại một số vị trí hạt nhưng có thể thu được từ nhau bằng phép quay hoặc phép lật vòng cổ vẫn được tính là hai cách khác nhau.)
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Walther Janous và Gerhard Kirchner, Innsbruck.*

**Lời giải.** Vì $$z^3 + 1 = (z + 1)(z^2 - z + 1)$$, ta chỉ cần chứng minh rằng $$\lvert z^2 - z + 1 \rvert \ge \frac{1}{2}$$.

Giả sử $$z + 1 = r e^{\phi i}$$, với $$r = \lvert z + 1 \rvert > 2$$ và $$\phi = \arg(z + 1)$$ là một số thực. Khi đó

$$
z^2 - z + 1 = (r e^{\phi i} - 1)^2 - (r e^{\phi i} - 1) + 1 = r^2 e^{2\phi i} - 3r e^{\phi i} + 3,
$$

và

$$
\begin{aligned}
\lvert z^2 - z + 1 \rvert^2 &= (r^2 e^{2\phi i} - 3r e^{\phi i} + 3)(r^2 e^{-2\phi i} - 3r e^{-\phi i} + 3) \\
&= r^4 + 9r^2 + 9 - (6r^3 + 18r)\cos \phi + 6r^2 \cos 2\phi \\
&= r^4 + 9r^2 + 9 - (6r^3 + 18r)\cos \phi + 6r^2 (2\cos^2 \phi - 1) \\
&= 12 \left( r\cos \phi - \frac{r^2 + 3}{4} \right)^2 + \frac{1}{4}(r^2 - 3)^2 > 0 + \frac{1}{4} = \frac{1}{4}.
\end{aligned}
$$

Điều này kết thúc chứng minh.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Alexander Bolbot, Đại học Tổng hợp Quốc gia, Novosibirsk.*

**Lời giải.** Trước hết giả sử $$pq$$ chẵn (suy ra $$p$$ và $$q$$ khác tính chẵn lẻ), và đặt $$a_k = (-1)^{\lfloor k/p \rfloor + \lfloor k/q \rfloor}$$. Ta chứng minh $$a_k + a_{pq-1-k} = 0$$, nhờ đó các số hạng ở vế trái của (∗) triệt tiêu nhau theo từng cặp.

Với mọi số nguyên dương $$k$$ ta có $$\left\{\frac{k}{p}\right\} + \left\{\frac{p-1-k}{p}\right\} = \frac{p-1}{p}$$, do đó

$$
\left\lfloor \frac{k}{p} \right\rfloor + \left\lfloor \frac{pq-1-k}{p} \right\rfloor = \left(\frac{k}{p} - \left\{\frac{k}{p}\right\}\right) + \left(\frac{pq-1-k}{p} - \left\{\frac{-1-k}{p}\right\}\right) = \frac{pq-1}{p} - \frac{p-1}{p} = q - 1,
$$

và tương tự

$$
\left\lfloor \frac{pq-1-k}{q} \right\rfloor + \left\lfloor \frac{k}{q} \right\rfloor = p - 1.
$$

Vì $$p$$ và $$q$$ khác tính chẵn lẻ, hai tổng $$\lfloor k/p \rfloor + \lfloor k/q \rfloor$$ và $$\lfloor (pq-1-k)/p \rfloor + \lfloor (pq-1-k)/q \rfloor$$ khác tính chẵn lẻ, do đó $$a_{pq-1-k} = -a_k$$.

Bây giờ giả sử $$pq$$ lẻ. Với mỗi chỉ số $$k$$, ký hiệu $$p_k$$ và $$q_k$$ lần lượt là số dư của $$k$$ khi chia cho $$p$$ và $$q$$ (tức là $$0 \le p_k < p$$, $$0 \le q_k < q$$ sao cho $$k \equiv p_k \pmod{p}$$ và $$k \equiv q_k \pmod{q}$$).

Chú ý rằng

$$
\left\lfloor \frac{k}{p} \right\rfloor + \left\lfloor \frac{k}{q} \right\rfloor \equiv p\left\lfloor \frac{k}{p} \right\rfloor + q\left\lfloor \frac{k}{q} \right\rfloor = (k - p_k) + (k - q_k) \equiv p_k + q_k \pmod{2}.
$$

Vì $$p$$ và $$q$$ nguyên tố cùng nhau, theo định lý số dư Trung Hoa, ánh xạ $$k \mapsto (p_k, q_k)$$ là một song ánh giữa $$\{0, 1, \ldots, pq - 1\}$$ và $$\{0, 1, \ldots, p - 1\} \times \{0, 1, \ldots, q - 1\}$$. Do đó

$$
\sum_{k=0}^{pq-1} (-1)^{\lfloor k/p \rfloor + \lfloor k/q \rfloor} = \sum_{k=0}^{pq-1} (-1)^{p_k + q_k} = \sum_{i=0}^{p-1} \sum_{j=0}^{q-1} (-1)^{i+j} = \left(\sum_{i=0}^{p-1} (-1)^i\right)\left(\sum_{j=0}^{q-1} (-1)^j\right) = 1.
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Tomasz Tkocz, Đại học Warwick.*

**Lời giải.** Nếu $$v_1, \ldots, v_d$$ phụ thuộc tuyến tính thì ta chỉ cần chọn một vectơ đơn vị $$u$$ vuông góc với $$\operatorname{span}(v_1, \ldots, v_d)$$. Vậy giả sử $$v_1, \ldots, v_d$$ độc lập tuyến tính. Gọi $$w_1, \ldots, w_d$$ là cơ sở đối ngẫu của $$(v_1, \ldots, v_d)$$, tức là

$$
w_i \cdot v_j = \delta_{ij} = \begin{cases} 1 & \text{nếu } i = j, \\ 0 & \text{nếu } i \ne j, \end{cases} \qquad 1 \le i, j \le d.
$$

Từ $$w_i \cdot v_i = 1$$ ta có $$\lvert w_i \rvert \ge 1$$.

Với mỗi dãy dấu $$\varepsilon = (\varepsilon_1, \ldots, \varepsilon_d) \in \{+1, -1\}^d$$, đặt $$u_\varepsilon = \sum_{i=1}^d \varepsilon_i w_i$$. Khi đó

$$
\lvert u_\varepsilon \cdot v_k \rvert = \left\lvert \sum_{i=1}^d \varepsilon_i (w_i \cdot v_k) \right\rvert = \left\lvert \sum_{i=1}^d \varepsilon_i \delta_{ik} \right\rvert = \lvert \varepsilon_k \rvert = 1 \quad \text{với } k = 1, \ldots, d.
$$

Bây giờ ta ước lượng trung bình của $$\lvert u_\varepsilon \rvert^2$$:

$$
\begin{aligned}
\frac{1}{2^d} \sum_{\varepsilon \in \{+1, -1\}^d} \lvert u_\varepsilon \rvert^2 &= \frac{1}{2^d} \sum_{\varepsilon \in \{+1, -1\}^d} \left(\sum_{i=1}^d \varepsilon_i w_i\right) \cdot \left(\sum_{j=1}^d \varepsilon_j w_j\right) \\
&= \sum_{i=1}^d \sum_{j=1}^d (w_i \cdot w_j) \left(\frac{1}{2^d} \sum_{\varepsilon \in \{+1, -1\}^d} \varepsilon_i \varepsilon_j\right) \\
&= \sum_{i=1}^d \sum_{j=1}^d (w_i \cdot w_j) \delta_{ij} = \sum_{i=1}^d \lvert w_i \rvert^2 \ge d.
\end{aligned}
$$

Suy ra tồn tại $$\varepsilon$$ sao cho $$\lvert u_\varepsilon \rvert^2 \ge d$$. Với $$\varepsilon$$ đó, vectơ $$u = \frac{u_\varepsilon}{\lvert u_\varepsilon \rvert}$$ thỏa mãn yêu cầu bài toán.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải.** Câu trả lời là **có**. Ta xây dựng một dãy vô hạn $$1 = n_1 < 2 = n_2 < n_3 < \cdots$$ sao cho $$n_i + n_j$$ không có ước chính phương với mọi $$i < j$$. Giả sử ta đã có các số $$n_1 < \cdots < n_k$$ ($$k \ge 2$$) thỏa mãn điều kiện và cần tìm $$n_{k+1}$$.

Ta chọn $$n_{k+1}$$ có dạng $$n_{k+1} = 1 + Mx$$, với $$M = \bigl((n_1 + \cdots + n_k + 2k)!\bigr)^2$$ và $$x$$ là một số nguyên dương nào đó. Với $$i = 1, 2, \ldots, k$$ ta có $$n_i + n_{k+1} = 1 + Mx + n_i = (1 + n_i)m_i$$, trong đó $$m_i$$ và $$M$$ nguyên tố cùng nhau, nên mọi số chính phương chia hết $$1 + Mx + n_i$$ đều nguyên tố cùng nhau với $$M$$.

Để tìm một giá trị $$x$$ phù hợp, lấy $$N$$ lớn và xét $$x = 1, 2, \ldots, N$$. Nếu một giá trị $$1 \le x \le N$$ không phù hợp, nghĩa là tồn tại chỉ số $$1 \le i \le k$$ và số nguyên tố $$p$$ sao cho $$p^2 \mid 1 + Mx + n_i$$. Với $$p \le 2k$$ điều này không thể xảy ra vì $$p \mid M$$. Hơn nữa, $$p^2 \le 1 + Mx + n_i < M(N + 1)$$, nên $$2k < p < \sqrt{M(N + 1)}$$.

Với mỗi cặp $$i$$ và $$p$$ cố định, các giá trị $$x$$ sao cho $$p^2 \mid 1 + Mx + n_i$$ lập thành một cấp số cộng công sai $$p^2$$. Do đó có nhiều nhất $$\frac{N}{p^2} + 1$$ giá trị như vậy. Tổng cộng, số giá trị $$x$$ không phù hợp nhỏ hơn

$$
\begin{aligned}
\sum_{i=1}^k \sum_{2k < p < \sqrt{M(N+1)}} \left(\frac{N}{p^2} + 1\right) &< k \left(N \sum_{p > 2k} \frac{1}{p^2} + \sum_{p < \sqrt{M(N+1)}} 1\right) \\
&< kN \sum_{p > 2k} \left(\frac{1}{p-1} - \frac{1}{p}\right) + k\sqrt{M(N+1)} < \frac{N}{2} + k\sqrt{M(N+1)}.
\end{aligned}
$$

Khi $$N$$ đủ lớn, biểu thức này nhỏ hơn $$N$$, do đó tồn tại một lựa chọn $$x$$ phù hợp.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Vsevolod Bykov và Oleksandr Rybak, Kiev.*

**Lời giải 1.** Với $$k = 0, 1, \ldots$$, ký hiệu $$N_k$$ là số *dây mở tốt* gồm $$k$$ hạt (trắng và xanh lá cây) xếp thành hàng sao cho trong $$21$$ hạt liên tiếp bất kỳ có ít nhất một hạt xanh lá cây. Với $$k \le 20$$ mọi dây đều thỏa mãn, nên $$N_k = 2^k$$ với $$0 \le k \le 20$$; đặc biệt, $$N_0$$ lẻ và $$N_1, \ldots, N_{20}$$ chẵn.

Với $$k \ge 21$$, phải có một hạt xanh lá cây trong $$21$$ hạt cuối cùng. Giả sử hạt xanh lá cây cuối cùng ở vị trí thứ $$\ell$$; khi đó $$\ell \ge k - 20$$. Phần $$\ell - 1$$ hạt phía trước có $$N_{\ell-1}$$ cách tô màu tốt, và mỗi cách như vậy tạo ra một dây mở tốt độ dài $$k$$. Do đó

$$
N_k = N_{k-1} + N_{k-2} + \cdots + N_{k-21} \quad \text{với } k \ge 21. \tag{1}
$$

Từ (1) ta thấy $$N_{21} = N_0 + \cdots + N_{20}$$ lẻ, và $$N_{22} = N_1 + \cdots + N_{21}$$ cũng lẻ. Áp dụng (1) lại cho số hạng $$N_{k-1}$$,

$$
N_k = N_{k-1} + \cdots + N_{k-21} = (N_{k-2} + \cdots + N_{k-22}) + N_{k-2} + \cdots + N_{k-21} \equiv N_{k-22} \pmod{2},
$$

nên dãy tính chẵn lẻ của $$(N_k)$$ tuần hoàn với chu kỳ $$22$$. Ta kết luận rằng:

- $$N_k$$ lẻ nếu $$k \equiv 0 \pmod{22}$$ hoặc $$k \equiv 21 \pmod{22}$$;
- $$N_k$$ chẵn trong các trường hợp còn lại.

Bây giờ xét các vòng cổ tròn tốt gồm $$2013$$ hạt. Tại một vị trí cố định giữa hai hạt, ta cắt rời mỗi vòng cổ. Dây mở thu được có thể có một số hạt trắng liên tiếp ở hai đầu, tổng cộng nhiều nhất $$20$$ hạt. Giả sử có $$x$$ hạt trắng ở đầu và $$y$$ hạt trắng ở cuối; khi đó $$x, y \ge 0$$ và $$x + y \le 20$$, còn ở giữa (từ hạt xanh lá cây đầu tiên đến hạt xanh lá cây cuối cùng, không tính hai hạt đó) là một dây mở tốt độ dài $$2011 - x - y$$. Vậy với mỗi cặp $$(x, y)$$ cố định, số trường hợp như vậy là $$N_{2011 - x - y}$$.

Dễ thấy từ dây mở như vậy ta khôi phục lại được vòng cổ ban đầu duy nhất. Do đó, số vòng cổ tròn tốt là

$$
\sum_{x+y \le 20} N_{2011 - x - y} = N_{2011} + 2N_{2010} + 3N_{2009} + \cdots + 21N_{1991} \equiv N_{2011} + N_{2009} + N_{2007} + \cdots + N_{1991} \pmod{2}.
$$

Vì $$91 \cdot 22 - 1 = 2001$$, số hạng $$N_{2001}$$ là lẻ, còn tất cả các số hạng khác đều chẵn, nên số vòng cổ tròn tốt là số lẻ.

**Lời giải 2 (của Yoav Krauz, Israel).** Chỉ có đúng một vòng cổ tốt đơn sắc (toàn màu xanh lá cây). Ta đếm tính chẵn lẻ của số vòng cổ tốt có đủ cả hai màu.

Với mỗi vòng cổ, ta định nghĩa một *vòng cổ đã điều chỉnh* sao cho tại vị trí $$0$$ là hạt trắng và tại vị trí $$1$$ là hạt xanh lá cây. Nếu vòng cổ đã thỏa mãn điều kiện thì nó ứng với chính nó; nếu cả hai hạt $$0$$ và $$1$$ đều trắng thì ta quay vòng cổ (đưa hạt $$1$$ về vị trí $$0$$) cho tới khi hạt $$1$$ màu xanh lá cây; nếu hạt $$1$$ đã xanh lá cây thì ta quay ngược lại cho tới khi hạt $$0$$ màu trắng. Thao tác này gọi là *điều chỉnh*, và ranh giới giữa hạt trắng ở vị trí $$0$$ và hạt xanh lá cây ở vị trí $$1$$ gọi là *vị trí phân biệt*. Đoạn gồm các hạt xanh lá cây liên tiếp ngay sau vị trí phân biệt và các hạt trắng liên tiếp ngay trước vị trí phân biệt gọi là *đoạn phân biệt*.

Ứng với mỗi vòng cổ đã điều chỉnh có một số vòng cổ ban đầu, và số này bằng độ dài của đoạn phân biệt (tổng số hạt trong nó) trừ đi $$1$$. Vì chỉ xét tính chẵn lẻ, ta bỏ qua các vòng cổ đã điều chỉnh có đoạn phân biệt chẵn và đếm mỗi vòng cổ đã điều chỉnh có đoạn phân biệt lẻ đúng một lần.

Bây giờ ta chứng minh số vòng cổ có đoạn phân biệt lẻ là chẵn bằng cách ghép cặp chúng. Quy tắc ghép cặp như sau: nếu số hạt trắng trong đoạn phân biệt là chẵn, ta đổi màu hạt trắng cuối cùng (tại vị trí phân biệt) thành xanh lá cây (đoạn trắng vẫn còn ít nhất $$1$$ hạt vì số chẵn dương trừ $$1$$ vẫn dương). Nếu số hạt trắng trong đoạn phân biệt là lẻ, ta đổi màu hạt xanh lá cây ngay sau vị trí phân biệt thành trắng (đoạn xanh vẫn còn vì trước đó nó có độ dài chẵn dương; đoạn trắng từ số lẻ nhỏ hơn hoặc bằng $$19$$ trở thành số chẵn nhỏ hơn hoặc bằng $$20$$ nên vẫn là vòng cổ tốt).

Phép ghép cặp này trên các vòng cổ tốt có đoạn phân biệt độ dài lẻ cho thấy số lượng chúng là chẵn; do đó tổng số vòng cổ tốt có đủ hai màu là chẵn. Cộng thêm vòng cổ đơn sắc toàn xanh lá cây, số vòng cổ tốt là số lẻ.
</details>

<p class="mp-credit">Nguồn: IMC 2013, Blagoevgrad, Bulgaria, Day 2, August 9, 2013, imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
