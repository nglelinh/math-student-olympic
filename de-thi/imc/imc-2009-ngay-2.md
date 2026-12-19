---
layout: page
title: "IMC 2009, ngày thi thứ hai (25–30/7/2009, Budapest)"
lang: vi
permalink: /de-thi/imc/imc-2009-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2009, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 25–30/7/2009, Budapest, Hungary &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Trong không gian $$\mathbb{R}^3$$, cho đường thẳng $$\ell$$ và điểm $$P$$ cách $$\ell$$ một khoảng $$d > 0$$. Gọi $$S$$ là tập hợp các điểm $$X$$ mà khoảng cách từ $$X$$ tới $$\ell$$ không nhỏ hơn hai lần khoảng cách $$XP$$. Tính thể tích của $$S$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho hàm số $$f : \mathbb{R} \to \mathbb{R}$$ khả vi hai lần sao cho $$f(0) = 1$$, $$f'(0) = 0$$ và với mọi $$x \geqslant 0$$,

$$
f''(x) - 5f'(x) + 6f(x) \geqslant 0.
$$

Chứng minh rằng $$f(x) \geqslant 3e^{2x} - 2e^{3x}$$ với mọi $$x \in [0, \infty)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho hai ma trận phức vuông cỡ $$n$$ là $$A, B \in M_n(\mathbb{C})$$ thỏa mãn hệ thức

$$
A^2 B + BA^2 = 2ABA.
$$

Chứng minh tồn tại số nguyên dương $$k$$ để $$(AB - BA)^k = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho số nguyên tố $$p$$ và trường hữu hạn $$\mathbb{F}_p$$ các lớp đồng dư theo môđun $$p$$. Gọi $$W$$ là tập nhỏ nhất các đa thức trên $$\mathbb{F}_p$$ chứa hai đa thức $$x + 1$$ và $$x^{p-2} + x^{p-3} + \cdots + x^2 + 2x + 1$$, đồng thời đóng dưới phép toán lấy phần dư của $$h_1(h_2(x))$$ khi chia cho $$x^p - x$$ với mọi $$h_1, h_2 \in W$$.

Hỏi $$W$$ có bao nhiêu phần tử?
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Ký hiệu $$\mathbb{M}$$ là không gian các ma trận thực cỡ $$m \times p$$. Với mỗi không gian con $$S \subseteq \mathbb{M}$$, gọi $$\delta(S)$$ là số chiều của không gian sinh bởi toàn bộ các cột của mọi ma trận thuộc $$S$$.

Một không gian con $$T \subseteq \mathbb{M}$$ được gọi là *không gian ma trận phủ* nếu

$$
\bigcup_{A \in T,\, A \neq 0} \ker A = \mathbb{R}^p.
$$

Ta gọi $$T$$ là *tối tiểu* nếu nó không chứa bất kỳ không gian con thực sự nào cũng là không gian ma trận phủ.

(a) *(8 điểm)* Nếu $$T$$ là không gian ma trận phủ tối tiểu có $$\dim T = n$$, chứng minh rằng

$$
\delta(T) \leqslant \binom{n}{2}.
$$

(b) *(2 điểm)* Chứng minh rằng với mỗi số nguyên dương $$n$$, tồn tại $$m, p$$ và một không gian ma trận phủ tối tiểu $$T$$ thỏa mãn $$\dim T = n$$ và $$\delta(T) = \binom{n}{2}$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Chọn hệ trục tọa độ Đề-các sao cho $$\ell$$ là trục $$Oz$$ và $$P = (d, 0, 0)$$. Khi đó khoảng cách từ $$X = (x, y, z)$$ đến $$\ell$$ là $$\sqrt{x^2 + y^2}$$, còn $$PX = \sqrt{(x - d)^2 + y^2 + z^2}$$. Bình phương hai vế của bất đẳng thức điều kiện ta được

$$
\begin{aligned}
x^2 + y^2 &\geqslant 4\bigl((x - d)^2 + y^2 + z^2\bigr) \\
3x^2 - 8dx + 4d^2 + 3y^2 + 4z^2 &\leqslant 0 \\
3\left(x - \frac{4}{3}d\right)^2 + 3y^2 + 4z^2 &\leqslant \left(\frac{16}{3} - 4\right) d^2 = \frac{4}{3}d^2.
\end{aligned}
$$

Đặt $$x_1 = x - \frac{4}{3}d$$ (phép tịnh tiến không đổi thể tích), bất phương trình trở thành dạng chính tắc của một khối elipsoit đặc:

