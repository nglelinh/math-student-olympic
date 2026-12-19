---
layout: page
title: "IMC 2014, ngày thi thứ hai (1/8/2014)"
lang: vi
permalink: /de-thi/imc/imc-2014-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2014, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 1/8/2014 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Với mỗi số nguyên dương $$x$$, ký hiệu chữ số thập phân thứ $$n$$ (từ phải sang trái) của nó là $$d_n(x)$$, tức là $$d_n(x) \in \{0, 1, \ldots, 9\}$$ và $$x = \sum_{n=1}^{\infty} d_n(x) 10^{n-1}$$. Giả sử với một dãy số nguyên dương $$(a_n)_{n=1}^{\infty}$$, chỉ có hữu hạn chữ số $$0$$ trong dãy $$(d_n(a_n))_{n=1}^{\infty}$$. Chứng minh rằng tồn tại vô hạn số nguyên dương không xuất hiện trong dãy $$(a_n)_{n=1}^{\infty}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$A = (a_{ij})_{i,j=1}^{n}$$ là một ma trận thực đối xứng cỡ $$n \times n$$, và ký hiệu $$\lambda_1, \lambda_2, \ldots, \lambda_n$$ là các giá trị riêng của nó. Chứng minh rằng

$$
\sum_{1 \le i < j \le n} a_{ii} a_{jj} \ge \sum_{1 \le i < j \le n} \lambda_i \lambda_j,
$$

và xác định tất cả các ma trận mà dấu đẳng thức xảy ra.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Xét hàm $$f(x) = \frac{\sin x}{x}$$ với $$x > 0$$, và cho $$n$$ là một số nguyên dương. Chứng minh rằng $$\vert f^{(n)}(x)\vert < \frac{1}{n+1}$$, trong đó $$f^{(n)}$$ là đạo hàm cấp $$n$$ của $$f$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Ta nói một tập con của $$\mathbb{R}^n$$ là *$$k$$-gần chứa trong* một siêu phẳng nếu có ít hơn $$k$$ điểm của tập đó không thuộc siêu phẳng. Ta gọi một tập hữu hạn các điểm là *$$k$$-tổng quát* (*$$k$$-generic*) nếu không tồn tại siêu phẳng nào $$k$$-gần chứa nó. Với mỗi cặp số nguyên dương $$k$$ và $$n$$, tìm số nhỏ nhất $$d(k, n)$$ sao cho mọi tập hữu hạn $$k$$-tổng quát trong $$\mathbb{R}^n$$ đều chứa một tập con $$k$$-tổng quát có không quá $$d(k, n)$$ phần tử.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Với mỗi số nguyên dương $$n$$, ký hiệu $$D_n$$ là số hoán vị $$(x_1, \ldots, x_n)$$ của $$(1, 2, \ldots, n)$$ sao cho $$x_j \ne j$$ với mọi $$1 \le j \le n$$. Với $$1 \le k \le \frac{n}{2}$$, ký hiệu $$\Delta(n, k)$$ là số hoán vị $$(x_1, \ldots, x_n)$$ của $$(1, 2, \ldots, n)$$ sao cho $$x_i = k + i$$ với mọi $$1 \le i \le k$$ và $$x_j \ne j$$ với mọi $$1 \le j \le n$$. Chứng minh rằng

$$
\Delta(n, k) = \sum_{i=0}^{k-1} \binom{k-1}{i} \frac{D_{(n+1)-(k+i)}}{n-(k+i)}.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Đề xuất bởi Alexander Bolbot, Đại học Bang Novosibirsk.*

**Lời giải 1.** Theo giả thiết, tồn tại chỉ số $$n_0$$ sao cho $$d_n(a_n) \ne 0$$ với mọi $$n \ge n_0$$. Ta chứng minh rằng

$$
a_{n+1}, a_{n+2}, \ldots > 10^n \quad \text{với } n \ge n_0. \tag{1}
$$

Nhận xét rằng trong tổng $$a_n = \sum_{k=1}^{\infty} d_k(a_n) 10^{k-1}$$ có số hạng $$d_n(a_n) 10^{n-1}$$ với $$d_n(a_n) \ge 1$$. Do đó $$a_n \ge 10^{n-1}$$. Khi đó với mọi $$m > n$$, ta có $$a_m \ge 10^{m-1} \ge 10^n$$ (và với $$m > n+1$$ thì $$a_m \ge 10^{m-1} > 10^n$$). *(Chú ý: bản gốc PDF ghi $$a_m \ge 10^m > 10^n$$.)* Điều này chứng minh $$(1)$$.

