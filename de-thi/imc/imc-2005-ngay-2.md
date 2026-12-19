---
layout: page
title: "IMC 2005, ngày thi thứ hai (22–28/7/2005)"
lang: vi
permalink: /de-thi/imc/imc-2005-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2005, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế lần thứ 12 (IMC) &middot; Blagoevgrad &middot; Ngày thi thứ hai, 22–28/7/2005 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$f(x) = x^2 + bx + c$$, trong đó $$b$$ và $$c$$ là các số thực, và đặt

$$
M = \{x \in \mathbb{R} : \vert f(x)\vert < 1\}.
$$

Rõ ràng tập $$M$$ hoặc rỗng hoặc gồm các khoảng mở rời nhau. Ký hiệu tổng độ dài của các khoảng đó là $$\vert M\vert$$. Chứng minh rằng

$$
\vert M\vert \le 2\sqrt{2}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số sao cho $$(f(x))^n$$ là một đa thức với mọi $$n = 2, 3, \ldots$$. Liệu có suy ra được rằng $$f$$ là một đa thức hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Trong không gian tuyến tính của tất cả các ma trận thực cỡ $$n \times n$$, hãy tìm số chiều lớn nhất có thể của một không gian con tuyến tính $$V$$ sao cho

$$
\forall X, Y \in V \qquad \operatorname{trace}(XY) = 0.
$$

