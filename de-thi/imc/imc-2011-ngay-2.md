---
layout: page
title: "IMC 2011, ngày thi thứ hai (31/7/2011)"
lang: vi
permalink: /de-thi/imc/imc-2011-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2011, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 31/7/2011 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho dãy số $$(a_n)_{n=0}^{\infty}$$ thỏa mãn $$\frac{1}{2} < a_n < 1$$ với mọi $$n \ge 0$$. Định nghĩa dãy $$(x_n)_{n=0}^{\infty}$$ bởi

$$
x_0 = a_0, \qquad x_{n+1} = \frac{a_{n+1} + x_n}{1 + a_{n+1} x_n} \quad (n \ge 0).
$$

Tìm các giá trị có thể của $$\lim_{n \to \infty} x_n$$. Liệu có dãy nào như vậy phân kỳ hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Một chủng tộc người ngoài hành tinh có ba giới tính: nam (*male*), nữ (*female*), và *emale*. Một *bộ ba kết hôn* gồm ba cá thể, mỗi giới tính một người, mà cả ba đều thích lẫn nhau. Mỗi cá thể chỉ được thuộc tối đa một bộ ba kết hôn. Một đặc điểm của chủng tộc này là tình cảm luôn có tính tương hỗ: nếu $$x$$ thích $$y$$ thì $$y$$ cũng thích $$x$$.

Chủng tộc này cử một đoàn thám hiểm đi định cư ở hành tinh mới gồm $$n$$ nam, $$n$$ nữ và $$n$$ emale. Biết rằng mỗi thành viên đều thích ít nhất $$k$$ cá thể ở mỗi một trong hai giới tính còn lại. Bài toán đặt ra là ghép càng nhiều bộ ba kết hôn càng tốt.

(a) Chứng minh rằng nếu $$n$$ chẵn và $$k = \frac{n}{2}$$, có thể không tạo nổi dù chỉ một bộ ba kết hôn.

(b) Chứng minh rằng nếu $$k \ge \frac{3n}{4}$$, luôn có thể tạo được $$n$$ bộ ba kết hôn rời nhau (ghép đôi được tất cả các thành viên).
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Tính giá trị của chuỗi

$$
\sum_{n=1}^{\infty} \ln\left(1 + \frac{1}{n}\right) \cdot \ln\left(1 + \frac{1}{2n}\right) \cdot \ln\left(1 + \frac{1}{2n + 1}\right).
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$f(x)$$ là một đa thức hệ số thực bậc $$n$$. Giả sử $$\frac{f(k) - f(m)}{k - m}$$ là số nguyên với mọi cặp số nguyên $$0 \le k < m \le n$$. Chứng minh rằng $$a - b$$ chia hết $$f(a) - f(b)$$ với mọi cặp số nguyên phân biệt $$a$$ và $$b$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$F = A_0 A_1 \ldots A_n$$ là một đa giác lồi trong mặt phẳng. Với mỗi $$1 \le k \le n - 1$$, định nghĩa phép biến đổi $$f_k$$ thay $$F$$ bằng đa giác mới

$$
f_k(F) = A_0 \ldots A_{k-1} A'_k A_{k+1} \ldots A_n,
$$

trong đó $$A'_k$$ là điểm đối xứng với $$A_k$$ qua đường trung trực của đoạn $$A_{k-1} A_{k+1}$$. Chứng minh rằng $$(f_1 \circ f_2 \circ \cdots \circ f_{n-1})^n(F) = F$$. Giả sử mọi phép biến đổi đều xác định tốt trên các đa giác xuất hiện trong quá trình (tức là kết quả vẫn là đa giác lồi, với $$A_0, A_1, \ldots, A_n$$ theo thứ tự liên tiếp).
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Johnson Olaleru, Lagos.*

**Lời giải 1.** Ta chứng minh bằng quy nạp rằng

$$
0 < 1 - x_n < \frac{1}{2^{n+1}}.
$$

Khi đó $$1 - x_n \to 0$$, suy ra $$x_n \to 1$$.

Với $$n = 0$$, bất đẳng thức đúng vì $$\frac{1}{2} < x_0 = a_0 < 1$$.

Giả sử giả thiết quy nạp đúng với $$n$$. Từ hệ thức truy hồi ta có

$$
1 - x_{n+1} = 1 - \frac{a_{n+1} + x_n}{1 + a_{n+1} x_n} = \frac{1 - a_{n+1}}{1 + a_{n+1} x_n}(1 - x_n).
$$

