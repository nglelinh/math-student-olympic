---
layout: page
title: "IMC 2012, ngày thi thứ hai (29/7/2012)"
lang: vi
permalink: /de-thi/imc/imc-2012-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2012, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 29/7/2012 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Xét đa thức

$$
f(x) = x^{2012} + a_{2011} x^{2011} + \cdots + a_1 x + a_0.
$$

Albert Einstein và Homer Simpson chơi trò chơi sau: lần lượt từng người chọn một hệ số trong các hệ số $$a_0, \ldots, a_{2011}$$ chưa được gán và gán cho nó một giá trị thực. Albert đi trước. Khi một hệ số đã được gán giá trị thì không được thay đổi nữa. Trò chơi kết thúc khi tất cả các hệ số đều đã được gán.

Mục tiêu của Homer là làm cho $$f(x)$$ chia hết cho một đa thức cố định $$m(x)$$, còn mục tiêu của Albert là ngăn điều này.

(a) Ai có chiến lược thắng nếu $$m(x) = x - 2012$$?

(b) Ai có chiến lược thắng nếu $$m(x) = x^2 + 1$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Định nghĩa dãy số $$a_0, a_1, \ldots$$ bằng quy nạp: $$a_0 = 1$$, $$a_1 = \frac{1}{2}$$ và

$$
a_{n+1} = \frac{n a_n^2}{1 + (n + 1)a_n} \qquad \text{với } n \ge 1.
$$

Chứng minh rằng chuỗi $$\sum_{k=0}^{\infty} \frac{a_{k+1}}{a_k}$$ hội tụ và tính tổng của nó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Tập hợp các số nguyên dương $$n$$ sao cho $$n! + 1$$ chia hết $$(2012n)!$$ là hữu hạn hay vô hạn?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho số nguyên $$n \ge 2$$. Tìm tất cả các số thực $$a$$ sao cho tồn tại các số thực $$x_1, \ldots, x_n$$ thỏa mãn

$$
x_1(1 - x_2) = x_2(1 - x_3) = \cdots = x_{n-1}(1 - x_n) = x_n(1 - x_1) = a. \tag{1}
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho số thực $$c \ge 1$$. Cho $$G$$ là một nhóm giao hoán và $$A \subset G$$ là một tập hữu hạn thỏa mãn $$\lvert A + A \rvert \le c\lvert A \rvert$$, trong đó $$X + Y := \{x + y \mid x \in X, y \in Y\}$$ và $$\lvert Z \rvert$$ ký hiệu lực lượng của $$Z$$. Chứng minh rằng

$$
\lvert \underbrace{A + A + \cdots + A}_{k \text{ lần}} \rvert \le c^k \lvert A \rvert
$$

với mọi số nguyên dương $$k$$. *(Bất đẳng thức Plünnecke)*
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Fedor Duzhin, Đại học Công nghệ Nanyang.*

**Lời giải.** Ta chỉ ra rằng Homer có chiến lược thắng trong cả hai phần (a) và (b).

(a) Chú ý rằng nước đi cuối cùng thuộc về Homer, và chỉ nước đi cuối cùng mới quan trọng. Homer thắng khi và chỉ khi $$f(2012) = 0$$, tức là

$$
2012^{2012} + a_{2011} \cdot 2012^{2011} + \cdots + a_k \cdot 2012^k + \cdots + a_1 \cdot 2012 + a_0 = 0. \tag{1}
$$

Giả sử tất cả các hệ số trừ $$a_k$$ đã được gán giá trị. Khi đó (1) là một phương trình bậc nhất theo $$a_k$$, rõ ràng có nghiệm thực duy nhất, nên Homer chọn giá trị đó và thắng.

(b) Xét các đa thức

$$
g(y) = a_0 + a_2 y + a_4 y^2 + \cdots + a_{2010} y^{1005} + y^{1006} \quad \text{và} \quad h(y) = a_1 + a_3 y + a_5 y^2 + \cdots + a_{2011} y^{1005},
$$

