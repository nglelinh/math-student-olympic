---
layout: page
title: "IMC 2004, ngày thi thứ nhất (25–26/7/2004)"
lang: vi
permalink: /de-thi/imc/imc-2004-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2004, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế lần thứ 11 (IMC) &middot; Skopje &middot; Ngày thi thứ nhất, 25–26/7/2004 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 6 bài, đánh số từ 1 đến 6 (mỗi bài 20 điểm). Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$S$$ là một tập vô hạn các số thực sao cho $$\vert s_1 + s_2 + \cdots + s_k\vert < 1$$ với mọi tập con hữu hạn $$\{s_1, s_2, \ldots, s_k\} \subset S$$. Chứng minh rằng $$S$$ đếm được. *[20 điểm]*
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$P(x) = x^2 - 1$$. Phương trình sau có bao nhiêu nghiệm thực phân biệt:

$$
\underbrace{P(P(\ldots(P(x))\ldots))}_{2004} = 0? \qquad [20\text{ điểm}]
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Gọi $$S_n$$ là tập tất cả các tổng $$\sum_{k=1}^n x_k$$, trong đó $$n \ge 2$$, $$0 \le x_1, x_2, \ldots, x_n \le \frac{\pi}{2}$$ và

$$
\sum_{k=1}^n \sin x_k = 1.
$$

a) Chứng minh rằng $$S_n$$ là một đoạn (khoảng liên thông). *[10 điểm]*

b) Gọi $$l_n$$ là độ dài của $$S_n$$. Tính $$\lim_{n \to \infty} l_n$$. *[10 điểm]*
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Giả sử $$n \ge 4$$ và cho $$M$$ là tập hữu hạn gồm $$n$$ điểm trong $$\mathbb{R}^3$$ sao cho không có 4 điểm nào cùng nằm trên một mặt phẳng. Giả sử các điểm có thể được tô màu đen hoặc trắng sao cho mọi mặt cầu đi qua ít nhất 4 điểm của $$M$$ đều có đúng một nửa số điểm trong giao của nó với $$M$$ là màu trắng. Chứng minh rằng tất cả các điểm của $$M$$ cùng nằm trên một mặt cầu. *[20 điểm]*
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$X$$ là một tập gồm $$\binom{2k - 4}{k - 2} + 1$$ số thực, $$k \ge 2$$. Chứng minh rằng tồn tại một dãy đơn điệu $$\{x_i\}_{i=1}^k \subseteq X$$ sao cho

$$
\vert x_{i+1} - x_1\vert \ge 2\vert x_i - x_1\vert
$$

với mọi $$i = 2, \ldots, k - 1$$. *[20 điểm]*
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Với mỗi số phức $$z \notin \{0, 1\}$$, định nghĩa

$$
f(z) := \sum (\log z)^{-4},
$$

trong đó tổng lấy trên tất cả các nhánh của hàm logarit phức.

a) Chứng minh rằng tồn tại hai đa thức $$P$$ và $$Q$$ sao cho $$f(z) = P(z)/Q(z)$$ với mọi $$z \in \mathbb{C} \setminus \{0, 1\}$$. *[10 điểm]*

b) Chứng minh rằng với mọi $$z \in \mathbb{C} \setminus \{0, 1\}$$,

