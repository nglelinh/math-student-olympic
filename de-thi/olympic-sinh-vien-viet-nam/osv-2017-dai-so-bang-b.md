---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2017, Đại số Bảng B"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2017-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2017, Đại số Bảng B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 25, Phú Yên, năm 2017 &middot; Đề thi chính thức &middot; Đại số, Bảng B &middot; 4 bài &middot; 180 phút
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Đại số Bảng B gồm 4 bài. Dưới đây là đề bài và hướng dẫn giải của cả 4 bài theo kỷ yếu.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho dãy số $$(x_n)$$ được xác định như sau: $$x_1 = 3$$, $$x_2 = 7$$ và $$x_n$$, $$n \geqslant 3$$, là định thức của ma trận vuông cấp $$n$$ như sau

$$
x_n = \begin{vmatrix}
3 & 2 & 0 & 0 & \ldots & 0 & 0 & 0 & 0 \\
1 & 3 & 2 & 0 & \ldots & 0 & 0 & 0 & 0 \\
0 & 1 & 3 & 2 & \ldots & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 3 & \ldots & 0 & 0 & 0 & 0 \\
\ldots & \ldots & \ldots & \ldots & \ddots & \ldots & \ldots & \ldots & \ldots \\
0 & 0 & 0 & 0 & \ldots & 3 & 2 & 0 & 0 \\
0 & 0 & 0 & 0 & \ldots & 1 & 3 & 2 & 0 \\
0 & 0 & 0 & 0 & \ldots & 0 & 1 & 3 & 2 \\
0 & 0 & 0 & 0 & \ldots & 0 & 0 & 1 & 3
\end{vmatrix}.
$$

(a) (2 điểm) Tính $$x_5$$.

(b) (3 điểm) Chứng minh rằng $$x_n = 3x_{n-1} - 2x_{n-2}$$ với mọi $$n \geqslant 3$$.

(c) (3 điểm) Chứng minh rằng với mọi $$n > 0$$, $$x_n + 1$$ là một số tự nhiên và là lũy thừa của 2.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** (8 điểm) Giải và biện luận hệ phương trình biến số thực $$x, y, z$$ theo tham số $$m \in \mathbb{R}$$:

$$
\begin{cases}
x + y + (1 - m)z = 2 + m \\
(1 + m)x - y + 2z = 0 \\
2x - my + 3z = 2 + m.
\end{cases}
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Ông V trồng 30 cây xoan dọc theo rìa xung quanh một mảnh vườn $$20\text{m} \times 40\text{m}$$ (xem Hình 1, cạnh dài $$AD = BC = 40\text{m}$$), khoảng cách giữa hai cây cạnh nhau là $$4\text{m}$$. Đến khi cây đủ độ tuổi khai thác, ông V muốn chặt một số cây để bán. Hỏi ông V có bao nhiêu phương án chặt cây nếu:

(a) (3 điểm) Ông V muốn chặt 2 cây không cạnh nhau trong số 11 cây trên cạnh $$BC$$?

(b) (4 điểm) Ông V muốn chặt 4 cây trong số 30 cây mà không có 3 cây liên tiếp nào bị chặt?

(c) (2 điểm) Ông V muốn chặt 5 cây trong số 30 cây mà giữa hai cây bị chặt bất kì (tính cả thuận và ngược chiều kim đồng hồ) luôn có ít nhất hai cây không bị chặt?
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2017-ds-a3-vuon-cay.svg' | relative_url }}" alt="Mảnh vườn hình chữ nhật ABCD với 30 cây trồng dọc theo rìa, cạnh dài AD và BC">
  <figcaption>Hình 1: 30 cây trồng quanh rìa mảnh vườn $ABCD$, cạnh dài $AD = BC = 40\text{m}$, khoảng cách giữa hai cây cạnh nhau là $4\text{m}$.</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Bài 4.** (5 điểm) Tìm tất cả các đa thức $$P(x)$$ có hệ số thực và có bậc 100 sao cho đa thức đạo hàm $$P'(x)$$ là ước của $$P(x)$$, nghĩa là có một đa thức với hệ số thực $$Q(x)$$ thỏa mãn $$Q(x)P'(x) = P(x)$$.
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Bài 1</summary>

