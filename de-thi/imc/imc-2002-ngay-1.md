---
layout: page
title: "IMC 2002, ngày thi thứ nhất (Warsaw, 19–25/7/2002)"
lang: vi
permalink: /de-thi/imc/imc-2002-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2002, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 19&ndash;25/7/2002 (Warsaw) &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Một parabol chuẩn là đồ thị của một đa thức bậc hai $$y = x^2 + ax + b$$ với hệ số cao nhất bằng $$1$$. Ba parabol chuẩn có đỉnh $$V_1, V_2, V_3$$ cắt nhau từng đôi một tại các điểm $$A_1, A_2, A_3$$. Gọi $$A \mapsto s(A)$$ là phép đối xứng trục qua trục $$x$$.

Chứng minh rằng ba parabol chuẩn có đỉnh $$s(A_1), s(A_2), s(A_3)$$ cắt nhau từng đôi một tại các điểm $$s(V_1), s(V_2), s(V_3)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Có tồn tại một hàm số khả vi liên tục $$f : \mathbb{R} \to \mathbb{R}$$ sao cho với mọi $$x \in \mathbb{R}$$, ta có $$f(x) > 0$$ và $$f'(x) = f(f(x))$$ hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$n$$ là một số nguyên dương và đặt

$$
a_k = \frac{1}{\binom{n}{k}}, \qquad b_k = 2^{k-n}, \qquad \text{với } k = 1, 2, \ldots, n.
$$

Chứng minh rằng

$$
\frac{a_1 - b_1}{1} + \frac{a_2 - b_2}{2} + \cdots + \frac{a_n - b_n}{n} = 0. \tag{1}
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$f : [a, b] \to [a, b]$$ là một hàm số liên tục và $$p \in [a, b]$$. Đặt $$p_0 = p$$ và $$p_{n+1} = f(p_n)$$ với $$n = 0, 1, 2, \ldots$$. Giả sử tập $$T_p = \{p_n : n = 0, 1, 2, \ldots\}$$ là tập đóng, nghĩa là nếu $$x \notin T_p$$ thì tồn tại $$\delta > 0$$ sao cho với mọi $$x' \in T_p$$ ta có $$\lvert x' - x \rvert \ge \delta$$. Chứng minh rằng $$T_p$$ có hữu hạn phần tử.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Chứng minh hoặc bác bỏ các khẳng định sau:

(a) Tồn tại một hàm đơn điệu $$f : [0, 1] \to [0, 1]$$ sao cho với mỗi $$y \in [0, 1]$$, phương trình $$f(x) = y$$ có không đếm được nghiệm $$x$$.

(b) Tồn tại một hàm khả vi liên tục $$f : [0, 1] \to [0, 1]$$ sao cho với mỗi $$y \in [0, 1]$$, phương trình $$f(x) = y$$ có không đếm được nghiệm $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Với mỗi ma trận thực $$M$$ cỡ $$n \times n$$, đặt

$$
\lVert M \rVert = \sup_{x \in \mathbb{R}^n \setminus \{0\}} \frac{\lVert Mx \rVert_2}{\lVert x \rVert_2},
$$

trong đó $$\lVert \cdot \rVert_2$$ là chuẩn Euclid trên $$\mathbb{R}^n$$. Giả sử ma trận thực $$A$$ cỡ $$n \times n$$ thỏa mãn $$\lVert A^k - A^{k-1} \rVert \le \frac{1}{2002k}$$ với mọi số nguyên dương $$k$$. Chứng minh rằng $$\lVert A^k \rVert \le 2002$$ với mọi số nguyên dương $$k$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Trước hết ta chứng minh parabol chuẩn đỉnh $$V$$ đi qua điểm $$A$$ khi và chỉ khi parabol chuẩn đỉnh $$s(A)$$ đi qua điểm $$s(V)$$.

Đặt $$A = (a, b)$$ và $$V = (v, w)$$. Phương trình parabol chuẩn đỉnh $$V = (v, w)$$ là $$y = (x - v)^2 + w$$, nên nó đi qua $$A$$ khi và chỉ khi $$b = (a - v)^2 + w$$. Tương tự, phương trình parabol chuẩn đỉnh $$s(A) = (a, -b)$$ là $$y = (x - a)^2 - b$$; nó đi qua $$s(V) = (v, -w)$$ khi và chỉ khi $$-w = (v - a)^2 - b$$. Hai điều kiện này tương đương nhau.

