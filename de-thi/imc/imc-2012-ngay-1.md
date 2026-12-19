---
layout: page
title: "IMC 2012, ngày thi thứ nhất (28/7/2012)"
lang: vi
permalink: /de-thi/imc/imc-2012-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2012, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 28/7/2012 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Với mỗi số nguyên dương $$n$$, gọi $$p(n)$$ là số cách biểu diễn $$n$$ thành tổng các số nguyên dương (không phân biệt thứ tự). Chẳng hạn, $$p(4) = 5$$ vì

$$
4 = 3 + 1 = 2 + 2 = 2 + 1 + 1 = 1 + 1 + 1 + 1.
$$

Quy ước thêm $$p(0) = 1$$.

Chứng minh rằng $$p(n) - p(n - 1)$$ bằng số cách biểu diễn $$n$$ thành tổng các số nguyên mà mỗi số hạng đều lớn hơn hẳn $$1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho trước số nguyên dương $$n$$. Xác định hạng nhỏ nhất có thể của một ma trận thực cỡ $$n \times n$$ có tất cả các phần tử trên đường chéo chính bằng $$0$$ và tất cả các phần tử ngoài đường chéo chính đều là số thực dương.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho số nguyên $$n > 1$$, gọi $$S_n$$ là nhóm các hoán vị của các số $$1, 2, \ldots, n$$. Hai người chơi $$A$$ và $$B$$ chơi trò chơi sau: lần lượt từng người chọn một phần tử của nhóm $$S_n$$. Không được phép chọn lại phần tử đã được chọn trước đó. Trò chơi kết thúc khi các phần tử đã chọn sinh ra toàn bộ nhóm $$S_n$$. Người đi nước cuối cùng thua cuộc. $$A$$ đi trước. Hỏi người chơi nào có chiến lược thắng?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số khả vi liên tục thỏa mãn $$f'(t) > f(f(t))$$ với mọi $$t \in \mathbb{R}$$. Chứng minh rằng $$f(f(f(t))) \le 0$$ với mọi $$t \ge 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$a$$ là một số hữu tỉ và $$n$$ là một số nguyên dương. Chứng minh rằng đa thức

$$
X^{2^n}(X + a)^{2^n} + 1
$$

bất khả quy trong vành $$\mathbb{Q}[X]$$ các đa thức hệ số hữu tỉ.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Fedor Duzhin, Đại học Công nghệ Nanyang.*

**Lời giải 1.** Khẳng định đúng với $$n = 1$$ vì $$p(0) = p(1) = 1$$ và phân hoạch duy nhất của $$1$$ có chứa số hạng $$1$$. Trong phần còn lại ta giả sử $$n \ge 2$$.

Gọi $$P_n = \{(a_1, \ldots, a_k) : k \in \mathbb{N},\, a_1 \ge \cdots \ge a_k,\, a_1 + \cdots + a_k = n\}$$ là tập các phân hoạch của $$n$$, và $$Q_n = \{(a_1, \ldots, a_k) \in P_n : a_k = 1\}$$ là tập các phân hoạch của $$n$$ có chứa số hạng $$1$$. Tập các phân hoạch của $$n$$ không chứa số hạng $$1$$ là $$P_n \setminus Q_n$$. Ta cần chứng minh $$\lvert P_n \setminus Q_n \rvert = \lvert P_n \rvert - \lvert P_{n-1} \rvert$$.

Định nghĩa ánh xạ $$\phi : P_{n-1} \to Q_n$$ bởi

$$
\phi(a_1, \ldots, a_k) = (a_1, \ldots, a_k, 1).
$$

Đây là một phân hoạch của $$n$$ có chứa số hạng $$1$$ (nên $$\phi(a_1, \ldots, a_k) \in Q_n$$). Hơn nữa, mỗi phân hoạch $$(a_1, \ldots, a_k, 1) \in Q_n$$ xác định duy nhất $$(a_1, \ldots, a_k) \in P_{n-1}$$. Do đó $$\phi$$ là một song ánh giữa $$P_{n-1}$$ và $$Q_n$$, suy ra $$\lvert P_{n-1} \rvert = \lvert Q_n \rvert$$. Vì $$Q_n \subset P_n$$, ta có