**(a)** Ta tính được $$x_3 = 15$$, $$x_4 = 31$$ và $$x_5 = 63$$.

**(b)** Khai triển Laplace theo hàng đầu tiên:

$$
x_n = 3 \begin{vmatrix}
3 & 2 & 0 & \ldots & 0 & 0 & 0 & 0 \\
1 & 3 & 2 & \ldots & 0 & 0 & 0 & 0 \\
\ldots & \ldots & \ldots & \ddots & \ldots & \ldots & \ldots & \ldots \\
0 & 0 & 0 & \ldots & 1 & 3 & 2 & 0 \\
0 & 0 & 0 & \ldots & 0 & 1 & 3 & 2 \\
0 & 0 & 0 & \ldots & 0 & 0 & 1 & 3
\end{vmatrix}
- 2 \begin{vmatrix}
1 & 2 & 0 & 0 & \ldots & 0 & 0 & 0 & 0 \\
0 & 3 & 2 & 0 & \ldots & 0 & 0 & 0 & 0 \\
0 & 1 & 3 & 2 & \ldots & 0 & 0 & 0 & 0 \\
\ldots & \ldots & \ldots & \ldots & \ddots & \ldots & \ldots & \ldots & \ldots \\
0 & 0 & 0 & 0 & \ldots & 1 & 3 & 2 & 0 \\
0 & 0 & 0 & 0 & \ldots & 0 & 1 & 3 & 2 \\
0 & 0 & 0 & 0 & \ldots & 0 & 0 & 1 & 3
\end{vmatrix}.
$$

Định thức thứ nhất bằng $$x_{n-1}$$. Khai triển định thức thứ hai theo cột đầu tiên, ta được định thức cùng dạng cấp $$n - 2$$, nên nó bằng $$x_{n-2}$$. Vậy

$$
x_n = 3x_{n-1} - 2x_{n-2}.
$$

**(c)** Từ hệ thức $$x_n = 3x_{n-1} - 2x_{n-2}$$ ta suy ra $$x_n - x_{n-1} = 2(x_{n-1} - x_{n-2})$$. Như vậy

$$
x_n - x_{n-1} = 2(x_{n-1} - x_{n-2}) = 4(x_{n-2} - x_{n-3}) = \cdots = 2^{n-2}(x_2 - x_1) = 2^{n-2}(7 - 3) = 2^n.
$$

Suy ra

$$
x_n - 3 = x_n - x_1 = (x_n - x_{n-1}) + \cdots + (x_2 - x_1) = 2^n + \cdots + 2^2
$$

và do đó $$x_n = 2^n + \cdots + 2^2 + 2 + 1 = 2^{n+1} - 1$$, hay

$$
x_n + 1 = 2^{n+1}
$$

với mọi $$n$$.

</details>

<details markdown="1">
<summary>Bài 2</summary>

Giữ nguyên phương trình (1), cộng phương trình (1) vào phương trình (2) và cộng $$m$$ lần phương trình (1) vào phương trình (3), ta được hệ tương đương

$$
\begin{cases}
x + y + (1 - m)z = 2 + m \\
(2 + m)x + (3 - m)z = 2 + m \\
(2 + m)x + (3 + m - m^2)z = (2 + m)(m + 1).
\end{cases}
$$

Trừ phương trình (2) khỏi phương trình (3), ta được hệ

$$
\begin{cases}
x + y + (1 - m)z = 2 + m \\
(2 + m)x + (3 - m)z = 2 + m \\
(2m - m^2)z = (2 + m)m.
\end{cases}
$$

**Trường hợp 1:** nếu $$m = 0$$ thì hệ có vô số nghiệm