khi đó $$f(x) = g(x^2) + h(x^2) \cdot x$$. Homer thắng nếu làm cho cả $$g(y)$$ và $$h(y)$$ đều chia hết cho $$y + 1$$, tức là $$g(-1) = h(-1) = 0$$.

Chú ý rằng ban đầu cả $$g(y)$$ và $$h(y)$$ đều có số chẵn hệ số chưa được gán. Một chiến lược cho Homer là bắt chước Albert: mỗi khi Albert gán giá trị cho một hệ số trong $$g$$ (hoặc $$h$$), ở nước đi tiếp theo Homer chọn và gán giá trị cho một hệ số trong cùng đa thức đó. Bằng cách này Homer là người gán hệ số cuối cùng của $$g$$ và cũng là người gán hệ số cuối cùng của $$h$$. Tương tự phần (a), Homer chọn hai giá trị cuối cùng này sao cho $$g(-1) = 0$$ và $$h(-1) = 0$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Christophe Debry, KU Leuven, Bỉ.*

**Lời giải.** Nhận xét rằng

$$
k a_k = \frac{(1 + (k + 1)a_k) a_{k+1}}{a_k} = \frac{a_{k+1}}{a_k} + (k + 1)a_{k+1} \qquad \text{với mọi } k \ge 1,
$$

suy ra

$$
\sum_{k=0}^n \frac{a_{k+1}}{a_k} = \frac{a_1}{a_0} + \sum_{k=1}^n \bigl(k a_k - (k + 1)a_{k+1}\bigr) = \frac{1}{2} + 1 \cdot a_1 - (n + 1)a_{n+1} = 1 - (n + 1)a_{n+1} \tag{1}
$$

với mọi $$n \ge 0$$.

Từ (1) ta có $$\sum_{k=0}^n \frac{a_{k+1}}{a_k} < 1$$. Vì mọi số hạng đều dương, chuỗi $$\sum_{k=0}^{\infty} \frac{a_{k+1}}{a_k}$$ hội tụ. Do đó dãy số hạng $$\frac{a_{k+1}}{a_k}$$ phải tiến về $$0$$. Đặc biệt, tồn tại chỉ số $$n_0$$ sao cho $$\frac{a_{k+1}}{a_k} < \frac{1}{2}$$ với mọi $$k \ge n_0$$. Bằng quy nạp, $$a_n < \frac{C}{2^n}$$ với một hằng số dương $$C$$. Từ $$n a_n < \frac{Cn}{2^n} \to 0$$ suy ra $$n a_n \to 0$$, và do đó

$$
\sum_{k=0}^{\infty} \frac{a_{k+1}}{a_k} = \lim_{n \to \infty} \sum_{k=0}^n \frac{a_{k+1}}{a_k} = \lim_{n \to \infty} \bigl(1 - (n + 1)a_{n+1}\bigr) = 1.
$$

**Nhận xét.** Bất đẳng thức $$a_n \le \frac{1}{2^n}$$ cũng có thể được chứng minh trực tiếp bằng quy nạp.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải 1.** Xét một số nguyên dương $$n$$ sao cho $$n! + 1 \mid (2012n)!$$. Đã biết với các số nguyên không âm tùy ý $$a_1, \ldots, a_k$$, số $$(a_1 + \cdots + a_k)!$$ chia hết cho $$a_1! \cdots a_k!$$ (vì số dãy gồm $$a_1$$ chữ số $$1$$, ..., $$a_k$$ chữ số $$k$$ là $$\frac{(a_1 + \cdots + a_k)!}{a_1! \cdots a_k!}$$). Đặc biệt, $$(n!)^{2012}$$ chia hết $$(2012n)!$$.

Vì $$n! + 1$$ nguyên tố cùng nhau với $$(n!)^{2012}$$, tích $$(n! + 1)(n!)^{2012}$$ cũng chia hết $$(2012n)!$$, do đó