Từ $$(1)$$ ta biết chỉ $$n$$ phần tử đầu tiên $$a_1, a_2, \ldots, a_n$$ mới có thể nằm trong đoạn $$[1, 10^n]$$. Do đó ít nhất $$10^n - n$$ số nguyên trong đoạn này hoàn toàn không xuất hiện trong dãy. Vì $$\lim_{n \to \infty} (10^n - n) = \infty$$, suy ra có vô hạn số nguyên dương không xuất hiện trong $$a_1, a_2, \ldots$$.

**Lời giải 2.** Ta sử dụng phương pháp đường chéo Cantor để dựng vô hạn số nguyên dương không xuất hiện trong dãy $$(a_n)$$.

Giả sử $$d_n(a_n) \ne 0$$ với mọi $$n > n_0$$. Định nghĩa dãy chữ số

$$
g_n = \begin{cases} 2 & \text{nếu } d_n(a_n) = 1, \\ 1 & \text{nếu } d_n(a_n) \ne 1. \end{cases}
$$

Khi đó $$g_n \ne d_n(a_n)$$ với mọi số nguyên dương $$n$$. Đặt

$$
x_k = \sum_{n=1}^{k} g_n \cdot 10^{n-1} \quad \text{với } k = 1, 2, \ldots.
$$

Vì $$x_{k+1} \ge 10^k > x_k$$, dãy $$(x_k)$$ tăng chặt nên chứa vô hạn số nguyên dương phân biệt. Ta chứng minh các số $$x_{n_0}, x_{n_0+1}, x_{n_0+2}, \ldots$$ không xuất hiện trong dãy $$(a_n)$$; nói cách khác, $$x_k \ne a_n$$ với mọi cặp số nguyên $$n \ge 1$$ và $$k \ge n_0$$.

Thật vậy:
- Nếu $$k \ge n$$ thì $$d_n(x_k) = g_n \ne d_n(a_n)$$, nên $$x_k \ne a_n$$.
- Nếu $$n > k \ge n_0$$ thì $$d_n(x_k) = 0 \ne d_n(a_n)$$, nên $$x_k \ne a_n$$.

</details>

<details markdown="1">
<summary>Bài 2</summary>

*Đề xuất bởi Martin Niepel, Đại học Comenius, Bratislava.*

**Đáp số:** Dấu đẳng thức xảy ra khi và chỉ khi $$A$$ là ma trận đường chéo.

Các giá trị riêng của ma trận thực đối xứng đều là số thực, nên bất đẳng thức có nghĩa. Tương tự, với ma trận Hermitian cả các phần tử trên đường chéo lẫn các giá trị riêng đều thực.

Vì vết của ma trận bằng tổng các giá trị riêng của nó, ta có

$$
\sum_{i=1}^{n} a_{ii} = \sum_{i=1}^{n} \lambda_i,
$$

và suy ra (bằng cách bình phương hai vế)

$$
\sum_{i=1}^{n} a_{ii}^2 + 2 \sum_{i < j} a_{ii} a_{jj} = \sum_{i=1}^{n} \lambda_i^2 + 2 \sum_{i < j} \lambda_i \lambda_j.
$$

Vì vậy bất đẳng thức cần chứng minh tương đương với

$$
\sum_{i=1}^{n} a_{ii}^2 \le \sum_{i=1}^{n} \lambda_i^2.
$$

Ma trận $$A^2$$, bằng $$A^T A$$ (hoặc $$A^* A$$ trong trường hợp Hermitian), có các giá trị riêng $$\lambda_1^2, \lambda_2^2, \ldots, \lambda_n^2$$. Mặt khác, vết của $$A^T A$$ bằng bình phương chuẩn Frobenius của $$A$$, nên

$$
\sum_{i=1}^{n} a_{ii}^2 \le \sum_{i,j=1}^{n} \vert a_{ij}\vert^2 = \operatorname{tr}(A^T A) = \operatorname{tr}(A^2) = \sum_{i=1}^{n} \lambda_i^2.
$$

Bất đẳng thức được chứng minh, và rõ ràng dấu đẳng thức xảy ra khi và chỉ khi $$a_{ij} = 0$$ với mọi $$i \ne j$$, tức là $$A$$ là ma trận đường chéo.

*Nhận xét.* Khẳng định tương tự cũng đúng cho ma trận Hermitian.

</details>

<details markdown="1">
<summary>Bài 3</summary>