$$
\begin{cases}
x = -\dfrac{3}{2}z + 1 \\[4pt]
y = \dfrac{1}{2}z + 1 \\[4pt]
z \in \mathbb{R}.
\end{cases}
$$

**Trường hợp 2:** nếu $$m = 2$$ thì hệ dẫn đến $$0 \cdot z = 8$$, nên hệ vô nghiệm.

**Trường hợp 3:** nếu $$m = -2$$ thì hệ có vô số nghiệm

$$
\begin{cases}
x \in \mathbb{R} \\
y = -x \\
z = 0.
\end{cases}
$$

**Trường hợp 4:** xét $$m \ne 0, 2, -2$$, hệ có nghiệm duy nhất

$$
x = \frac{1}{m - 2}, \qquad y = \frac{m + 3}{2 - m}, \qquad z = \frac{m + 2}{2 - m}.
$$

</details>

<details markdown="1">
<summary>Bài 3</summary>

**(a)** Có $$\binom{11}{2} = 55$$ cách chọn ra 2 cây trong số 11 cây. Có 10 cách chặt 2 cây liên tiếp trong số 11 cây đó. Như vậy có tất cả $$55 - 10 = 45$$ cách chặt cây thỏa mãn yêu cầu.

**(b)** Có $$\binom{30}{4}$$ cách chặt 4 cây bất kì từ 30 cây. Có đúng 30 cách chặt đi 4 cây sao cho cả 4 cây là cạnh nhau. Ta đếm số cách chặt đi 4 cây sao cho trong số 4 cây bị chặt có đúng 3 cây kề nhau. Có cả thảy 30 cách chặt đi 3 cây liên tiếp. Với mỗi cách chặt đi 3 cây như vậy có đúng 25 cách chặt đi cây thứ 4 sao cho cây này không kề với 3 cây đã bị chặt. Như vậy có tổng cộng $$30 \times 25$$ cách chặt đi 4 cây trong đó có đúng 3 cây kề nhau. Suy ra số cách chặt đi 4 cây cần tìm là

$$
\binom{30}{4} - 30 - 30 \times 25 = 27405 - 30 - 750 = 26625.
$$

**(c)** Đánh dấu 2 cây liên tiếp bất kì. Có 2 khả năng.

- **Một trong hai cây được đánh dấu bị chặt.** Trong trường hợp này, ta không được chặt cây nào trong 2 cây bên cạnh cây đã bị chặt cũng như 2 cây kế tiếp chúng. Như vậy cần chặt 4 cây trong số 25 cây còn lại sao cho giữa 2 cây bị chặt bất kì có ít nhất 2 cây không bị chặt. Đánh số các cây này từ 1 đến 25. Số cách cần tìm bằng số bộ số nguyên dương $$1 \leqslant a < b < c < d \leqslant 25$$ sao cho $$b - a > 2$$, $$c - b > 2$$, $$d - c > 2$$. Các bộ như vậy tương ứng 1–1 với các bộ số nguyên $$1 \leqslant a' < b' < c' < d' \leqslant 19$$ qua hai ánh xạ $$(a, b, c, d) \mapsto (a, b - 2, c - 4, d - 6)$$ và $$(a', b', c', d') \mapsto (a', b' + 2, c' + 4, d' + 6)$$. Có $$\binom{19}{4}$$ bộ $$(a', b', c', d')$$ như vậy. Vì có hai cách chọn cây bị chặt trong hai cây đánh dấu, số cách chặt cây trong trường hợp này là $$2 \times \binom{19}{4}$$.

- **Hai cây được đánh dấu không bị chặt.** Trong trường hợp này, cần chặt 5 cây trong số 28 cây còn lại sao cho giữa 2 cây bị chặt bất kì còn ít nhất 2 cây nữa. Tương tự như trên, số cách chặt cây như vậy bằng số bộ số nguyên $$1 \leqslant a < b < c < d < e \leqslant 28$$ sao cho $$b - a > 2$$, $$c - b > 2$$, $$d - c > 2$$, $$e - d > 2$$. Đặt $$a' = a$$, $$b' = b - 2$$, $$c' = c - 4$$, $$d' = d - 6$$, $$e' = e - 8$$. Khi đó $$1 \leqslant a' < b' < c' < d' < e' \leqslant 20$$, nên số bộ bằng $$\binom{20}{5}$$.