$$
(n! + 1) \cdot (n!)^{2012} \le (2012n)!.
$$

Từ các bất đẳng thức quen thuộc $$\bigl(\frac{n+1}{e}\bigr)^n < n! \le n^n$$, ta được

$$
\left(\frac{n}{e}\right)^{2013n} < (n!)^{2013} < (n! + 1) \cdot (n!)^{2012} \le (2012n)! < (2012n)^{2012n},
$$

suy ra

$$
n < 2012^{2012} e^{2013}.
$$

Do đó chỉ có hữu hạn số nguyên dương $$n$$ như vậy.

**Nhận xét.** Thay vì dùng ước lượng $$\bigl(\frac{n+1}{e}\bigr)^n < n!$$, ta có thể dùng định lý đa thức:

$$
(x_1 + \cdots + x_\ell)^N = \sum_{k_1 + \cdots + k_\ell = N} \frac{N!}{k_1! \cdots k_\ell!} x_1^{k_1} \cdots x_\ell^{k_\ell}.
$$

Áp dụng cho $$N = 2012n$$, $$\ell = 2012$$ và $$x_1 = \cdots = x_\ell = 1$$, ta được

$$
\frac{(2012n)!}{(n!)^{2012}} < (\underbrace{1 + 1 + \cdots + 1}_{2012})^{2012n} = 2012^{2012n},
$$

nên $$n! < n! + 1 \le \frac{(2012n)!}{(n!)^{2012}} < 2012^{2012n}$$. Vế phải là cấp số nhân tăng chậm hơn giai thừa ở vế trái, nên chỉ đúng với hữu hạn $$n$$.

**Lời giải 2.** Giả sử $$n > 2012$$ là số nguyên thỏa mãn $$n! + 1 \mid (2012n)!$$. Chú ý rằng mọi ước nguyên tố của $$n! + 1$$ đều lớn hơn $$n$$, còn mọi ước nguyên tố của $$(2012n)!$$ đều nhỏ hơn $$2012n$$.

Xét số nguyên tố $$p$$ với $$n < p < 2012n$$. Trong các số $$1, 2, \ldots, 2012n$$ có $$\left\lfloor \frac{2012n}{p} \right\rfloor < 2012$$ số chia hết cho $$p$$; vì $$p^2 > n^2 > 2012n$$ nên không có số nào chia hết cho $$p^2$$. Do đó số mũ của $$p$$ trong phân tích thừa số nguyên tố của $$(2012n)!$$ nhiều nhất là $$2011$$. Vậy

$$
n! + 1 = \gcd\bigl(n! + 1, (2012n)!\bigr) < \prod_{n < p < 2012n} p^{2011}.
$$

Áp dụng bất đẳng thức $$\prod_{p \le X} p < 4^X$$,

$$
n! < \prod_{n < p < 2012n} p^{2011} < \left(\prod_{p < 2012n} p\right)^{2011} < \bigl(4^{2012n}\bigr)^{2011} = \bigl(4^{2012 \cdot 2011}\bigr)^n. \tag{2}
$$

Một lần nữa, vế trái là giai thừa còn vế phải là cấp số nhân, nên chỉ có hữu hạn $$n$$ thỏa mãn.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Walther Janous và Gerhard Kirchner, Innsbruck.*

**Lời giải.** Trong toàn bộ lời giải, ta quy ước $$x_{n+1} = x_1$$. Ta chứng minh tập hợp các giá trị $$a$$ có thể là

$$
\left(-\infty, \frac{1}{4}\right] \cup \left\{ \frac{1}{4\cos^2 \frac{k\pi}{n}} : k \in \mathbb{N},\, 1 \le k < \frac{n}{2} \right\}.
$$

Với $$a \le \frac{1}{4}$$, ta có thể chọn $$x_1 \in \mathbb{R}$$ sao cho $$x_1(1 - x_1) = a$$ rồi đặt $$x_1 = x_2 = \cdots = x_n$$. Do đó ta giả sử $$a > \frac{1}{4}$$.