Nhờ đánh giá

$$
0 < \frac{1 - a_{n+1}}{1 + a_{n+1} x_n} < \frac{1 - \frac{1}{2}}{1 + 0} = \frac{1}{2},
$$

ta thu được

$$
0 < 1 - x_{n+1} < \frac{1}{2}(1 - x_n) < \frac{1}{2} \cdot \frac{1}{2^{n+1}} = \frac{1}{2^{n+2}}.
$$

Do đó dãy luôn hội tụ và $$\lim_{n \to \infty} x_n = 1$$.

**Lời giải 2.** Như đã biết,

$$
\tanh(u + v) = \frac{\tanh u + \tanh v}{1 + \tanh u \tanh v}
$$

với mọi số thực $$u, v$$. Đặt $$u_n = \operatorname{artanh} a_n$$, ta có $$x_n = \tanh(u_0 + u_1 + \cdots + u_n)$$. Khi đó $$u_0 + u_1 + \cdots + u_n > (n + 1)\operatorname{artanh} \frac{1}{2} \to +\infty$$, nên $$\lim_{n \to \infty} x_n = \lim_{u \to \infty} \tanh u = 1$$.

**Nhận xét.** Nếu thay điều kiện $$a_n \in (\frac{1}{2}, 1)$$ bằng $$a_n \in (0, 1)$$ thì dãy vẫn tăng và bị chặn, nhưng giới hạn có thể nhỏ hơn $$1$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Fedor Duzhin và Nick Gravin, Singapore.*

**Lời giải.** (a) Gọi $$M, F, E$$ lần lượt là tập các nam, nữ và emale. Xét đồ thị ba phần $$G$$ trên tập đỉnh $$M \cup F \cup E$$, với cạnh nối hai cá thể thích nhau. Một tam giác (chu trình độ dài $$3$$) chính là một bộ ba kết hôn khả dĩ.

Với $$k = \frac{n}{2}$$ ($$n$$ chẵn), ta xây dựng đồ thị $$G$$ không có tam giác như sau: chia mỗi tập $$M, F, E$$ thành hai phần bằng nhau $$M_1, M_2$$; $$F_1, F_2$$; $$E_1, E_2$$ (mỗi phần $$\frac{n}{2}$$ đỉnh). Xếp sáu phần theo vòng tròn theo thứ tự $$M_1 - F_1 - E_1 - M_2 - F_2 - E_2 - M_1$$ và nối toàn bộ các cặp đỉnh giữa hai phần kề nhau trên vòng tròn này (hình lục giác các đồ thị hai phần đầy đủ $$K_{n/2, n/2}$$).

Mỗi đỉnh đều có đúng $$\frac{n}{2}$$ láng giềng ở mỗi giới tính còn lại, và rõ ràng đồ thị không chứa bất kỳ tam giác nào (vì độ dài mọi chu trình đi qua $$3$$ giới tính khác nhau đều ít nhất là $$6$$).

(b) Trước hết, chia tùy ý đoàn thám hiểm thành $$n$$ bộ ba gồm một nam, một nữ, một emale. Gọi *độ không hài lòng* của cách chia là số cặp cá thể nằm trong cùng một bộ ba nhưng không thích nhau. Ta chứng minh nếu độ không hài lòng dương thì luôn giảm được nó nhờ một phép hoán đổi đơn giản; lặp lại hữu hạn bước ta thu được cách chia có độ không hài lòng bằng $$0$$.

Giả sử có một emale không thích ít nhất một người trong bộ ba của mình (các trường hợp khác tương tự). Đánh số các bộ ba từ $$1$$ đến $$n$$, gọi $$E_i, F_i, M_i$$ là các thành viên của bộ ba thứ $$i$$. Không mất tính tổng quát, giả sử $$E_1$$ không thích ít nhất một trong hai người $$F_1, M_1$$. Ta cần tìm chỉ số $$i > 1$$ sao cho $$E_i$$ thích cả $$F_1, M_1$$ và $$E_1$$ thích cả $$F_i, M_i$$; khi đó hoán đổi $$E_1$$ và $$E_i$$ sẽ làm giảm độ không hài lòng.