$$
f(z) = z \frac{z^2 + 4z + 1}{6(z - 1)^4}. \qquad [10\text{ điểm}]
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Đặt $$S_n = S \cap \left(\frac{1}{n}, \infty\right)$$ với mỗi số nguyên $$n > 0$$. Từ bất đẳng thức giả thiết ta suy ra $$\vert S_n\vert < n$$. Tương tự, nếu đặt $$S_{-n} = S \cap \left(-\infty, -\frac{1}{n}\right)$$ thì $$\vert S_{-n}\vert < n$$. Mọi phần tử khác không $$x \in S$$ đều thuộc một tập $$S_n$$ hoặc $$S_{-n}$$ nào đó, vì tồn tại $$n$$ sao cho $$x > \frac{1}{n}$$ hoặc $$x < -\frac{1}{n}$$. Do đó $$S \subset \{0\} \cup \bigcup_{n \in \mathbb{N}} (S_n \cup S_{-n})$$, tức $$S$$ là hợp đếm được của các tập hữu hạn, nên $$S$$ đếm được.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Đặt $$P_n(x) = \underbrace{P(P(\ldots(P(x))\ldots))}_{n}$$. Vì $$P_1(x) \ge -1$$ với mọi $$x \in \mathbb{R}$$, ta có $$P_{n+1}(x) = P_1(P_n(x)) \ge -1$$ với mọi $$n \in \mathbb{N}$$ và $$x \in \mathbb{R}$$. Do đó phương trình $$P_n(x) = a$$ với $$a < -1$$ vô nghiệm thực.

Ta chứng minh phương trình $$P_n(x) = a$$ với $$a > 0$$ có đúng hai nghiệm thực phân biệt, bằng quy nạp theo $$n$$. Với $$n = 1$$ khẳng định đúng trực tiếp. Giả sử khẳng định đúng với $$n \in \mathbb{N}$$, ta chứng minh đúng với $$n + 1$$. Phương trình $$P_{n+1}(x) = a$$ tương đương với $$P_1(P_n(x)) = a$$, tức $$P_n(x) = \sqrt{a + 1}$$ hoặc $$P_n(x) = -\sqrt{a + 1}$$. Phương trình $$P_n(x) = \sqrt{a + 1}$$ (do $$\sqrt{a + 1} > 1$$) có đúng hai nghiệm thực phân biệt theo giả thiết quy nạp, còn phương trình $$P_n(x) = -\sqrt{a + 1}$$ vô nghiệm thực (do $$-\sqrt{a + 1} < -1$$). Vậy phương trình $$P_{n+1}(x) = a$$ có đúng hai nghiệm thực phân biệt.

Bây giờ ta chứng minh phương trình $$P_n(x) = 0$$ có đúng $$n + 1$$ nghiệm thực phân biệt, cũng bằng quy nạp. Với $$n = 1$$ các nghiệm là $$x = \pm 1$$; với $$n = 2$$ các nghiệm là $$x = 0$$ và $$x = \pm \sqrt{2}$$, nên cả hai trường hợp đều có $$n + 1$$ nghiệm. Giả sử khẳng định đúng với $$n \in \mathbb{N}$$. Vì $$P_{n+2}(x) = P_2(P_n(x)) = P_n^2(x)(P_n^2(x) - 2)$$, tập nghiệm thực của $$P_{n+2}(x) = 0$$ chính là hợp các tập nghiệm thực của $$P_n(x) = 0$$, $$P_n(x) = \sqrt{2}$$ và $$P_n(x) = -\sqrt{2}$$. Theo giả thiết quy nạp, $$P_n(x) = 0$$ có đúng $$n + 1$$ nghiệm thực phân biệt; $$P_n(x) = \sqrt{2}$$ có đúng $$2$$ nghiệm thực phân biệt và $$P_n(x) = -\sqrt{2}$$ vô nghiệm thực. Ba tập nghiệm này đôi một rời nhau nên $$P_{n+2}(x) = 0$$ có đúng $$n + 3$$ nghiệm thực phân biệt. Vậy với mọi $$n \in \mathbb{N}$$, phương trình $$P_n(x) = 0$$ có đúng $$n + 1$$ nghiệm thực phân biệt. Đáp số của bài toán là $$2005$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** (a) Tương đương, ta xét tập hợp

$$
Y = \{y = (y_1, y_2, \ldots, y_n) \mid 0 \le y_1, y_2, \ldots, y_n \le 1,\ y_1 + y_2 + \ldots + y_n = 1\} \subset \mathbb{R}^n
$$

và ảnh $$f(Y)$$ của $$Y$$ qua hàm

$$
f(y) = \arcsin y_1 + \arcsin y_2 + \ldots + \arcsin y_n.
$$

