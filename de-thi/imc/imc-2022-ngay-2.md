---
layout: page
title: "IMC 2022, ngày thi thứ hai (4/8/2022)"
lang: vi
permalink: /de-thi/imc/imc-2022-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2022, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 4/8/2022 &middot; 4 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 4 bài, đánh số từ 5 đến 8. Dưới đây là đề bài và lời giải chính thức của cả 4 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 5.** Ta tô màu tất cả các cạnh và đường chéo của một đa giác đều $$P$$ có 43 đỉnh bằng màu đỏ hoặc màu xanh sao cho mỗi đỉnh là đầu mút của 20 đoạn màu đỏ và 22 đoạn màu xanh. Một tam giác tạo bởi các đỉnh của $$P$$ được gọi là đơn sắc nếu cả ba cạnh của nó cùng màu. Giả sử có 2022 tam giác đơn sắc màu xanh. Có bao nhiêu tam giác đơn sắc màu đỏ?
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$p > 2$$ là một số nguyên tố. Chứng minh rằng tồn tại một hoán vị $$(x_1, x_2, \ldots, x_{p-1})$$ của các số $$(1, 2, \ldots, p - 1)$$ sao cho

$$
x_1x_2 + x_2x_3 + \ldots + x_{p-2}x_{p-1} \equiv 2 \pmod p.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Cho $$A_1, A_2, \ldots, A_k$$ là các ma trận lũy đẳng cỡ $$n \times n$$ với các phần tử phức sao cho

$$
A_iA_j = -A_jA_i \quad \text{với mọi } i \neq j.
$$

Chứng minh rằng ít nhất một trong các ma trận đã cho có hạng $$\leqslant \frac{n}{k}$$.

