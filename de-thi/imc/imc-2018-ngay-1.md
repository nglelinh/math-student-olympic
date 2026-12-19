---
layout: page
title: "IMC 2018, ngày thi thứ nhất (24/7/2018)"
lang: vi
permalink: /de-thi/imc/imc-2018-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2018, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 24/7/2018 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$(a_n)_{n=1}^{\infty}$$ và $$(b_n)_{n=1}^{\infty}$$ là hai dãy số dương. Chứng minh rằng các khẳng định sau tương đương:

(1) Tồn tại một dãy số dương $$(c_n)_{n=1}^{\infty}$$ sao cho cả hai chuỗi $$\sum_{n=1}^{\infty} \frac{a_n}{c_n}$$ và $$\sum_{n=1}^{\infty} \frac{c_n}{b_n}$$ đều hội tụ;

(2) Chuỗi $$\sum_{n=1}^{\infty} \sqrt{\frac{a_n}{b_n}}$$ hội tụ.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Có tồn tại một trường mà nhóm nhân của nó đẳng cấu với nhóm cộng của nó hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Tìm tất cả các số hữu tỉ $$a$$ sao cho ma trận

$$
\begin{pmatrix}
a & -a & -1 & 0 \\
a & -a & 0 & -1 \\
1 & 0 & a & -a \\
0 & 1 & a & -a
\end{pmatrix}
$$

là bình phương của một ma trận có tất cả các phần tử hữu tỉ.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Tìm tất cả các hàm khả vi $$f : (0, \infty) \to \mathbb{R}$$ thỏa mãn

$$
f(b) - f(a) = (b - a) f'(\sqrt{ab}) \quad \text{với mọi } a, b > 0. \tag{2}
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$p$$ và $$q$$ là hai số nguyên tố với $$p < q$$. Giả sử trong một đa giác lồi $$P_1 P_2 \ldots P_{pq}$$ tất cả các góc đều bằng nhau và độ dài các cạnh là các số nguyên dương phân biệt. Chứng minh rằng

$$
P_1 P_2 + P_2 P_3 + \cdots + P_k P_{k+1} \geqslant \frac{k^3 + k}{2}
$$

đúng với mọi số nguyên $$k$$ thỏa mãn $$1 \leqslant k \leqslant p$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Tomáš Bárta, Đại học Charles, Praha.*

**Lời giải.** Chú ý rằng tổng của một chuỗi số dương chỉ có thể hữu hạn hoặc bằng $$+\infty$$, nên với chuỗi như vậy, "hội tụ" tương đương với "hữu hạn".

*Chứng minh (1) $$\implies$$ (2):* Theo bất đẳng thức AM-GM,

$$
\sqrt{\frac{a_n}{b_n}} = \sqrt{\frac{a_n}{c_n} \cdot \frac{c_n}{b_n}} \leqslant \frac{1}{2}\left(\frac{a_n}{c_n} + \frac{c_n}{b_n}\right),
$$

nên

$$
\sum_{n=1}^{\infty} \sqrt{\frac{a_n}{b_n}} \leqslant \frac{1}{2} \sum_{n=1}^{\infty} \frac{a_n}{c_n} + \frac{1}{2} \sum_{n=1}^{\infty} \frac{c_n}{b_n} < +\infty.
$$

Do đó chuỗi $$\sum_{n=1}^{\infty} \sqrt{\frac{a_n}{b_n}}$$ hữu hạn và vì vậy hội tụ.

*Chứng minh (2) $$\implies$$ (1):* Chọn $$c_n = \sqrt{a_n b_n}$$. Khi đó

$$
\frac{a_n}{c_n} = \frac{c_n}{b_n} = \sqrt{\frac{a_n}{b_n}}.
$$

Theo giả thiết chuỗi $$\sum_{n=1}^{\infty} \sqrt{\frac{a_n}{b_n}}$$ hội tụ, nên cả hai chuỗi $$\sum_{n=1}^{\infty} \frac{a_n}{c_n}$$ và $$\sum_{n=1}^{\infty} \frac{c_n}{b_n}$$ cũng hội tụ.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Alexandre Chapovalov, Đại học New York, Abu Dhabi.*

**Lời giải.** Không tồn tại trường như vậy.

Giả sử $$F$$ là một trường thỏa mãn và $$g : F^* \to F^+$$ là một đẳng cấu nhóm. Khi đó $$g(1) = 0$$.

