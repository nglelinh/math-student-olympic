---
layout: page
title: "IMC 2016, ngày thi thứ nhất (27/7/2016)"
lang: vi
permalink: /de-thi/imc/imc-2016-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2016, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 27/7/2016 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$f : [a, b] \to \mathbb{R}$$ là hàm liên tục trên $$[a, b]$$ và khả vi trên $$(a, b)$$. Giả sử rằng $$f$$ có vô hạn không điểm, nhưng không tồn tại $$x \in (a, b)$$ sao cho $$f(x) = f'(x) = 0$$.

(a) Chứng minh rằng $$f(a)f(b) = 0$$.

(b) Hãy nêu một ví dụ về hàm số như vậy trên $$[0, 1]$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$k$$ và $$n$$ là các số nguyên dương. Một dãy $$(A_1, \ldots, A_k)$$ các ma trận thực cỡ $$n \times n$$ được gọi là *ưa thích* bởi Ivan Người Xưng Tội nếu $$A_i^2 \neq 0$$ với mọi $$1 \le i \le k$$, nhưng $$A_i A_j = 0$$ với mọi $$1 \le i, j \le k$$ sao cho $$i \neq j$$. Chứng minh rằng $$k \le n$$ trong mọi dãy ưa thích, và chỉ ra một ví dụ về dãy ưa thích với $$k = n$$ cho mỗi $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$n$$ là một số nguyên dương. Cho $$a_1, a_2, \ldots, a_n$$ và $$b_1, b_2, \ldots, b_n$$ là các số thực sao cho $$a_i + b_i > 0$$ với $$i = 1, 2, \ldots, n$$. Chứng minh rằng

$$
\sum_{i=1}^{n} \frac{a_i b_i - b_i^2}{a_i + b_i} \le \frac{\sum_{i=1}^{n} a_i \cdot \sum_{i=1}^{n} b_i - \left(\sum_{i=1}^{n} b_i\right)^2}{\sum_{i=1}^{n} (a_i + b_i)}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$n \ge k$$ là các số nguyên dương, và gọi $$\mathcal{F}$$ là một họ các tập hữu hạn thỏa mãn hai tính chất sau:

(i) $$\mathcal{F}$$ chứa ít nhất $$\binom{n}{k} + 1$$ tập phân biệt có đúng $$k$$ phần tử;

(ii) với mọi hai tập $$A, B \in \mathcal{F}$$, hợp của chúng $$A \cup B$$ cũng thuộc $$\mathcal{F}$$.

Chứng minh rằng $$\mathcal{F}$$ chứa ít nhất ba tập có ít nhất $$n$$ phần tử.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Ký hiệu $$S_n$$ là tập hợp các hoán vị của dãy $$(1, 2, \ldots, n)$$. Với mỗi hoán vị $$\pi = (\pi_1, \ldots, \pi_n) \in S_n$$, gọi $$\operatorname{inv}(\pi)$$ là số cặp $$1 \le i < j \le n$$ thỏa mãn $$\pi_i > \pi_j$$, tức là số nghịch thế của $$\pi$$. Ký hiệu $$f(n)$$ là số hoán vị $$\pi \in S_n$$ sao cho $$\operatorname{inv}(\pi)$$ chia hết cho $$n + 1$$.

Chứng minh rằng tồn tại vô hạn số nguyên tố $$p$$ sao cho $$f(p - 1) > \frac{(p - 1)!}{p}$$, và vô hạn số nguyên tố $$p$$ sao cho $$f(p - 1) < \frac{(p - 1)!}{p}$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Alexandr Bolbot, Đại học Tổng hợp Novosibirsk.*

**Lời giải.** (a) Chọn một dãy hội tụ $$z_n$$ gồm các không điểm phân biệt của $$f$$ và đặt $$c = \lim z_n \in [a, b]$$. Do $$f$$ liên tục, ta thu được $$f(c) = 0$$. Ta cần chứng minh $$c = a$$ hoặc $$c = b$$, từ đó suy ra $$f(a) = 0$$ hoặc $$f(b) = 0$$ và có điều phải chứng minh.

Nếu $$c$$ là điểm trong của $$[a, b]$$ thì ta đồng thời có $$f(c) = 0$$ và

$$
f'(c) = \lim \frac{f(z_n) - f(c)}{z_n - c} = \lim \frac{0 - 0}{z_n - c} = 0,
$$

mâu thuẫn với giả thiết. Vậy $$c = a$$ hoặc $$c = b$$.

(b) Xét hàm số

