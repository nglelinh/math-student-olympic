---
layout: page
title: "IMC 2022, ngày thi thứ nhất (3/8/2022)"
lang: vi
permalink: /de-thi/imc/imc-2022-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2022, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 3/8/2022 &middot; 4 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 4 bài, đánh số từ 1 đến 4. Dưới đây là đề bài và lời giải chính thức của cả 4 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$f : [0, 1] \to (0, \infty)$$ là một hàm khả tích sao cho $$f(x) \cdot f(1 - x) = 1$$ với mọi $$x \in [0, 1]$$. Chứng minh rằng

$$
\int_0^1 f(x)\, dx \geqslant 1.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$n$$ là một số nguyên dương. Tìm tất cả các ma trận thực $$A$$ cỡ $$n \times n$$ chỉ có các giá trị riêng thực và thỏa mãn

$$
A + A^k = A^T
$$

với một số nguyên $$k \geqslant n$$ nào đó.

($$A^T$$ là ma trận chuyển vị của $$A$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$p$$ là một số nguyên tố. Một con bọ chét đang ở điểm $$0$$ trên trục số thực. Mỗi phút, con bọ chét có ba lựa chọn: đứng yên tại vị trí của nó, hoặc nhảy sang trái một đơn vị, hoặc nhảy sang phải một đơn vị. Sau $$p - 1$$ phút, nó muốn quay lại điểm $$0$$. Gọi $$f(p)$$ là số cách thực hiện việc này (ví dụ, $$f(3) = 3$$: nó có thể đứng yên ở $$0$$ suốt thời gian đó, hoặc nhảy sang trái rồi nhảy sang phải, hoặc nhảy sang phải rồi nhảy sang trái). Tìm $$f(p)$$ theo môđun $$p$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$n > 3$$ là một số nguyên. Gọi $$\Omega$$ là tập hợp tất cả các bộ ba phần tử phân biệt của $$\{1, 2, \ldots, n\}$$. Gọi $$m$$ là số màu nhỏ nhất đủ để tô màu $$\Omega$$ sao cho với mọi $$1 \leqslant a < b < c < d \leqslant n$$, hai bộ ba $$\{a, b, c\}$$ và $$\{b, c, d\}$$ có màu khác nhau. Chứng minh rằng

$$
\frac{1}{100} \log \log n \leqslant m \leqslant 100 \log \log n.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Mike Daas, Đại học Leiden.*

**Gợi ý:** Áp dụng bất đẳng thức AM–GM.

**Lời giải 1.** Theo bất đẳng thức AM–GM, ta có

$$
\begin{gathered}
f(x) + f(1 - x) \\
\geqslant 2\sqrt{f(x)f(1 - x)} = 2.
\end{gathered}
$$

Lấy tích phân trên đoạn $$[0, \frac{1}{2}]$$, ta được

$$
\begin{gathered}
\int_0^1 f(x)\, dx
= \int_0^{\frac{1}{2}} f(x)\, dx \\
{}+ \int_0^{\frac{1}{2}} f(1 - x)\, dx \\
= \int_0^{\frac{1}{2}} \bigl(f(x) + f(1 - x)\bigr)\, dx \\
\geqslant \int_0^{\frac{1}{2}} 2\, dx = 1.
\end{gathered}
$$

**Lời giải 2.** Từ điều kiện của bài toán, ta có

$$
\begin{gathered}
\int_0^1 f(x)\, dx = \int_0^1 f(1 - x)\, dx \\
= \int_0^1 \frac{1}{f(x)}\, dx
\end{gathered}
$$

và do đó, vì $$f$$ dương, điều cần chứng minh suy ra từ

$$
\begin{gathered}
\left(\int_0^1 f(x)\, dx\right)^2
= \int_0^1 f(x)\, dx \\
{}\cdot \int_0^1 \frac{1}{f(x)}\, dx \\
\geqslant \left(\int_0^1 1\, dx\right)^2 \geqslant 1
\end{gathered}
$$

theo bất đẳng thức Cauchy–Schwarz.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Camille Mau, Đại học Công nghệ Nanyang.*

**Gợi ý:** Xét các giá trị riêng của $$A$$.

**Lời giải 1.** Lấy chuyển vị của phương trình ma trận rồi thay vào, ta có

$$
\begin{aligned}
A^T + (A^T)^k &= A \\
\implies A + A^k + (A + A^k)^k &= A \\
\implies A^k\bigl(I + (I + A^{k-1})^k\bigr) &= 0.
\end{aligned}
$$

Do đó $$p(x) = x^k\bigl(1 + (1 + x^{k-1})^k\bigr)$$ là một đa thức triệt tiêu của $$A$$. Suy ra mọi giá trị riêng của $$A$$ đều là nghiệm của $$p$$ (có thể với số bội khác nhau). Chú ý rằng với mọi $$x \in \mathbb{R}$$ (điều này thấy được bằng cách xét các trường hợp $$k$$ chẵn và $$k$$ lẻ),

$$
(1 + x^{k-1})^k \geqslant 0,
$$

và ta kết luận rằng giá trị riêng duy nhất của $$A$$ là $$0$$ với số bội $$n$$.

Như vậy $$A$$ là ma trận lũy linh, và vì $$A$$ có cỡ $$n \times n$$ nên $$A^n = 0$$. Suy ra $$A^k = 0$$, và $$A = A^T$$. Do đó $$A$$ chỉ có thể là ma trận không: $$A$$ là ma trận thực đối xứng nên chéo hóa được bằng ma trận trực giao, và mọi giá trị riêng của nó đều bằng $$0$$.

**Nhận xét.** Khá dễ chứng minh rằng các giá trị riêng phải là nghiệm của mọi đa thức triệt tiêu. Nếu $$\lambda$$ là một giá trị riêng và $$v$$ là một vectơ riêng tương ứng, thì $$f(A)v = f(\lambda)v$$. Nếu $$f$$ triệt tiêu $$A$$, thì $$f(\lambda)v = 0$$, và vì $$v \neq 0$$ nên $$f(\lambda) = 0$$.

**Lời giải 2.** Nếu $$\lambda$$ là một giá trị riêng của $$A$$, thì $$\lambda + \lambda^k$$ là một giá trị riêng của $$A^T = A + A^k$$, do đó cũng là giá trị riêng của $$A$$. Bây giờ, nếu $$k$$ lẻ, thì lấy $$\lambda$$ có giá trị tuyệt đối lớn nhất, ta gặp mâu thuẫn trừ khi mọi giá trị riêng đều bằng $$0$$. Nếu $$k$$ chẵn, cũng mâu thuẫn như vậy thu được bằng cách so sánh vết của $$A^T$$ và của $$A + A^k$$.

Do đó mọi giá trị riêng đều bằng không và $$A$$ lũy linh. Giả thiết $$k \geqslant n$$ bảo đảm $$A = A^T$$. Một toán tử lũy linh tự liên hợp thì chéo hóa được và bắt buộc phải bằng không.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Gợi ý:** Tìm một hệ thức truy hồi cho $$f(p)$$ hoặc dùng hàm sinh.

**Lời giải 1.** Đáp số là $$f(p) \equiv 0 \pmod 3$$ khi $$p = 3$$, $$f(p) \equiv 1 \pmod 3$$ khi $$p = 3k + 1$$, và $$f(p) \equiv -1 \pmod 3$$ khi $$p = 3k - 1$$.

Trường hợp $$p = 3$$ đã được xét, từ đây giả sử $$p \neq 3$$. Với một số dư $$i$$ theo môđun $$p$$, gọi $$a_i(k)$$ là số cách đi của con bọ chét mà sau $$k$$ phút nó ở vị trí $$i$$ theo môđun $$p$$. Khi đó $$f(p) = a_0(p - 1)$$. Hệ thức truy hồi tự nhiên là $$a_i(k + 1) = a_{i-1}(k) + a_i(k) + a_{i+1}(k)$$, trong đó các chỉ số được lấy theo môđun $$p$$. Ý tưởng là theo môđun $$p$$ ta có $$a_0(p) \equiv 3$$ và $$a_i(p) \equiv 0$$. Thật vậy, với mọi cách đi trong $$p$$ phút mà không phải cả $$p$$ hành động đều giống nhau, ta có thể dịch vòng các hành động, và như vậy ta chia các cách đi đó thành các nhóm, mỗi nhóm gồm $$p$$ cách đi cho cùng một $$i$$. Ba cách đi còn lại ứng với $$i = 0$$. Do đó, nếu đặt $$x_i = a_i(p - 1)$$, ta được hệ phương trình $$x_{-1} + x_0 + x_1 = 3$$, $$x_{i-1} + x_i + x_{i+1} = 0$$ với mọi $$i = 1, \ldots, p - 1$$. Không khó để giải hệ này (ví dụ, dùng tính tuần hoàn chu kỳ 3). Với $$p = 3k + 1$$ ta được $$(x_0, x_1, \ldots, x_{p-1}) = (1, 1, -2, 1, 1, -2, \ldots, 1)$$, còn $$(x_0, x_1, \ldots, x_{p-1}) = (-1, 2, -1, -1, 2, \ldots, 2)$$ với $$p = 3k + 2$$.

**Lời giải 2.** Chú ý rằng $$f(p)$$ là hệ số tự do của đa thức Laurent $$(x + 1 + 1/x)^{p-1}$$ (các bước nhảy sang phải, sang trái và đứng yên lần lượt ứng với $$x$$, $$1/x$$ và $$1$$.) Do đó, làm việc với các chuỗi lũy thừa trên $$\mathbb{F}_p$$, ta được (dùng ký hiệu $$[x^k]P(x)$$ cho hệ số của $$x^k$$ trong $$P$$)

$$
\begin{aligned}
f(p) &= [x^{p-1}](1 + x + x^2)^{p-1} \\[2pt]
&= [x^{p-1}](1 - x^3)^{p-1}(1 - x)^{1-p} \\
&= [x^{p-1}](1 - x^3)^p(1 - x)^{-p} \\
&\qquad\cdot (1 - x^3)^{-1}(1 - x) \\
&= [x^{p-1}](1 - x^{3p})(1 - x^p)^{-1} \\
&\qquad\cdot (1 - x^3)^{-1}(1 - x) \\
&= [x^{p-1}](1 - x^3)^{-1}(1 - x),
\end{aligned}
$$

và khai triển $$(1 - x^3)^{-1} = \sum x^{3k}$$ ta được đáp số.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Danila Cherkashin, Đại học Tổng hợp St. Petersburg.*

**Gợi ý:** Định nghĩa hai đồ thị, một đồ thị trên $$\Omega$$ và một đồ thị khác trên các cặp (các tập 2 phần tử).

**Lời giải.** Với $$k = 1, 2, \ldots, n$$, gọi $$\Omega_k$$ là tập hợp tất cả $$\binom{n}{k}$$ tập con $$k$$ phần tử của $$[n]$$. Với mỗi $$k = 1, 2, \ldots, n - 1$$, định nghĩa một đồ thị có hướng $$G_k$$ có các đỉnh là các phần tử của $$\Omega_k$$, và các cạnh ứng với các phần tử của $$\Omega_{k+1}$$ như sau: nếu $$1 \leqslant a_1 < a_2 < \ldots < a_{k+1} \leqslant n$$, thì cạnh của $$G_k$$ ứng với $$(a_1, \ldots, a_{k+1})$$ đi từ $$(a_1, \ldots, a_k)$$ đến $$(a_2, \ldots, a_{k+1})$$.

Với một đồ thị có hướng $$G = (V, E)$$, ta gọi một tập con $$E_1 \subset E$$ là *chấp nhận được* nếu $$E_1$$ không chứa một đường đi có hướng $$a - b - c$$ độ dài 2. Định nghĩa *chỉ số b* $$b(G)$$ của $$G$$ là số nhỏ nhất các tập chấp nhận được phủ $$E$$. Như thường lệ, một tập con $$V_1 \subset V$$ được gọi là *độc lập* nếu không có cạnh nào có cả hai đầu mút trong $$V_1$$; *sắc số* của $$G$$ được định nghĩa là số nhỏ nhất các tập độc lập phủ $$V$$.

Một nhận xét đơn giản nhưng quan trọng như sau.

**Bổ đề.** Với mọi $$k = 2, 3, \ldots, n$$, một tập con $$A_k \subset \Omega_k$$ là tập độc lập trong $$G_k$$ khi và chỉ khi nó là tập chấp nhận được khi xem như một tập cạnh của $$G_{k-1}$$.

**Hệ quả.** $$\chi(G_k) = b(G_{k-1})$$ với mọi $$k = 2, 3, \ldots, n$$.

Bây giờ các đánh giá cho các số $$\chi(G_k)$$ suy ra bằng quy nạp từ bổ đề tổng quát sau.

**Bổ đề.** Với một đồ thị có hướng $$G = (V, E)$$, ta có

$$
\log_2 \chi(G) \leqslant b(G) \leqslant 2\lceil \log_2 \chi(G) \rceil.
$$

*Chứng minh.* 1) Đặt $$b(G) = m$$ và chứng minh $$\log_2 \chi(G) \leqslant m$$. Để làm điều này, ta lấy một phủ của $$E$$ bởi $$m$$ tập con chấp nhận được $$E_1, \ldots, E_m$$ và định nghĩa màu $$c(v)$$ của một đỉnh $$v \in V$$ là tập con sau của $$[m]$$: $$c(v) := \{i \in [m] : \exists\, vw \in E_i\}$$. Chú ý rằng với mọi cạnh $$vw \in E$$ tồn tại $$i$$ sao cho $$vw \in E_i$$, điều này cho $$i \in c(v)$$ và $$i \notin c(w)$$, do đó $$c(v) \neq c(w)$$. Như vậy, mỗi lớp màu là một tập độc lập và ta được $$\chi(G) \leqslant 2^m$$ như cần.