*Đề xuất bởi Alexander Bolbot, Đại học Bang Novosibirsk.*

**Lời giải 1.** Đặt $$f(0) = 1$$ thì ta có thể xem $$f$$ là hàm giải tích trên $$\mathbb{R}$$. Xét $$g(x) = x^{n+1}\left(f^{(n)}(x) - \frac{1}{n+1}\right)$$. Khi đó $$g(0) = 0$$ và

$$
\begin{aligned}
g'(x) &= (n+1) x^n \left(f^{(n)}(x) - \frac{1}{n+1}\right) + x^{n+1} f^{(n+1)}(x) \\
&= x^n \left((n+1) f^{(n)}(x) + x f^{(n+1)}(x) - 1\right) \\
&= x^n \left((x f(x))^{(n+1)} - 1\right) = x^n \left(\sin^{(n+1)}(x) - 1\right) \le 0.
\end{aligned}
$$

Do đó $$g(x) \le 0$$ với mọi $$x > 0$$. Vì $$g'(x) < 0$$ với $$0 < x < \frac{\pi}{2}$$, ta thu được bất đẳng thức chặt $$g(x) < 0$$ với mọi $$x > 0$$, tức là $$f^{(n)}(x) < \frac{1}{n+1}$$.

*(Tương tự, với $$h(x) = x^{n+1}\left(f^{(n)}(x) + \frac{1}{n+1}\right)$$ ta có $$h(0) = 0$$ và $$h'(x) = x^n(\sin^{(n+1)}(x) + 1) \ge 0$$, chặt trên một khoảng gần $$0$$, nên $$f^{(n)}(x) > -\frac{1}{n+1}$$ với mọi $$x > 0$$.)*

**Lời giải 2.** Ta có

$$
\left(\frac{\sin x}{x}\right)^{(n)} = \frac{\mathrm{d}^n}{\mathrm{d}x^n} \int_{0}^{1} -\cos(xt)\,\mathrm{d}t = \int_{0}^{1} \frac{\partial^n}{\partial x^n}(-\cos(xt))\,\mathrm{d}t = \int_{0}^{1} t^n g_n(xt)\,\mathrm{d}t,
$$

trong đó $$g_n(u)$$ là $$\pm \sin u$$ hoặc $$\pm \cos u$$ tùy thuộc vào $$n$$. Ta chỉ cần dùng $$\vert g_n(u)\vert \le 1$$ và dấu đẳng thức chỉ xảy ra tại hữu hạn điểm trên $$[0, x]$$. Do đó,

$$
\left\vert\left(\frac{\sin x}{x}\right)^{(n)}\right\vert \le \int_{0}^{1} t^n \vert g_n(xt)\vert\,\mathrm{d}t < \int_{0}^{1} t^n\,\mathrm{d}t = \frac{1}{n+1}.
$$

</details>

<details markdown="1">
<summary>Bài 4</summary>

*Đề xuất bởi Shachar Carmeli, Viện Weizmann và Lev Radzivilovsky, Đại học Tel Aviv.*

**Đáp số:**

$$
d(k, n) = \begin{cases} k \cdot n & \text{nếu } k, n > 1, \\ k + n & \text{trong các trường hợp còn lại.} \end{cases}
$$

Trong toàn bộ lời giải, ta nói một siêu phẳng **bỏ qua** (*skips*) một điểm nếu siêu phẳng đó không chứa điểm ấy.

Với $$n = 1$$, khẳng định hiển nhiên đúng (một tập là $$k$$-tổng quát khi và chỉ khi có ít nhất $$k+1$$ điểm).

Với $$k = 1$$, ta có một tập hữu hạn tùy ý trong $$\mathbb{R}^n$$ sao cho không siêu phẳng nào chứa toàn bộ tập. Ta có thể xây dựng một tập con gồm $$n + 1$$ điểm từng bước: ở mỗi bước ta thêm một điểm không nằm trong phẳng nhỏ nhất đi qua các điểm trước đó. Như vậy mọi tập $$1$$-tổng quát đều chứa một đơn hình không suy biến gồm $$n + 1$$ điểm, và hiển nhiên không thể bỏ đi điểm nào mà vẫn giữ được tính $$1$$-tổng quát.

Trong trường hợp $$k, n > 1$$, trước hết ta chỉ ra một ví dụ gồm $$k \cdot n$$ điểm. Trên mỗi trục tọa độ Descartes, chọn $$k$$ điểm phân biệt khác gốc tọa độ. Ta chứng minh tập này là $$k$$-tổng quát. Có hai loại siêu phẳng: đi qua gốc tọa độ và không đi qua gốc tọa độ. Nếu siêu phẳng đi qua gốc tọa độ, với mỗi trục nó hoặc chứa tất cả $$k$$ điểm đã chọn trên trục đó hoặc bỏ qua tất cả chúng; vì không siêu phẳng nào chứa mọi trục, nó bỏ qua ít nhất $$k$$ điểm. Nếu siêu phẳng không đi qua gốc tọa độ, nó chứa nhiều nhất $$1$$ điểm trên mỗi trục, nên bỏ qua ít nhất $$n(k - 1)$$ điểm. Ta có $$n(k - 1) \ge k \iff (n - 1)(k - 1) \ge 1$$, đúng với mọi $$n, k > 1$$.

Ví dụ vừa nêu là tối tiểu theo phép bao hàm: nếu bỏ bất kỳ một điểm nào (chẳng hạn trên trục $$i$$), thì siêu phẳng $$x_i = 0$$ chỉ bỏ qua $$k - 1$$ điểm, và tập không còn $$k$$-tổng quát. Do đó $$d(k, n) \ge kn$$.

Còn lại phải chứng minh $$d(k, n) \le kn$$ với $$k, n > 1$$, nghĩa là với mọi tập hữu hạn $$k$$-tổng quát, có thể chọn ra một tập con $$k$$-tổng quát có không quá $$kn$$ điểm. Ta gọi một tập con là **tối tiểu** nếu bỏ đi bất kỳ điểm nào của nó cũng làm mất tính $$k$$-tổng quát. Đủ để chứng minh mọi tập con $$k$$-tổng quát tối tiểu trong $$\mathbb{R}^n$$ có không quá $$kn$$ điểm. Một siêu phẳng được gọi là **đủ** (*ample*) nếu nó bỏ qua đúng $$k$$ điểm. Một điểm không thể bị bỏ khỏi một tập $$k$$-tổng quát khi và chỉ khi nó bị bỏ qua bởi một siêu phẳng đủ. Vì vậy, trong một tập tối tiểu, mỗi điểm đều bị bỏ qua bởi ít nhất một siêu phẳng đủ.

Tổ chức quá trình sau: ở mỗi bước, chọn một siêu phẳng đủ bỏ qua ít nhất một điểm chưa được tô màu, rồi tô màu xanh tất cả các điểm bị nó bỏ qua. Các điểm chưa được tô màu ở mỗi bước (sau khi bắt đầu) nằm trong giao của tất cả các siêu phẳng đã chọn. Số chiều của giao các siêu phẳng đã chọn giảm chặt ít nhất $$1$$ sau mỗi bước (vì có ít nhất một điểm chưa tô bị bỏ qua).

Nhận xét rằng ở mỗi bước ta tô màu nhiều nhất $$k$$ điểm. Vậy nếu ta xuất phát từ một tập tối tiểu có hơn $$nk$$ điểm, ta có thể chọn $$n$$ siêu phẳng mà vẫn còn ít nhất một điểm chưa tô. Giao của $$n$$ siêu phẳng đã chọn là một điểm duy nhất (vì số chiều giảm ở mỗi bước), nên có nhiều nhất $$nk + 1$$ điểm trong tập. Điểm chưa tô cuối cùng ký hiệu là $$O$$. Đường thẳng chưa tô cuối cùng (tạo ra ở bước trước bước cuối) ký hiệu là $$\ell_1$$.

Đường thẳng $$\ell_1$$ là giao của tất cả các siêu phẳng đã chọn trừ siêu phẳng cuối cùng. Nếu tập có hơn $$nk$$ điểm thì $$\ell_1$$ phải chứa đúng $$k + 1$$ điểm của tập, trong đó có $$O$$.

Ta có thể thực hiện lại cùng quá trình với đúng các siêu phẳng đã chọn nhưng theo thứ tự khác. Dù theo thứ tự nào, ở mỗi bước ta tô nhiều nhất $$k$$ điểm và sau $$n$$ bước chỉ còn lại $$O$$ chưa tô, nên ở mỗi bước phải có đúng $$k$$ điểm được tô. Ở bước áp chót ta thu được các đường thẳng $$\ell_1, \ell_2, \ldots, \ell_n$$ (mỗi đường là giao của $$n - 1$$ siêu phẳng), và mỗi đường chứa đúng $$k$$ điểm khác $$O$$. Vì có $$O$$ và $$k$$ điểm trên mỗi đường trong số $$n$$ đường đó, đó là toàn bộ tập điểm. Chú ý rằng các vectơ chỉ phương của các đường thẳng này độc lập tuyến tính (vì với mỗi đường có một siêu phẳng chứa tất cả các đường còn lại trừ đường đó). Do đó nếu bỏ đi $$O$$ ta thu được đúng ví dụ đã mô tả ở trên, vốn là $$k$$-tổng quát — mâu thuẫn với tính tối tiểu!

*Nhận xét.* Từ chứng minh ta thấy ví dụ gồm $$kn$$ điểm là duy nhất (sai khác phép biến đổi afin).

</details>

<details markdown="1">
<summary>Bài 5</summary>

*Đề xuất bởi Khoa Tổ hợp, Đại học Ferdowsi Mashhad, Iran (Mirzavaziri).*

*(Ghi chú: Lời giải chính thức chứng minh bài toán tổng quát hơn cho các hoán vị mất thứ tự — derangements — $$x = (x_1, \ldots, x_n)$$ của $$[n]$$ thỏa mãn $$x_{i_j} = a_j$$ với hai tập $$k$$ phần tử $$\{i_1, \ldots, i_k\}$$ và $$\{a_1, \ldots, a_k\}$$ có $$\ell$$ phần tử chung; trường hợp $$\ell = 0$$ ứng với $$i_j = j, a_j = k + j$$ cho ta $$\Delta(n, k) = \Delta(n, k, 0)$$.)*

Gọi $$a_r \in \{i_1, \ldots, i_k\} \cap \{a_1, \ldots, a_k\}$$. Khi đó $$a_r = i_s$$ với một $$s \ne r$$ nào đó. Có hai trường hợp:

- **Trường hợp 1:** $$a_s \in \{i_1, \ldots, i_k\}$$. Đặt $$a_s = i_t$$. Trong trường hợp này, một hoán vị mất thứ tự $$x = (x_1, \ldots, x_n)$$ của $$[n]$$ thỏa mãn $$x_{i_j} = a_j$$ khi và chỉ khi hoán vị mất thứ tự $$x' = (x'_1, \ldots, x'_{i_t-1}, x'_{i_t+1}, x'_n)$$ của tập $$[n] \setminus \{i_t\}$$ thỏa mãn $$x'_{i_j} = a'_j$$ với mọi $$j \ne t$$, trong đó $$a'_j = a_j$$ với $$j \ne s$$ và $$a'_s = a_t$$. Điều này cho một song ánh giữa các hoán vị mất thứ tự của $$[n]$$ thỏa mãn điều kiện cho $$\{i_1, \ldots, i_k\}, \{a_1, \ldots, a_k\}$$ có giao $$\ell$$ phần tử và các hoán vị mất thứ tự của $$[n] \setminus \{i_t\}$$ thỏa mãn điều kiện cho $$\{i_1, \ldots, i_k\} \setminus \{i_t\}, \{a'_1, \ldots, a'_k\} \setminus \{a'_t\}$$ có giao $$\ell - 1$$ phần tử.
- **Trường hợp 2:** $$a_s \notin \{i_1, \ldots, i_k\}$$. Trong trường hợp này, một hoán vị mất thứ tự $$x = (x_1, \ldots, x_n)$$ thỏa mãn $$x_{i_j} = a_j$$ khi và chỉ khi hoán vị mất thứ tự $$x' = (x'_1, \ldots, x'_{a_s-1}, x'_{a_s+1}, x'_n)$$ của tập $$[n] \setminus \{a_s\}$$ thỏa mãn $$x'_{i_j} = a_j$$ với mọi $$j \ne s$$. Điều này cho một song ánh sang các hoán vị mất thứ tự của $$[n] \setminus \{a_s\}$$ cho hai tập $$\{i_1, \ldots, i_k\} \setminus \{i_s\}$$ và $$\{a_1, \ldots, a_k\} \setminus \{a_s\}$$ có giao $$\ell - 1$$ phần tử.