Lưu ý rằng $$f(Y) = S_n$$. Vì $$Y$$ là không gian con liên thông của $$\mathbb{R}^n$$ và $$f$$ liên tục nên ảnh $$f(Y)$$ cũng liên thông; mà các tập con liên thông của $$\mathbb{R}$$ chính là các khoảng/đoạn. Vậy $$S_n$$ là một đoạn.

(b) Ta chứng minh rằng

$$
n \arcsin \frac{1}{n} \le x_1 + x_2 + \ldots + x_n \le \frac{\pi}{2}.
$$

Vì đồ thị hàm $$\sin x$$ lõm trên $$\left[0, \frac{\pi}{2}\right]$$, dây cung nối hai điểm $$(0, 0)$$ và $$\left(\frac{\pi}{2}, 1\right)$$ nằm phía dưới đồ thị. Do đó

$$
\frac{2x}{\pi} \le \sin x \qquad \text{với mọi } x \in \left[0, \frac{\pi}{2}\right]
$$

suy ra bất đẳng thức vế phải:

$$
\frac{2}{\pi}(x_1 + x_2 + \ldots + x_n) \le \sin x_1 + \sin x_2 + \ldots + \sin x_n = 1.
$$

Giá trị $$\frac{\pi}{2}$$ đạt được khi chọn $$x_1 = \frac{\pi}{2}$$ và $$x_2 = \cdots = x_n = 0$$.

Bất đẳng thức vế trái suy ra trực tiếp từ bất đẳng thức Jensen, vì $$\sin x$$ lõm trên $$\left[0, \frac{\pi}{2}\right]$$ và $$0 \le \frac{x_1 + x_2 + \ldots + x_n}{n} \le \frac{\pi}{2}$$:

$$
\frac{1}{n} = \frac{\sin x_1 + \sin x_2 + \ldots + \sin x_n}{n} \le \sin \frac{x_1 + x_2 + \ldots + x_n}{n}.
$$

Dấu bằng xảy ra khi $$x_1 = \cdots = x_n = \arcsin \frac{1}{n}$$.

Như vậy $$S_n = \left[n \arcsin \frac{1}{n}, \frac{\pi}{2}\right]$$, do đó $$l_n = \frac{\pi}{2} - n \arcsin \frac{1}{n}$$ và

$$
\lim_{n \to \infty} l_n = \frac{\pi}{2} - \lim_{n \to \infty} \frac{\arcsin(1/n)}{1/n} = \frac{\pi}{2} - 1.
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Định nghĩa hàm $$f : M \to \{-1, 1\}$$,

$$
f(X) = \begin{cases} -1, & \text{nếu } X \text{ màu trắng}, \\ 1, & \text{nếu } X \text{ màu đen}. \end{cases}
$$

Điều kiện bài toán trở thành $$\sum_{X \in S} f(X) = 0$$ với mọi mặt cầu $$S$$ đi qua ít nhất 4 điểm của $$M$$. Với 3 điểm bất kỳ $$A, B, C$$ thuộc $$M$$, ký hiệu $$\mathcal{S}(A, B, C)$$ là tập các mặt cầu đi qua $$A, B, C$$ và ít nhất một điểm khác của $$M$$, và $$\vert\mathcal{S}(A, B, C)\vert$$ là số mặt cầu đó. Đặt $$\Sigma = \sum_{X \in M} f(X)$$.

Ta có

$$
0 = \sum_{S \in \mathcal{S}(A, B, C)} \sum_{X \in S} f(X) = (\vert\mathcal{S}(A, B, C)\vert - 1)(f(A) + f(B) + f(C)) + \Sigma \tag{1}
$$

vì các giá trị tại $$A, B, C$$ xuất hiện đúng $$\vert\mathcal{S}(A, B, C)\vert$$ lần còn các điểm khác xuất hiện đúng một lần.

Nếu tồn tại 3 điểm $$A, B, C$$ sao cho $$\vert\mathcal{S}(A, B, C)\vert = 1$$ thì bài toán được chứng minh.