2) Đặt $$\chi(G) = k$$ và chứng minh $$b(G) \leqslant 2\lceil \log_2 k \rceil$$. Lấy một cách tô màu đúng $$\tau : V \to \{0, 1, \ldots, k - 1\}$$ (nghĩa là $$\tau(u) \neq \tau(v)$$ với mọi cạnh $$vu \in E$$). Với một số nguyên $$x \in \{0, 1, \ldots, k - 1\}$$, lấy biểu diễn nhị phân $$x = \sum_{i=0}^{r-1} \varepsilon_i(x)2^i$$, $$\varepsilon_i(x) \in \{0, 1\}$$, trong đó $$r = \lceil \log_2 k \rceil$$. Xét $$2r$$ tập con sau của $$E$$, hai tập con $$E_{i,+}$$ và $$E_{i,-}$$ với mỗi $$i \in \{0, 1, \ldots, k - 1\}$$:

$$
\begin{aligned}
E_{i,+} = \bigl\{vu \in E :{}& \varepsilon_i(\tau(v)) = 0, \\
&\varepsilon_i(\tau(u)) = 1\bigr\}, \\
E_{i,-} = \bigl\{vu \in E :{}& \varepsilon_i(\tau(v)) = 1, \\
&\varepsilon_i(\tau(u)) = 0\bigr\}.
\end{aligned}
$$

