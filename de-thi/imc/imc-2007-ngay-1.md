---
layout: page
title: "IMC 2007, ngày thi thứ nhất (5/8/2007)"
lang: vi
permalink: /de-thi/imc/imc-2007-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2007, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 5/8/2007, Blagoevgrad, Bulgaria &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$f$$ là một đa thức bậc $$2$$ với hệ số nguyên. Giả sử $$f(k)$$ chia hết cho $$5$$ với mọi số nguyên $$k$$. Chứng minh rằng tất cả các hệ số của $$f$$ đều chia hết cho $$5$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$n \geqslant 2$$ là một số nguyên. Hỏi hạng nhỏ nhất và hạng lớn nhất có thể của một ma trận cỡ $$n \times n$$ có $$n^2$$ phần tử đúng là các số $$1, 2, \ldots, n^2$$ là bao nhiêu?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Ta gọi một đa thức $$P(x_1, \ldots, x_k)$$ là *tốt* (good) nếu tồn tại các ma trận thực cỡ $$2 \times 2$$ là $$A_1, \ldots, A_k$$ sao cho

$$
P(x_1, \ldots, x_k) = \det\left(\sum_{i=1}^k x_i A_i\right).
$$

Tìm tất cả các giá trị của $$k$$ sao cho mọi đa thức thuần nhất bậc $$2$$ của $$k$$ biến đều tốt.

*(Một đa thức là thuần nhất nếu mọi hạng tử của nó đều có cùng tổng bậc.)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$G$$ là một nhóm hữu hạn. Với các tập tùy ý $$U, V, W \subset G$$, ký hiệu $$N_{UVW}$$ là số bộ ba $$(x, y, z) \in U \times V \times W$$ sao cho $$xyz$$ là phần tử đơn vị.

Giả sử $$G$$ được phân hoạch thành ba tập $$A, B$$ và $$C$$ (tức là $$A, B, C$$ đôi một rời nhau và $$G = A \cup B \cup C$$). Chứng minh rằng $$N_{ABC} = N_{CBA}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$n$$ là một số nguyên dương và $$a_1, \ldots, a_n$$ là các số nguyên tùy ý. Giả sử hàm $$f : \mathbb{Z} \to \mathbb{R}$$ thỏa mãn $$\sum_{i=1}^n f(k + a_i \ell) = 0$$ với mọi số nguyên $$k$$ và $$\ell$$ thỏa mãn $$\ell \neq 0$$. Chứng minh rằng $$f = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Một đa thức $$P(z)$$ có hệ số nguyên và thỏa mãn $$\lvert P(z) \rvert \leqslant 2$$ với mọi số phức $$z$$ có môđun bằng $$1$$ có thể có bao nhiêu hệ số khác không?
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải 1.** Đặt $$f(x) = ax^2 + bx + c$$. Thay $$x = 0$$, $$x = 1$$ và $$x = -1$$, ta thu được $$5 \mid f(0) = c$$, $$5 \mid f(1) = a + b + c$$ và $$5 \mid f(-1) = a - b + c$$. Do đó $$5 \mid f(1) + f(-1) - 2f(0) = 2a$$ và $$5 \mid f(1) - f(-1) = 2b$$. Vì $$\gcd(2, 5) = 1$$, suy ra $$5$$ chia hết $$a, b$$ và $$c$$.

**Lời giải 2.** Xét $$f(x)$$ như một đa thức trên trường $$5$$ phần tử $$\mathbb{F}_5$$ (theo môđun $$5$$). Đa thức này có $$5$$ nghiệm trong khi bậc của nó nhiều nhất bằng $$2$$. Do đó $$f \equiv 0 \pmod{5}$$ và mọi hệ số của nó đều chia hết cho $$5$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Hạng nhỏ nhất là $$2$$ và hạng lớn nhất là $$n$$. Ta cần chứng minh hạng có thể bằng $$2$$ và $$n$$, nhưng không thể bằng $$1$$.

(i) *Hạng ít nhất là $$2$$.* Xét ma trận tùy ý $$A = [a_{ij}]$$ chứa các số $$1, 2, \ldots, n^2$$. Vì việc hoán vị hàng hoặc cột không làm đổi hạng, ta có thể giả sử $$1 = a_{11} < a_{21} < \cdots < a_{n1}$$ và $$a_{11} < a_{12} < \cdots < a_{1n}$$. Do đó $$a_{n1} \geqslant n$$ và $$a_{1n} \geqslant n$$, trong đó ít nhất một bất đẳng thức xảy ra ngặt. Khi đó