Nếu $$\vert\mathcal{S}(A, B, C)\vert > 1$$ với mọi bộ ba điểm phân biệt $$A, B, C \in M$$, trước hết ta chứng minh $$\Sigma = 0$$.

Giả sử $$\Sigma > 0$$. Từ (1) suy ra $$f(A) + f(B) + f(C) < 0$$; lấy tổng theo tất cả $$\binom{n}{3}$$ cách chọn bộ ba $$(A, B, C)$$, ta thu được $$\binom{n-1}{2} \Sigma < 0$$, tức $$\Sigma < 0$$ (mâu thuẫn). Lập luận tương tự khi giả sử $$\Sigma < 0$$.

Từ $$\Sigma = 0$$ và (1), ta có $$f(A) + f(B) + f(C) = 0$$ với mọi bộ ba điểm phân biệt $$A, B, C \in M$$. Chọn thêm một điểm $$D \in M$$, ta có hệ

$$
\begin{aligned}
f(A) + f(B) + f(C) &= 0 \\
f(A) + f(B) + f(D) &= 0 \\
f(A) + f(C) + f(D) &= 0 \\
f(B) + f(C) + f(D) &= 0
\end{aligned}
$$

suy ra ngay $$f(A) = f(B) = f(C) = f(D) = 0$$, mâu thuẫn với định nghĩa của $$f$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Ta chứng minh một mệnh đề tổng quát hơn:

**Bổ đề.** Cho $$k, l \ge 2$$ và $$X$$ là một tập gồm $$\binom{k + l - 4}{k - 2} + 1$$ số thực. Khi đó hoặc $$X$$ chứa một dãy tăng $$\{x_i\}_{i=1}^k \subseteq X$$ độ dài $$k$$ thỏa mãn

$$
\vert x_{i+1} - x_1\vert \ge 2\vert x_i - x_1\vert \qquad \forall i = 2, \ldots, k - 1,
$$

hoặc $$X$$ chứa một dãy giảm $$\{x_i\}_{i=1}^l \subseteq X$$ độ dài $$l$$ thỏa mãn

$$
\vert x_{i+1} - x_1\vert \ge 2\vert x_i - x_1\vert \qquad \forall i = 2, \ldots, l - 1.
$$

*Chứng minh bổ đề.* Ta dùng quy nạp theo $$k + l$$. Với $$k = 2$$ hoặc $$l = 2$$, bổ đề hiển nhiên đúng.

Bước quy nạp: gọi $$m$$ là phần tử nhỏ nhất và $$M$$ là phần tử lớn nhất của $$X$$. Đặt

$$
X_m = \left\{x \in X : x \le \frac{m + M}{2}\right\}, \qquad X_M = \left\{x \in X : x > \frac{m + M}{2}\right\}.
$$

Vì $$\binom{k + l - 4}{k - 2} = \binom{k + (l - 1) - 4}{k - 2} + \binom{(k - 1) + l - 4}{(k - 1) - 2}$$, ta suy ra hoặc

$$
\vert X_m\vert \ge \binom{(k - 1) + l - 4}{(k - 1) - 2} + 1 \qquad \text{hoặc} \qquad \vert X_M\vert \ge \binom{k + (l - 1) - 4}{k - 2} + 1.
$$

Trong trường hợp thứ nhất, áp dụng giả thiết quy nạp cho $$X_m$$: hoặc ta được một dãy giảm độ dài $$l$$ thỏa mãn yêu cầu (hoàn tất bước quy nạp), hoặc ta được một dãy tăng $$\{x_i\}_{i=1}^{k-1} \subseteq X_m$$ độ dài $$k - 1$$. Khi đó dãy $$\{x_1, x_2, \ldots, x_{k-1}, M\} \subseteq X$$ có độ dài $$k$$ và thỏa mãn tất cả các tính chất yêu cầu.

Trong trường hợp $$\vert X_M\vert \ge \binom{k + (l - 1) - 4}{k - 2} + 1$$, bước quy nạp được thực hiện hoàn toàn tương tự. Bổ đề được chứng minh.