Giả sử các parabol chuẩn đỉnh $$V_1$$ và $$V_2$$, $$V_1$$ và $$V_3$$, $$V_2$$ và $$V_3$$ cắt nhau lần lượt tại $$A_3, A_2, A_1$$. Khi đó theo nhận xét trên, các parabol chuẩn đỉnh $$s(A_1)$$ và $$s(A_2)$$, $$s(A_1)$$ và $$s(A_3)$$, $$s(A_2)$$ và $$s(A_3)$$ đi qua các điểm tương ứng $$s(V_3), s(V_2), s(V_1)$$, nên chúng cắt nhau tại các điểm này. *(Bản PDF gốc in nhầm là $$V_3, V_2, V_1$$.)*
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Giả sử tồn tại hàm số như vậy. Vì $$f'(x) = f(f(x)) > 0$$, hàm $$f$$ tăng ngặt.

Do tính đơn điệu, từ $$f(x) > 0$$ suy ra $$f(f(x)) > f(0)$$ với mọi $$x$$. Như vậy $$f'(x) > f(0)$$ với mọi $$x$$, nên với mọi $$x < 0$$ ta có $$f(x) < f(0) + x \cdot f(0) = (1 + x) f(0)$$. Do đó nếu $$x \le -1$$ thì $$f(x) \le 0$$, mâu thuẫn với $$f(x) > 0$$.

Vậy không tồn tại hàm số như vậy.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Vì $$k \binom{n}{k} = n \binom{n-1}{k-1}$$ với mọi $$k \ge 1$$, đẳng thức (1) tương đương với

$$
\frac{2^n}{n} \left[ \frac{1}{\binom{n-1}{0}} + \frac{1}{\binom{n-1}{1}} + \cdots + \frac{1}{\binom{n-1}{n-1}} \right] = \frac{2^1}{1} + \frac{2^2}{2} + \cdots + \frac{2^n}{n}. \tag{2}
$$

Ta chứng minh (2) bằng quy nạp. Với $$n = 1$$, cả hai vế đều bằng $$2$$.

Giả sử (2) đúng với $$n$$. Đặt

$$
x_n = \frac{2^n}{n} \left[ \frac{1}{\binom{n-1}{0}} + \frac{1}{\binom{n-1}{1}} + \cdots + \frac{1}{\binom{n-1}{n-1}} \right];
$$

khi đó

$$
\begin{aligned}
x_{n+1} &= \frac{2^{n+1}}{n+1} \sum_{k=0}^n \frac{1}{\binom{n}{k}} = \frac{2^n}{n+1} \left( 1 + \sum_{k=0}^{n-1} \left( \frac{1}{\binom{n}{k}} + \frac{1}{\binom{n}{k+1}} \right) + 1 \right) \\
&= \frac{2^n}{n+1} \sum_{k=0}^{n-1} \frac{\frac{n-k}{n} + \frac{k+1}{n}}{\binom{n-1}{k}} + \frac{2^{n+1}}{n+1} = \frac{2^n}{n} \sum_{k=0}^{n-1} \frac{1}{\binom{n-1}{k}} + \frac{2^{n+1}}{n+1} = x_n + \frac{2^{n+1}}{n+1}.
\end{aligned}
$$

Điều này suy ra (2) đúng với $$n + 1$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Nếu tồn tại $$n > m$$ sao cho $$p_m = p_n$$ thì $$T_p$$ là tập hữu hạn. Vì vậy ta có thể giả sử các điểm $$p_0, p_1, \ldots$$ đôi một phân biệt. Dãy có một dãy con hội tụ $$p_{n_k}$$ với giới hạn $$q \in T_p$$. Do $$f$$ liên tục, $$p_{n_k+1} = f(p_{n_k}) \to f(q)$$, nên mọi điểm $$p_n$$ (trừ hữu hạn điểm) đều là điểm tụ của $$T_p$$. Do đó ta có thể giả sử tất cả các điểm của $$T_p$$ đều là điểm tụ của $$T_p$$. Đặt $$d = \sup\{\lvert p_m - p_n \rvert : m, n \ge 0\}$$. Chọn các số dương $$\delta_n$$ sao cho $$\sum_{n=0}^\infty \delta_n < \frac{d}{2}$$. Với mỗi $$n$$, chọn một khoảng $$I_n$$ có độ dài nhỏ hơn $$\delta_n$$ và nhận $$p_n$$ làm tâm sao cho có vô số chỉ số $$k$$ thỏa mãn $$p_k \notin \bigcup_{j=0}^n I_j$$ (làm được bằng quy nạp). Đặt $$n_0 = 0$$ và gọi $$n_{m+1}$$ là số nguyên nhỏ nhất $$k > n_m$$ sao cho $$p_k \notin \bigcup_{j=0}^{n_m} I_j$$. Vì $$T_p$$ đóng nên giới hạn của dãy con $$(p_{n_m})$$ (hoặc một dãy con hội tụ của nó) phải thuộc $$T_p$$, điều này mâu thuẫn với cách chọn các khoảng $$I_n$$. Phép chứng minh hoàn tất.