$$
\det \begin{bmatrix} a_{11} & a_{1n} \\ a_{n1} & a_{nn} \end{bmatrix} = 1 \cdot a_{nn} - a_{1n} a_{n1} < 1 \cdot n^2 - n \cdot n = 0,
$$

nên $$\operatorname{rk}(A) \geqslant \operatorname{rk} \begin{bmatrix} a_{11} & a_{1n} \\ a_{n1} & a_{nn} \end{bmatrix} = 2$$.

(ii) *Hạng có thể bằng $$2$$.* Xét ma trận

$$
T = \begin{bmatrix}
1 & 2 & \ldots & n \\
n + 1 & n + 2 & \ldots & 2n \\
\vdots & \vdots & \ddots & \vdots \\
n^2 - n + 1 & n^2 - n + 2 & \ldots & n^2
\end{bmatrix}.
$$

Hàng thứ $$i$$ là $$(1, 2, \ldots, n) + n(i - 1) \cdot (1, 1, \ldots, 1)$$, nên mọi hàng đều nằm trong không gian con hai chiều sinh bởi $$(1, 2, \ldots, n)$$ và $$(1, 1, \ldots, 1)$$. Kết hợp với (i), ta được $$\operatorname{rk}(T) = 2$$.

(iii) *Hạng có thể bằng $$n$$.* Xếp tất cả các số lẻ vào đường chéo chính (chưa đủ thì lấy tùy ý số chẵn ở phần còn lại? Không: với $$n \geqslant 2$$, số lượng số lẻ là $$\lceil n^2/2 \rceil \geqslant n$$ — kiểm tra $$n=2$$: $$2$$ lẻ, $$2$$ chẵn; $$n=3$$: $$5$$ lẻ, $$4$$ chẵn; luôn đủ!). Xếp toàn bộ các số chẵn vào phía trên đường chéo chính (số lượng số chẵn là $$\lfloor n^2/2 \rfloor \geqslant \binom{n}{2}$$ vì $$\frac{n^2-1}{2} \geqslant \frac{n^2-n}{2}$$), còn phía dưới đường chéo xếp tùy ý các số còn lại. Khi đó định thức của ma trận có tính chẵn lẻ bằng tích các phần tử trên đường chéo (vì mọi hoán vị khác đồng nhất đều chứa ít nhất một phần tử phía trên đường chéo, là số chẵn), nên $$\det A$$ là số lẻ, tức $$\det A \neq 0$$ và $$\operatorname{rk}(A) = n$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Các giá trị có thể của $$k$$ là $$1$$ và $$2$$.

- Nếu $$k = 1$$ thì $$P(x) = \alpha x^2$$, ta chọn $$A_1 = \begin{pmatrix} 1 & 0 \\ 0 & \alpha \end{pmatrix}$$.
- Nếu $$k = 2$$ thì $$P(x, y) = \alpha x^2 + \beta y^2 + \gamma xy$$, ta chọn $$A_1 = \begin{pmatrix} 1 & 0 \\ 0 & \alpha \end{pmatrix}$$ và $$A_2 = \begin{pmatrix} 0 & \beta \\ -1 & \gamma \end{pmatrix}$$. Thật vậy,
  $$\det(x A_1 + y A_2) = \det\begin{pmatrix} x & \beta y \\ -y & \alpha x + \gamma y \end{pmatrix} = \alpha x^2 + \gamma xy + \beta y^2.$$

Bây giờ giả sử $$k \geqslant 3$$. Ta chứng minh đa thức $$P(x_1, \ldots, x_k) = \sum_{i=1}^k x_i^2$$ không tốt. Giả sử ngược lại $$P(x_1, \ldots, x_k) = \det\left(\sum_{i=1}^k x_i A_i\right)$$. Vì cột thứ nhất của các ma trận $$A_1, \ldots, A_k$$ là $$k \geqslant 3$$ vectơ trong $$\mathbb{R}^2$$, chúng phụ thuộc tuyến tính. Do đó tồn tại một tổ hợp tuyến tính không tầm thường $$(y_1, \ldots, y_k) \neq (0, \ldots, 0)$$ sao cho cột thứ nhất của $$y_1 A_1 + \cdots + y_k A_k$$ bằng $$0$$. Khi đó $$\det(y_1 A_1 + \cdots + y_k A_k) = 0$$ nhưng $$P(y_1, \ldots, y_k) = \sum_{i=1}^k y_i^2 > 0$$, mâu thuẫn.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Ta bắt đầu với ba nhận xét sơ bộ.