Hệ (1) cho công thức truy hồi

$$
x_{i+1} = \phi(x_i) = 1 - \frac{a}{x_i} = \frac{x_i - a}{x_i}, \qquad i = 1, \ldots, n.
$$

Phép biến đổi phân tuyến tính $$\phi$$ có thể hiểu như một phép biến đổi xạ ảnh trên đường thẳng xạ ảnh thực $$\mathbb{R} \cup \{\infty\}$$; ánh xạ $$\phi$$ thuộc nhóm $$\mathrm{PGL}_2(\mathbb{R})$$ và được biểu diễn bởi ma trận $$M = \begin{pmatrix} 1 & -a \\ 1 & 0 \end{pmatrix}$$ (chú ý $$\det M = a \ne 0$$). Khi đó $$\phi^n$$ được biểu diễn bởi $$M^n$$. Một điểm $$[u, v]$$ (trong tọa độ thuần nhất) là điểm bất động của $$\phi^n$$ khi và chỉ khi $$(u, v)^T$$ là vectơ riêng của $$M^n$$. Vì $$M^n$$ và $$u, v$$ đều thực nên giá trị riêng tương ứng cũng thực.

Đa thức đặc trưng của $$M$$ là $$x^2 - x + a$$, vô nghiệm thực khi $$a > \frac{1}{4}$$. Vậy $$M$$ có hai giá trị riêng phức liên hợp $$\lambda_{1,2} = \frac{1}{2}\bigl(1 \pm \sqrt{4a - 1}\,i\bigr)$$. Giá trị riêng của $$M^n$$ là $$\lambda_{1,2}^n$$; chúng thực khi và chỉ khi $$\arg \lambda_{1,2} = \pm \frac{k\pi}{n}$$ với số nguyên $$k$$ nào đó, điều này tương đương với

$$
\pm \sqrt{4a - 1} = \tan \frac{k\pi}{n},
$$

$$
a = \frac{1}{4}\left(1 + \tan^2 \frac{k\pi}{n}\right) = \frac{1}{4\cos^2 \frac{k\pi}{n}}.
$$

Ngược lại, nếu $$\arg \lambda_1 = \frac{k\pi}{n}$$ thì $$\lambda_1^n = \lambda_2^n$$, nên các giá trị riêng của $$M^n$$ bằng nhau. Vì hai giá trị riêng của $$M$$ phân biệt nên $$M$$ (và do đó $$M^n$$) có hai vectơ riêng độc lập tuyến tính; suy ra $$M^n$$ là bội của ma trận đơn vị. Điều này nghĩa là $$\phi^n$$ là phép đồng nhất: xuất phát từ bất kỳ $$x_1 \in \mathbb{R} \cup \{\infty\}$$, chu trình $$x_1, x_2, \ldots, x_n$$ đều khép kín với $$x_{n+1} = x_1$$. Chỉ có hữu hạn chu trình chứa điểm $$\infty$$; mọi chu trình còn lại đều cho nghiệm thực của (1).

**Nhận xét.** Nếu viết $$x_j = P + Q\tan t_j$$ với $$P, Q, t_1, \ldots, t_n \in \mathbb{R}$$, hệ thức truy hồi trở thành

$$
(1 - P)Q\tan t_j - PQ\tan t_{j+1} = a + P(P - 1) + Q^2 \tan t_j \tan t_{j+1} \qquad (j = 1, \ldots, n).
$$

Nhờ đồng nhất thức $$\tan(\alpha - \beta) = \frac{\tan \alpha - \tan \beta}{1 + \tan \alpha \tan \beta}$$, ta chọn $$P = \frac{1}{2}$$ và $$Q = \sqrt{a - \frac{1}{4}}$$. Khi đó hệ thức dẫn đến

$$
t_j - t_{j+1} \equiv \arctan \sqrt{4a - 1} \pmod{\pi}.
$$
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Przemysław Mazur, Đại học Jagiellonian.*