$$
\left(\frac{3x_1}{2d}\right)^2 + \left(\frac{3y}{2d}\right)^2 + \left(\frac{\sqrt{3}z}{d}\right)^2 \leqslant 1.
$$

Các bán trục của khối elipsoit lần lượt là $$\frac{2d}{3}$$, $$\frac{2d}{3}$$ và $$\frac{d}{\sqrt{3}}$$. Do đó thể tích của $$S$$ bằng

$$
\frac{4}{3}\pi \cdot \frac{2d}{3} \cdot \frac{2d}{3} \cdot \frac{d}{\sqrt{3}} = \frac{16\pi d^3}{27\sqrt{3}}.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Viết lại giả thiết dưới dạng

$$
\bigl(f''(x) - 2f'(x)\bigr) - 3\bigl(f'(x) - 2f(x)\bigr) \geqslant 0, \quad x \geqslant 0.
$$

Đặt $$g(x) = f'(x) - 2f(x)$$. Khi đó $$g'(x) - 3g(x) \geqslant 0$$ với mọi $$x \geqslant 0$$, hay tương đương $$(g(x)e^{-3x})' \geqslant 0$$. Do đó hàm $$g(x)e^{-3x}$$ không giảm trên $$[0, \infty)$$, suy ra

$$
g(x)e^{-3x} \geqslant g(0) = f'(0) - 2f(0) = -2,
$$

tức là

$$
f'(x) - 2f(x) \geqslant -2e^{3x}, \quad x \geqslant 0.
$$

Nhân hai vế với $$e^{-2x} > 0$$ ta có

$$
(f(x)e^{-2x})' \geqslant -2e^x \iff (f(x)e^{-2x} + 2e^x)' \geqslant 0.
$$

Vì vậy hàm $$f(x)e^{-2x} + 2e^x$$ không giảm trên $$[0, \infty)$$, dẫn đến

$$
f(x)e^{-2x} + 2e^x \geqslant f(0) + 2 = 3 \iff f(x) \geqslant 3e^{2x} - 2e^{3x}, \quad x \in [0, \infty).
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải 1.** Với ma trận $$A \in M_n(\mathbb{C})$$ cố định, xét toán tử tuyến tính $$\Delta : M_n(\mathbb{C}) \to M_n(\mathbb{C})$$ định nghĩa bởi $$\Delta X := AX - XA$$. Ta cần chứng minh $$\Delta B$$ lũy linh.

Điều kiện $$A^2 B + BA^2 = 2ABA$$ tương đương với

$$
\Delta^2 B = \Delta(\Delta B) = 0. \tag{1}
$$

Toán tử $$\Delta$$ là một phép đạo hàm (thỏa quy tắc Leibniz):

$$
\Delta(XY) = (\Delta X)Y + X(\Delta Y), \quad \forall X, Y \in M_n(\mathbb{C}).
$$

Bằng quy nạp theo $$k$$, với mọi $$X_1, \ldots, X_k \in M_n(\mathbb{C})$$ ta có

$$
\Delta(X_1 \cdots X_k) = (\Delta X_1) X_2 \cdots X_k + \cdots + X_1 \cdots X_{j-1}(\Delta X_j) X_{j+1} \cdots X_k + X_1 \cdots X_{k-1}(\Delta X_k). \tag{2}
$$

Áp dụng (1) và (2) liên tiếp thu được

$$
\Delta^k(B^k) = k!(\Delta B)^k, \quad \forall k \in \mathbb{N}. \tag{3}
$$

Vì thế chỉ cần chứng minh $$\Delta^n(B^n) = 0$$. Từ (3) và $$\Delta^2 B = 0$$, ta suy ra $$\Delta^{k+1}(B^k) = 0$$ với mọi $$k \in \mathbb{N}$$, và do đó

$$
\Delta^k(B^j) = 0, \quad \forall k, j \in \mathbb{N},\ j < k. \tag{4}
$$

Theo định lý Cayley–Hamilton, tồn tại các số phức $$\alpha_0, \ldots, \alpha_{n-1}$$ sao cho

$$
B^n = \alpha_0 I + \alpha_1 B + \cdots + \alpha_{n-1} B^{n-1}.
$$

Tác động $$\Delta^n$$ lên hai vế và áp dụng (4), ta nhận được $$\Delta^n(B^n) = 0$$, suy ra $$(\Delta B)^n = 0$$.

**Lời giải 2.** Đặt $$X = AB - BA$$. Do giả thiết nên $$X$$ giao hoán với $$A$$:

$$
AX - XA = (A^2 B - ABA) - (ABA - BA^2) = A^2 B + BA^2 - 2ABA = 0.
$$

Vì vậy với mọi số nguyên $$m \geqslant 0$$,

$$
X^{m+1} = X^m(AB - BA) = AX^m B - X^m BA.
$$

Lấy vết cả hai vế và dùng tính chất $$\operatorname{tr}(UV) = \operatorname{tr}(VU)$$:

$$
\operatorname{tr}(X^{m+1}) = \operatorname{tr}\bigl(A(X^m B)\bigr) - \operatorname{tr}\bigl((X^m B)A\bigr) = 0.
$$

Do tổng lũy thừa bậc $$1, 2, \ldots, n$$ của các giá trị riêng của $$X$$ đều bằng $$0$$, theo các đồng nhất thức Newton mọi giá trị riêng của $$X$$ đều bằng $$0$$. Vậy $$X$$ là ma trận lũy linh.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Cả hai đa thức ban đầu đều cảm sinh song ánh trên $$\mathbb{F}_p$$: $$f_1(x) = x + 1$$ là chu trình $$0 \to 1 \to 2 \to \cdots \to (p - 1) \to 0$$, còn $$f_2(x) = x^{p-2} + x^{p-3} + \cdots + x^2 + 2x + 1$$ là phép chuyển vị $$0 \leftrightarrow 1$$ (thật vậy, theo định lý Fermat nhỏ, $$f_2(x) = \frac{x^{p-1} - 1}{x - 1} + x$$ cho $$f_2(0) = 1$$, $$f_2(1) = (p - 1) + 1 \equiv 0$$ và $$f_2(x) = x$$ với mọi $$x \notin \{0, 1\}$$).

Hợp thành của các song ánh là một song ánh, và việc lấy phần dư khi chia cho $$x^p - x$$ giữ nguyên giá trị đa thức tại mọi điểm của $$\mathbb{F}_p$$. Mặt khác, $$f_1^k \circ f_2 \circ f_1^{p-k}$$ chính là phép chuyển vị kề nhau $$k \leftrightarrow k + 1$$ (theo môđun $$p$$), mà các phép chuyển vị kề nhau sinh ra toàn bộ nhóm đối xứng $$S_p$$. Do đó mọi hoán vị của $$\mathbb{F}_p$$ đều được biểu diễn bởi ít nhất một đa thức trong $$W$$.

Lại vì $$W$$ chỉ chứa các đa thức có bậc không vượt quá $$p - 1$$, nên hai đa thức phân biệt trong $$W$$ không thể cảm sinh cùng một ánh xạ trên $$\mathbb{F}_p$$. Suy ra $$W$$ có đúng $$p!$$ phần tử.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải 1.** (a) Ta sẽ phân tích không gian $$T = Z_0 \oplus Z_1 \oplus \cdots$$ tương ứng với phân tích không gian cột $$W_0 \oplus W_1 \oplus \cdots$$ sao cho $$\dim W_0 \leqslant n - 1$$, $$\dim W_1 \leqslant n - 2$$, v.v.

Trước hết, ta chứng minh khẳng định: *trong mọi không gian ma trận phủ $$S$$, tồn tại $$A \in S$$ sao cho $$\operatorname{rk} A \leqslant \dim S - 1$$.*

Lấy một không gian con phủ tối tiểu $$S_0 \subseteq S$$ có số chiều $$s = \dim S_0$$, và chọn một không gian con $$S' \subset S_0$$ có số chiều $$s - 1$$. Vì $$S_0$$ tối tiểu nên $$S'$$ không phủ, tồn tại $$u \in \mathbb{R}^p$$ sao cho $$Bu \neq 0$$ với mọi $$0 \neq B \in S'$$. Đặt $$V = S'(u)$$; theo định lý hạng – số không thì $$\dim V = s - 1$$. Do $$S_0$$ phủ nên tồn tại $$A \in S_0 \setminus S'$$ thỏa $$Au = 0$$. Ta chứng minh $$\operatorname{Im} A \subseteq V$$.

Nếu ngược lại tồn tại $$v \in \mathbb{R}^p$$ để $$Av \notin V$$, xét họ ánh xạ tuyến tính $$f_\alpha : S_0 \to \mathbb{R}^m$$ xác định bởi