Bạn đọc có thể kiểm tra rằng số $$\binom{k + l - 4}{k - 2} + 1$$ là tốt nhất trong bổ đề.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải 1.** Rõ ràng vế trái được xác định tốt và không phụ thuộc vào thứ tự lấy tổng, vì ta có chuỗi dạng $$\sum n^{-4}$$, và việc chọn nhánh logarit không quan trọng do tổng lấy trên tất cả các nhánh. Dễ kiểm tra sự hội tụ là đều địa phương trên $$\mathbb{C} \setminus \{0, 1\}$$; do đó $$f$$ là hàm chỉnh hình trên mặt phẳng phức trừ khả năng có các điểm kỳ dị cô lập tại $$0$$ và $$1$$. (Ta lược bỏ các ước lượng chi tiết.)

Hàm $$\log$$ chỉ có một không điểm (đơn) tại $$z = 1$$, nên $$f$$ có một cực điểm bậc 4 tại $$z = 1$$.

Xét dáng điệu của $$f$$ gần vô cực. Ta có $$\operatorname{Re}(\log(z)) = \log \vert z\vert$$, nên (với $$c := \log \vert z\vert$$)

$$
\begin{aligned}
\left\vert\sum (\log z)^{-4}\right\vert &\le \sum \vert\log z\vert^{-4} = \sum (\log \vert z\vert + 2\pi i n)^{-4} + O(1) \\
&= \int_{-\infty}^{\infty} (c + 2\pi i x)^{-4}\,dx + O(1) \\
&= c^{-4} \int_{-\infty}^{\infty} (1 + 2\pi i x / c)^{-4}\,dx + O(1) \\
&= c^{-3} \int_{-\infty}^{\infty} (1 + 2\pi i t)^{-4}\,dt + O(1) \\
&\le \alpha (\log \vert z\vert)^{-3}
\end{aligned}
$$

với một hằng số phổ quát $$\alpha$$. Do đó tổng vô hạn tiến về $$0$$ khi $$\vert z\vert \to \infty$$. Đặc biệt, điểm kỳ dị cô lập tại $$\infty$$ không phải điểm kỳ dị cốt yếu, mà là một không điểm (bội ít nhất 1) tại $$\infty$$.

Điểm kỳ dị còn lại là tại $$z = 0$$. Dễ thấy $$f(1/z) = f(z)$$ (vì $$\log(1/z) = -\log(z)$$); điều này suy ra $$f$$ có không điểm tại $$z = 0$$.

Ta kết luận rằng tổng vô hạn chỉnh hình trên $$\mathbb{C}$$ với nhiều nhất một cực điểm và không có kỳ dị cốt yếu tại $$\infty$$, nên nó là hàm hữu tỉ, tức có thể viết $$f(z) = P(z)/Q(z)$$ với hai đa thức $$P, Q$$ nguyên tố cùng nhau. Điều này giải quyết câu a).

Vì $$f$$ có cực điểm bậc 4 tại $$z = 1$$ và không có cực điểm nào khác, ta có $$Q(z) = (z - 1)^4$$ (có thể chọn hệ số bằng $$1$$), và điều này xác định duy nhất $$P$$. Vì $$f(z) \to 0$$ khi $$z \to \infty$$ nên bậc của $$P$$ nhiều nhất là $$3$$, và vì $$P(0) = 0$$ nên $$P(z) = z(az^2 + bz + c)$$ với các hằng số phức $$a, b, c$$ chưa biết.

Có nhiều cách tính $$a, b, c$$ (kết quả là $$a = c = 1/6$$, $$b = 2/3$$). Từ $$f(z) = f(1/z)$$ suy ra $$a = c$$. Hơn nữa $$\lim_{z \to 1} (z - 1)^4 f(z) = 1$$ suy ra $$a + b + c = 1$$ (tại $$z = 1$$, mọi số hạng đều triệt tiêu hoặc hữu hạn trừ nhánh chính đóng góp cực điểm bậc 4). Cuối cùng ta tính