Từ đó ta có $$\Delta(n, k, \ell) = \Delta(n - 1, k - 1, \ell - 1)$$. Lặp lại lập luận này, ta thu được

$$
\Delta(n, k, \ell) = \Delta(n - \ell, k - \ell, 0).
$$

Vì vậy ta có thể giả sử $$\ell = 0$$ và đi tính $$\Delta(n, k, 0)$$ với $$2k \le n$$. Với $$k = 0$$, hiển nhiên $$\Delta(n, 0, 0) = D_n$$. Với $$k \ge 1$$, ta khẳng định

$$
\Delta(n, k, 0) = \Delta(n - 1, k - 1, 0) + \Delta(n - 2, k - 1, 0).
$$

Thật vậy, xét giá trị $$x_{a_1}$$ trong một hoán vị mất thứ tự $$x = (x_1, \ldots, x_n)$$ thỏa mãn $$x_{i_j} = a_j$$:
- Nếu $$x_{a_1} = i_1$$, ta cần đếm số hoán vị mất thứ tự của $$[n] \setminus \{i_1, a_1\}$$ ứng với hai tập $$\{i_2, \ldots, i_k\}$$ và $$\{a_2, \ldots, a_k\}$$ rời nhau; số lượng này là $$\Delta(n - 2, k - 1, 0)$$.
- Nếu $$x_{a_1} \ne i_1$$, ta cần đếm số hoán vị mất thứ tự của $$[n] \setminus \{a_1\}$$ ứng với hai tập $$\{i_2, \ldots, i_k\}$$ và $$\{a_2, \ldots, a_k\}$$ rời nhau; số lượng này là $$\Delta(n - 1, k - 1, 0)$$.