Có nhiều nhất $$\frac{n}{4}$$ chỉ số $$i$$ mà $$E_1$$ không thích $$F_i$$ và nhiều nhất $$\frac{n}{4}$$ chỉ số $$i$$ mà $$E_1$$ không thích $$M_i$$, nên tập các chỉ số xấu mà $$E_1$$ không thích ít nhất một người trong cặp $$(M_i, F_i)$$ có nhiều nhất $$\frac{n}{2}$$ phần tử (và có chứa $$1$$). Tương tự, tập các chỉ số xấu mà $$M_1$$ hoặc $$F_1$$ không thích $$E_i$$ cũng có nhiều nhất $$\frac{n}{2}$$ phần tử và có chứa $$1$$. Vì cả hai tập đều chứa $$1$$ nên hợp của chúng có nhiều nhất $$\frac{n}{2} + \frac{n}{2} - 1 = n - 1$$ phần tử, do đó luôn tồn tại chỉ số $$i > 1$$ không thuộc cả hai tập này.

**Lời giải 2 (cho phần b).** Giả sử $$k \ge \frac{3n}{4}$$. Trước hết ta chứng minh tồn tại ghép cặp hoàn hảo giữa $$M$$ và $$F$$ bằng định lý Hall. Với $$A \subset M$$ khác rỗng, gọi $$B \subset F$$ là tập các đỉnh kề với ít nhất một đỉnh của $$A$$. Giả sử phản chứng $$\lvert A \rvert > \lvert B \rvert$$. Rõ ràng $$\lvert B \rvert \ge k$$. Xét $$f \in F \setminus B$$: đỉnh $$f$$ không kề với đỉnh nào trong $$A$$, nên bậc của $$f$$ trong $$M$$ không quá $$n - \lvert A \rvert < n - \lvert B \rvert \le n - k \le \frac{n}{4}$$, mâu thuẫn với giả thiết bậc tối thiểu $$\ge \frac{3n}{4}$$.

Bây giờ xây dựng đồ thị hai phần mới $$H$$ trên tập đỉnh $$P \cup E$$, trong đó $$P$$ là tập $$n$$ cặp nam–nữ từ ghép cặp hoàn hảo vừa tìm. Nối $$(m, f) = p \in P$$ với $$e \in E$$ nếu $$(m, f, e)$$ là một tam giác trong $$G$$. Bậc của mỗi đỉnh $$p \in P$$ trong $$H$$ ít nhất là $$2k - n$$.

Còn lại cần kiểm tra điều kiện Hall cho $$H$$. Giả sử phản chứng tồn tại $$A \subset P$$ và $$B \subset E$$ sao cho $$\lvert A \rvert = \ell$$, $$\lvert B \rvert < \ell$$, và $$B$$ là tập tất cả các đỉnh của $$E$$ kề với ít nhất một đỉnh của $$A$$. Vì mỗi đỉnh của $$P$$ có bậc ít nhất $$2k - n$$, ta có $$2k - n \le \lvert B \rvert < \ell$$. Mặt khác, lấy $$e \in E \setminus B$$. Với mỗi cặp $$(m, f) \in A$$, nhiều nhất một trong hai cạnh $$(e, m)$$ và $$(e, f)$$ tồn tại trong $$G$$, nên bậc của $$e$$ trong $$G$$ nhiều nhất là $$2(n - \ell) + \ell = 2n - \ell$$. Nhưng bậc của $$e$$ trong $$G$$ ít nhất là $$2k$$, nên $$2k \le 2n - \ell$$, tức $$\ell \le 2n - 2k$$.

Từ $$2k - n < \ell \le 2n - 2k$$ suy ra $$k < \frac{3n}{4}$$, mâu thuẫn.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Gerhard Woeginger, Utrecht.*

**Lời giải.** Đặt $$f(n) = \ln\bigl(\frac{n+1}{n}\bigr)$$ với $$n \ge 1$$, nhận xét rằng $$f(2n) + f(2n + 1) = f(n)$$. Từ bất đẳng thức quen thuộc $$\ln(1 + x) \le x$$ ta có $$f(n) \le \frac{1}{n}$$. Tiếp theo đặt

$$
g(n) = \sum_{k=n}^{2n-1} f^3(k) < n f^3(n) \le \frac{1}{n^2}.
$$

Khi đó

$$
\begin{aligned}
g(n) - g(n + 1) &= f^3(n) - f^3(2n) - f^3(2n + 1) \\
&= \bigl(f(2n) + f(2n + 1)\bigr)^3 - f^3(2n) - f^3(2n + 1) \\
&= 3\bigl(f(2n) + f(2n + 1)\bigr) f(2n) f(2n + 1) \\
&= 3 f(n) f(2n) f(2n + 1),
\end{aligned}
$$