$$
f(x) = \begin{cases}
x \sin \dfrac{1}{x} & \text{nếu } 0 < x \le 1, \\
0 & \text{nếu } x = 0.
\end{cases}
$$

Hàm này có các không điểm tại $$\frac{1}{k\pi}$$ với $$k = 1, 2, \ldots$$, và cũng liên tục tại $$0$$.

Trên $$(0, 1)$$ ta có

$$
f'(x) = \sin \frac{1}{x} - \frac{1}{x} \cos \frac{1}{x}.
$$

Vì $$\sin \frac{1}{x}$$ và $$\cos \frac{1}{x}$$ không thể đồng thời bằng $$0$$ tại cùng một điểm, nên tại mọi điểm trong $$(0, 1)$$ ta có $$f(x) \neq 0$$ hoặc $$f'(x) \neq 0$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải 1.** Với mỗi $$i = 1, \ldots, k$$, vì $$A_i \cdot A_i \neq 0$$, tồn tại một cột $$v_i \in \mathbb{R}^n$$ của $$A_i$$ sao cho $$A_i v_i \neq 0$$. Ta sẽ chứng minh các vectơ $$v_1, \ldots, v_k$$ độc lập tuyến tính; điều này lập tức kéo theo $$k \le n$$.

Giả sử có một tổ hợp tuyến tính của $$v_1, \ldots, v_k$$ bằng $$0$$:

$$
c_1 v_1 + \cdots + c_k v_k = 0, \qquad c_1, \ldots, c_k \in \mathbb{R}.
$$

Với $$i \neq j$$ ta có $$A_i A_j = 0$$; đặc biệt, $$A_i v_j = 0$$. Do đó, với mỗi $$i = 1, \ldots, k$$, từ

$$
0 = A_i(c_1 v_1 + \cdots + c_k v_k) = \sum_{j=1}^{k} c_j (A_i v_j) = c_i (A_i v_i)
$$

ta suy ra $$c_i = 0$$. Vậy $$c_1 = \cdots = c_k = 0$$.

Trường hợp $$k = n$$ có thể đạt được: nếu $$A_i$$ có đúng một số $$1$$ trên đường chéo chính ở vị trí thứ $$i$$ và các phần tử còn lại đều bằng $$0$$, thì $$A_i^2 = A_i \neq 0$$ và $$A_i A_j = 0$$ với $$i \neq j$$.

*Nhận xét.* Lời giải trên có thể được diễn đạt lại bằng ma trận khối như sau. Xét

$$
\begin{pmatrix} A_1 & A_2 & \cdots & A_k \end{pmatrix}
\begin{pmatrix} A_1 \\ A_2 \\ \vdots \\ A_k \end{pmatrix}
=
\begin{pmatrix}
A_1^2 & 0 & \cdots & 0 \\
0 & A_2^2 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & A_k^2
\end{pmatrix}.
$$

Dễ thấy hạng của vế trái không vượt quá $$n$$, còn hạng của vế phải ít nhất bằng $$k$$.

**Lời giải 2.** Gọi $$U_i$$ và $$K_i$$ lần lượt là ảnh và hạt nhân của ma trận $$A_i$$ (xem như toán tử tuyến tính trên $$\mathbb{R}^n$$). Với mọi cặp chỉ số $$i, j$$, ta có $$U_j \subset K_i$$ khi và chỉ khi $$i \neq j$$.

Đặt $$X_0 = \mathbb{R}^n$$ và $$X_i = K_1 \cap K_2 \cap \cdots \cap K_i$$ với $$i = 1, \ldots, k$$, khi đó $$X_0 \supset X_1 \supset \cdots \supset X_k$$. Nhận xét rằng $$U_i \subset X_{i-1}$$ vì $$U_i \subset K_j$$ với mọi $$j < i$$, và $$U_i \not\subset X_i$$ vì $$U_i \not\subset K_i$$. Do đó $$X_i \neq X_{i-1}$$; $$X_i$$ là không gian con thực sự của $$X_{i-1}$$.

Từ

$$
n = \dim X_0 > \dim X_1 > \cdots > \dim X_k \ge 0
$$

ta suy ra $$k \le n$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Daniel Strzelecki, Đại học Nicolaus Copernicus tại Toruń, Ba Lan.*

**Lời giải.** Áp dụng đẳng thức

$$
\frac{XY - Y^2}{X + Y} = Y - \frac{2Y^2}{X + Y}
$$