$$
\lvert P_n \setminus Q_n \rvert = \lvert P_n \rvert - \lvert Q_n \rvert = \lvert P_n \rvert - \lvert P_{n-1} \rvert = p(n) - p(n - 1).
$$

**Lời giải 2 (phác thảo).** Ký hiệu $$q(n)$$ là số phân hoạch của $$n$$ không chứa số hạng $$1$$ (với $$q(0) = 1$$ ứng với tổng rỗng), và xét các hàm sinh

$$
F(x) = \sum_{n=0}^{\infty} p(n) x^n \qquad \text{và} \qquad G(x) = \sum_{n=0}^{\infty} q(n) x^n.
$$

Vì $$q(n) \le p(n) < 2^n$$, hai chuỗi này hội tụ trên khoảng $$\lvert x \rvert < \frac{1}{2}$$, và giá trị của hàm xác định duy nhất các hệ số. Theo lập luận của Euler,

$$
F(x) = \sum_{n=0}^{\infty} p(n) x^n = \prod_{k=1}^{\infty} (1 + x^k + x^{2k} + \cdots) = \prod_{k=1}^{\infty} \frac{1}{1 - x^k}
$$

và

$$
G(x) = \sum_{n=0}^{\infty} q(n) x^n = \prod_{k=2}^{\infty} (1 + x^k + x^{2k} + \cdots) = \prod_{k=2}^{\infty} \frac{1}{1 - x^k}.
$$

Do đó $$G(x) = (1 - x)F(x)$$. Đồng nhất hệ số của $$x^n$$ ở hai vế ta thu được $$q(n) = p(n) - p(n - 1)$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Ilya Bogdanov và Grigoriy Chelnokov, MIPT, Moscow.*

**Lời giải.** Với $$n = 1$$, ma trận duy nhất là $$(0)$$ có hạng $$0$$. Với $$n = 2$$, định thức của ma trận như vậy luôn âm, nên hạng bằng $$2$$. Ta chứng minh với mọi $$n \ge 3$$, hạng nhỏ nhất là $$3$$.

Chú ý rằng ba hàng đầu tiên luôn độc lập tuyến tính. Giả sử một tổ hợp tuyến tính của chúng với các hệ số $$c_1, c_2, c_3$$ bằng vectơ không. Từ cột thứ nhất suy ra $$c_2$$ và $$c_3$$ trái dấu hoặc cùng bằng $$0$$. Điều tương tự đúng cho các cặp $$(c_1, c_2)$$ và $$(c_1, c_3)$$. Do đó $$c_1 = c_2 = c_3 = 0$$.

Còn lại ta chỉ ra một ví dụ ma trận có hạng (không quá) $$3$$. Chẳng hạn, ma trận

$$
\begin{pmatrix}
0^2 & 1^2 & 2^2 & \cdots & (n-1)^2 \\
(-1)^2 & 0^2 & 1^2 & \cdots & (n-2)^2 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
(-n+1)^2 & (-n+2)^2 & (-n+3)^2 & \cdots & 0^2
\end{pmatrix} = \bigl((i - j)^2\bigr)_{i,j=1}^n
$$

$$
= \begin{pmatrix} 1^2 \\ 2^2 \\ \vdots \\ n^2 \end{pmatrix} (1, 1, \ldots, 1) - 2 \begin{pmatrix} 1 \\ 2 \\ \vdots \\ n \end{pmatrix} (1, 2, \ldots, n) + \begin{pmatrix} 1 \\ 1 \\ \vdots \\ 1 \end{pmatrix} (1^2, 2^2, \ldots, n^2)
$$

là tổng của ba ma trận hạng $$1$$, nên hạng của nó không vượt quá $$3$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải.** Người chơi $$A$$ thắng với $$n = 2$$ (chọn phần tử đơn vị) và với $$n = 3$$ (chọn một chu trình độ dài $$3$$).

Ta chứng minh người chơi $$B$$ có chiến lược thắng với mọi $$n \ge 4$$. Xét thời điểm mà mọi nước đi hợp lệ tiếp theo đều thua ngay lập tức, và gọi $$H$$ là nhóm con sinh bởi các phần tử đã được chọn. Nếu còn phần tử nào thuộc $$H$$ chưa được chọn thì chọn nó sẽ không thua ngay, do đó mọi phần tử của $$H$$ đều đã được chọn. Vì $$H$$ cùng với bất kỳ phần tử nào ngoài $$H$$ đều sinh ra $$S_n$$, nên $$H$$ là một nhóm con cực đại của $$S_n$$.