Như vậy số cách chặt cây cần tìm bằng

$$
2 \times \binom{19}{4} + \binom{20}{5} = 7752 + 15504 = 23256.
$$

*Ghi chú:* trong hướng dẫn giải của kỷ yếu, điều kiện ở trường hợp thứ nhất được viết là $$c - a > 2$$, và trường hợp thứ hai được kết luận bằng $$\binom{17}{5} = 6188$$, cho tổng $$13940$$. Phép đổi biến $$(a, b - 2, c - 4, d - 6)$$ tương ứng với các hiệu liên tiếp $$b - a$$, $$c - b$$, $$d - c$$, nên điều kiện đúng là $$c - b > 2$$. Với 5 chỉ số trong $$\{1, \ldots, 28\}$$, cận trên sau khi đổi biến là $$28 - 8 = 20$$, không phải 17. Đếm vét cạn các tập con 5 phần tử của 30 cây xếp thành vòng cho kết quả $$23256$$.

</details>

<details markdown="1">
<summary>Bài 4</summary>

**Cách 1.** Giả sử $$P$$ là một đa thức bậc $$n = 100$$ thỏa mãn điều kiện bài toán. So sánh bậc và hệ số cao nhất, ta phải có $$nP(x) = (x + a)P'(x)$$ với $$a \in \mathbb{R}$$ nào đó. Đặt

$$
P(x) = c(x^n + c_{n-1}x^{n-1} + \cdots + c_0),
$$

trong đó $$c \ne 0$$ và $$c_0, c_1, \ldots, c_{n-1} \in \mathbb{R}$$. Ta có

$$
\begin{aligned}
(x + a)P'(x) &= c(x + a)\bigl(nx^{n-1} + c_{n-1}(n - 1)x^{n-2} + \cdots + c_1\bigr) \\
&= c\bigl[nx^n + \bigl((n - 1)c_{n-1} + an\bigr)x^{n-1} + \bigl((n - 2)c_{n-2} + a(n - 1)c_{n-1}\bigr)x^{n-2} \\
&\qquad + \cdots + (c_1 + 2ac_2)x + ac_1\bigr].
\end{aligned}
$$

So sánh hệ số của $$x^{n-1}, x^{n-2}, \ldots, x^0$$ ở hai vế của $$nP(x) = (x + a)P'(x)$$, ta lần lượt được

$$
nc_{n-1} = (n - 1)c_{n-1} + an, \quad \text{hay} \quad c_{n-1} = na;
$$

$$
(n - 2)c_{n-2} + a(n - 1)c_{n-1} = nc_{n-2}, \quad \text{hay} \quad 2c_{n-2} = a(n - 1)c_{n-1}, \quad \text{hay} \quad c_{n-2} = \binom{n}{2}a^2;
$$

và tổng quát

$$
c_{n-k} = \binom{n}{k}a^k, \qquad \forall k = 1, \ldots, n.
$$

Như vậy

$$
P(x) = c\left(x^n + \binom{n}{1}ax^{n-1} + \cdots + \binom{n}{k}a^k x^{n-k} + \cdots + \binom{n}{n}a^n\right) = c(x + a)^n.
$$

Ngược lại, mọi đa thức dạng $$P(x) = c(x + a)^n$$ với $$c \ne 0$$ đều thỏa mãn yêu cầu, vì $$P'(x) = cn(x + a)^{n-1}$$.