với $$X = a_i$$, $$Y = b_i$$ cho các số hạng ở vế trái và $$X = \sum_{i=1}^{n} a_i$$, $$Y = \sum_{i=1}^{n} b_i$$ cho vế phải, ta được

$$
\mathrm{LHS} = \sum_{i=1}^{n} \frac{a_i b_i - b_i^2}{a_i + b_i} = \sum_{i=1}^{n} \left(b_i - \frac{2b_i^2}{a_i + b_i}\right) = \sum_{i=1}^{n} b_i - 2 \sum_{i=1}^{n} \frac{b_i^2}{a_i + b_i},
$$

$$
\mathrm{RHS} = \frac{\sum_{i=1}^{n} a_i \cdot \sum_{i=1}^{n} b_i - \left(\sum_{i=1}^{n} b_i\right)^2}{\sum_{i=1}^{n} a_i + \sum_{i=1}^{n} b_i} = \sum_{i=1}^{n} b_i - 2 \frac{\left(\sum_{i=1}^{n} b_i\right)^2}{\sum_{i=1}^{n} (a_i + b_i)}.
$$

Do đó, bất đẳng thức cần chứng minh tương đương với

$$
\sum_{i=1}^{n} \frac{b_i^2}{a_i + b_i} \ge \frac{\left(\sum_{i=1}^{n} b_i\right)^2}{\sum_{i=1}^{n} (a_i + b_i)},
$$

chính là dạng quen thuộc của bất đẳng thức Cauchy–Schwarz (bất đẳng thức Engel):

$$
\sum_{i=1}^{n} \frac{X_i^2}{Y_i} \ge \frac{(X_1 + \cdots + X_n)^2}{Y_1 + \cdots + Y_n} \qquad (Y_1, \ldots, Y_n > 0)
$$

với $$X_i = b_i$$ và $$Y_i = a_i + b_i$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải 1.** Nếu $$n = k$$ thì trong họ có ít nhất hai tập phân biệt có đúng $$n$$ phần tử và hợp của chúng, nên mệnh đề đúng. Từ đây giả sử $$n > k$$.

Cố định $$\binom{n}{k} + 1$$ tập có kích thước $$k$$ trong $$\mathcal{F}$$, gọi chúng là các *tập sinh*. Gọi $$V \in \mathcal{F}$$ là hợp của tất cả các tập sinh. Vì $$V$$ chứa ít nhất $$\binom{n}{k} + 1$$ tập con có kích thước $$k$$, ta có $$\lvert V \rvert > n$$.

Gọi một phần tử $$v \in V$$ là *thích hợp* nếu $$v$$ thuộc nhiều nhất $$\binom{n-1}{k-1}$$ tập sinh. Khi đó tồn tại ít nhất

$$
\binom{n}{k} + 1 - \binom{n-1}{k-1} = \binom{n-1}{k} + 1
$$

tập sinh không chứa $$v$$. Hợp của chúng chứa ít nhất $$n$$ phần tử và không chứa $$v$$.

Bây giờ ta khẳng định rằng trong $$n$$ phần tử bất kỳ $$x_1, \ldots, x_n$$ của $$V$$, luôn tồn tại một phần tử thích hợp. Xét tất cả các cặp $$(G, x_i)$$ sao cho $$G$$ là một tập sinh và $$x_i \in G$$. Mỗi tập sinh có đúng $$k$$ phần tử, nên số cặp như vậy là $$\left(\binom{n}{k} + 1\right) \cdot k$$. Nếu một phần tử $$x_i$$ nào đó không thích hợp thì $$x_i$$ thuộc ít nhất $$\binom{n-1}{k-1} + 1$$ tập sinh; nếu không có phần tử nào trong $$x_1, \ldots, x_n$$ thích hợp thì ta có ít nhất $$n \cdot \left(\binom{n-1}{k-1} + 1\right)$$ cặp. Tuy nhiên

$$
n \cdot \left(\binom{n-1}{k-1} + 1\right) = k \binom{n}{k} + n > \left(\binom{n}{k} + 1\right) \cdot k
$$

(do $$n > k$$), nên điều này không thể xảy ra; ít nhất một trong các phần tử $$x_1, \ldots, x_n$$ phải thích hợp.