**Nhận xét.** Nếu $$T_p = \{p_1, p_2, \ldots\}$$ và mỗi $$p_n$$ là điểm tụ của $$T_p$$ thì $$T_p$$ là hợp đếm được của các tập không đâu trù mật (các tập đơn $$\{p_n\}$$). Nếu $$T_p$$ đóng thì điều này mâu thuẫn với định lý phạm trù Baire.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** (a) Không tồn tại. Với mỗi $$y$$, tập $$\{x : y = f(x)\}$$ hoặc rỗng, hoặc gồm đúng $$1$$ điểm, hoặc là một khoảng. Các tập này đôi một rời nhau nên chỉ có tối đa đếm được tập thuộc loại thứ ba.

(b) Giả sử tồn tại hàm $$f$$ như vậy. Với mỗi giá trị $$y$$, tập không đếm được $$\{x : y = f(x)\}$$ chứa một điểm tụ $$x_0$$ và rõ ràng $$f'(x_0) = 0$$. Với mọi $$\varepsilon > 0$$ và mỗi $$x_0$$ sao cho $$f'(x_0) = 0$$, tồn tại một khoảng mở $$I_{x_0}$$ sao cho $$\lvert f'(x) \rvert < \varepsilon$$ với mọi $$x \in I_{x_0}$$. Hợp của tất cả các khoảng $$I_{x_0}$$ có thể viết thành hợp của các khoảng mở đôi một rời nhau $$J_n$$. Theo định lý giá trị trung bình Lagrange, ảnh của mỗi $$J_n$$ là một khoảng (hoặc một điểm) có độ dài $$< \varepsilon \cdot \operatorname{length}(J_n)$$. Do đó ảnh của đoạn $$[0, 1]$$ có thể được phủ bởi các khoảng có tổng độ dài không vượt quá $$\varepsilon \cdot 1 = \varepsilon$$. Điều này không thể xảy ra khi $$\varepsilon < 1$$.

**Nhận xét.** 1. Chứng minh câu (b) về bản chất là phần dễ của định lý Sard về độ đo của tập các giá trị tới hạn của một ánh xạ trơn.

2. Nếu chỉ yêu cầu liên tục thì có tồn tại hàm như vậy, chẳng hạn tọa độ thứ nhất của đường cong Peano ánh xạ liên tục một đoạn lên một hình vuông.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.**

**Bổ đề 1.** Cho $$(a_n)_{n \ge 0}$$ là dãy số không âm thỏa mãn $$a_{2k} - a_{2k+1} \le a_k^2$$, $$a_{2k+1} - a_{2k+2} \le a_k a_{k+1}$$ với mọi $$k \ge 0$$ và $$\limsup_{n \to \infty} n a_n < 1/4$$. Khi đó $$\limsup_{n \to \infty} \sqrt[n]{a_n} < 1$$.

*Chứng minh.* Đặt $$c_l = \sup_{n \ge 2^l} (n + 1) a_n$$ với $$l \ge 0$$. Ta chứng minh $$c_{l+1} \le 4 c_l^2$$. Thật vậy, với mọi số nguyên $$n \ge 2^{l+1}$$, tồn tại $$k \ge 2^l$$ sao cho $$n = 2k$$ hoặc $$n = 2k + 1$$. Trong trường hợp thứ nhất,

$$
a_{2k} - a_{2k+1} \le a_k^2 \le \frac{c_l^2}{(k+1)^2} \le \frac{4 c_l^2}{2k+1} - \frac{4 c_l^2}{2k+2},
$$

còn trong trường hợp thứ hai,

$$
a_{2k+1} - a_{2k+2} \le a_k a_{k+1} \le \frac{c_l^2}{(k+1)(k+2)} \le \frac{4 c_l^2}{2k+2} - \frac{4 c_l^2}{2k+3}.
$$