Nếu $$\lvert H \rvert$$ chẵn, thì người đi tiếp theo là $$A$$, nên $$B$$ thắng. Ký hiệu $$n_i$$ là cấp của nhóm con sinh bởi $$i$$ phần tử đầu tiên được chọn; khi đó $$n_1 \mid n_2 \mid n_3 \mid \cdots$$. Ta chỉ ra rằng $$B$$ có thể đảm bảo $$n_2$$ chẵn và $$n_2 < n!$$; khi đó $$\lvert H \rvert$$ sẽ chẵn và $$A$$ buộc phải đi nước cuối cùng (thua cuộc).

Gọi $$g$$ là phần tử $$A$$ chọn ở nước đi đầu tiên.

- Nếu cấp $$n_1$$ của $$g$$ là chẵn, $$B$$ chỉ cần chọn phép đồng nhất $$\mathrm{id}$$; khi đó $$n_2 = n_1$$ chẵn và $$n_2 = n_1 < n!$$.
- Nếu $$n_1$$ lẻ, thì $$g$$ là tích các chu trình rời nhau độ dài lẻ, nên $$g$$ là hoán vị chẵn. Khi đó $$B$$ chọn hoán vị $$h = (1, 2)(3, 4)$$, cũng là một hoán vị chẵn khác. Vì $$g$$ và $$h$$ đều thuộc nhóm thay phiên $$A_n$$ nên chúng không thể sinh ra toàn bộ $$S_n$$. Hơn nữa $$h$$ có cấp $$2$$, nên $$2 \mid n_2$$.

**Nhận xét.** Với $$n \ge 4$$, mọi nhóm con có cấp lẻ đều nằm trong $$A_n$$ (mà $$A_n$$ có cấp chẵn). Do đó mọi nhóm con cực đại đều có cấp chẵn và $$B$$ không bao giờ bị ép thua.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Tomáš Bárta, Đại học Charles, Prague.*

**Lời giải.**

**Bổ đề 1.** Hoặc $$\lim_{t \to +\infty} f(t)$$ không tồn tại, hoặc $$\lim_{t \to +\infty} f(t) \ne +\infty$$.

