---
layout: page
title: "IMC 2015, ngày thi thứ hai (30/7/2015)"
lang: vi
permalink: /de-thi/imc/imc-2015-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2015, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 30/7/2015 &middot; 5 bài (Bài 6–10)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, giữ nguyên cách đánh số gốc từ 6 đến 10. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 6.** Chứng minh rằng

$$
\sum_{n=1}^{\infty} \frac{1}{\sqrt{n}\,(n+1)} < 2.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Tính

$$
\lim_{A \to +\infty} \frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Xét tất cả $$26^{26}$$ từ độ dài 26 trong bảng chữ cái Latin. Định nghĩa *trọng số* của một từ là $$1/(k+1)$$, trong đó $$k$$ là số chữ cái không xuất hiện trong từ đó. Chứng minh rằng tổng trọng số của tất cả các từ bằng $$3^{75}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 9.** Một ma trận phức $$A$$ cỡ $$n \times n$$ được gọi là *t-normal* nếu $$AA^t = A^t A$$, trong đó $$A^t$$ là ma trận chuyển vị của $$A$$. Với mỗi $$n$$, hãy xác định số chiều lớn nhất của một không gian tuyến tính các ma trận phức cỡ $$n \times n$$ gồm toàn các ma trận t-normal.
</div>

<div class="textbook-statement" markdown="1">
**Bài 10.** Cho $$n$$ là một số nguyên dương và $$p(x)$$ là một đa thức bậc $$n$$ với hệ số nguyên. Chứng minh rằng

$$
\max_{0 \le x \le 1} \vert p(x)\vert > \frac{1}{e^n}.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 6</summary>

*Đề xuất bởi Ivan Krijan, Đại học Zagreb.*

Ta chứng minh rằng

$$
\frac{1}{\sqrt{n}\,(n+1)} < \frac{2}{\sqrt{n}} - \frac{2}{\sqrt{n+1}}. \tag{1}
$$

Nhân cả hai vế với $$\sqrt{n}\,(n+1)$$, bất đẳng thức $$(1)$$ tương đương với

$$
1 < 2(n+1) - 2\sqrt{n(n+1)}
$$

hay

$$
2\sqrt{n(n+1)} < n + (n+1),
$$

hiển nhiên đúng theo bất đẳng thức AM-GM (vì $$n \ne n+1$$).

Áp dụng $$(1)$$ cho từng số hạng ở vế trái, ta được

$$
\sum_{n=1}^{\infty} \frac{1}{\sqrt{n}\,(n+1)} < \sum_{n=1}^{\infty} \left(\frac{2}{\sqrt{n}} - \frac{2}{\sqrt{n+1}}\right) = 2.
$$

</details>

<details markdown="1">
<summary>Bài 7</summary>

*Đề xuất bởi Jan Šustek, Đại học Ostrava.*

**Lời giải 1.** Ta chứng minh rằng

$$
\lim_{A \to +\infty} \frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x = 1.
$$

Với $$A > 1$$, hàm dưới dấu tích phân lớn hơn $$1$$, nên

$$
\frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x > \frac{1}{A} \int_{1}^{A} 1\,\mathrm{d}x = \frac{1}{A}(A-1) = 1 - \frac{1}{A}.
$$

Để tìm cận trên chặt, cố định hai số thực $$\delta > 0$$ và $$K > 0$$, rồi chia đoạn lấy tích phân thành ba phần tại các điểm $$1+\delta$$ và $$K \log A$$. Chú ý rằng với $$A$$ đủ lớn (tức là $$A > A_0(\delta, K)$$ với một hằng số $$A_0(\delta, K) > 1$$ nào đó), ta có $$1 + \delta < K \log A < A$$. Với $$A > 1$$, hàm dưới dấu tích phân giảm theo $$x$$, nên ta có thể đánh giá mỗi tích phân bằng giá trị của hàm tại đầu mút trái của đoạn:

$$
\begin{aligned}
\frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x &= \frac{1}{A}\left(\int_{1}^{1+\delta} + \int_{1+\delta}^{K\log A} + \int_{K\log A}^{A}\right) A^{\frac{1}{x}}\,\mathrm{d}x \\
&< \frac{1}{A}\left(\delta \cdot A + (K\log A - 1 - \delta) A^{\frac{1}{1+\delta}} + (A - K\log A) A^{\frac{1}{K\log A}}\right) \\
&< \frac{1}{A}\left(\delta A + K A^{\frac{1}{1+\delta}} \log A + A \cdot A^{\frac{1}{K\log A}}\right) = \delta + K A^{-\frac{\delta}{1+\delta}} \log A + e^{\frac{1}{K}}.
\end{aligned}
$$

Do đó, với $$A > A_0(\delta, K)$$ ta có

$$
1 - \frac{1}{A} < \frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x < \delta + K A^{-\frac{\delta}{1+\delta}} \log A + e^{\frac{1}{K}}.
$$

Cho $$A \to \infty$$, ta thu được

$$
1 \le \liminf_{A \to \infty} \frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x \le \limsup_{A \to \infty} \frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x \le \delta + e^{\frac{1}{K}}.
$$

Bây giờ cho $$\delta \to +0$$ và $$K \to \infty$$, ta được

$$
1 \le \liminf_{A \to \infty} \frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x \le \limsup_{A \to \infty} \frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x \le 1,
$$

nên $$\liminf_{A \to \infty} \frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x = \limsup_{A \to \infty} \frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x = 1$$, và vì vậy

$$
\lim_{A \to +\infty} \frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x = 1.
$$

**Lời giải 2.** Ta sử dụng quy tắc l'Hospital.

Đặt $$f(A, x) = A^{\frac{1}{x}}$$, $$g(A, x) = \frac{1}{x} A^{\frac{1}{x}}$$, $$F(A) = \int_{1}^{A} f(A, x)\,\mathrm{d}x$$ và $$G(A) = \int_{1}^{A} g(A, x)\,\mathrm{d}x$$. Vì $$\frac{\partial}{\partial A} f$$ và $$\frac{\partial}{\partial A} g$$ liên tục, các tích phân phụ thuộc tham số $$F(A)$$ và $$G(A)$$ khả vi theo $$A$$, và

$$
F'(A) = f(A, A) + \int_{1}^{A} \frac{\partial}{\partial A} f(A, x)\,\mathrm{d}x = A^{\frac{1}{A}} + \int_{1}^{A} \frac{1}{x} A^{\frac{1}{x}-1}\,\mathrm{d}x = A^{\frac{1}{A}} + \frac{1}{A} G(A),
$$

và

$$
\begin{aligned}
G'(A) &= g(A, A) + \int_{1}^{A} \frac{\partial}{\partial A} g(A, x)\,\mathrm{d}x = \frac{A^{\frac{1}{A}}}{A} + \int_{1}^{A} \frac{1}{x^2} A^{\frac{1}{x}-1}\,\mathrm{d}x \\
&= A^{\frac{1}{A}} \cdot \frac{1}{A} + \left[\frac{-1}{\log A} A^{\frac{1}{x}-1}\right]_{1}^{A} = \frac{A^{\frac{1}{A}}}{A} - \frac{A^{\frac{1}{A}}}{A\log A} + \frac{1}{\log A}.
\end{aligned}
$$

Vì $$\lim_{A \to \infty} A^{\frac{1}{A}} = 1$$, ta thấy $$\lim_{A \to \infty} G'(A) = 0$$. Áp dụng quy tắc l'Hospital cho $$\lim_{A \to \infty} \frac{G(A)}{A}$$, ta được