Mỗi tập trong số đó là chấp nhận được, và chúng phủ $$E$$, do đó $$b(G) \leqslant 2r$$.

Chú ý rằng $$\chi(G_1) = n$$, do đó $$b(G_1) \geqslant \log_2 n$$. Thực ra ta có $$b(G_1) = \lceil \log_2 n \rceil$$: thật vậy, nếu định nghĩa $$\tau(v) = v - 1$$ với mọi $$v \in [n] = \Omega_1$$, thì các tập $$E_{i,+}$$ ở trên phủ mọi cạnh của $$G_1$$.

Bổ đề trên bây giờ cho ta các đánh giá sau đối với số $$m = \chi(G_3) = b(G_2)$$ của bài toán, các đánh giá này tốt hơn yêu cầu:

$$
\begin{aligned}
b(G_2) &\geqslant \log_2 \chi(G_2) = \log_2 b(G_1) \\
&= \log_2 \lceil \log_2 n \rceil \\
b(G_2) &\leqslant 2\lceil \log_2 \chi(G_2) \rceil = 2\lceil \log_2 b(G_1) \rceil \\
&= 2\lceil \log_2 \lceil \log_2 n \rceil \rceil.
\end{aligned}
$$

**Nhận xét.** Thực ra, cận trên trong bổ đề có thể cải thiện thành $$(1 + o(1))\log_2 \chi(G)$$, điều này cho $$m = (1 + o(1))\log_2 \log_2 n$$.
</details>

<p class="mp-credit">Nguồn: IMC 2022, First Day, August 3, 2022, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