*Chứng minh.* Giả sử giới hạn bằng $$+\infty$$. Khi đó tồn tại $$T_1 > 0$$ sao cho với mọi $$t > T_1$$ ta có $$f(t) > 2$$. Tồn tại $$T_2 > 0$$ sao cho $$f(t) > T_1$$ với mọi $$t > T_2$$. Suy ra $$f'(t) > f(f(t)) > 2$$ với $$t > T_2$$. Do đó tồn tại $$T_3 > 0$$ sao cho $$f(t) > t$$ với mọi $$t > T_3$$. Khi đó $$f'(t) > f(f(t)) > f(t)$$, tức $$\frac{f'(t)}{f(t)} > 1$$; lấy tích phân ta được $$\ln f(t) - \ln T_3 > t - T_3$$, hay $$f(t) > T_3 e^{t - T_3}$$ với mọi $$t > T_3$$. Tiếp theo, $$f'(t) > f(f(t)) > T_3 e^{f(t) - T_3}$$, suy ra $$f'(t) e^{-f(t)} > T_3 e^{-T_3}$$. Lấy tích phân từ $$T_3$$ đến $$t$$ ta thu được

$$
e^{-f(T_3)} - e^{-f(t)} > (t - T_3) T_3 e^{-T_3}.
$$

Vế phải tiến ra $$+\infty$$ khi $$t \to +\infty$$, còn vế trái bị chặn trên, mâu thuẫn.

**Bổ đề 2.** Với mọi $$t > 0$$ ta có $$f(t) < t$$.

*Chứng minh.* Theo Bổ đề 1, tồn tại các số thực dương $$t$$ sao cho $$f(t) < t$$. Do đó nếu khẳng định sai thì tồn tại $$t_0 > 0$$ sao cho $$f(t_0) = t_0$$.

- *Trường hợp I:* Tồn tại $$t \ge t_0$$ sao cho $$f(t) < t_0$$. Đặt $$T = \inf\{t \ge t_0 : f(t) < t_0\}$$. Do tính liên tục của $$f$$, $$f(T) = t_0$$. Khi đó $$f'(T) > f(f(T)) = f(t_0) = t_0 > 0$$. Điều này suy ra $$f > f(T) = t_0$$ trong một lân cận phải của $$T$$, mâu thuẫn với định nghĩa của $$T$$.
- *Trường hợp II:* $$f(t) \ge t_0$$ với mọi $$t \ge t_0$$. Khi đó $$f'(t) > f(f(t)) \ge t_0 > 0$$ trên $$(t_0, \infty)$$, nên $$\lim_{t \to +\infty} f(t) = +\infty$$, mâu thuẫn với Bổ đề 1.

**Bổ đề 3.** (a) Nếu $$f(s_1) > 0$$ và $$f(s_2) \ge s_1$$, thì $$f(s) > s_1$$ với mọi $$s > s_2$$.

(b) Đặc biệt, nếu $$s_1 \le 0$$ và $$f(s_1) > 0$$, thì $$f(s) > s_1$$ với mọi $$s > s_1$$.

*Chứng minh.* Giả sử tồn tại $$s > s_2$$ sao cho $$f(s) \le s_1$$ và đặt $$S = \inf\{s > s_2 : f(s) \le s_1\}$$. Do liên tục ta có $$f(S) = s_1$$. Tương tự Bổ đề 2, $$f'(S) > f(f(S)) = f(s_1) > 0$$. Nếu $$S > s_2$$ thì trong một lân cận trái của $$S$$ có $$f < s_1$$, mâu thuẫn với định nghĩa của $$S$$. Nếu $$S = s_2$$ thì trong một lân cận phải của $$s_2$$ có $$f > s_1$$, cũng mâu thuẫn. Phần (b) suy ra trực tiếp bằng cách lấy $$s_2 = s_1$$.

Với các bổ đề trên, ta chứng minh bằng phản chứng. Giả sử tồn tại $$t_0 > 0$$ sao cho $$f(f(f(t_0))) > 0$$. Đặt $$t_1 = f(t_0)$$, $$t_2 = f(t_1)$$ và $$t_3 = f(t_2) > 0$$. Ta chứng minh $$0 < t_3 < t_2 < t_1 < t_0$$. Theo Bổ đề 2, chỉ cần chứng minh $$t_1 > 0$$ và $$t_2 > 0$$.

- Nếu $$t_1 < 0$$, thì $$f(t_1) \le 0$$ (vì nếu $$f(t_1) > 0$$ thì áp dụng Bổ đề 3(b) với $$s_1 = t_1$$ cho $$f(t_0) > t_1$$, mâu thuẫn).
- Nếu $$t_1 = 0$$, thì $$f(t_1) \le 0$$ theo Bổ đề 2 và tính liên tục của $$f$$.

Vậy nếu $$t_1 \le 0$$ thì $$t_2 \le 0$$. Nếu $$t_2 = 0$$ thì $$f(t_2) \le 0$$ (mâu thuẫn vì $$f(t_2) = t_3 > 0$$). Nếu $$t_2 < 0$$ thì theo Bổ đề 3(b) ta có $$f(t_0) > t_2$$, tức $$t_1 > t_2$$; áp dụng Bổ đề 3(a) cho $$f(t_1) > t_2$$, mâu thuẫn. Do đó $$0 < t_3 < t_2 < t_1 < t_0$$.

Theo Bổ đề 3(a) (với $$f(t_1) > 0$$, $$f(t_0) \ge t_1$$), ta có $$f(t) > t_1$$ với mọi $$t > t_0$$, và tương tự $$f(t) > t_2$$ với mọi $$t > t_1$$. Suy ra với mọi $$t > t_0$$ ta có $$f'(t) > f(f(t)) > t_2 > 0$$, nên $$\lim_{t \to +\infty} f(t) = +\infty$$, mâu thuẫn với Bổ đề 1. Vậy $$f(f(f(t))) \le 0$$ với mọi $$t > 0$$. Với $$t = 0$$, bất đẳng thức suy ra nhờ tính liên tục của $$f$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Vincent Jugé, École Polytechnique, Paris.*

**Lời giải.** Trước hết xét trường hợp $$a = 0$$. Các nghiệm của $$X^{2^{n+1}} + 1$$ chính là tất cả các căn nguyên thủy bậc $$2^{n+2}$$ của đơn vị, tức là $$e^{2\pi i k / 2^{n+2}}$$ với $$k = 1, 3, 5, \ldots, 2^{n+2} - 1$$ lẻ. Đây là một đa thức cyclotomic, nên bất khả quy trong $$\mathbb{Q}[X]$$.

Bây giờ giả sử $$a \ne 0$$ và đa thức đã cho khả quy. Đặt $$X = Y - \frac{a}{2}$$, ta thu được đa thức

$$
\left(Y - \frac{a}{2}\right)^{2^n}\left(Y + \frac{a}{2}\right)^{2^n} + 1 = \left(Y^2 - \frac{a^2}{4}\right)^{2^n} + 1.
$$

Đây lại là một đa thức cyclotomic theo biến $$Z = Y^2 - \frac{a^2}{4}$$, và do đó nó không chia hết cho bất kỳ đa thức nào theo $$Y^2$$ với hệ số hữu tỉ. Ta phân tích đa thức này thành tích các đa thức monic bất khả quy theo $$Y$$ với các bội thích hợp:

$$
\left(Y^2 - \frac{a^2}{4}\right)^{2^n} + 1 = \prod_{i=1}^r f_i(Y)^{m_i}, \qquad f_i \text{ monic, bất khả quy, đôi một phân biệt.}
$$

Vì vế trái là một đa thức theo $$Y^2$$, ta có $$\prod_i f_i(Y)^{m_i} = \prod_i f_i(-Y)^{m_i}$$. Theo lập luận trên, không có $$f_i$$ nào là đa thức theo $$Y^2$$, tức là $$f_i(-Y) \ne f_i(Y)$$. Do đó với mỗi $$i$$ tồn tại $$i' \ne i$$ sao cho $$f_i(-Y) = \pm f_{i'}(Y)$$. Đặc biệt, $$r$$ chẵn và các nhân tử bất khả quy $$f_i$$ chia thành từng cặp. Đánh số lại sao cho $$f_1, \ldots, f_{r/2}$$ thuộc các cặp khác nhau và $$f_{i + r/2}(-Y) = \pm f_i(Y)$$. Xét đa thức