$$
\lim_{A \to \infty} \frac{G(A)}{A} = \lim_{A \to \infty} \frac{G'(A)}{1} = 0,
$$

nên

$$
\lim_{A \to \infty} F'(A) = \lim_{A \to \infty} \left(A^{\frac{1}{A}} + \frac{G(A)}{A}\right) = 1 + 0 = 1.
$$

Áp dụng quy tắc l'Hospital cho $$\lim_{A \to \infty} \frac{F(A)}{A}$$, ta thu được

$$
\lim_{A \to +\infty} \frac{1}{A} \int_{1}^{A} A^{\frac{1}{x}}\,\mathrm{d}x = \lim_{A \to \infty} \frac{F(A)}{A} = \lim_{A \to \infty} \frac{F'(A)}{1} = 1.
$$

</details>

<details markdown="1">
<summary>Bài 8</summary>

*Đề xuất bởi Fedor Petrov, Đại học Bang St. Petersburg.*

Đặt $$n = 26$$, khi đó $$3^{75} = (n+1)^{n-1}$$. Ta sử dụng bổ đề quen thuộc sau:

**Bổ đề.** Nếu $$f(x)$$ là một đa thức bậc không quá $$n$$, thì sai phân hữu hạn bậc $$n+1$$ của nó đồng nhất bằng $$0$$:

$$
\Delta^{n+1} f(x) := \sum_{i=0}^{n+1} (-1)^i \binom{n+1}{i} f(x+i) \equiv 0.
$$

*Chứng minh.* Nếu $$\Delta$$ là toán tử biến $$f(x)$$ thành $$f(x+1) - f(x)$$, thì $$\Delta^{n+1}$$ chính là lũy thừa bậc $$n+1$$ của $$\Delta$$, và khẳng định suy ra từ nhận xét rằng $$\Delta$$ làm giảm bậc của đa thức đi ít nhất $$1$$.

Nói cách khác, $$f(x) = \sum_{i=1}^{n+1} (-1)^{i+1} \binom{n+1}{i} f(x+i)$$. Áp dụng điều này cho $$f(x) = (n-x)^n$$, thay $$x = -1$$ và đặt $$i = j+1$$, ta được

$$
(n+1)^n = \sum_{j=0}^{n} (-1)^j \binom{n+1}{j+1} (n-j)^n = (n+1) \sum_{j=0}^{n} \binom{n}{j} \cdot \frac{(-1)^j}{j+1} \cdot (n-j)^n.
$$

Số hạng thứ $$j$$ là $$\binom{n}{j} \cdot \frac{(-1)^j}{j+1} \cdot (n-j)^n$$ có thể được diễn giải như sau: chọn $$j$$ chữ cái, xét tất cả $$(n-j)^n$$ từ không chứa $$j$$ chữ cái đó, và cộng $$\frac{(-1)^j}{j+1}$$ trên tất cả các từ này. Bây giờ ta đổi thứ tự lấy tổng, đếm theo từng từ trước. Với mỗi từ $$W$$ cố định có $$k$$ chữ cái không xuất hiện, ta thu được

$$
\sum_{j=0}^{k} \binom{k}{j} \cdot \frac{(-1)^j}{j+1} = \frac{1}{k+1} \cdot \sum_{j=0}^{k} (-1)^j \cdot \binom{k+1}{j+1} = \frac{1}{k+1},
$$

vì tổng đan dấu các hệ số nhị thức $$\sum_{j=-1}^{k} (-1)^j \cdot \binom{k+1}{j+1}$$ bằng $$0$$. Nghĩa là, sau khi đổi thứ tự lấy tổng ta thu được đúng tổng ban đầu, và nó bằng $$(n+1)^{n-1}$$.

</details>

<details markdown="1">
<summary>Bài 9</summary>

*Đề xuất bởi Shachar Carmeli, Viện Khoa học Weizmann.*

**Đáp số:** Số chiều lớn nhất của một không gian như vậy là $$\frac{n(n+1)}{2}$$.

Giá trị $$\frac{n(n+1)}{2}$$ đạt được, chẳng hạn các ma trận đối xứng hiển nhiên là t-normal và tạo thành một không gian tuyến tính có số chiều $$\frac{n(n+1)}{2}$$. Ta sẽ chứng minh đây là số chiều lớn nhất có thể.

Ký hiệu $$M_n$$ là không gian các ma trận phức cỡ $$n \times n$$, $$S_n \subset M_n$$ là không gian con các ma trận đối xứng, và $$A_n \subset M_n$$ là không gian con các ma trận phản đối xứng, tức là các ma trận $$A$$ thỏa mãn $$A^t = -A$$.

Cho $$V \subset M_n$$ là một không gian tuyến tính gồm các ma trận t-normal. Ta cần chứng minh $$\dim(V) \le \dim(S_n)$$. Xét ánh xạ tuyến tính $$\pi : V \to S_n$$ xác định bởi $$\pi(A) = A + A^t$$. Ta có

$$
\dim(V) = \dim(\operatorname{Ker}(\pi)) + \dim(\operatorname{Im}(\pi)),
$$

nên ta cần chứng minh $$\dim(\operatorname{Ker}(\pi)) + \dim(\operatorname{Im}(\pi)) \le \dim(S_n)$$. Chú ý rằng $$\operatorname{Ker}(\pi) \subseteq A_n$$.

Ta khẳng định rằng với mọi $$A \in \operatorname{Ker}(\pi)$$ và $$B \in V$$, ta có $$A\pi(B) = \pi(B)A$$. Nói cách khác, $$\operatorname{Ker}(\pi)$$ và $$\operatorname{Im}(\pi)$$ giao hoán với nhau. Thật vậy, nếu $$A, B \in V$$ và $$A = -A^t$$ thì

$$
\begin{aligned}
(A+B)(A+B)^t = (A+B)^t(A+B) &\iff AA^t + AB^t + BA^t + BB^t = A^t A + A^t B + B^t A + B^t B \\
&\iff AB^t - BA = -AB + B^t A \\
&\iff A(B+B^t) = (B+B^t)A \\
&\iff A\pi(B) = \pi(B)A.
\end{aligned}
$$

Cận trên cho số chiều của $$V$$ suy ra từ bổ đề sau:

**Bổ đề.** Cho $$X \subseteq S_n$$ và $$Y \subseteq A_n$$ là các không gian tuyến tính con sao cho mọi phần tử của $$X$$ giao hoán với mọi phần tử của $$Y$$. Khi đó

$$
\dim(X) + \dim(Y) \le \dim(S_n).
$$

*Chứng minh.* Không mất tính tổng quát, ta có thể giả sử $$X = Z_{S_n}(Y) := \{x \in S_n : xy = yx \ \forall y \in Y\}$$. Định nghĩa ánh xạ song tuyến tính $$B : S_n \times A_n \to \mathbb{C}$$ bởi $$B(x, y) = \operatorname{tr}(d[x, y])$$, trong đó $$[x, y] = xy - yx$$ và $$d = \operatorname{diag}(1, \ldots, n)$$ là ma trận đường chéo có các phần tử trên đường chéo là $$1, \ldots, n$$. Rõ ràng $$B(X, Y) = \{0\}$$. Hơn nữa, nếu $$y \in Y$$ thỏa mãn $$B(x, y) = 0$$ với mọi $$x \in S_n$$ thì $$\operatorname{tr}(d[x, y]) = -\operatorname{tr}([d, x], y) = 0$$ với mọi $$x \in S_n$$.

Ta khẳng định rằng $$\{[d, x] : x \in S_n\} = A_n$$. Ký hiệu $$E_i^j$$ là ma trận có $$1$$ tại vị trí $$(i, j)$$ và $$0$$ ở mọi vị trí khác. Một tính toán trực tiếp cho thấy $$[d, E_i^j] = (j-i) E_i^j$$, do đó $$[d, E_i^j + E_j^i] = (j-i)(E_i^j - E_j^i)$$, và họ $$\{(j-i)(E_i^j - E_j^i)\}_{1 \le i < j \le n}$$ sinh ra $$A_n$$ (vì $$i \ne j$$).

Suy ra rằng nếu $$B(x, y) = 0$$ với mọi $$x \in S_n$$ thì $$\operatorname{tr}(yz) = 0$$ với mọi $$z \in A_n$$. Khi đó, chọn $$z = \bar{y}$$ (trong đó $$\bar{y}$$ là liên hợp phức theo từng phần tử của $$y$$), ta thu được $$0 = \operatorname{tr}(y\bar{y}) = -\operatorname{tr}(y\bar{y}^t)$$, mà $$\operatorname{tr}(y\bar{y}^t)$$ là tổng bình phương mô-đun của tất cả các phần tử của $$y$$. Điều này kéo theo $$y = 0$$.

Do đó, nếu $$y_1, \ldots, y_k \in Y$$ độc lập tuyến tính thì các phương trình

$$
B(x, y_1) = 0, \quad \ldots, \quad B(x, y_k) = 0
$$

độc lập tuyến tính như các phương trình tuyến tính theo $$x$$, nếu không sẽ tồn tại $$a_1, \ldots, a_k$$ (không đồng thời bằng $$0$$) sao cho $$B(x, a_1 y_1 + \cdots + a_k y_k) = 0$$ với mọi $$x \in S_n$$, mâu thuẫn với nhận xét trên. Vì không gian nghiệm của $$k$$ phương trình tuyến tính độc lập có đối số chiều bằng $$k$$, ta có

$$
\dim(\{x \in S_n : [x, y_i] = 0 \text{ với } i = 1, \ldots, k\}) \le \dim(\{x \in S_n : B(x, y_i) = 0 \text{ với } i = 1, \ldots, k\}) = \dim(S_n) - k.
$$

Bổ đề được chứng minh bằng cách chọn $$y_1, \ldots, y_k$$ là một cơ sở của $$Y$$.

Vì $$\operatorname{Ker}(\pi)$$ và $$\operatorname{Im}(\pi)$$ giao hoán với nhau, theo bổ đề ta suy ra

$$
\dim(V) = \dim(\operatorname{Ker}(\pi)) + \dim(\operatorname{Im}(\pi)) \le \dim(S_n) = \frac{n(n+1)}{2}.
$$

</details>

<details markdown="1">
<summary>Bài 10</summary>

*Đề xuất bởi Géza Kós, Đại học Eötvös, Budapest.*

Đặt

$$
M = \max_{0 \le x \le 1} \vert p(x)\vert.
$$

Với mỗi số nguyên dương $$k$$, đặt

$$
J_k = \int_{0}^{1} (p(x))^{2k}\,\mathrm{d}x.
$$

Rõ ràng $$0 < J_k < M^{2k}$$ là một số hữu tỉ. Nếu $$(p(x))^{2k} = \sum_{i=0}^{2kn} a_{k,i} x^i$$ thì $$J_k = \sum_{i=0}^{2kn} \frac{a_{k,i}}{i+1}$$. Quy đồng mẫu số chung nhỏ nhất, ta thấy

$$
J_k \ge \frac{1}{\operatorname{lcm}(1, 2, \ldots, 2kn+1)}.
$$

Một dạng tương đương của định lý số nguyên tố là $$\log \operatorname{lcm}(1, 2, \ldots, N) \sim N$$ khi $$N \to \infty$$. Vì vậy, với mọi $$\varepsilon > 0$$ và mọi $$k$$ đủ lớn, ta có

$$
\operatorname{lcm}(1, 2, \ldots, 2kn+1) < e^{(1+\varepsilon)(2kn+1)}
$$

và do đó

$$
M^{2k} > J_k \ge \frac{1}{\operatorname{lcm}(1, 2, \ldots, 2kn+1)} > \frac{1}{e^{(1+\varepsilon)(2kn+1)}},
$$

suy ra

$$
M > \frac{1}{e^{(1+\varepsilon)\left(n + \frac{1}{2k}\right)}}.
$$

Cho $$k \to \infty$$ rồi cho $$\varepsilon \to +0$$, ta thu được

$$
M \ge \frac{1}{e^n}.
$$

Vì $$e$$ là số siêu việt, dấu đẳng thức không thể xảy ra.

*Nhận xét.* Hằng số $$\frac{1}{e} \approx 0.3679$$ chưa phải là tốt nhất. Người ta biết rằng hằng số tốt nhất nằm giữa $$0.4213$$ và $$0.4232$$. (Xem I. E. Pritsker, *The Gelfond–Schnirelman method in prime number theory*, Canad. J. Math. 57 (2005), 1080–1101.)

</details>

<p class="mp-credit">Nguồn: IMC 2015, Blagoevgrad, Bulgaria, Day 2, July 30, 2015, đề bài và lời giải chính thức, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