1. Với hai tập con tùy ý $$U, V \subset G$$, ứng với mỗi $$x \in U$$ và $$y \in V$$ tồn tại duy nhất $$z = (xy)^{-1} \in G$$ sao cho $$xyz = e$$. Do đó

$$
N_{UVG} = \lvert U \times V \rvert = \lvert U \rvert \cdot \lvert V \rvert. \tag{1}
$$

2. Phương trình $$xyz = e$$ tương đương với $$yzx = e$$ và $$zxy = e$$. Do đó

$$
N_{UVW} = N_{VWU} = N_{WUV}. \tag{2}
$$

3. Nếu $$W = W_1 \sqcup W_2 \sqcup W_3$$ là phân hoạch của $$W$$ thành ba tập đôi một rời nhau, thì

$$
N_{UVW} = N_{UVW_1} + N_{UVW_2} + N_{UVW_3}. \tag{3}
$$

Áp dụng ba nhận xét này, ta có

$$
N_{ABC} = N_{ABG} - N_{ABA} - N_{ABB} = \lvert A \rvert \cdot \lvert B \rvert - N_{BAA} - N_{BAB} = N_{BAG} - N_{BAA} - N_{BAB} = N_{BAC} = N_{CBA}.
$$
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Định nghĩa tập con $$\mathcal{I}$$ của vành đa thức $$\mathbb{R}[X]$$ như sau:

$$
\mathcal{I} = \left\{P(X) = \sum_{j=0}^m b_j X^j : \sum_{j=0}^m b_j f(k + j\ell) = 0 \quad \text{với mọi } k, \ell \in \mathbb{Z},\ \ell \neq 0\right\}.
$$

Rõ ràng $$\mathcal{I}$$ là một không gian con của $$\mathbb{R}[X]$$. Hơn nữa, nếu $$P(X) \in \mathcal{I}$$ thì $$X \cdot P(X) \in \mathcal{I}$$ (chỉ cần thay $$k$$ bởi $$k + \ell$$). Do đó $$\mathcal{I}$$ là một iđêan của $$\mathbb{R}[X]$$.

Đặt $$M = \max(0, -\min_i a_i)$$; khi đó đa thức $$R(X) = \sum_{i=1}^n X^{a_i + M} \in \mathbb{R}[X]$$ khác không và thuộc $$\mathcal{I}$$ (vì $$R(1) = n \neq 0$$ và với mọi $$k, \ell$$, thay $$k$$ bởi $$k - M\ell$$ trong điều kiện bài toán ta được $$\sum_{i=1}^n f(k + (a_i + M)\ell) = 0$$). Vì $$\mathbb{R}[X]$$ là vành iđêan chính, $$\mathcal{I}$$ được sinh bởi một đa thức khác không $$Q(X)$$.

Nếu $$Q$$ là hằng số khác không thì $$1 \in \mathcal{I}$$, suy ra $$f = 0$$. Giả sử ngược lại $$\deg Q \geqslant 1$$, khi đó $$Q$$ có một nghiệm phức $$c$$. Từ định nghĩa của $$\mathcal{I}$$, với mọi số tự nhiên $$m \geqslant 1$$ thì $$Q(X^m) \in \mathcal{I}$$ (do thay $$\ell$$ bởi $$m\ell \neq 0$$), nên $$Q(X)$$ chia hết $$Q(X^m)$$. Điều này kéo theo tất cả các số phức

$$
c, c^2, c^3, c^4, \ldots
$$

đều là nghiệm của $$Q$$. Vì $$Q$$ khác không chỉ có hữu hạn nghiệm, nên phải tồn tại hai số nguyên dương phân biệt để lũy thừa của $$c$$ trùng nhau; xét $$c = 0$$ hoặc $$c^N = 1$$ với $$N \geqslant 1$$ nào đó.
- Nếu $$c^N = 1$$ thì $$Q(1) = 0$$ (vì $$1 = c^N$$ là nghiệm của $$Q$$), suy ra $$P(1) = 0$$ với mọi $$P \in \mathcal{I}$$, mâu thuẫn với $$R(1) = n \neq 0$$.
- Nếu $$c = 0$$, ta vẫn có thể chia $$Q(X)$$ cho lũy thừa lớn nhất của $$X$$: nếu $$Q(X) = X^r Q_1(X)$$ với $$Q_1(0) \neq 0$$, thì $$Q_1 \in \mathcal{I}$$ (do thay $$k$$ bởi $$k - r\ell$$), trái tính sinh tối tiểu của $$Q$$ nếu $$r > 0$$.