$$
f(Y) = \prod_{i=1}^{r/2} f_i(Y)^{m_i}.
$$

Đa thức này monic bậc $$2^n$$ và $$\bigl(Y^2 - \frac{a^2}{4}\bigr)^{2^n} + 1 = f(Y) f(-Y)$$. Viết $$f(Y) = Y^{2^n} + \cdots + b$$ với $$b = f(0) \in \mathbb{Q}$$. So sánh hệ số tự do, ta được $$\bigl(\frac{a}{2}\bigr)^{2^{n+1}} + 1 = b^2$$. Đặt $$c = \bigl(\frac{a}{2}\bigr)^{2^{n-1}}$$. Đây là một số hữu tỉ khác không thỏa mãn $$c^4 + 1 = b^2$$.

Còn lại cần chứng minh phương trình $$c^4 + 1 = b^2$$ không có nghiệm hữu tỉ $$c, b \in \mathbb{Q}$$ với $$c \ne 0$$. Giả sử tồn tại nghiệm; không mất tính tổng quát giả sử $$c, b > 0$$. Viết $$c = \frac{u}{v}$$ với $$u, v$$ nguyên dương nguyên tố cùng nhau. Khi đó $$u^4 + v^4 = (bv^2)^2$$. Đặt $$w = bv^2$$; đây cũng là một số nguyên dương. Ta chứng minh tập $$\mathcal{T} = \{(u, v, w) \in \mathbb{N}^3 \mid u^4 + v^4 = w^2 \text{ và } u, v, w \ge 1\}$$ là rỗng.

