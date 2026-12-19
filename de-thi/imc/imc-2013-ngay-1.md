---
layout: page
title: "IMC 2013, ngày thi thứ nhất (8/8/2013)"
lang: vi
permalink: /de-thi/imc/imc-2013-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2013, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 8/8/2013 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$A$$ và $$B$$ là hai ma trận thực đối xứng có tất cả các giá trị riêng lớn hơn hẳn $$1$$. Cho $$\lambda$$ là một giá trị riêng thực của ma trận $$AB$$. Chứng minh rằng $$\lvert \lambda \rvert > 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số có đạo hàm cấp hai. Giả sử $$f(0) = 0$$. Chứng minh rằng tồn tại $$\xi \in (-\pi/2, \pi/2)$$ sao cho

$$
f''(\xi) = f(\xi)(1 + 2\tan^2 \xi).
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Có $$2n$$ học sinh trong một trường học ($$n \in \mathbb{N}$$, $$n \ge 2$$). Mỗi tuần có $$n$$ học sinh đi tham quan. Sau một số chuyến đi, điều kiện sau được thỏa mãn: hai học sinh bất kỳ đều từng đi chung ít nhất một chuyến. Hỏi cần ít nhất bao nhiêu chuyến đi để điều này xảy ra?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$n \ge 3$$ và các số thực không âm $$x_1, \ldots, x_n$$. Đặt $$A = \sum_{i=1}^n x_i$$, $$B = \sum_{i=1}^n x_i^2$$ và $$C = \sum_{i=1}^n x_i^3$$. Chứng minh rằng

$$
(n + 1)A^2 B + (n - 2)B^2 \ge A^4 + (2n - 2)AC.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Có tồn tại hay không một dãy $$(a_n)$$ các số phức sao cho với mọi số nguyên dương $$p$$, chuỗi $$\sum_{n=1}^{\infty} a_n^p$$ hội tụ khi và chỉ khi $$p$$ không phải là số nguyên tố?
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Pavel Kozhevnikov, MIPT, Moscow.*

**Lời giải.** Các phép biến đổi tuyến tính cho bởi $$A$$ và $$B$$ đều làm tăng ngặt độ dài của mọi vectơ khác không; điều này dễ thấy trong cơ sở mà mỗi ma trận có dạng chéo với các phần tử trên đường chéo đều lớn hơn $$1$$. Do đó tích $$AB$$ của chúng cũng làm tăng ngặt độ dài của mọi vectơ khác không, và vì vậy mọi giá trị riêng thực của nó đều lớn hơn $$1$$ hoặc nhỏ hơn $$-1$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Karen Keryan, Đại học Quốc gia Yerevan, Yerevan, Armenia.*

**Lời giải.** Đặt $$g(x) = f(x)\cos x$$. Vì $$g(-\pi/2) = g(0) = g(\pi/2) = 0$$, theo định lý Rolle tồn tại $$\xi_1 \in (-\pi/2, 0)$$ và $$\xi_2 \in (0, \pi/2)$$ sao cho

$$
g'(\xi_1) = g'(\xi_2) = 0.
$$

Bây giờ xét hàm số

$$
h(x) = \frac{g'(x)}{\cos^2 x} = \frac{f'(x)\cos x - f(x)\sin x}{\cos^2 x}.
$$

Ta có $$h(\xi_1) = h(\xi_2) = 0$$, nên theo định lý Rolle tồn tại $$\xi \in (\xi_1, \xi_2)$$ sao cho

$$
\begin{aligned}
0 = h'(\xi) &= \frac{g''(\xi)\cos^2 \xi + 2\cos \xi \sin \xi \, g'(\xi)}{\cos^4 \xi} \\
&= \frac{\bigl(f''(\xi)\cos \xi - 2f'(\xi)\sin \xi - f(\xi)\cos \xi\bigr)\cos \xi + 2\sin \xi\bigl(f'(\xi)\cos \xi - f(\xi)\sin \xi\bigr)}{\cos^3 \xi} \\
&= \frac{f''(\xi)\cos^2 \xi - f(\xi)(\cos^2 \xi + 2\sin^2 \xi)}{\cos^3 \xi} = \frac{1}{\cos \xi}\bigl(f''(\xi) - f(\xi)(1 + 2\tan^2 \xi)\bigr).
\end{aligned}
$$

Đẳng thức cuối cùng cho ta điều phải chứng minh.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Oleksandr Rybak, Kiev, Ukraine.*

**Lời giải.** Ta chứng minh rằng với mọi $$n \ge 2$$, đáp số là $$6$$.

Trước hết ta chỉ ra rằng ít hơn $$6$$ chuyến đi là không đủ. Khi đó tổng số lượt học sinh tham gia tất cả các chuyến đi không vượt quá $$5n$$. Trong mỗi chuyến đi, một học sinh gặp $$n - 1$$ bạn khác, nên học sinh đó phải tham gia ít nhất $$3$$ chuyến để gặp đủ $$2n - 1$$ bạn cùng trường. Do đó tổng số lượt học sinh tham gia các chuyến đi không nhỏ hơn $$6n$$, mâu thuẫn.