**Lời giải.** Gọi $$B$$ là một tập con khác rỗng của $$A$$ sao cho tỷ số $$c_1 = \frac{\lvert A + B \rvert}{\lvert B \rvert}$$ đạt giá trị nhỏ nhất. Chú ý $$c_1 \le c$$ vì $$A$$ là một lựa chọn hợp lệ cho $$B$$.

**Bổ đề 1.** Với mọi tập hữu hạn $$D \subset G$$ ta có $$\lvert A + B + D \rvert \le c_1 \lvert B + D \rvert$$.

*Chứng minh.* Quy nạp theo lực lượng của $$D$$. Với $$\lvert D \rvert = 1$$, bổ đề đúng theo định nghĩa của $$c_1$$. Giả sử bổ đề đúng với $$D$$ và lấy $$x \notin D$$. Đặt $$B_1 = \{y \in B \mid x + y \in B + D\}$$. Khi đó $$B + (D \cup \{x\})$$ phân hoạch thành hợp của hai tập rời nhau:

$$
B + (D \cup \{x\}) = (B + D) \sqcup \bigl((B \setminus B_1) + \{x\}\bigr),
$$

do đó $$\lvert B + (D \cup \{x\}) \rvert = \lvert B + D \rvert + \lvert B \rvert - \lvert B_1 \rvert$$. Bây giờ xét $$A + B + (D \cup \{x\}) = (A + B + D) \cup (A + B + \{x\})$$. Với mọi $$y \in B_1$$, ta có $$A + \{y\} + \{x\} \subset (A + B + D) \cap (A + B + \{x\})$$, nên mọi phần tử của $$A + B_1 + \{x\}$$ đều được đếm hai lần. Vậy

$$
\begin{aligned}
\lvert A + B + (D \cup \{x\}) \rvert &\le \lvert A + B + D \rvert + \lvert A + B + \{x\} \rvert - \lvert A + B_1 + \{x\} \rvert \\
&= \lvert A + B + D \rvert + \lvert A + B \rvert - \lvert A + B_1 \rvert \\
&\le c_1\bigl(\lvert B + D \rvert + \lvert B \rvert - \lvert B_1 \rvert\bigr) = c_1 \lvert B + (D \cup \{x\}) \rvert,
\end{aligned}
$$

trong đó bất đẳng thức cuối suy ra từ giả thiết quy nạp và nhận xét $$\frac{\lvert A + B \rvert}{\lvert B \rvert} = c_1 \le \frac{\lvert A + B_1 \rvert}{\lvert B_1 \rvert}$$ (hoặc $$B_1 = \varnothing$$).

**Bổ đề 2.** Với mọi $$k \ge 1$$ ta có $$\lvert \underbrace{A + \cdots + A}_{k \text{ lần}} + B \rvert \le c_1^k \lvert B \rvert$$.

*Chứng minh.* Quy nạp theo $$k$$. Với $$k = 1$$, khẳng định đúng theo định nghĩa của $$c_1$$. Với $$k$$ lớn hơn, chọn $$D = \underbrace{A + \cdots + A}_{k-1 \text{ lần}}$$ trong Bổ đề 1:

$$
\lvert \underbrace{A + \cdots + A}_{k \text{ lần}} + B \rvert \le c_1 \lvert \underbrace{A + \cdots + A}_{k-1 \text{ lần}} + B \rvert \le c_1^k \lvert B \rvert.
$$

Cuối cùng,

$$
\lvert \underbrace{A + \cdots + A}_{k \text{ lần}} \rvert \le \lvert \underbrace{A + \cdots + A}_{k \text{ lần}} + B \rvert \le c_1^k \lvert B \rvert \le c^k \lvert A \rvert.
$$

**Nhận xét.** Chứng minh trên là của Giorgios Petridis.
</details>

<p class="mp-credit">Nguồn: IMC 2012, Blagoevgrad, Bulgaria, Day 2, July 29, 2012, imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