(Vết của một ma trận là tổng các phần tử trên đường chéo chính.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Chứng minh rằng nếu $$f : \mathbb{R} \to \mathbb{R}$$ khả vi ba lần thì tồn tại một số thực $$\xi \in (-1, 1)$$ sao cho

$$
\frac{f'''(\xi)}{6} = \frac{f(1) - f(-1)}{2} - f'(0).
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Tìm tất cả các số $$r > 0$$ sao cho với mọi hàm khả vi $$f : \mathbb{R}^2 \to \mathbb{R}$$ thỏa mãn $$\vert\operatorname{grad} f(0, 0)\vert = 1$$ và $$\vert\operatorname{grad} f(u) - \operatorname{grad} f(v)\vert \le \vert u - v\vert$$ với mọi $$u, v \in \mathbb{R}^2$$, giá trị lớn nhất của $$f$$ trên hình tròn $$\{u \in \mathbb{R}^2 : \vert u\vert \le r\}$$ đạt được tại đúng một điểm.

($$\operatorname{grad} f(u) = (\partial_1 f(u), \partial_2 f(u))$$ là vectơ gradient của $$f$$ tại điểm $$u$$. Với vectơ $$u = (a, b)$$, $$\vert u\vert = \sqrt{a^2 + b^2}$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Chứng minh rằng nếu $$p$$ và $$q$$ là các số hữu tỉ và $$r = p + q\sqrt{7}$$ thì tồn tại một ma trận $$\begin{pmatrix} a & b \\ c & d \end{pmatrix} \neq \pm \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$$ có các phần tử nguyên và $$ad - bc = 1$$ sao cho

$$
\frac{ar + b}{cr + d} = r.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Viết $$f(x) = \left(x + \frac{b}{2}\right)^2 + d$$ với $$d = c - \frac{b^2}{4}$$. Giá trị nhỏ nhất tuyệt đối của $$f$$ là $$d$$.

Nếu $$d \ge 1$$ thì $$f(x) \ge 1$$ với mọi $$x$$, $$M = \varnothing$$ và $$\vert M\vert = 0$$.

Nếu $$-1 < d < 1$$ thì $$f(x) > -1$$ với mọi $$x$$,

$$
-1 < \left(x + \frac{b}{2}\right)^2 + d < 1 \iff \left\vert x + \frac{b}{2}\right\vert < \sqrt{1 - d}
$$

do đó

$$
M = \left(-\frac{b}{2} - \sqrt{1 - d}, -\frac{b}{2} + \sqrt{1 - d}\right)
$$

và

$$
\vert M\vert = 2\sqrt{1 - d} < 2\sqrt{2}.
$$

Nếu $$d \le -1$$ thì

$$
-1 < \left(x + \frac{b}{2}\right)^2 + d < 1 \iff \sqrt{\vert d\vert - 1} < \left\vert x + \frac{b}{2}\right\vert < \sqrt{\vert d\vert + 1}
$$

do đó

$$
M = \left(-\frac{b}{2} - \sqrt{\vert d\vert + 1}, -\frac{b}{2} - \sqrt{\vert d\vert - 1}\right) \cup \left(-\frac{b}{2} + \sqrt{\vert d\vert - 1}, -\frac{b}{2} + \sqrt{\vert d\vert + 1}\right)
$$

và

$$
\vert M\vert = 2\left(\sqrt{\vert d\vert + 1} - \sqrt{\vert d\vert - 1}\right) = 2\frac{(\vert d\vert + 1) - (\vert d\vert - 1)}{\sqrt{\vert d\vert + 1} + \sqrt{\vert d\vert - 1}} \le 2\frac{2}{\sqrt{1 + 1} + \sqrt{1 - 0}} = 2\sqrt{2}.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải 1.** Có, thậm chí chỉ cần giả sử $$f^2$$ và $$f^3$$ là các đa thức.

Đặt $$p = f^2$$ và $$q = f^3$$. Viết các đa thức này dưới dạng

$$
p = a \cdot p_1^{a_1} \cdot \ldots \cdot p_k^{a_k}, \qquad q = b \cdot q_1^{b_1} \cdot \ldots \cdot q_l^{b_l},
$$

trong đó $$a, b \in \mathbb{R}$$, $$a_1, \ldots, a_k, b_1, \ldots, b_l$$ là các số nguyên dương và $$p_1, \ldots, p_k, q_1, \ldots, q_l$$ là các đa thức bất khả quy có hệ số cao nhất bằng $$1$$. Vì $$p^3 = q^2$$ và sự phân tích thành nhân tử của $$p^3 = q^2$$ là duy nhất, ta được $$a^3 = b^2$$, $$k = l$$ và tồn tại một hoán vị $$(i_1, \ldots, i_k)$$ của $$(1, \ldots, k)$$ sao cho $$p_1 = q_{i_1}, \ldots, p_k = q_{i_k}$$ và $$3a_1 = 2b_{i_1}, \ldots, 3a_k = 2b_{i_k}$$. Do đó $$b_1, \ldots, b_l$$ đều chia hết cho $$3$$; đặt đa thức $$r = b^{1/3} \cdot q_1^{b_1/3} \cdot \ldots \cdot q_l^{b_l/3}$$. Vì $$r^3 = q = f^3$$ nên $$f = r$$.

**Lời giải 2.** Gọi $$\frac{p}{q}$$ là dạng tối giản của hàm hữu tỉ $$\frac{f^3}{f^2}$$. Khi đó dạng tối giản của bình phương nó là $$\frac{p^2}{q^2}$$. Mặt khác $$\frac{p^2}{q^2} = \left(\frac{f^3}{f^2}\right)^2 = f^2$$ là một đa thức, do đó $$q$$ phải là hằng số và vì vậy $$f = \frac{f^3}{f^2} = \frac{p}{q}$$ là một đa thức.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Nếu $$A$$ là một ma trận đối xứng khác không thì $$\operatorname{trace}(A^2) = \operatorname{trace}(A^t A)$$ là tổng bình phương các phần tử của $$A$$, nên dương. Do đó $$V$$ không thể chứa ma trận đối xứng nào ngoài $$0$$.

Ký hiệu $$S$$ là không gian tuyến tính các ma trận thực đối xứng cỡ $$n \times n$$; $$\dim S = \frac{n(n + 1)}{2}$$. Vì $$V \cap S = \{0\}$$, ta có $$\dim V + \dim S \le n^2$$, suy ra $$\dim V \le n^2 - \frac{n(n + 1)}{2} = \frac{n(n - 1)}{2}$$.

Không gian các ma trận tam giác trên ngặt có số chiều $$\frac{n(n - 1)}{2}$$ và thỏa mãn điều kiện bài toán.

Vậy số chiều lớn nhất của $$V$$ là $$\frac{n(n - 1)}{2}$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải 1.** Đặt

$$
g(x) = -\frac{f(-1)}{2} x^2(x - 1) - f(0)(x^2 - 1) + \frac{f(1)}{2} x^2(x + 1) - f'(0) x(x - 1)(x + 1).
$$

Dễ kiểm tra rằng $$g(\pm 1) = f(\pm 1)$$, $$g(0) = f(0)$$ và $$g'(0) = f'(0)$$.

Áp dụng định lý Rolle cho hàm số $$h(x) = f(x) - g(x)$$ và các đạo hàm của nó. Vì $$h(-1) = h(0) = h(1) = 0$$, tồn tại $$\eta \in (-1, 0)$$ và $$\vartheta \in (0, 1)$$ sao cho $$h'(\eta) = h'(\vartheta) = 0$$. Ta cũng có $$h'(0) = 0$$, nên tồn tại $$\rho \in (\eta, 0)$$ và $$\sigma \in (0, \vartheta)$$ sao cho $$h''(\rho) = h''(\sigma) = 0$$. Cuối cùng tồn tại $$\xi \in (\rho, \sigma) \subset (-1, 1)$$ sao cho $$h'''(\xi) = 0$$. Khi đó

$$
\frac{f'''(\xi)}{6} = \frac{g'''(\xi)}{6} = -\frac{f(-1)}{2} - f(0) \cdot 0 + \frac{f(1)}{2} - f'(0) = \frac{f(1) - f(-1)}{2} - f'(0).
$$

**Lời giải 2.** Biểu thức $$\frac{f(1) - f(-1)}{2} - f'(0)$$ là tỷ sai phân $$f[-1, 0, 0, 1]$$ và tồn tại một số $$\xi \in (-1, 1)$$ sao cho $$f[-1, 0, 0, 1] = \frac{f'''(\xi)}{3!}$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Để tìm chặn trên cho $$r$$, chọn $$f(x, y) = x - \frac{x^2}{2} + \frac{y^2}{2}$$. Hàm này thỏa mãn các điều kiện vì $$\operatorname{grad} f(x, y) = (1 - x, y)$$, $$\operatorname{grad} f(0, 0) = (1, 0)$$ và $$\vert\operatorname{grad} f(x_1, y_1) - \operatorname{grad} f(x_2, y_2)\vert = \vert(x_2 - x_1, y_1 - y_2)\vert = \vert(x_1, y_1) - (x_2, y_2)\vert$$.

Trong hình tròn $$D_r = \{(x, y) : x^2 + y^2 \le r^2\}$$,

$$
f(x, y) = \frac{x^2 + y^2}{2} - \left(x - \frac{1}{2}\right)^2 + \frac{1}{4} \le \frac{r^2}{2} + \frac{1}{4}.
$$

Nếu $$r > \frac{1}{2}$$ thì giá trị lớn nhất tuyệt đối là $$\frac{r^2}{2} + \frac{1}{4}$$, đạt được tại hai điểm $$\left(\frac{1}{2}, \pm \sqrt{r^2 - \frac{1}{4}}\right)$$. Do đó điều kiện cần là $$r \le \frac{1}{2}$$ vì nếu $$r > \frac{1}{2}$$ giá trị lớn nhất đạt được tại hai điểm.

Bây giờ giả sử $$r \le 1/2$$ và $$f$$ đạt cực đại trên $$D_r$$ tại hai điểm phân biệt $$u, v$$. Vì $$\vert\operatorname{grad} f(z) - \operatorname{grad} f(0)\vert \le r$$, ta có $$\vert\operatorname{grad} f(z)\vert \ge 1 - r > 0$$ với mọi $$z \in D_r$$. Do đó $$f$$ chỉ có thể đạt cực đại trên biên của $$D_r$$, suy ra $$\vert u\vert = \vert v\vert = r$$ và $$\operatorname{grad} f(u) = au$$, $$\operatorname{grad} f(v) = bv$$ với $$a, b \ge 0$$. Vì $$au = \operatorname{grad} f(u)$$ và $$bv = \operatorname{grad} f(v)$$ thuộc hình tròn $$D$$ tâm $$\operatorname{grad} f(0)$$ bán kính $$r$$, chúng không thuộc phần trong của $$D_r$$. Suy ra $$\vert\operatorname{grad} f(u) - \operatorname{grad} f(v)\vert = \vert au - bv\vert \ge \vert u - v\vert$$ và bất đẳng thức này ngặt vì $$D \cap D_r$$ chứa không quá một điểm. Điều này mâu thuẫn với giả thiết $$\vert\operatorname{grad} f(u) - \operatorname{grad} f(v)\vert \le \vert u - v\vert$$. Vậy mọi $$r \le \frac{1}{2}$$ đều thỏa mãn điều kiện bài toán.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Trước hết xét trường hợp $$q = 0$$ và $$r$$ hữu tỉ. Chọn số nguyên dương $$t$$ sao cho $$r^2 t$$ là số nguyên và đặt

$$
\begin{pmatrix} a & b \\ c & d \end{pmatrix} = \begin{pmatrix} 1 + rt & -r^2 t \\ t & 1 - rt \end{pmatrix}.
$$

Khi đó

$$
\det \begin{pmatrix} a & b \\ c & d \end{pmatrix} = 1 \qquad \text{và} \qquad \frac{ar + b}{cr + d} = \frac{(1 + rt)r - r^2 t}{tr + (1 - rt)} = r.
$$

Bây giờ giả sử $$q \neq 0$$. Gọi đa thức tối tiểu của $$r$$ trong $$\mathbb{Z}[x]$$ là $$ux^2 + vx + w$$. Nghiệm còn lại của đa thức này là $$\overline{r} = p - q\sqrt{7}$$, nên $$v = -u(r + \overline{r}) = -2up$$ và $$w = ur\overline{r} = u(p^2 - 7q^2)$$. Biệt thức là $$v^2 - 4uw = 7 \cdot (2uq)^2$$. Vế trái là số nguyên, suy ra $$\Delta = 2uq$$ cũng là số nguyên.

Phương trình $$\frac{ar + b}{cr + d} = r$$ tương đương với $$cr^2 + (d - a)r - b = 0$$. Đa thức này phải là bội của đa thức tối tiểu, do đó ta cần

$$
c = ut, \qquad d - a = vt, \qquad -b = wt
$$

với một số nguyên $$t \neq 0$$. Kết hợp với $$ad - bc = 1$$ ta thu được

$$
(a + d)^2 = (a - d)^2 + 4ad = 4 + (v^2 - 4uw)t^2 = 4 + 7\Delta^2 t^2.
$$

Vì vậy $$4 + 7\Delta^2 t^2$$ phải là số chính phương. Đặt $$s = a + d$$, ta cần một nghiệm nguyên $$(s, t)$$ của phương trình Diophantine

$$
s^2 - 7\Delta^2 t^2 = 4 \tag{1}
$$

với $$t \neq 0$$.

Các số $$s$$ và $$t$$ sẽ chẵn. Khi đó $$a + d = s$$ và $$d - a = vt$$ đều chẵn, nên $$a$$ và $$d$$ thực sự là số nguyên.

Đặt $$(8 \pm 3\sqrt{7})^n = k_n \pm l_n\sqrt{7}$$ với mỗi số nguyên $$n$$. Khi đó $$k_n^2 - 7l_n^2 = (k_n + l_n\sqrt{7})(k_n - l_n\sqrt{7}) = ((8 + 3\sqrt{7})(8 - 3\sqrt{7}))^n = 1$$ và dãy $$(l_n)$$ thỏa mãn hệ thức truy hồi tuyến tính $$l_{n+1} = 16l_n - l_{n-1}$$. Xét số dư của $$l_n$$ theo môđun $$\Delta$$. Chỉ có $$\Delta^2$$ cặp số dư có thể cho $$(l_n, l_{n+1})$$ nên phải có hai cặp trùng nhau. Bắt đầu từ hai vị trí đó, hệ thức truy hồi cho thấy dãy số dư tuần hoàn theo cả hai chiều. Do đó tồn tại vô hạn chỉ số $$n$$ sao cho $$l_n \equiv l_0 = 0 \pmod{\Delta}$$.

Chọn một chỉ số $$n$$ như vậy, ta đặt $$s = 2k_n$$ và $$t = 2l_n/\Delta$$.

*Nhận xét.* 1. Đã biết rằng nếu $$D > 0$$ không phải là số chính phương thì phương trình Pell

$$
x^2 - Dy^2 = 1
$$

có vô hạn nghiệm. Dùng kết quả này, lời giải có thể tổng quát cho mọi số đại số bậc hai.

2. Người ta cũng biết rằng liên phân số của một số thực $$r$$ tuần hoàn kể từ một vị trí nào đó khi và chỉ khi $$r$$ là nghiệm của một phương trình bậc hai. Điều này dẫn tới một lời giải khác.
</details>

<p class="mp-credit">Nguồn: 12th IMC, Blagoevgrad, July 22–28, 2005, Second Day, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