Vì $$\lvert V \rvert > n$$, tập $$V$$ chứa một phần tử thích hợp $$v_1$$. Gọi $$U_1 \in \mathcal{F}$$ là hợp của tất cả các tập sinh không chứa $$v_1$$. Khi đó $$\lvert U_1 \rvert \ge n$$ và $$v_1 \notin U_1$$. Bây giờ chọn một phần tử thích hợp $$v_2$$ từ $$U_1$$ và gọi $$U_2 \in \mathcal{F}$$ là hợp của tất cả các tập sinh không chứa $$v_2$$. Khi đó $$\lvert U_2 \rvert \ge n$$, vậy ta có ba tập $$V, U_1, U_2 \in \mathcal{F}$$ có ít nhất $$n$$ phần tử: $$V \neq U_1$$ vì $$v_1 \in V$$ còn $$v_1 \notin U_1$$, và $$U_2$$ khác cả $$V$$ lẫn $$U_1$$ vì $$v_2 \in V, U_1$$ còn $$v_2 \notin U_2$$.

**Lời giải 2.** Ta tiến hành quy nạp theo $$k$$, giả sử mệnh đề đã đúng với các giá trị nhỏ hơn của $$k$$. Phản chứng, giả sử $$\mathcal{F}$$ có ít hơn $$3$$ tập có ít nhất $$n$$ phần tử (tức là $$0, 1$$ hoặc $$2$$ tập). Không mất tính tổng quát, giả sử $$\mathcal{F}$$ gồm đúng $$N := \binom{n}{k} + 1$$ tập phân biệt có kích thước $$k$$ và tất cả các hợp có thể của chúng. Ký hiệu các tập có kích thước $$k$$ là $$S_1, S_2, \ldots$$.

Xét một tập chỉ số tối đại $$I \subset \{1, \ldots, N\}$$ sao cho $$A := \bigcup_{i \in I} S_i$$ có kích thước nhỏ hơn $$n$$, $$\lvert A \rvert < n$$. Điều này có nghĩa là khi thêm bất kỳ $$S_j$$ nào với $$j \notin I$$ thì $$\lvert S_j \cup A \rvert \ge n$$. Trước hết, chứng minh rằng tồn tại ít nhất một chỉ số $$j \notin I$$. Nếu không, mọi tập $$S_i$$ đều nằm trong $$A$$. Nhưng chỉ có $$\binom{\lvert A \rvert}{k} \le \binom{n-1}{k} < N$$ tập con $$k$$ phần tử phân biệt của $$A$$, mâu thuẫn. Vậy tồn tại ít nhất một $$j$$ sao cho $$\lvert S_j \cup A \rvert \ge n$$.

Xét tất cả các tập có thể nhận được dưới dạng $$S_j \cup A$$ với $$j \notin I$$. Kích thước của chúng ít nhất là $$n$$, nên số lượng của chúng chỉ có thể là $$1$$ hoặc $$2$$. Nếu có hai tập như vậy, giả sử $$B$$ và $$C$$, thì $$B \subset C$$ hoặc $$C \subset B$$, vì nếu không thì $$B \cup C$$ sẽ khác cả $$B$$ lẫn $$C$$, tạo thành ba tập $$B, C$$ và $$B \cup C$$ có kích thước ít nhất $$n$$. Do đó, trong mọi trường hợp đều phải tồn tại một phần tử $$x \notin A$$ sao cho $$x \in S_j$$ với mọi $$j \notin I$$.

Xét các tập $$S_j' = S_j \setminus \{x\}$$ với $$j \notin I$$. Kích thước của chúng bằng $$k - 1$$. Số lượng của chúng ít nhất là

$$
N - \binom{n-1}{k} = \binom{n-1}{k-1} + 1.
$$

Theo giả thiết quy nạp, ta có thể tạo ra $$3$$ tập có kích thước ít nhất $$n - 1$$ bằng cách lấy hợp của các tập $$S_j'$$ với $$j \notin I$$. Thêm lại phần tử $$x$$, các hợp tương ứng của các tập $$S_j$$ sẽ có kích thước ít nhất $$n$$, hoàn tất bước quy nạp.

Lập luận trên cho phép giảm $$k$$ cho đến $$k = 0$$. Khi $$k = 0$$, giả thiết nói rằng có ít nhất $$\binom{n}{0} + 1 = 2$$ tập có kích thước $$0$$, điều này không thể xảy ra vì chỉ có duy nhất một tập rỗng. Do đó mệnh đề đúng tầm thường với $$k = 0$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải.** Ta sử dụng công thức quen thuộc

$$
\sum_{\pi \in S_n} x^{\operatorname{inv}(\pi)} = 1 \cdot (1 + x) \cdot (1 + x + x^2) \cdots (1 + x + \cdots + x^{n-1}).
$$