Bây giờ ta xây dựng một cách tổ chức gồm $$6$$ chuyến đi.

- Nếu $$n$$ chẵn, ta chia $$2n$$ học sinh thành bốn nhóm bằng nhau $$A, B, C, D$$. Khi đó ta tổ chức $$6$$ chuyến đi gồm các nhóm $$(A, B)$$, $$(C, D)$$, $$(A, C)$$, $$(B, D)$$, $$(A, D)$$ và $$(B, C)$$.
- Nếu $$n$$ lẻ và chia hết cho $$3$$, ta chia toàn bộ học sinh thành sáu nhóm bằng nhau $$E, F, G, H, I, J$$. Khi đó thành phần các chuyến đi có thể là: $$(E, F, G)$$, $$(E, F, H)$$, $$(G, H, I)$$, $$(G, H, J)$$, $$(E, I, J)$$, $$(F, I, J)$$.
- Trong các trường hợp còn lại, viết $$n = 2x + 3y$$ với $$x$$ và $$y$$ là các số tự nhiên. Ta lập bốn nhóm $$A, B, C, D$$ mỗi nhóm $$x$$ học sinh, và sáu nhóm $$E, F, G, H, I, J$$ mỗi nhóm $$y$$ học sinh. Áp dụng hai trường hợp trước, ta tổ chức các chuyến đi: $$(A, B, E, F, G)$$, $$(C, D, E, F, H)$$, $$(A, C, G, H, I)$$, $$(B, D, G, H, J)$$, $$(A, D, E, I, J)$$, $$(B, C, F, I, J)$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Géza Kós, Đại học Eötvös, Budapest.*

**Lời giải.** Xét đa thức

$$
p(X) = \prod_{i=1}^n (X - x_i) = X^n - A X^{n-1} + \frac{A^2 - B}{2} X^{n-2} - \frac{A^3 - 3AB + 2C}{6} X^{n-3} + \cdots.
$$

Đạo hàm cấp $$(n - 3)$$ của $$p$$ có ba nghiệm thực không âm $$0 \le u \le v \le w$$. Do đó,

$$
\frac{6}{n!} p^{(n-3)}(X) = X^3 - \frac{3A}{n} X^2 + \frac{3(A^2 - B)}{n(n-1)} X - \frac{A^3 - 3AB + 2C}{n(n-1)(n-2)} = (X - u)(X - v)(X - w),
$$

suy ra

$$
u + v + w = \frac{3A}{n}, \qquad uv + vw + wu = \frac{3(A^2 - B)}{n(n-1)}, \qquad uvw = \frac{A^3 - 3AB + 2C}{n(n-1)(n-2)}.
$$

Từ đây ta thấy

$$
\begin{aligned}
&\frac{9}{n^2(n-1)^2(n-2)}\bigl((n+1)A^2 B + (n-2)B^2 - A^4 - (2n-2)AC\bigr) = \cdots \\
&\qquad = u^2 v^2 + v^2 w^2 + w^2 u^2 - uvw(u + v + w) \\
&\qquad = uv(u - w)(v - w) + vw(v - u)(w - u) + wu(w - v)(u - v) \\
&\qquad \ge 0 + uw(v - u)(w - v) + wu(w - v)(u - v) = 0.
\end{aligned}
$$
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Tomáš Bárta, Đại học Charles, Prague.*

**Lời giải.** Câu trả lời là **CÓ**. Ta chứng minh một khẳng định tổng quát hơn: giả sử $$\mathbb{N} = C \cup D$$ là một phân hoạch tùy ý của $$\mathbb{N}$$ thành hai tập rời nhau. Khi đó tồn tại một dãy $$(a_n)_{n=1}^{\infty}$$ các số phức sao cho $$\sum_{n=1}^{\infty} a_n^p$$ hội tụ với mọi $$p \in C$$ và phân kỳ với mọi $$p \in D$$.

Đặt $$C_k = C \cap [1, k]$$ và $$D_k = D \cap [1, k]$$.

**Bổ đề.** Với mọi số nguyên dương $$k$$, tồn tại số nguyên dương $$N_k$$ và một dãy $$X_k = (x_{k,1}, \ldots, x_{k,N_k})$$ các số phức có các tính chất sau:

(a) Với $$p \in D_k$$, ta có $$\left\lvert \sum_{j=1}^{N_k} x_{k,j}^p \right\rvert \ge 1$$.

(b) Với $$p \in C_k$$, ta có $$\sum_{j=1}^{N_k} x_{k,j}^p = 0$$; hơn nữa, $$\left\lvert \sum_{j=1}^{m} x_{k,j}^p \right\rvert \le \frac{1}{k}$$ với mọi $$1 \le m \le N_k$$.