Đặt $$a = g(-1)$$. Ta có $$2a = 2 \cdot g(-1) = g\bigl((-1)^2\bigr) = g(1) = 0$$; suy ra hoặc $$a = 0$$ hoặc $$\operatorname{char} F = 2$$. Nếu $$a = 0$$ thì $$-1 = g^{-1}(a) = g^{-1}(0) = 1$$; vậy trong mọi trường hợp $$\operatorname{char} F = 2$$.

Với mọi $$x \in F^*$$, ta có $$g(x^2) = 2g(x) = 0 = g(1)$$, nên $$x^2 = 1$$. Nhưng phương trình này chỉ có một hoặc hai nghiệm. Suy ra $$F$$ là trường gồm 2 phần tử; tuy nhiên nhóm cộng và nhóm nhân của nó có số phần tử khác nhau nên không thể đẳng cấu.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Daniël Kroes, Đại học California, San Diego.*

**Lời giải.** Ta sẽ chỉ ra rằng số duy nhất thỏa mãn là $$a = 0$$.

Đặt

$$
A = \begin{pmatrix}
a & -a & -1 & 0 \\
a & -a & 0 & -1 \\
1 & 0 & a & -a \\
0 & 1 & a & -a
\end{pmatrix}
$$

và giả sử $$A = B^2$$. Dễ dàng tính được đa thức đặc trưng của $$A$$ là

$$
p_A(x) = \det(A - xI) = (x^2 + 1)^2.
$$

Theo định lý Cayley–Hamilton ta có $$p_A(B^2) = p_A(A) = 0$$.

Gọi $$\mu_B(x)$$ là đa thức tối tiểu của $$B$$. Đa thức tối tiểu chia hết mọi đa thức triệt tiêu tại $$B$$; đặc biệt $$\mu_B(x)$$ phải là ước của đa thức $$p_A(x^2) = (x^4 + 1)^2$$. Đa thức $$\mu_B(x)$$ có hệ số hữu tỉ và bậc không quá 4. Mặt khác, $$x^4 + 1$$ là đa thức chia đường tròn thứ 8 nên bất khả quy trong $$\mathbb{Q}[x]$$. Do đó khả năng duy nhất là $$\mu_B(x) = x^4 + 1$$. Suy ra

$$
A^2 + I = \mu_B(B) = 0. \tag{1}
$$

Vì

$$
A^2 + I = \begin{pmatrix}
0 & 0 & -2a & 2a \\
0 & 0 & -2a & 2a \\
2a & -2a & 0 & 0 \\
2a & -2a & 0 & 0
\end{pmatrix},
$$

hệ thức (1) bắt buộc $$a = 0$$.

Với $$a = 0$$, ta có

$$
A = \begin{pmatrix}
0 & 0 & -1 & 0 \\
0 & 0 & 0 & -1 \\
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0
\end{pmatrix}
= \begin{pmatrix}
0 & 0 & 0 & -1 \\
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0
\end{pmatrix}^2,
$$

nên $$a = 0$$ thỏa mãn điều kiện bài toán.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Orif Ibrogimov, Đại học Quốc gia Uzbekistan.*

**Lời giải.** Trước hết ta chứng minh $$f$$ khả vi vô hạn lần. Thay $$a = \frac{1}{2} t$$ và $$b = 2t$$ vào (2), ta được

$$
f'(t) = \frac{f(2t) - f(\frac{1}{2} t)}{\frac{3}{2} t}. \tag{3}
$$

Bằng quy nạp, nếu $$f$$ khả vi $$k$$ lần thì vế phải của (3) khả vi $$k$$ lần, nên $$f'(t)$$ ở vế trái cũng khả vi $$k$$ lần; suy ra $$f$$ khả vi $$k + 1$$ lần.

Bây giờ thay $$b = e^h t$$ và $$a = e^{-h} t$$ vào (2), lấy đạo hàm ba lần theo $$h$$ rồi cho $$h \to 0$$:

$$
\begin{aligned}
f(e^h t) - f(e^{-h} t) - (e^h t - e^{-h} t)f'(t) &= 0 \\
\left(\frac{\partial}{\partial h}\right)^3 \bigl(f(e^h t) - f(e^{-h} t) - (e^h t - e^{-h} t)f'(t)\bigr) &= 0 \\
e^{3h} t^3 f'''(e^h t) + 3e^{2h} t^2 f''(e^h t) + e^h t f'(e^h t) + e^{-3h} t^3 f'''(e^{-h} t) + 3e^{-2h} t^2 f''(e^{-h} t) + e^{-h} t f'(e^{-h} t) - (e^h t + e^{-h} t)f'(t) &= 0 \\
2t^3 f'''(t) + 6t^2 f''(t) &= 0 \\
t f'''(t) + 3f''(t) &= 0 \\
(t f(t))''' &= 0.
\end{aligned}
$$

Do đó $$tf(t)$$ là một đa thức theo $$t$$ có bậc nhiều nhất là 2, và vì vậy

$$
f(t) = C_1 t + \frac{C_2}{t} + C_3 \tag{4}
$$

với các hằng số $$C_1, C_2$$ và $$C_3$$ nào đó.

Dễ kiểm tra rằng tất cả các hàm có dạng (4) đều thỏa mãn phương trình (2).
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Ander Lamaison Vidarte, Trường Toán học Berlin, Berlin.*

**Lời giải.** Đặt đa giác trong mặt phẳng phức ngược chiều kim đồng hồ sao cho $$P_2 - P_1$$ là một số thực dương. Đặt $$a_i = \vert P_{i+2} - P_{i+1}\vert$$ (là các số nguyên), và xét đa thức $$f(x) = a_{pq-1} x^{pq-1} + \cdots + a_1 x + a_0$$. Đặt $$\omega = e^{\frac{2\pi i}{pq}}$$; khi đó $$P_{i+1} - P_i = a_{i-1} \omega^{i-1}$$, nên $$f(\omega) = 0$$.

Đa thức tối tiểu của $$\omega$$ trên $$\mathbb{Q}[x]$$ là đa thức chia đường tròn

$$
\Phi_{pq}(x) = \frac{(x^{pq} - 1)(x - 1)}{(x^p - 1)(x^q - 1)},
$$

nên $$\Phi_{pq}(x)$$ chia hết $$f(x)$$. Đồng thời, $$\Phi_{pq}(x)$$ là ước chung lớn nhất của $$s(x) = \dfrac{x^{pq} - 1}{x^p - 1} = \Phi_q(x^p)$$ và $$t(x) = \dfrac{x^{pq} - 1}{x^q - 1} = \Phi_p(x^q)$$, nên theo định lý Bézout (cho đa thức thực), ta có thể viết $$f(x) = s(x)u(x) + t(x)v(x)$$ với các đa thức $$u(x), v(x)$$ nào đó. Ta có thể thay các đa thức này bằng

$$
u^*(x) = u(x) + w(x) \frac{x^p - 1}{x - 1} \quad \text{và} \quad v^*(x) = v(x) - w(x) \frac{x^q - 1}{x - 1},
$$

nên không mất tính tổng quát giả sử $$\deg u \leqslant p - 1$$. Vì $$\deg f = pq - 1$$ *(lỗi đánh máy nhỏ trong PDF gốc: ghi $$\deg a = pq - 1$$)*, điều này kéo theo $$\deg v \leqslant q - 1$$.

Đặt $$u(x) = u_{p-1} x^{p-1} + \cdots + u_1 x + u_0$$ và $$v(x) = v_{q-1} x^{q-1} + \cdots + v_1 x + v_0$$. Ký hiệu $$(i, j)$$ là số nguyên duy nhất $$n \in \{0, 1, \ldots, pq - 1\}$$ thỏa mãn $$n \equiv i \pmod{p}$$ và $$n \equiv j \pmod{q}$$. Theo cách chọn $$s$$ và $$t$$, ta có $$a_{(i, j)} = u_i + v_j$$. Khi đó

$$
\begin{aligned}
P_1 P_2 + \cdots + P_k P_{k+1} &= \sum_{i=0}^{k-1} a_{(i, i)} = \sum_{i=0}^{k-1} (u_i + v_i) = \frac{1}{k} \sum_{i=0}^{k-1} \sum_{j=0}^{k-1} (u_i + v_j) \\
&= \frac{1}{k} \sum_{i=0}^{k-1} \sum_{j=0}^{k-1} a_{(i, j)} \stackrel{(*)}{\geqslant} \frac{1}{k}(1 + 2 + \cdots + k^2) = \frac{k^3 + k}{2},
\end{aligned}
$$

trong đó $$(*)$$ dùng tính chất các số $$(i, j)$$ đôi một phân biệt.
</details>

<p class="mp-credit">Nguồn: IMC 2018, Blagoevgrad, Bulgaria, Day 1, July 24, 2018, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