do đó

$$
\sum_{n=1}^N f(n) f(2n) f(2n + 1) = \frac{1}{3} \sum_{n=1}^N \bigl(g(n) - g(n + 1)\bigr) = \frac{1}{3}\bigl(g(1) - g(N + 1)\bigr).
$$

Vì $$g(N + 1) \to 0$$ khi $$N \to \infty$$, giá trị của chuỗi cần tìm là

$$
\sum_{n=1}^{\infty} f(n) f(2n) f(2n + 1) = \frac{1}{3} g(1) = \frac{1}{3} \ln^3(2).
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Fedor Petrov, St. Petersburg.*

**Lời giải 1.** Ta cần bổ đề sau.

**Bổ đề.** Ký hiệu $$L(k) = \operatorname{lcm}(1, 2, \ldots, k)$$, và định nghĩa

$$
h_k(x) = L(k) \cdot \binom{x}{k} \qquad (k = 1, 2, \ldots).
$$

Khi đó $$a - b$$ chia hết $$h_k(a) - h_k(b)$$ với mọi cặp số nguyên phân biệt $$a, b$$.

*Chứng minh.* Theo đồng nhất thức Vandermonde,

$$
\binom{a}{k} = \sum_{j=0}^k \binom{a - b}{j} \binom{b}{k - j}.
$$

Từ đây ta có

$$
h_k(a) - h_k(b) = L(k)\left(\binom{a}{k} - \binom{b}{k}\right) = L(k) \sum_{j=1}^k \binom{a - b}{j} \binom{b}{k - j} = (a - b) \sum_{j=1}^k \frac{L(k)}{j} \binom{a - b - 1}{j - 1} \binom{b}{k - j}.
$$

Ở vế phải, mọi phân số $$\frac{L(k)}{j}$$ đều là số nguyên, nên vế phải chia hết cho $$a - b$$. Bổ đề được chứng minh.

Khai triển đa thức $$f$$ trong cơ sở $$1, \binom{x}{1}, \binom{x}{2}, \ldots$$:

$$
f(x) = A_0 + A_1 \binom{x}{1} + A_2 \binom{x}{2} + \cdots + A_n \binom{x}{n}. \tag{1}
$$

Ta chứng minh bằng quy nạp theo $$j$$ rằng $$L(j) \mid A_j$$ với mọi $$1 \le j \le n$$. Giả sử $$L(j) \mid A_j$$ với mọi $$1 \le j \le m - 1$$. Thay $$m$$ và một $$k \in \{0, 1, \ldots, m - 1\}$$ bất kỳ vào (1),

$$
\frac{f(m) - f(k)}{m - k} = \sum_{j=1}^{m-1} \frac{A_j}{L(j)} \cdot \frac{h_j(m) - h_j(k)}{m - k} + \frac{A_m}{m - k}.
$$

Vì tất cả các số hạng khác đều là số nguyên, số hạng cuối $$\frac{A_m}{m - k}$$ cũng là số nguyên với mọi $$0 \le k < m$$. Do đó $$A_m$$ là số nguyên chia hết cho $$L(m)$$.

Suy ra $$L(j) \mid A_j$$ với mọi $$1 \le j \le n$$. Theo bổ đề, điều này kéo theo điều phải chứng minh.

**Lời giải 2.** Bài toán suy ra ngay từ mệnh đề sau, áp dụng cho đa thức hai biến $$g(x, y) = \frac{f(x) - f(y)}{x - y}$$.

**Mệnh đề.** Cho $$g(x, y)$$ là một đa thức thực hai biến có tổng bậc nhỏ hơn $$n$$. Giả sử $$g(k, m)$$ là số nguyên với mọi cặp số nguyên $$0 \le k < m \le n$$. Khi đó $$g(k, m)$$ là số nguyên với mọi cặp số nguyên $$k, m$$.

*Chứng minh.* Quy nạp theo $$n$$. Nếu $$n = 1$$ thì $$g$$ là hằng số, và hằng số đó bằng $$g(0, 1) \in \mathbb{Z}$$.

Giả sử $$n \ge 2$$ và mệnh đề đúng với $$n - 1$$. Xét các đa thức

$$
g_1(x, y) = g(x + 1, y + 1) - g(x, y + 1) \qquad \text{và} \qquad g_2(x, y) = g(x, y + 1) - g(x, y). \tag{1}
$$