*Chứng minh.* Trước hết ta tìm các số phức $$z_1, \ldots, z_k$$ sao cho

$$
\sum_{j=1}^k z_j^p = \begin{cases} 0, & p \in C_k, \\ 1, & p \in D_k. \end{cases} \tag{1}
$$

Như đã biết, hệ phương trình này tương đương với hệ $$\sigma_\nu(z_1, \ldots, z_k) = w_\nu$$ ($$\nu = 1, 2, \ldots, k$$), trong đó $$\sigma_\nu$$ là đa thức đối xứng cơ bản thứ $$\nu$$, và các hằng số $$w_\nu$$ được xác định duy nhất bởi các công thức Newton–Waring–Girard. Khi đó các số $$z_1, \ldots, z_k$$ là các nghiệm của đa thức $$z^k - w_1 z^{k-1} + \cdots + (-1)^k w_k$$ theo một thứ tự nào đó.

Bây giờ đặt

$$
M = \left\lceil \max_{1 \le m \le k,\, p \in C_k} \left\lvert \sum_{j=1}^m z_j^p \right\rvert \right\rceil
$$

và $$N_k = k \cdot (kM)^k$$. Ta định nghĩa các số $$x_{k,1}, \ldots, x_{k,N_k}$$ bằng cách lặp lại dãy $$\bigl(\frac{z_1}{kM}, \frac{z_2}{kM}, \ldots, \frac{z_k}{kM}\bigr)$$ đúng $$(kM)^k$$ lần, tức là $$x_{k,\ell} = \frac{z_j}{kM}$$ nếu $$\ell \equiv j \pmod{k}$$. Khi đó ta có

$$
\sum_{j=1}^{N_k} x_{k,j}^p = (kM)^k \sum_{j=1}^k \left(\frac{z_j}{kM}\right)^p = (kM)^{k-p} \sum_{j=1}^k z_j^p;
$$

từ (1), tính chất (a) và phần đầu của (b) suy ra ngay. Với phần thứ hai của (b), giả sử $$p \in C_k$$ và $$1 \le m \le N_k$$; viết $$m = kr + s$$ với các số nguyên $$r$$ và $$1 \le s \le k$$, ta được

$$
\left\lvert \sum_{j=1}^m x_{k,j}^p \right\rvert = \left\lvert \sum_{j=1}^{kr} + \sum_{j=kr+1}^{kr+s} \right\rvert = \left\lvert \sum_{j=1}^s \left(\frac{z_j}{kM}\right)^p \right\rvert \le \frac{M}{(kM)^p} \le \frac{1}{k}.
$$

Bổ đề được chứng minh.

Bây giờ đặt $$S_k = N_1 + \cdots + N_k$$ (và quy ước $$S_0 = 0$$). Định nghĩa dãy $$(a_n)$$ bằng cách nối tiếp các dãy $$X_1, X_2, \ldots$$:

$$
(a_1, a_2, \ldots) = (x_{1,1}, \ldots, x_{1,N_1}, x_{2,1}, \ldots, x_{2,N_2}, \ldots, x_{k,1}, \ldots, x_{k,N_k}, \ldots),
$$

tức là $$a_{S_k + j} = x_{k+1, j}$$ ($$1 \le j \le N_{k+1}$$).

Nếu $$p \in D$$ và $$k \ge p$$ thì

$$
\left\lvert \sum_{j=S_k+1}^{S_{k+1}} a_j^p \right\rvert = \left\lvert \sum_{j=1}^{N_{k+1}} x_{k+1,j}^p \right\rvert \ge 1;
$$

theo tiêu chuẩn hội tụ Cauchy, chuỗi $$\sum a_n^p$$ phân kỳ.

Nếu $$p \in C$$ và $$S_u < n \le S_{u+1}$$ với $$u \ge p$$ nào đó thì

$$
\left\lvert \sum_{j=S_p+1}^n a_j^p \right\rvert = \left\lvert \sum_{k=p+1}^{u-1} \sum_{j=1}^{N_k} x_{k,j}^p + \sum_{j=1}^{n-S_{u-1}} x_{u,j}^p \right\rvert = \left\lvert \sum_{j=1}^{n-S_{u-1}} x_{u,j}^p \right\rvert \le \frac{1}{u}.
$$

Suy ra $$\sum_{n=S_p+1}^{\infty} a_n^p = 0$$, và do đó chuỗi $$\sum_{n=1}^{\infty} a_n^p$$ hội tụ.
</details>

<p class="mp-credit">Nguồn: IMC 2013, Blagoevgrad, Bulgaria, Day 1, August 8, 2013 (lưu ý: tiêu đề PDF gốc in nhầm là IMC 2012, Day 1, July 28, 2012), imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