$$
f(-1) = \pi^{-4} \sum_{n\text{ lẻ}} n^{-4} = 2\pi^{-4} \sum_{n \ge 1\text{ lẻ}} n^{-4} = 2\pi^{-4} \left(\sum_{n \ge 1} n^{-4} - \sum_{n \ge 1\text{ chẵn}} n^{-4}\right) = \frac{1}{48}.
$$

Từ đó $$a - b + c = -1/3$$. Giải ba phương trình này dễ dàng tìm được $$a, b, c$$.

Ngoài ra, hàm $$f$$ thỏa mãn $$f(z) + f(-z) = 16 f(z^2)$$ vì các nhánh của $$\log(z^2) = \log((-z)^2)$$ chính là $$2\log(z)$$ và $$2\log(-z)$$. Nhận xét này cho hai phương trình $$b = 4a$$ và $$a = c$$, có thể dùng thay cho một số lập luận trên.

Một cách khác là tính trước $$g(z) = \sum \frac{1}{(\log z)^2} = \frac{dz}{(z - 1)^2}$$. Từ $$\lim_{z \to 1} (z - 1)^2 g(z) = 1$$ suy ra $$d = 1$$. Sau đó tăng số mũ ở mẫu bằng cách lấy đạo hàm (xem Lời giải 2).

Cách trực tiếp hơn (dù hơi dài) là khai triển bốn số hạng đầu của chuỗi Laurent của $$f$$ quanh $$z = 1$$. Với nhánh logarit triệt tiêu tại $$1$$, với mọi $$\vert w\vert < \frac{1}{2}$$ ta có

$$
\log(1 + w) = w - \frac{w^2}{2} + \frac{w^3}{3} - \frac{w^4}{4} + O(\vert w\vert^5);
$$

sau một số biến đổi ta thu được

$$
\frac{1}{\log(1 + w)^4} = w^{-4} + 2w^{-3} + \frac{7}{6} w^{-2} + \frac{1}{6} w^{-1} + O(1).
$$

Các nhánh còn lại cho một hàm bị chặn. Do đó

$$
f(1 + w) = w^{-4} + 2w^{-3} + \frac{7}{6} w^{-2} + \frac{1}{6} w^{-1}
$$

(phần dư triệt tiêu) và

$$
f(z) = \frac{1 + 2(z - 1) + \frac{7}{6}(z - 1)^2 + \frac{1}{6}(z - 1)^3}{(z - 1)^4} = \frac{z(z^2 + 4z + 1)}{6(z - 1)^4}.
$$

**Lời giải 2.** Từ khai triển chuỗi nổi tiếng của hàm cotang,

$$
\lim_{N \to \infty} \sum_{k=-N}^{N} \frac{1}{w + 2\pi i \cdot k} = \frac{i}{2} \cot \frac{iw}{2}
$$

và

$$
\lim_{N \to \infty} \sum_{k=-N}^{N} \frac{1}{\log z + 2\pi i \cdot k} = \frac{i}{2} \cot \frac{i \log z}{2} = \frac{i}{2} \cdot i \frac{e^{2i \cdot \frac{i \log z}{2}} + 1}{e^{2i \cdot \frac{i \log z}{2}} - 1} = \frac{1}{2} + \frac{1}{z - 1}.
$$

Lấy đạo hàm lần lượt ta được

$$
\sum \frac{1}{(\log z)^2} = -z \cdot \left(\frac{1}{2} + \frac{1}{z - 1}\right)' = \frac{z}{(z - 1)^2},
$$

$$
\sum \frac{1}{(\log z)^3} = -\frac{z}{2} \cdot \left(\frac{z}{(z - 1)^2}\right)' = \frac{z(z + 1)}{2(z - 1)^3}
$$

và

$$
\sum \frac{1}{(\log z)^4} = -\frac{z}{3} \cdot \left(\frac{z(z + 1)}{2(z - 1)^3}\right)' = \frac{z(z^2 + 4z + 1)}{6(z - 1)^4}.
$$
</details>

<p class="mp-credit">Nguồn: 11th IMC, Skopje, 25–26 July 2004, Day 1, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