(Công thức này có thể chứng minh bằng quy nạp theo $$n$$. Các trường hợp $$n = 1, 2$$ là hiển nhiên. Từ mỗi hoán vị của $$(1, 2, \ldots, n - 1)$$, ta tạo được hoán vị của $$(1, 2, \ldots, n)$$ bằng cách chèn phần tử $$n$$ vào một trong $$n$$ vị trí trước, giữa hoặc sau các số $$1, 2, \ldots, n - 1$$; số nghịch thế tăng thêm tương ứng là $$n - 1, n - 2, \ldots, 1$$ hoặc $$0$$.)

Đặt

$$
G_n(x) = \sum_{\pi \in S_n} x^{\operatorname{inv}(\pi)}
$$

và đặt $$\varepsilon = e^{\frac{2\pi i}{n+1}}$$. Tổng các hệ số của các lũy thừa chia hết cho $$n + 1$$ được biểu diễn dưới dạng tổng lượng giác là

$$
f(n) = \frac{1}{n + 1} \sum_{k=0}^{n} G_n(\varepsilon^k) = \frac{n!}{n + 1} + \frac{1}{n + 1} \sum_{k=1}^{n} G_n(\varepsilon^k).
$$

Do đó, ta quan tâm đến dấu của

$$
f(n) - \frac{n!}{n + 1} = \frac{1}{n + 1} \sum_{k=1}^{n} G_n(\varepsilon^k)
$$

với $$n = p - 1$$, trong đó $$p$$ là một số nguyên tố lẻ đủ lớn.

Với mỗi $$1 \le k \le p - 1$$ cố định, ta có

$$
G_{p-1}(\varepsilon^k) = \prod_{j=1}^{p-1} \left(1 + \varepsilon^k + \varepsilon^{2k} + \cdots + \varepsilon^{(j-1)k}\right) = \prod_{j=1}^{p-1} \frac{1 - \varepsilon^{jk}}{1 - \varepsilon^k} = \frac{(1 - \varepsilon^k)(1 - \varepsilon^{2k}) \cdots (1 - \varepsilon^{(p-1)k})}{(1 - \varepsilon^k)^{p-1}}.
$$

Nhận thấy rằng các thừa số ở tử số chính là $$(1 - \varepsilon), (1 - \varepsilon^2), \ldots, (1 - \varepsilon^{p-1})$$, chỉ khác nhau về thứ tự. Vì vậy, theo đẳng thức $$(z - \varepsilon)(z - \varepsilon^2) \cdots (z - \varepsilon^{p-1}) = 1 + z + \cdots + z^{p-1}$$, ta có

$$
G_{p-1}(\varepsilon^k) = \frac{p}{(1 - \varepsilon^k)^{p-1}} = \frac{p}{\left(1 - e^{\frac{2k\pi i}{p}}\right)^{p-1}}.
$$

Do đó, $$f(p - 1) - \frac{(p - 1)!}{p}$$ có cùng dấu với

$$
\begin{aligned}
\sum_{k=1}^{p-1} \left(1 - e^{\frac{2k\pi i}{p}}\right)^{1-p}
&= \sum_{k=1}^{p-1} e^{\frac{k(1-p)\pi i}{p}} \left(-2i \sin \frac{\pi k}{p}\right)^{1-p} \\
&= 2 \cdot 2^{1-p} (-1)^{\frac{p-1}{2}} \sum_{k=1}^{\frac{p-1}{2}} \cos \frac{\pi k(p - 1)}{p} \left(\sin \frac{\pi k}{p}\right)^{1-p}.
\end{aligned}
$$

Với số nguyên tố $$p$$ đủ lớn, số hạng ứng với $$k = 1$$ tăng nhanh theo hàm mũ so với tất cả các số hạng còn lại, nên nó quyết định dấu của cả tổng. Nhận xét rằng $$\cos \frac{\pi(p - 1)}{p}$$ hội tụ về $$-1$$. Vì vậy, tổng là dương nếu $$\frac{p - 1}{2}$$ lẻ và âm nếu $$\frac{p - 1}{2}$$ chẵn. Do đó, với các số nguyên tố $$p$$ đủ lớn, $$f(p - 1) - \frac{(p - 1)!}{p}$$ dương nếu $$p \equiv 3 \pmod 4$$ và âm nếu $$p \equiv 1 \pmod 4$$.
</details>

<p class="mp-credit">Nguồn: IMC 2016, Blagoevgrad, Bulgaria, Day 1, July 27, 2016, đề bài và lời giải chính thức, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