Bây giờ ta dùng quy nạp theo $$k$$ để chứng minh

$$
\Delta(n, k, 0) = \sum_{i=0}^{k-1} \binom{k-1}{i} \frac{D_{(n+1)-(k+i)}}{n-(k+i)}, \qquad 2 \le 2k \le n.
$$

Với $$k = 1$$, ta có

$$
\Delta(n, 1, 0) = \Delta(n - 1, 0, 0) + \Delta(n - 2, 0, 0) = D_{n-1} + D_{n-2} = \frac{D_n}{n - 1}.
$$

Giả sử kết quả đúng với $$k - 1$$. Khi đó

$$
\begin{aligned}
\Delta(n, k, 0) &= \Delta(n - 1, k - 1, 0) + \Delta(n - 2, k - 1, 0) \\
&= \sum_{i=0}^{k-2} \binom{k-2}{i} \frac{D_{n-(k-1+i)}}{(n-1)-(k-1+i)} + \sum_{i=0}^{k-2} \binom{k-2}{i} \frac{D_{(n-1)-(k-1+i)}}{(n-2)-(k-1+i)} \\
&= \sum_{i=0}^{k-2} \binom{k-2}{i} \frac{D_{(n+1)-(k+i)}}{n-(k+i)} + \sum_{i=1}^{k-1} \binom{k-2}{i-1} \frac{D_{n-(k+i-1)}}{(n-1)-(k+i-1)} \\
&= \frac{D_{(n+1)-k}}{n-k} + \sum_{i=1}^{k-2} \binom{k-2}{i} \frac{D_{(n+1)-(k+i)}}{n-(k+i)} + \frac{D_{(n+1)-(2k-1)}}{n-(2k-1)} + \sum_{i=1}^{k-2} \binom{k-2}{i-1} \frac{D_{(n+1)-(k+i)}}{n-(k+i)} \\
&= \frac{D_{(n+1)-k}}{n-k} + \sum_{i=1}^{k-2} \left[\binom{k-2}{i} + \binom{k-2}{i-1}\right] \frac{D_{(n+1)-(k+i)}}{n-(k+i)} + \frac{D_{(n+1)-(2k-1)}}{n-(2k-1)} \\
&= \frac{D_{(n+1)-k}}{n-k} + \sum_{i=1}^{k-2} \binom{k-1}{i} \frac{D_{(n+1)-(k+i)}}{n-(k+i)} + \frac{D_{(n+1)-(2k-1)}}{n-(2k-1)} \\
&= \sum_{i=0}^{k-1} \binom{k-1}{i} \frac{D_{(n+1)-(k+i)}}{n-(k+i)}.
\end{aligned}
$$

*Nhận xét.* Chọn $$n = 2k$$, $$i_j = j$$ và $$a_j = k + j$$ với $$j = 1, \ldots, k$$. Khi đó $$x$$ thỏa mãn điều kiện khi và chỉ khi $$(x_{k+1}, \ldots, x_n)$$ là một hoán vị của $$[k]$$, nên ta thu được đồng nhất thức $$\sum_{i=0}^{k-1} \binom{k-1}{i} \frac{D_{k+1-i}}{k-i} = k!$$.

</details>

<p class="mp-credit">Nguồn: IMC 2014, Blagoevgrad, Bulgaria, Day 2, August 1, 2014, đề bài và lời giải chính thức, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