Do đó dãy $$\left(a_n - \frac{4 c_l^2}{n+1}\right)_{n \ge 2^{l+1}}$$ không giảm và các số hạng đều không dương vì hội tụ về $$0$$. Suy ra $$a_n \le \frac{4 c_l^2}{n+1}$$ với $$n \ge 2^{l+1}$$, tức là $$c_{l+1} \le 4 c_l^2$$ *(bản PDF gốc in nhầm thành $$c_{l+1}^2 \le 4 c_l^2$$)*. Từ đó suy ra dãy $$\bigl((4 c_l)^{2^{-l}}\bigr)_{l \ge 0}$$ không tăng và bị chặn trên bởi một số $$q \in (0, 1)$$ (do hầu hết các số hạng đều nhỏ hơn $$1$$). Vậy $$c_l \le q^{2^l}$$ với $$l$$ đủ lớn. Với mọi $$n$$ thỏa $$2^l \le n < 2^{l+1}$$, ta có $$a_n \le \frac{c_l}{n+1} \le q^{2^l} \le (\sqrt{q})^n$$, kéo theo $$\limsup_{n \to \infty} \sqrt[n]{a_n} \le \sqrt{q} < 1$$.

**Bổ đề 2.** Cho $$T$$ là một ánh xạ tuyến tính từ $$\mathbb{R}^n$$ vào chính nó. Giả sử $$\limsup_{n \to \infty} n \lVert T^{n+1} - T^n \rVert < 1/4$$. Khi đó $$\limsup_{n \to \infty} \lVert T^{n+1} - T^n \rVert^{1/n} < 1$$. Đặc biệt $$T^n$$ hội tụ theo chuẩn toán tử và $$T$$ bị chặn lũy thừa.

*Chứng minh.* Đặt $$a_n = \lVert T^{n+1} - T^n \rVert$$. Nhận xét rằng

$$
T^{k+m+1} - T^{k+m} = (T^{k+m+2} - T^{k+m+1}) - (T^{k+1} - T^k)(T^{m+1} - T^m),
$$

suy ra $$a_{k+m} \le a_{k+m+1} + a_k a_m$$. Do đó dãy $$(a_m)_{m \ge 0}$$ thỏa mãn giả thiết của Bổ đề 1 và kết luận của Bổ đề 2 được suy ra.

**Nhận xét.** 1. Định lý trên đúng cho toán tử $$T$$ trên một không gian định chuẩn $$X$$ bất kỳ (không cần hữu hạn chiều).

2. Hằng số $$1/4$$ trong Bổ đề 1 không thể thay bằng số lớn hơn vì dãy $$a_n = \frac{1}{4n}$$ thỏa mãn $$a_{k+m} - a_{k+m+1} \le a_k a_m$$ với mọi $$k, m \ge 1$$ nhưng không giảm theo hàm mũ.

3. Hằng số $$1/4$$ trong Bổ đề 2 không thể thay bằng số lớn hơn $$1/e$$. Xét toán tử $$(Tf)(x) = x f(x)$$ trên $$L^2([0, 1])$$: ta có $$\limsup_{n \to \infty} n \lVert T^{n+1} - T^n \rVert = 1/e$$ nhưng $$T^n$$ không hội tụ theo chuẩn toán tử. Câu hỏi liệu nói chung $$\limsup_{n \to \infty} n \lVert T^{n+1} - T^n \rVert < \infty$$ có suy ra $$T$$ bị chặn lũy thừa hay không vẫn đang mở.

**Ghi chú.** Đề bài bị in sai trong kỳ thi: thay vì điều kiện $$\lVert A^k - A^{k-1} \rVert \le \frac{1}{2002k}$$, đề gốc ghi $$\lVert A^k - A^{k-1} \rVert \le \frac{1}{2002n}$$. Nếu $$A = \begin{pmatrix} 1 & \varepsilon \\ 0 & 1 \end{pmatrix}$$ thì $$A^k = \begin{pmatrix} 1 & k\varepsilon \\ 0 & 1 \end{pmatrix}$$, do đó $$A^k - A^{k-1} = \begin{pmatrix} 0 & \varepsilon \\ 0 & 0 \end{pmatrix}$$, nên với $$\varepsilon$$ đủ nhỏ điều kiện được thỏa mãn dù dãy $$(\lVert A^k \rVert)$$ rõ ràng không bị chặn.
</details>

<p class="mp-credit">Nguồn: 9th IMC 2002, Warsaw, 19&ndash;25/7/2002, First Day, Problems và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