**Cách 2.** Lập luận như trên, từ $$nP(x) = (x + a)P'(x)$$, đa thức $$P(x)$$ có một nghiệm thực $$b \in \mathbb{R}$$ nào đó ($$b = -a$$). Đặt $$P(x) = (x - b)^r R(x)$$, với $$r > 0$$, $$R(x)$$ là đa thức bậc $$n - r$$ và $$b$$ không là nghiệm của $$R(x)$$. Ta có

$$
P'(x) = r(x - b)^{r-1}R(x) + (x - b)^r R'(x) = (x - b)^{r-1}\bigl(rR(x) + (x - b)R'(x)\bigr).
$$

Thay vào đẳng thức $$nP(x) = (x - b)P'(x)$$ ta được $$nR(x) = rR(x) + (x - b)R'(x)$$, hay

$$
(n - r)R(x) = (x - b)R'(x).
$$

Vì $$b$$ không là nghiệm của $$R(x)$$ nên $$x - b$$ không chia hết vế trái trừ khi $$n - r = 0$$. Suy ra $$r = n$$ và $$R'(x) = 0$$, tức $$R$$ là hằng số. Vậy

$$
P(x) = \lambda(x - b)^n,
$$

với một hằng số $$\lambda \ne 0$$ nào đó.

*Ghi chú:* kỷ yếu viết hệ thức này dưới dạng $$\bigl(1 - \tfrac{r}{n}\bigr)R(x) = (x - b)R'(x)$$. Hệ thức đúng suy ra từ $$nP = (x - b)P'$$ là $$(n - r)R = (x - b)R'$$; hai vế của hệ thức trong kỷ yếu lệch nhau một hệ số $$n$$. Kết luận $$r = n$$ không đổi.

**Cách 3.** Giả sử $$P$$ là đa thức bậc $$n = 100$$ sao cho $$P' \mid P$$. Vì $$\deg P' = \deg P - 1$$, so sánh hệ số cao nhất ta có $$P(x) = \tfrac{1}{n}(x - \alpha_1)P'(x)$$ với $$\alpha_1 \in \mathbb{R}$$ nào đó. Do đó

$$
\frac{P'(x)}{P(x)} = \frac{n}{x - \alpha_1}. \tag{$*$}
$$

Nếu $$P(x) = c(x - \alpha_1)^{m_1} \cdots (x - \alpha_k)^{m_k}$$, trong đó $$\alpha_1, \ldots, \alpha_k$$ là các nghiệm phức phân biệt của $$P$$ với bội tương ứng $$m_1, \ldots, m_k$$, thì

$$
\frac{P'(x)}{P(x)} = \sum_{i=1}^{k} \frac{m_i}{x - \alpha_i}. \tag{$**$}
$$

Nếu $$k \geqslant 2$$ thì vô lý: từ $$(*)$$, $$\lim_{x \to \alpha_2}(x - \alpha_2)\dfrac{P'(x)}{P(x)} = 0$$, còn từ $$(**)$$, giới hạn đó bằng $$m_2 \ne 0$$. Vậy $$\alpha_1$$ là nghiệm duy nhất của $$P$$, nên $$P(x) = c(x - \alpha_1)^n$$. Ngược lại, mọi đa thức như vậy thỏa mãn điều kiện bài toán.

*Ghi chú:* trong $$(**)$$, kỷ yếu in mẫu số $$x - \alpha_k$$; mẫu số đúng là $$x - \alpha_i$$. Dòng giới hạn trong kỷ yếu cũng in "$$= 0 = m_2$$"; ý đúng là giới hạn đó bằng $$m_2$$.

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 25, Phú Yên, năm 2017, phần Đề thi chính thức và Hướng dẫn giải, Đại số Bảng B. Một số chỗ in nhầm trong hướng dẫn giải của kỷ yếu đã được sửa và ghi chú ngay tại chỗ.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
.mp-article figure.thtt-fig img{max-width:100%;height:auto}
.mp-article figure.thtt-fig{margin:1rem 0;text-align:center}
.mp-article .osv-tbl-wrap{overflow-x:auto;max-width:100%;margin:1rem 0}
</style>