Do đó $$Q$$ phải là hằng số khác không, và $$f = 0$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Ta chứng minh số hệ số khác không có thể là $$0, 1$$ và $$2$$. Các giá trị này đạt được, chẳng hạn bởi các đa thức $$P_0(z) = 0$$, $$P_1(z) = 1$$ và $$P_2(z) = 1 + z$$.

Bây giờ xét một đa thức $$P(z) = a_0 + a_1 z + \cdots + a_n z^n$$ bất kỳ thỏa mãn điều kiện và giả sử nó có ít nhất hai hệ số khác không (nên $$n \geqslant 1$$, $$a_n \neq 0$$). Chia $$P(z)$$ cho một lũy thừa của $$z$$ (giữ nguyên $$\lvert P(z) \rvert$$ trên $$\lvert z \rvert = 1$$) và đổi dấu nếu cần, ta có thể giả sử $$a_0 > 0$$.

Đặt $$Q(z) = a_1 z + \cdots + a_{n-1} z^{n-1}$$. Mục tiêu của ta là chứng minh $$Q(z) = 0$$.

Xét $$n$$ số phức $$w_0, w_1, \ldots, w_{n-1}$$ trên đường tròn đơn vị sao cho $$a_n w_k^n = \lvert a_n \rvert$$, cụ thể là

$$
w_k = \begin{cases}
e^{2k\pi i/n} & \text{nếu } a_n > 0, \\
e^{(2k + 1)\pi i/n} & \text{nếu } a_n < 0
\end{cases} \qquad (k = 0, 1, \ldots, n - 1).
$$

Nhận xét rằng với mỗi $$1 \leqslant j \leqslant n - 1$$, $$\sum_{k=0}^{n-1} (e^{2j\pi i/n})^k = 0$$, do đó

$$
\sum_{k=0}^{n-1} Q(w_k) = \sum_{k=0}^{n-1} Q(w_0 e^{2k\pi i/n}) = \sum_{j=1}^{n-1} a_j w_0^j \sum_{k=0}^{n-1} (e^{2j\pi i/n})^k = 0.
$$

Lấy trung bình cộng của $$P(z)$$ tại các điểm $$w_k$$, ta thu được

$$
\frac{1}{n} \sum_{k=0}^{n-1} P(w_k) = \frac{1}{n} \sum_{k=0}^{n-1} \bigl(a_0 + Q(w_k) + a_n w_k^n\bigr) = a_0 + \lvert a_n \rvert
$$

và vì $$a_0, \lvert a_n \rvert$$ là các số nguyên dương nên

$$
2 \geqslant \frac{1}{n} \sum_{k=0}^{n-1} \lvert P(w_k) \rvert \geqslant \left\lvert \frac{1}{n} \sum_{k=0}^{n-1} P(w_k) \right\rvert = a_0 + \lvert a_n \rvert \geqslant 2.
$$

Suy ra $$a_0 = \lvert a_n \rvert = 1$$ và $$\lvert P(w_k) \rvert = \lvert 2 + Q(w_k) \rvert = 2$$ với mọi $$k$$. Do đó mọi giá trị $$Q(w_k)$$ đều nằm trên đường tròn $$\lvert 2 + z \rvert = 2$$ (tức $$\operatorname{Re}(Q(w_k)) \leqslant 0$$, dấu bằng chỉ khi $$Q(w_k) = 0$$), trong khi tổng của chúng bằng $$0$$. Điều này chỉ xảy ra khi $$Q(w_k) = 0$$ với mọi $$k = 0, 1, \ldots, n - 1$$.

Vì $$Q(z)$$ có bậc nhiều nhất $$n - 1$$ mà có ít nhất $$n$$ nghiệm phân biệt, ta buộc phải có $$Q(z) = 0$$, tức $$P(z) = a_0 + a_n z^n$$ chỉ có hai hệ số khác không.

*Nhận xét.* Từ công thức Parseval:

$$
\lvert a_0 \rvert^2 + \cdots + \lvert a_n \rvert^2 = \frac{1}{2\pi} \int_0^{2\pi} \lvert P(e^{it}) \rvert^2 \,\mathrm{d}t \leqslant \frac{1}{2\pi} \int_0^{2\pi} 4 \,\mathrm{d}t = 4, \tag{4}
$$

có thể thấy ngay $$P$$ có nhiều nhất $$4$$ hệ số khác không, và nếu có nhiều hơn $$1$$ hệ số thì các hệ số đều bằng $$\pm 1$$.
</details>

<p class="mp-credit">Nguồn: IMC 2007, Blagoevgrad, Bulgaria, Day 1, August 5, 2007, Problems and Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
