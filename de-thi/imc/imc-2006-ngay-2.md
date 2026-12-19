---
layout: page
title: "IMC 2006, ngày thi thứ hai (20–26/7/2006)"
lang: vi
permalink: /de-thi/imc/imc-2006-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2006, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế lần thứ 13 (IMC) &middot; Odessa &middot; Ngày thi thứ hai, 20–26/7/2006 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 6 bài, đánh số từ 1 đến 6 (mỗi bài 20 điểm). Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$V$$ là một đa giác lồi có $$n$$ đỉnh.

(a) Chứng minh rằng nếu $$n$$ chia hết cho $$3$$ thì $$V$$ có thể được tam giác phân (tức là chia thành các tam giác không chồng lên nhau có các đỉnh là đỉnh của $$V$$) sao cho mỗi đỉnh của $$V$$ là đỉnh của một số lẻ tam giác.

(b) Chứng minh rằng nếu $$n$$ không chia hết cho $$3$$ thì $$V$$ có thể được tam giác phân sao cho có đúng hai đỉnh là đỉnh của một số chẵn tam giác.

*(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ sao cho với mọi số thực $$a < b$$, ảnh $$f([a, b])$$ là một đoạn đóng có độ dài $$b - a$$.

*(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** So sánh $$\tan(\sin x)$$ và $$\sin(\tan x)$$ với mọi $$x \in \left(0, \frac{\pi}{2}\right)$$.

*(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$v_0$$ là vectơ không trong $$\mathbb{R}^n$$ và cho $$v_1, v_2, \ldots, v_{n+1} \in \mathbb{R}^n$$ sao cho chuẩn Euclid $$\vert v_i - v_j\vert$$ là số hữu tỉ với mọi $$0 \le i, j \le n + 1$$. Chứng minh rằng $$v_1, \ldots, v_{n+1}$$ phụ thuộc tuyến tính trên trường số hữu tỉ.

*(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Chứng minh rằng tồn tại vô hạn cặp số nguyên dương nguyên tố cùng nhau $$(m, n)$$ sao cho phương trình

$$
(x + m)^3 = nx
$$

có ba nghiệm nguyên phân biệt.

*(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$A_i, B_i, S_i$$ ($$i = 1, 2, 3$$) là các ma trận thực khả nghịch cỡ $$2 \times 2$$ sao cho

(1) không phải tất cả các $$A_i$$ đều có chung một vectơ riêng thực;

(2) $$A_i = S_i^{-1} B_i S_i$$ với mọi $$i = 1, 2, 3$$;

(3) $$A_1 A_2 A_3 = B_1 B_2 B_3 = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$$.

Chứng minh rằng tồn tại một ma trận thực khả nghịch $$S$$ cỡ $$2 \times 2$$ sao cho $$A_i = S^{-1} B_i S$$ với mọi $$i = 1, 2, 3$$.

*(20 điểm)*
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Ta áp dụng quy nạp theo $$n$$. Với các trường hợp cơ sở $$n = 3, 4, 5$$, chọn các phép tam giác phân như sau:

- $$n = 3$$: chính tam giác đó (cả 3 đỉnh đều thuộc 1 tam giác, lẻ);
- $$n = 4$$: kẻ một đường chéo (hai đầu mút đường chéo thuộc 2 tam giác, chẵn; hai đỉnh còn lại thuộc 1 tam giác, lẻ);
- $$n = 5$$: kẻ cả hai đường chéo xuất phát từ một đỉnh (đỉnh đó thuộc 3 tam giác, lẻ; hai đỉnh kề nó thuộc 1 tam giác, lẻ; hai đỉnh đối diện còn lại thuộc 2 tam giác, chẵn).

Bây giờ giả sử khẳng định đúng với $$n = k$$ và xét trường hợp $$n = k + 3$$. Ký hiệu các đỉnh của $$V$$ là $$P_1, \ldots, P_{k+3}$$. Áp dụng giả thiết quy nạp cho đa giác $$P_1 P_2 \ldots P_k$$; trong phép tam giác phân này mỗi đỉnh trong $$P_1, \ldots, P_k$$ thuộc một số lẻ tam giác, ngoại trừ đúng hai đỉnh nếu $$k$$ không chia hết cho $$3$$. Bây giờ thêm vào ba tam giác $$P_1 P_k P_{k+2}$$, $$P_k P_{k+1} P_{k+2}$$ và $$P_1 P_{k+2} P_{k+3}$$. Bằng cách này, ta thêm hai tam giác mới tại mỗi đỉnh $$P_1$$ và $$P_k$$ nên tính chẵn lẻ tại hai đỉnh này được bảo toàn. Ba đỉnh $$P_{k+1}$$, $$P_{k+2}$$ và $$P_{k+3}$$ lần lượt thuộc $$1$$, $$3$$ và $$1$$ tam giác mới (đều là số lẻ). Do đó số đỉnh thuộc một số chẵn tam giác giữ nguyên như trong đa giác $$P_1 P_2 \ldots P_k$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Các hàm $$f(x) = x + c$$ và $$f(x) = -x + c$$ với hằng số $$c$$ hiển nhiên thỏa mãn điều kiện bài toán. Ta chứng minh rằng đây là tất cả các hàm thỏa mãn tính chất đó.

Cho $$f$$ là một hàm như vậy. Rõ ràng $$f$$ thỏa mãn $$\vert f(x) - f(y)\vert \le \vert x - y\vert$$ với mọi $$x, y$$; do đó $$f$$ liên tục. Với mọi $$x < y$$, chọn $$a, b \in [x, y]$$ sao cho $$f(a)$$ là giá trị lớn nhất và $$f(b)$$ là giá trị nhỏ nhất của $$f$$ trên $$[x, y]$$. Khi đó $$f([x, y]) = [f(b), f(a)]$$, suy ra

$$
y - x = f(a) - f(b) \le \vert a - b\vert \le y - x.
$$

Điều này kéo theo $$\{a, b\} = \{x, y\}$$, và do đó $$f$$ là một hàm đơn điệu. Giả sử $$f$$ đồng biến. Khi đó $$f(x) - f(y) = x - y$$ suy ra $$f(x) - x = f(y) - y$$, tức là $$f(x) = x + c$$ với một hằng số $$c$$ nào đó. Tương tự, trường hợp $$f$$ nghịch biến cho ta $$f(x) = -x + c$$ với một hằng số $$c$$ nào đó.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Đặt $$f(x) = \tan(\sin x) - \sin(\tan x)$$. Khi đó

$$
f'(x) = \frac{\cos x}{\cos^2(\sin x)} - \frac{\cos(\tan x)}{\cos^2 x} = \frac{\cos^3 x - \cos(\tan x) \cdot \cos^2(\sin x)}{\cos^2 x \cdot \cos^2(\sin x)}.
$$

Cho $$0 < x < \arctan \frac{\pi}{2}$$. Từ bất đẳng thức AM-GM và tính lõm của hàm côsin trên $$\left(0, \frac{\pi}{2}\right)$$, ta có

$$
\sqrt[3]{\cos(\tan x) \cdot \cos^2(\sin x)} < \frac{1}{3}[\cos(\tan x) + 2\cos(\sin x)] \le \cos\left[\frac{\tan x + 2\sin x}{3}\right] < \cos x,
$$

trong đó bất đẳng thức cuối suy ra từ

$$
\left[\frac{\tan x + 2\sin x}{3}\right]' = \frac{1}{3}\left[\frac{1}{\cos^2 x} + 2\cos x\right] \ge \sqrt[3]{\frac{1}{\cos^2 x} \cdot \cos x \cdot \cos x} = 1.
$$

Điều này chứng tỏ $$\cos^3 x - \cos(\tan x) \cdot \cos^2(\sin x) > 0$$, nên $$f'(x) > 0$$, do đó $$f$$ tăng trên đoạn $$\left[0, \arctan \frac{\pi}{2}\right]$$. Để kết thúc chứng minh, chỉ cần nhận xét rằng (lưu ý $$4 + \pi^2 < 16$$)

$$
\tan\left[\sin\left(\arctan \frac{\pi}{2}\right)\right] = \tan\frac{\pi/2}{\sqrt{1 + \pi^2/4}} > \tan\frac{\pi}{4} = 1.
$$

Suy ra với $$x \in \left[\arctan \frac{\pi}{2}, \frac{\pi}{2}\right)$$ thì $$\tan(\sin x) > 1$$ và do đó $$f(x) > 0$$.

Vậy $$\tan(\sin x) > \sin(\tan x)$$ với mọi $$x \in \left(0, \frac{\pi}{2}\right)$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Chuyển sang không gian con nếu cần, ta có thể giả sử $$v_1, \ldots, v_n$$ độc lập tuyến tính trên $$\mathbb{R}$$. Khi đó tồn tại $$\lambda_1, \ldots, \lambda_n \in \mathbb{R}$$ thỏa mãn

$$
v_{n+1} = \sum_{j=1}^n \lambda_j v_j.
$$

Ta sẽ chứng minh $$\lambda_j$$ hữu tỉ với mọi $$j$$. Từ đẳng thức

$$
-2 \langle v_i, v_j \rangle = \vert v_i - v_j\vert^2 - \vert v_i\vert^2 - \vert v_j\vert^2
$$

ta suy ra $$\langle v_i, v_j \rangle$$ là số hữu tỉ với mọi $$i, j$$. Định nghĩa ma trận hữu tỉ $$A$$ cỡ $$n \times n$$ bởi $$A_{ij} = \langle v_i, v_j \rangle$$, vectơ $$w \in \mathbb{Q}^n$$ bởi $$w_i = \langle v_i, v_{n+1} \rangle$$, và $$\lambda = (\lambda_i)_i \in \mathbb{R}^n$$. Khi đó hệ

$$
\langle v_i, v_{n+1} \rangle = \sum_{j=1}^n \lambda_j \langle v_i, v_j \rangle
$$

viết lại là $$A\lambda = w$$. Vì $$v_1, \ldots, v_n$$ độc lập tuyến tính nên $$A$$ khả nghịch. Các phần tử của $$A^{-1}$$ đều hữu tỉ, do đó $$\lambda = A^{-1} w \in \mathbb{Q}^n$$, và bài toán được chứng minh.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Đặt $$y = x + m$$, phương trình trở thành

$$
y^3 - ny + mn = 0.
$$

Gọi hai nghiệm là $$u$$ và $$v$$; nghiệm thứ ba phải là $$w = -(u + v)$$ vì tổng ba nghiệm bằng $$0$$. Các nghiệm còn thỏa mãn

$$
uv + uw + vw = -(u^2 + uv + v^2) = -n, \qquad \text{tức là } u^2 + uv + v^2 = n
$$

và

$$
uvw = -uv(u + v) = mn.
$$

Vì vậy ta cần tìm các cặp số nguyên $$(u, v)$$ sao cho $$uv(u + v)$$ chia hết cho $$u^2 + uv + v^2$$. Ta tìm các cặp dưới dạng $$u = kp$$, $$v = kq$$. Khi đó

$$
u^2 + uv + v^2 = k^2(p^2 + pq + q^2),
$$

và

$$
uv(u + v) = k^3 pq(p + q).
$$

Chọn $$p, q$$ nguyên tố cùng nhau rồi đặt $$k = p^2 + pq + q^2$$, ta có $$\frac{uv(u + v)}{u^2 + uv + v^2} = pq(p + q)$$.

Thay trở lại các biến ban đầu (theo đúng lời giải gốc của ban tổ chức), ta thu được họ nghiệm

$$
n = (p^2 + pq + q^2)^3, \qquad m = p^2 q + pq^2,
$$

và ba nghiệm là $$x_1 = p^3$$, $$x_2 = q^3$$, $$x_3 = -(p + q)^3$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Nhận thấy bài toán tầm thường nếu $$A_j = \lambda I$$ với một chỉ số $$j$$ nào đó, vì vậy giả sử điều này không xảy ra. Trước hết xét trường hợp *một* ma trận $$A_j$$ nào đó, chẳng hạn $$A_3$$, có hai giá trị riêng thực phân biệt. Bằng phép liên hợp cả hai vế, ta có thể giả sử $$A_3 = B_3 = \begin{pmatrix} \lambda & 0 \\ 0 & \mu \end{pmatrix}$$. Đặt $$A_2 = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$$ và $$B_2 = \begin{pmatrix} a' & b' \\ c' & d' \end{pmatrix}$$. Khi đó

$$
\begin{aligned}
a + d &= \operatorname{Tr} A_2 = \operatorname{Tr} B_2 = a' + d' \\
a\lambda + d\mu &= \operatorname{Tr}(A_2 A_3) = \operatorname{Tr} A_1^{-1} = \operatorname{Tr} B_1^{-1} = \operatorname{Tr}(B_2 B_3) = a'\lambda + d'\mu.
\end{aligned}
$$

Do đó $$a = a'$$ và $$d = d'$$, suy ra $$bc = b' c'$$. Ta không thể có $$c = 0$$ hoặc $$b = 0$$, vì khi đó $$(1, 0)^\top$$ hoặc $$(0, 1)^\top$$ sẽ là vectơ riêng chung của tất cả các $$A_j$$. Ma trận $$S = \begin{pmatrix} c' & 0 \\ 0 & c \end{pmatrix}$$ thỏa mãn $$A_2 = S^{-1} B_2 S$$, và vì $$S$$ giao hoán với $$A_3 = B_3$$ nên $$A_j = S^{-1} B_j S$$ với mọi $$j$$.

Nếu hai giá trị riêng phân biệt của $$A_3 = B_3$$ không thực, theo lập luận trên ta có $$A_j = S^{-1} B_j S$$ với một $$S \in \mathrm{GL}_2(\mathbb{C})$$ nào đó, trừ khi tất cả các $$A_j$$ có chung một vectơ riêng trên $$\mathbb{C}$$. Ngay cả khi chúng có chung vectơ riêng $$A_j v = \lambda_j v$$, bằng cách lấy vectơ liên hợp phức, ta suy ra các $$A_j$$ có thể chéo hóa đồng thời. Nếu $$A_2 = \begin{pmatrix} a & 0 \\ 0 & d \end{pmatrix}$$ và $$B_2 = \begin{pmatrix} a' & b' \\ c' & d' \end{pmatrix}$$, tương tự như trên ta có $$a = a'$$, $$d = d'$$ và $$b' c' = 0$$. Khi đó $$B_2$$ và $$B_3$$ (và do đó cả $$B_1$$) có chung một vectơ riêng trên $$\mathbb{C}$$ nên chúng cũng chéo hóa đồng thời được. Vậy trong mọi trường hợp đều tồn tại $$S \in \mathrm{GL}_2(\mathbb{C})$$ sao cho $$S A_j = B_j S$$. Đặt $$S_0 = \operatorname{Re} S$$ và $$S_1 = \operatorname{Im} S$$. Tách phần thực và phần ảo, bài toán hoàn tất nếu $$S_0$$ hoặc $$S_1$$ khả nghịch. Nếu không, có thể liên hợp $$S_0$$ về dạng $$T^{-1} S_0 T = \begin{pmatrix} x & 0 \\ y & 0 \end{pmatrix}$$ với $$(x, y)^\top \neq (0, 0)^\top$$, khi đó tất cả các $$A_j$$ đều có chung vectơ riêng $$T(0, 1)^\top$$, mâu thuẫn.

Còn lại trường hợp *không* có ma trận $$A_j$$ nào có hai giá trị riêng phân biệt; khi đó các giá trị riêng bắt buộc phải thực. Bằng phép liên hợp và chia cho hằng số khác không, ta có thể giả sử $$A_3 = \begin{pmatrix} 1 & b \\ 0 & 1 \end{pmatrix}$$ với $$b \neq 0$$. Liên hợp tiếp bằng các ma trận tam giác trên (bảo toàn dạng của $$A_3$$ sai khác giá trị của $$b$$), ta có thể giả sử thêm $$A_2 = \begin{pmatrix} 0 & u \\ 1 & v \end{pmatrix}$$. Ở đây $$v^2 = \operatorname{Tr}^2 A_2 = 4 \det A_2 = -4u$$. Mặt khác $$A_1 = A_3^{-1} A_2^{-1} = \begin{pmatrix} -(b+v)/u & 1 \\ 1/u & 0 \end{pmatrix}$$, suy ra $$(b + v)^2 / u^2 = \operatorname{Tr}^2 A_1 = 4 \det A_1 = -4/u$$. So sánh hai đẳng thức này ta được $$b = -2v$$. Như vậy ta đã đưa đồng thời tất cả các $$A_j$$ về những ma trận có các phần tử chỉ phụ thuộc vào $$u$$ và $$v$$ (tức là $$-\det A_2$$ và $$\operatorname{Tr} A_2$$), mà hai đại lượng này bất biến qua phép đồng dạng. Do đó các $$B_j$$ cũng có thể được đưa đồng thời về chính các ma trận đó.
</details>

<p class="mp-credit">Nguồn: 13th IMC, Odessa, July 20–26, 2006, Second Day, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