$$
f_\alpha(\tau + \beta A) = \tau(u + \alpha v) + \beta Av \quad (\tau \in S',\ \beta \in \mathbb{R}).
$$

Khi $$\alpha = 0$$, $$\operatorname{rk} f_0 = s = \dim S_0$$, nên một định thức con cỡ $$s \times s$$ của ma trận biểu diễn $$f_0$$ khác $$0$$. Định thức con tương ứng của $$f_\alpha$$ là đa thức khác không theo $$\alpha$$, vì thế với mọi $$\alpha$$ trừ hữu hạn giá trị ta có $$\operatorname{rk} f_\alpha = s$$, tức $$\ker f_\alpha = \{0\}$$. Chọn một $$\alpha \neq 0$$ như vậy, khi đó với mọi $$(\tau, \beta) \neq (0, 0)$$ thì

$$
0 \neq \tau(u + \alpha v) + \beta Av = (\tau + \alpha^{-1}\beta A)(u + \alpha v),
$$

mâu thuẫn với việc $$S_0$$ là không gian phủ. Vậy $$\operatorname{Im} A \subseteq V$$, suy ra $$\operatorname{rk} A \leqslant s - 1 \leqslant \dim S - 1$$.

Trở lại không gian phủ tối tiểu $$T$$ với $$\dim T = n$$. Chọn $$A \in T$$ sao cho $$W_0 = \operatorname{Im} A$$ có $$w_0 = \dim W_0 \leqslant n - 1$$. Đặt $$Z_0 = \{B \in T : \operatorname{Im} B \subseteq W_0\}$$ và $$t_0 = \dim Z_0 \geqslant 1$$. Nếu $$T = Z_0$$ thì $$\delta(T) \leqslant w_0 \leqslant n - 1$$, xong. Nếu không, viết $$T = Z_0 \oplus T_1$$, $$\mathbb{R}^m = W_0 \oplus V_1$$ và gọi $$\pi_1 : \mathbb{R}^m \to \mathbb{R}^m$$ là phép chiếu lên $$V_1$$. Khi đó

$$
T_1^\sharp = \{\pi_1 \tau_1 : \tau_1 \in T_1\}
$$

đẳng cấu với $$T_1$$ (nên $$\dim T_1^\sharp = n - t_0$$) và $$\delta(T) = w_0 + \delta(T_1^\sharp)$$.

Ta chứng minh $$T_1^\sharp$$ cũng là một không gian ma trận phủ. Giả sử ngược lại, tồn tại $$v_1 \in \mathbb{R}^p$$ sao cho $$\pi_1 \tau_1(v_1) \neq 0$$ với mọi $$0 \neq \tau_1 \in T_1$$. Vì $$T$$ tối tiểu nên $$Z_0$$ không phủ, tồn tại $$u_1 \in \mathbb{R}^p$$ sao cho $$\tau_0(u_1) \neq 0$$ với mọi $$0 \neq \tau_0 \in Z_0$$. Xét hai họ ánh xạ $$g_\alpha : Z_0 \to W_0$$, $$\tau_0 \mapsto \tau_0(u_1 + \alpha v_1)$$ và $$h_\beta : T_1 \to V_1$$, $$\tau_1 \mapsto \pi_1(\tau_1(v_1 + \beta u_1))$$. Ta có $$\operatorname{rk} g_0 = t_0$$ và $$\operatorname{rk} h_0 = n - t_0$$, do đó theo cùng lập luận định thức con như trên, với mọi $$\alpha \neq 0$$ trừ hữu hạn giá trị thì cả $$g_\alpha$$ và $$h_{\alpha^{-1}}$$ đều đơn ánh. Chọn một $$\alpha$$ như vậy và giả sử $$(\tau_0 + \tau_1)(u_1 + \alpha v_1) = 0$$. Tác động $$\pi_1$$ hai vế thu được $$\pi_1(\tau_1(u_1 + \alpha v_1)) = 0$$, suy ra $$\tau_1 = 0$$, rồi từ $$g_\alpha(\tau_0) = 0$$ suy ra $$\tau_0 = 0$$. Điều này mâu thuẫn vì $$T$$ phủ.

Áp dụng lặp lại quá trình cho $$T_1^\sharp$$, rồi $$T_2^\sharp$$, ... ta được dãy $$w_0 \leqslant n - 1$$, $$w_1 \leqslant n - t_0 - 1 \leqslant n - 2$$, ..., do đó

$$
\delta(T) = w_0 + \delta(T_1^\sharp) = w_0 + w_1 + \delta(T_2^\sharp) = \cdots \leqslant (n - 1) + (n - 2) + \cdots + 1 = \binom{n}{2}.
$$

(b) Với mỗi $$n \geqslant 1$$, xét không gian các ma trận cỡ $$\binom{n}{2} \times n$$ có hàng đánh chỉ số bởi các cặp $$(i, j)$$ thỏa $$1 \leqslant i < j \leqslant n$$. Với mỗi $$u = (u_1, \ldots, u_n) \in \mathbb{R}^n$$, định nghĩa ma trận $$A(u)$$ bởi

$$
(A(u))_{(i,j), k} = \begin{cases}
u_i, & k = j, \\
-u_j, & k = i, \\
0, & \text{ngược lại.}
\end{cases}
$$

Dễ kiểm tra $$\ker A(u) = \mathbb{R} \cdot u$$ với mọi $$u \neq 0$$, nên $$S = \{A(u) : u \in \mathbb{R}^n\}$$ là không gian ma trận phủ tối tiểu có $$\dim S = n$$. Hơn nữa, với mỗi $$1 \leqslant i < j \leqslant n$$, cột thứ $$j$$ của $$A(e_i)$$ đúng là vectơ cơ sở chính tắc ứng với chỉ số $$(i, j)$$ trong $$\mathbb{R}^{\binom{n}{2}}$$. Suy ra $$\delta(S) = \binom{n}{2}$$.

**Lời giải 2.** (cho phần a)

Đặt $$X = \mathbb{R}^p$$, $$Y = \mathbb{R}^m$$. Với mỗi $$x \in X$$, gọi $$\mu_x : T \to Y$$ là ánh xạ $$\tau \mapsto \tau(x)$$. Do $$T$$ phủ nên $$\dim \ker \mu_x > 0$$ với mọi $$x \in X$$. Đặt $$U = \{x \in X : \dim \ker \mu_x = 1\}$$.

Đặt $$T_1 = \operatorname{span}\{\ker \mu_x : x \in U\}$$. Ta có $$T_1 = T$$: nếu ngược lại, chọn không gian con $$T' \subset T$$ số chiều $$n - 1$$ chứa $$T_1$$. Khi đó với $$x \in U$$ thì $$(\ker \mu_x) \cap T' = \ker \mu_x \neq \{0\}$$; với $$x \notin U$$ thì $$\dim \ker \mu_x \geqslant 2$$ nên bằng công thức số chiều $$(\ker \mu_x) \cap T' \neq \{0\}$$. Vậy $$T'$$ cũng là không gian phủ, trái tính tối tiểu của $$T$$.

Chọn $$x_1, \ldots, x_n \in U$$ và $$\tau_1, \ldots, \tau_n \in T$$ sao cho $$\ker \mu_{x_i} = \mathbb{R}\tau_i$$ và $$\{\tau_1, \ldots, \tau_n\}$$ là cơ sở của $$T$$. Bổ sung thành hệ sinh $$x_1, \ldots, x_d$$ của $$X$$ và đặt $$y_{ij} = \tau_i(x_j)$$. Các vectơ $$y_{ij}$$ sinh không gian cột của $$T$$, đồng thời $$y_{ii} = 0$$.

Ta chỉ cần chứng minh mọi $$y_{ij}$$ với $$i < j$$ là tổ hợp tuyến tính của $$y_{ki}$$ ($$k = 1, \ldots, n$$); khi đó $$\{y_{ij} : i > j\}$$ đã đủ sinh không gian cột của $$T$$, suy ra $$\delta(T) \leqslant \binom{n}{2}$$. Điều này theo từ bổ đề:

*Bổ đề.* Với mọi $$x_0 \in U$$, $$0 \neq \tau_0 \in \ker \mu_{x_0}$$ và $$x \in X$$, tồn tại $$\tau \in T$$ sao cho $$\tau_0(x) = \tau(x_0)$$.

*Chứng minh.* Vì $$\operatorname{rk} \mu_{x_0} = n - 1$$, với $$\varepsilon$$ đủ nhỏ thì $$\operatorname{rk} \mu_{x_0 + \varepsilon x} = n - 1$$. Do đó có một hàm hữu tỉ $$\tau(\varepsilon) \in T$$ với $$\tau(0) = \tau_0$$ thỏa $$\mu_{x_0 + \varepsilon x}(\tau(\varepsilon)) = 0$$. Lấy đạo hàm tại $$\varepsilon = 0$$ ta được $$\mu_{x_0}(\tau'(0)) + \mu_x(\tau_0) = 0$$, nên $$\tau = -\tau'(0)$$ thỏa yêu cầu.
</details>

<p class="mp-credit">Nguồn: IMC 2009, Budapest, Hungary, Day 2, July 25–30, 2009, Problems and Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