Giả sử ngược lại và chọn bộ ba $$(u, v, w) \in \mathcal{T}$$ có $$w$$ nhỏ nhất. Không mất tính tổng quát giả sử $$u$$ lẻ. Khi đó $$(u^2, v^2, w)$$ là một bộ ba Pythagoras nguyên thủy nên tồn tại các số nguyên nguyên tố cùng nhau $$d > e \ge 1$$ sao cho $$u^2 = d^2 - e^2$$, $$v^2 = 2de$$ và $$w = d^2 + e^2$$. Xét $$u^2 = d^2 - e^2$$ trong $$\mathbb{Z}/4\mathbb{Z}$$ suy ra $$d$$ lẻ và $$e$$ chẵn. Do đó có thể viết $$d = f^2$$ và $$e = 2g^2$$. Hơn nữa, vì $$u^2 + e^2 = d^2$$, bộ $$(u, e, d)$$ cũng là một bộ ba Pythagoras nguyên thủy: tồn tại các số nguyên nguyên tố cùng nhau $$h > i \ge 1$$ sao cho $$u = h^2 - i^2$$, $$e = 2hi = 2g^2$$ và $$d = h^2 + i^2$$. Một lần nữa ta viết $$h = k^2$$ và $$i = l^2$$, thu được $$f^2 = d = h^2 + i^2 = k^4 + l^4$$, nên $$(k, l, f) \in \mathcal{T}$$. Khi đó $$w > d^2 = f^4 \ge f$$ mâu thuẫn với tính nhỏ nhất của $$w$$.

**Nhận xét 1.** Ta cũng có thể dùng lý thuyết Galois. Đặt $$P(X) = X^{2^n}(X + a)^{2^n} + 1$$ và $$T(X) = X^{2^n} + 1$$. Với $$a \ne 0$$, gọi $$x$$ là một nghiệm phức bất kỳ của $$P(x) = 0$$. Khi đó $$\zeta = x(x + a)$$ thỏa mãn $$T(\zeta) = 0$$ nên là căn nguyên thủy bậc $$2^{n+1}$$ của đơn vị. Trường $$\mathbb{Q}[x]$$ là một mở rộng của $$\mathbb{Q}[\zeta]$$, với $$\dim_{\mathbb{Q}}(\mathbb{Q}[\zeta]) = 2^n$$. Vì $$\deg P = 2^{n+1}$$, đa thức $$P$$ khả quy khi và chỉ khi $$\mathbb{Q}[x] = \mathbb{Q}[\zeta]$$. Giả sử điều đó xảy ra, gọi $$S(X)$$ là đa thức tối tiểu của $$x$$ trên $$\mathbb{Q}$$. Khi đó $$\deg S = 2^n$$, và ta có thể đánh số các nghiệm của $$S$$ bằng các số lẻ trong $$I = \{1, 3, \ldots, 2^{n+1} - 1\}$$ sao cho $$S(X) = \prod_{k \in I}(X - x_k)$$ và $$x_k(x_k + a) = \zeta^k$$ (vì các tự đẳng cấu Galois của $$\mathbb{Q}[\zeta]$$ đưa $$\zeta$$ về $$\zeta^k$$). Khi đó

$$
S(X)S(-a - X) = \prod_{k \in I} (X - x_k)(-a - X - x_k) = (-1)^{\lvert I \rvert} \prod_{k \in I}\bigl(X(X + a) - \zeta^k\bigr) = T(X(X + a)) = P(X).
$$

Đặc biệt, $$P(-\frac{a}{2}) = S(-\frac{a}{2})^2$$, tức $$\bigl(\frac{a}{2}\bigr)^{2^{n+1}} + 1 = b^2$$ với $$b = S(-\frac{a}{2}) \in \mathbb{Q}$$. Do đó $$c = \bigl(\frac{a}{2}\bigr)^{2^{n-1}} \ne 0$$ và $$b \in \mathbb{Q}$$ thỏa mãn $$c^4 + 1 = b^2$$, mâu thuẫn như ở lời giải trên.

**Nhận xét 2.** Đã biết phương trình Diophantine $$x^4 + y^4 = z^2$$ chỉ có nghiệm tầm thường ($$x = 0$$ hoặc $$y = 0$$). Điều này suy ra ngay $$c^4 + 1 = b^2$$ không có nghiệm hữu tỉ với $$c \ne 0$$.
</details>

<p class="mp-credit">Nguồn: IMC 2012, Blagoevgrad, Bulgaria, Day 1, July 28, 2012, imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