(Một ma trận $$A$$ được gọi là lũy đẳng nếu $$A^2 = A$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Cho $$n, k \geqslant 3$$ là các số nguyên, và cho $$S$$ là một đường tròn. Chọn ngẫu nhiên, độc lập và theo phân phối đều, $$n$$ điểm màu xanh và $$k$$ điểm màu đỏ trên đường tròn $$S$$. Gọi $$F$$ là giao của bao lồi các điểm đỏ và bao lồi các điểm xanh. Gọi $$m$$ là số đỉnh của đa giác lồi $$F$$ (đặc biệt, $$m = 0$$ khi $$F$$ rỗng). Tìm kỳ vọng của $$m$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Mike Daas, Đại học Leiden.*

**Gợi ý:** Gọi hai cạnh có chung một đỉnh là một *quả anh đào*. Đếm các quả anh đào theo hai cách.

**Lời giải.** Định nghĩa một *quả anh đào* là một tập gồm hai cạnh phân biệt của $$K_{43}$$ có chung một đỉnh. Ta nhận thấy rằng một tam giác đơn sắc luôn chứa ba quả anh đào đơn sắc, còn một tam giác nhiều màu luôn chứa một quả anh đào đơn sắc và hai quả anh đào nhiều màu. Do đó ta xét đại lượng $$2M - P$$, trong đó $$M$$ là số quả anh đào đơn sắc và $$P$$ là số quả anh đào nhiều màu. Nhận thấy rằng mỗi quả anh đào nằm trong đúng một tam giác, ta có thể tách đại lượng này theo tất cả các tam giác phân biệt trong $$K_{43}$$. Theo cách xây dựng, đóng góp của một tam giác nhiều màu sẽ triệt tiêu, còn một tam giác đơn sắc đóng góp 6. Ta kết luận rằng

$$
\begin{gathered}
2M - P = 6 \cdot {}\\
\{\text{số tam giác đơn sắc}\}.
\end{gathered}
$$

Xét một đỉnh $$v$$ bất kỳ. Gọi $$M_v$$ là số quả anh đào đơn sắc có đỉnh trung tâm $$v$$ và $$P_v$$ là số quả anh đào nhiều màu như vậy. Khi đó

$$
\begin{gathered}
M_v = \frac{20 \cdot 19}{2} + \frac{22 \cdot 21}{2} = 421 \\
\text{và} \quad P_v = 20 \cdot 22 = 440.
\end{gathered}
$$

Nói cách khác, với mọi đỉnh $$v$$ ta có $$2M_v - P_v = 402$$. Cộng tất cả các đóng góp này lại, ta được

$$
2M - P = 43 \cdot 402.
$$

Ta kết luận rằng có tổng cộng $$43 \cdot 402/6 = 43 \cdot 67 = 2881$$ tam giác đơn sắc. Vì 2022 tam giác trong số đó là màu xanh, nên 859 tam giác phải là màu đỏ.
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: Giorgi Arabidze, Đại học Tự do Tbilisi, Gruzia.*

**Gợi ý:**

**Lời giải 1.** Ta chỉ ra một hoán vị như vậy.

Đặt $$x_i \equiv i^{-1} \pmod p$$ với $$i = 1, 2, \cdots, p - 1$$. Khi đó

$$
\begin{gathered}
\sum_{i=1}^{p-2} x_ix_{i+1}
\equiv \sum_{i=1}^{p-2} \frac{1}{i} \cdot \frac{1}{i+1}
\equiv \sum_{i=1}^{p-2} \left(\frac{1}{i} - \frac{1}{i+1}\right) \\
\equiv 1 - \frac{1}{p-1} \\
\equiv \frac{p-2}{p-1}
\equiv 2 \pmod p
\end{gathered}
$$

**Lời giải 2.** Trước hết ta nhận thấy rằng hoán vị đồng nhất cho giá trị

$$
\begin{gathered}
1 \cdot 2 + 2 \cdot 3 + \cdots + (p - 2)(p - 1) \\
= 2 \cdot \binom{p}{3} \equiv 0 \pmod p
\end{gathered}
$$

ngay khi $$p > 3$$. Ý tưởng bây giờ là thay đổi một chút hoán vị đó để thu được giá trị 2 mong muốn.

Một điều ta có thể làm là thay $$(i, i + 1, i + 2, i + 3)$$ bằng $$(i, i + 2, i + 1, i + 3)$$. Thật vậy, điều này làm tổng giảm đi 3. Vì vậy nếu $$p \equiv 2 \pmod 3$$, ta có thể lấy hoán vị $$(1, 3, 2, 4, 6, 5, 7, \ldots, p - 4, p - 2, p - 3, p - 1)$$, tức là đổi chỗ $$3k - 1$$ và $$3k$$ với mọi $$k = 1, 2, \ldots, \frac{p-2}{3}$$. Điều này có nghĩa là ta giảm tổng $$\frac{p-2}{3}$$ lần, mỗi lần 3, dẫn đến tổng còn lại là $$-(p - 2) \equiv 2 \pmod p$$.

Nếu $$p \equiv 1 \pmod 3$$, cách làm này không áp dụng được ngay. Thay vào đó, ta có thể đổi $$(1, 2, 3, 4, 5)$$ thành $$(1, 4, 3, 2, 5)$$, làm tổng giảm đi 8. Nếu sau đó ta đổi chỗ $$3k$$ và $$3k + 1$$ với $$k = 2, 3, \ldots, \frac{p-7}{3}$$ như trước, ta được thêm $$\frac{p-10}{3}$$ lần giảm đi 3, dẫn đến tổng còn lại là $$-8 - \frac{p-10}{3} \cdot 3 \equiv 2 \pmod p$$.

Tất nhiên điều này chỉ đúng nếu $$p \geqslant 13$$. Do đó còn lại phải xét trực tiếp các trường hợp $$p = 3$$ và $$p = 7$$. Với $$p = 3$$, ta chỉ cần lấy $$(1, 2)$$, còn với $$p = 7$$ ta có thể lấy $$(1, 4, 5, 2, 3, 6)$$.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: Danila Belousov, Novosibirsk.*

**Gợi ý:** Xét vết và hạng của $$A$$.

**Lời giải 1.**

**Bổ đề.** Với mọi ma trận lũy đẳng $$B$$

$$
\operatorname{tr}(B) = \operatorname{rank}(B)
$$

*Chứng minh.* Nhận thấy rằng một ma trận lũy đẳng thỏa mãn phương trình $$\lambda(1 - \lambda) = 0$$. Do đó đa thức tối tiểu là tích của các nhân tử tuyến tính và ma trận chéo hóa được. Vì vậy hạng của ma trận bằng số giá trị riêng khác không. Vì ma trận có các giá trị riêng bằng 0 hoặc 1, điều này cho thấy vết bằng số giá trị riêng bằng 1, tức là số giá trị riêng khác không.

Có thể chứng minh rằng $$\sum_{i=1}^{k} A_i$$ cũng là một ma trận lũy đẳng. Thật vậy,

$$
\begin{gathered}
\left(\sum_{i=1}^{k} A_i\right)^2
= \sum_{i=1}^{k} A_i^2 \\
{}+ \sum_{i \neq j} (A_iA_j + A_jA_i) \\
= \sum_{i=1}^{k} A_i
\end{gathered}
$$

Áp dụng bổ đề, ta được

$$
\begin{gathered}
\sum_{i=1}^{k} \operatorname{rank}(A_i)
= \sum_{i=1}^{k} \operatorname{tr}(A_i)
= \operatorname{tr}\left(\sum_{i=1}^{k} A_i\right) \\
= \operatorname{rank}\left(\sum_{i=1}^{k} A_i\right) \leqslant n
\end{gathered}
$$

Bất đẳng thức cần chứng minh suy ra từ đây.

**Lời giải 2.** Trước hết ta chứng minh rằng với các ma trận lũy đẳng $$A$$, $$B$$ thỏa mãn $$AB = -BA$$ thì bắt buộc $$AB = BA = 0$$. Thật vậy, rõ ràng $$ABx = BAx = 0$$ với $$x \in \ker(A)$$ nên chỉ cần chứng minh điều tương tự với $$x \in \operatorname{im}(A)$$, tức là khi $$Ax = x$$. Nhưng khi đó, viết $$Bx = y$$, ta có $$Ay = -y$$, tức là $$y = -Ay = -A^2y = Ay = -y$$, do đó $$y = 0$$, nên lại có $$ABx = BAx = 0$$.

Từ đây, ta có thể giả sử điều kiện mạnh hơn $$A_iA_j = 0$$ với mọi $$i \neq j$$. Tiếp theo ta khẳng định rằng các không gian ảnh $$V_i$$ của các $$A_i$$ độc lập tuyến tính với nhau. Điều này kéo theo điều cần chứng minh, vì khi đó tổng số chiều của chúng nhiều nhất là $$n$$, nên một trong chúng phải $$\leqslant \frac{n}{k}$$. Bây giờ, để dẫn đến mâu thuẫn, giả sử $$\sum_i v_i = 0$$ với $$v_i \in V_i$$ và không mất tính tổng quát $$v_1 \neq 0$$. Nhưng khi đó

$$
\begin{gathered}
0 = A_1(v_1 + \cdots + v_k)
= v_1 + A_1v_2 \\
{}+ \cdots + A_1v_k \\
= v_1 + A_1A_2v_2 + \cdots + A_1A_kv_k = v_1
\end{gathered}
$$

vì $$A_1A_i = 0$$ với mọi $$i$$.

**Nhận xét.** Đây là một lập luận khác cho $$AB = BA = 0$$, không dùng vectơ riêng: nhân với $$A$$ và dùng tính lũy đẳng của nó cùng tính phản giao hoán, ta có

$$
\begin{gathered}
-BA = AB = A^2B = AAB = -ABA \\
= BAA = BA^2 = BA
\end{gathered}
$$

do đó $$BA = 0$$.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Gợi ý:**

**Lời giải 1.** Ta chứng minh rằng

$$
E(m) = \frac{2kn}{n + k - 1} - 2\frac{k!n!}{(k + n - 1)!}.
$$

Gọi $$A_1, \ldots, A_n$$ là các điểm xanh. Cố định $$i \in \{1, \ldots, n\}$$. Đánh số $$n + k$$ điểm của ta, bắt đầu từ điểm xanh $$A_i$$ theo chiều ngược kim đồng hồ, là $$A_i$$, $$X_{1,i}$$, $$X_{2,i}$$, $$\ldots$$, $$X_{(n+k-1),i}$$. Gọi $$m(i)$$ là chỉ số $$j$$ nhỏ nhất mà điểm $$X_{j,i}$$ là điểm xanh. Như vậy, $$A_iX_{m(i),i}$$ là một cạnh của bao lồi các điểm xanh. Gọi $$b_i$$ là biến ngẫu nhiên sau:

$$
b_i = \begin{cases}
1, & \text{nếu dây cung } A_iX_{m(i),i} \\
& \text{chứa một cạnh của } F \\
0, & \text{trong trường hợp còn lại.}
\end{cases}
$$

Định nghĩa tương tự $$k$$ biến ngẫu nhiên $$r_1, \ldots, r_k$$ cho các điểm đỏ. Rõ ràng

$$
m = b_1 + \ldots + b_n + r_1 + \ldots + r_k. \qquad (\heartsuit)
$$

Ta tiếp tục tính kỳ vọng của mỗi $$b_i$$ và $$r_j$$. Chú ý rằng $$b_i = 0$$ khi và chỉ khi tất cả các điểm đỏ nằm về một phía của đường thẳng $$A_iX_{m(i),i}$$. Điều này xảy ra hoặc khi $$m(i) = 1$$, *tức là điểm $$X_{i,1}$$ là điểm xanh* (xảy ra với xác suất $$\frac{n-1}{k+n-1}$$), hoặc khi $$i = k + 1$$, *các điểm $$X_{1,i}, \ldots, X_{k,i}$$ là điểm đỏ, và các điểm $$X_{k+1,i}, \ldots, X_{k+n-1,i}$$ là điểm xanh* (xảy ra với xác suất $$1/\binom{k+n-1}{k}$$, vì mọi tập con cỡ $$k$$ của $$\{1, 2, \ldots, n + k - 1\}$$ đều có xác suất bằng nhau để ứng với các chỉ số của các điểm đỏ trong $$X_{1,i}, \ldots, X_{n+k-1,i}$$). Do đó kỳ vọng của $$b_i$$ bằng $$1 - \frac{n-1}{k+n-1} - 1/\binom{k+n-1}{k} = \frac{k}{n+k-1} - \frac{k!(n-1)!}{(k+n-1)!}$$. Tương tự, kỳ vọng của $$r_j$$ bằng $$\frac{n}{n+k-1} - \frac{n!(k-1)!}{(k+n-1)!}$$. Chỉ còn dùng $$(\heartsuit)$$ và tính chất tuyến tính của kỳ vọng.

**Lời giải 2.** Gọi $$C_1, \ldots, C_{n+k}$$ là màu của các điểm, được duyệt theo chiều ngược kim đồng hồ từ một điểm cố định trên đường tròn. Ta xem dãy này là dãy vòng (nên $$C_{n+k}$$ cũng kề với $$C_1$$). Có hai trường hợp: Hoặc (i) tất cả các điểm đỏ nằm liền nhau, tiếp theo là tất cả các điểm xanh nằm liền nhau, hoặc (ii) các điểm đỏ và xanh xen kẽ ít nhất hai lần. Có thể thấy rằng trong trường hợp thứ hai, $$m$$ đúng bằng số lần đổi màu trong dãy $$C_i$$: Ví dụ, nếu $$C_i$$ là đỏ và $$C_{i+1}$$ là xanh, thì giao của dây cung đỏ nối $$C_i$$ với điểm đỏ tiếp theo và dây cung xanh nối $$C_{i+1}$$ với điểm xanh trước đó là một đỉnh của $$F$$, và mọi đỉnh đều có dạng này. Trường hợp (i) là ngoại lệ, vì ta có hai lần đổi màu, nhưng $$m = 0$$, nên nó nhỏ hơn số lần đổi màu 2 đơn vị trong trường hợp đó.

Bây giờ nhận thấy rằng phân phối của $$C_i$$ hoàn toàn mang tính tổ hợp: Mỗi cách trong số $$\binom{n+k}{n,k}$$ cách phân bố màu đều có khả năng như nhau (ví dụ, vì ta có thể tạo ra phân phối bằng cách trước hết chọn tất cả $$n + k$$ điểm trên đường tròn, rồi gán màu một cách đều). Đặc biệt, xác suất để $$C_iC_{i+1}$$ là một lần đổi màu đúng bằng $$\frac{2nk}{(n+k)(n+k-1)}$$, và theo tính chất tuyến tính của kỳ vọng, tổng số lần đổi màu kỳ vọng (kể cả $$i = n + k$$) bằng $$n + k$$ lần số này, tức là $$\frac{2nk}{n+k-1}$$.

Để có kỳ vọng của $$m$$, ta phải trừ đi từ giá trị trên 2 lần xác suất của trường hợp (i). Có đúng $$n + k$$ cách trong số $$\binom{n+k}{n,k}$$ cách thuộc trường hợp (i), nên ta phải trừ $$2(n + k)\binom{n+k}{n,k}^{-1} = 2\frac{n!k!}{(n+k-1)!}$$, như đã nêu.

**Lời giải 3.** Gọi $$A_1, \ldots, A_n$$ là các điểm xanh và $$B_1, \ldots, B_k$$ là các điểm đỏ. Với mỗi cặp điểm xanh $$A_i$$, $$A_j$$, $$1 \leqslant i < j \leqslant n$$, ta tính xác suất $$p$$ để $$A_iA_j$$ chứa một cạnh của $$F$$ (rõ ràng xác suất này không phụ thuộc vào cách chọn $$i$$ và $$j$$). Gọi $$q$$ là xác suất tương tự đối với các điểm đỏ. Khi đó theo tính chất tuyến tính của kỳ vọng, ta có $$\mathbb{E}m = \binom{n}{2}p + \binom{k}{2}q$$.

Ta tiếp tục tìm $$p$$. Không mất tính tổng quát, $$i = 1, j = 2$$. Cho độ dài đường tròn bằng 1, và độ dài cung $$A_1A_2$$ (theo chiều ngược kim đồng hồ từ $$A_1$$ đến $$A_2$$) bằng $$x$$. Khi đó $$x$$ phân phối đều trên $$[0, 1]$$. Khi đó $$A_1A_2$$ chứa một cạnh của $$F$$ nếu

(i) tất cả các điểm xanh nằm về cùng một phía của $$A_1A_2$$, nhưng

(ii) các điểm đỏ không nằm về cùng một phía của $$A_1A_2$$.

Xác suất của (i) là $$x^{n-2} + (1 - x)^{n-2}$$. Xác suất của (ii) là $$1 - \bigl(x^k + (1 - x)^{n-k}\bigr)$$.

Do đó, dùng giá trị của hàm Beta:

$$
\begin{gathered}
B(a, b) = \int_0^1 x^{a-1}(1 - x)^{b-1}\, dx \\
= B(a, b) = \frac{(a-1)!(b-1)!}{(a+b-1)!}
\end{gathered}
$$

Với các số nguyên dương $$a$$, $$b$$

$$
\begin{aligned}
p &= \int_0^1 \bigl(x^{n-2} + (1 - x)^{n-2}\bigr) \\
&\qquad \cdot \bigl(1 - \bigl(x^k + (1 - x)^{n-k}\bigr)\bigr)\, dx \\
&= \frac{2}{n-1} - \frac{2}{n+k-1} \\
&\qquad - 2B(n - 1, k + 1) \\
&= \frac{2}{n-1} - \frac{2}{n+k-1} \\
&\qquad - 2\frac{(n - 2)!k!}{(n + k - 1)!}.
\end{aligned}
$$

Tiếp theo,

$$
\begin{aligned}
\binom{n}{2}p
&= n - \frac{n(n - 1)}{n + k - 1} \\
&\qquad - \frac{n!k!}{(n + k - 1)!} \\
&= \frac{nk}{n + k - 1} - \frac{n!k!}{(n + k - 1)!},
\end{aligned}
$$

và theo tính đối xứng, $$\binom{k}{2}q$$ cũng nhận cùng giá trị đó (điều này phù hợp với nhận xét rằng các cạnh đỏ và xanh của $$F$$ xen kẽ nhau).
</details>

<p class="mp-credit">Nguồn: IMC 2022, Second Day, August 4, 2022, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