Với mọi cặp số nguyên $$0 \le k < m \le n - 1$$, các số $$g(k, m)$$, $$g(k, m + 1)$$ và $$g(k + 1, m + 1)$$ đều nguyên, nên $$g_1(k, m)$$ và $$g_2(k, m)$$ đều nguyên. Hơn nữa trong (1), các hạng tử bậc cao nhất của $$g$$ triệt tiêu nhau nên $$\deg g_1, \deg g_2 < \deg g$$. Theo giả thiết quy nạp, $$g_1(k, m), g_2(k, m) \in \mathbb{Z}$$ với mọi $$k, m \in \mathbb{Z}$$.

Từ (1), với mọi $$k, m \in \mathbb{Z}$$, ta có:

(a) $$g(0, 1) \in \mathbb{Z}$$;

(b) $$g(k, m) \in \mathbb{Z} \iff g(k + 1, m + 1) \in \mathbb{Z}$$;

(c) $$g(k, m) \in \mathbb{Z} \iff g(k, m + 1) \in \mathbb{Z}$$.

Với hai số nguyên $$k, m$$ tùy ý, áp dụng (b) $$\lvert k \rvert$$ lần rồi áp dụng (c) $$\lvert m - k - 1 \rvert$$ lần:

$$
g(k, m) \in \mathbb{Z} \iff \cdots \iff g(0, m - k) \in \mathbb{Z} \iff \cdots \iff g(0, 1) \in \mathbb{Z}.
$$

Vậy $$g(k, m) \in \mathbb{Z}$$. Mệnh đề được chứng minh.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Mikhail Khristoforov, St. Petersburg.*

**Lời giải.** Các phép biến đổi $$f_i$$ là các ánh xạ hữu tỉ trên không gian pha chiều $$2(n - 1)$$ các tọa độ của các đỉnh $$A_1, \ldots, A_{n-1}$$. Để chứng minh $$(f_1 \circ f_2 \circ \cdots \circ f_{n-1})^n$$ là ánh xạ đồng nhất, chỉ cần kiểm tra điều đó trên một tập mở nào đó. Chẳng hạn, ta có thể chọn một lân cận đủ nhỏ của đa giác đều; khi đó mọi đa giác trung gian trong chứng minh đều là đa giác lồi.

Xét các phép biến đổi $$f_i$$. Dễ thấy:

(i) $$f_i \circ f_i = \mathrm{id}$$;

(ii) $$f_i \circ f_j = f_j \circ f_i$$ khi $$\lvert i - j \rvert \ge 2$$.

Ta chứng minh thêm rằng:

(iii) $$(f_i \circ f_{i+1})^3 = \mathrm{id}$$ với mọi $$1 \le i \le n - 2$$.

Các phép biến đổi $$f_i$$ và $$f_{i+1}$$ chỉ đổi chỗ hai cạnh kề nhau trong dãy độ dài cạnh; sau khi thực hiện $$(f_i \circ f_{i+1})^3$$, độ dài các cạnh trở về đúng thứ tự ban đầu. Hơn nữa, tổng hai góc đối diện của tứ giác lồi $$A_{i-1} A_i A_{i+1} A_{i+2}$$ được bảo toàn qua mọi phép biến đổi. Các đại lượng này xác định duy nhất tứ giác, vì với các độ dài cạnh cố định, cả hai góc $$\angle A_{i-1} A_i A_{i+1}$$ và $$\angle A_{i-1} A_{i+2} A_{i+1}$$ đều giảm khi đường chéo $$A_{i-1} A_{i+1}$$ tăng. Vậy tính chất (iii) được chứng minh.

Trong nhóm đối xứng $$S_n$$, các phép chuyển vị kề $$\sigma_i = (i, i + 1)$$ lập thành một hệ sinh và thỏa mãn đúng các quan hệ (i)–(iii). Đã biết $$S_n$$ là nhóm lớn nhất với $$n - 1$$ phần tử sinh thỏa mãn (i)–(iii) (biểu diễn Coxeter của $$S_n$$). Trong $$S_n$$ ta có

$$
(\sigma_1 \circ \sigma_2 \circ \cdots \circ \sigma_{n-1})^n = (1, 2, 3, \ldots, n)^n = \mathrm{id},
$$

suy ra $$(f_1 \circ f_2 \circ \cdots \circ f_{n-1})^n = \mathrm{id}$$.
</details>

<p class="mp-credit">Nguồn: IMC 2011, Blagoevgrad, Bulgaria, Day 2, July 31, 2011, imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
