---
layout: page
title: "IMC 2021, ngày thi thứ nhất (3/8/2021)"
lang: vi
permalink: /de-thi/imc/imc-2021-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2021, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 3/8/2021 &middot; 4 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 4 bài, đánh số từ 1 đến 4. Dưới đây là đề bài và lời giải chính thức của cả 4 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$A$$ là một ma trận thực cỡ $$n \times n$$ sao cho $$A^3 = 0$$.

(a) Chứng minh rằng tồn tại duy nhất một ma trận thực $$X$$ cỡ $$n \times n$$ thỏa mãn phương trình

$$
X + AX + XA^2 = A.
$$

(b) Biểu diễn $$X$$ theo $$A$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$n$$ và $$k$$ là các số nguyên dương cố định, và cho $$a$$ là một số nguyên không âm tùy ý. Chọn ngẫu nhiên một tập con $$k$$ phần tử $$X$$ của $$\{1, 2, \ldots, k + a\}$$ một cách đều (tức là mọi tập con $$k$$ phần tử đều được chọn với cùng xác suất) và, độc lập với $$X$$, chọn ngẫu nhiên một tập con $$n$$ phần tử $$Y$$ của $$\{1, \ldots, k + n + a\}$$ một cách đều.

Chứng minh rằng xác suất

$$
\mathsf{P}\bigl(\min(Y) > \max(X)\bigr)
$$

không phụ thuộc vào $$a$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Ta nói rằng một số thực dương $$d$$ là *tốt* nếu tồn tại một dãy vô hạn $$a_1, a_2, a_3, \ldots \in (0, d)$$ sao cho với mỗi $$n$$, các điểm $$a_1, \ldots, a_n$$ chia đoạn $$[0, d]$$ thành các đoạn có độ dài không quá $$1/n$$. Tìm

$$
\sup \bigl\{d \mid d \text{ là số tốt}\bigr\}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số. Giả sử rằng với mọi $$\varepsilon > 0$$, tồn tại một hàm $$g : \mathbb{R} \to (0, \infty)$$ sao cho với mọi cặp số thực $$(x, y)$$,

$$
\begin{gathered}
\text{nếu } \lvert x - y \rvert < \min \bigl\{g(x), g(y)\bigr\}, \\
\text{thì } \lvert f(x) - f(y) \rvert < \varepsilon.
\end{gathered}
$$

Chứng minh rằng $$f$$ là giới hạn từng điểm của một dãy hàm liên tục từ $$\mathbb{R}$$ vào $$\mathbb{R}$$, tức là tồn tại một dãy $$h_1, h_2, \ldots$$ các hàm liên tục từ $$\mathbb{R}$$ vào $$\mathbb{R}$$ sao cho $$\lim_{n \to \infty} h_n(x) = f(x)$$ với mọi $$x \in \mathbb{R}$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Bekhzod Kurbonboev, Viện Toán học, Tashkent.*

**Gợi ý:** (a) Nhân phương trình với một lũy thừa nào đó của $$A$$ từ bên trái và một lũy thừa khác của $$A$$ từ bên phải.
(b) Thay thế lặp lại $$X = A - AX - XA^2$$.

**Lời giải 1.** Trước hết giả sử một ma trận $$X$$ nào đó thỏa mãn phương trình. Ta có thể thu được các phương trình mới nếu nhân phương trình đã cho với một lũy thừa nào đó của $$A$$ từ bên trái và một lũy thừa khác của $$A$$ từ bên phải. Ví dụ,

$$
\begin{gathered}
A^2(X + AX + XA^2)A^2 \\
= A^2 XA^2 + A^3 \cdot XA^2 \\
{}+ A^2 XA \cdot A^3 \\
= A^2 XA^2.
\end{gathered}
$$

Vế phải là $$A^2 \cdot A \cdot A^2 = A^3 \cdot A^2 = 0$$, do đó

$$
\begin{gathered}
A^2 XA^2 = A^2(X + AX + XA^2)A^2 \\
= A^5 = 0. \\
\qquad \text{Tương tự,} \\
A^2 X = A^2(X + AX + XA^2) \\
= A^3 = 0 \\
AXA = A(X + AX + XA^2)A \\
= A^3 = 0 \\
XA^2 = (X + AX + XA^2)A^2 \\
= A^3 = 0 \\
AX = A(X + AX + XA^2) \\
= A^2. \\
\qquad \text{Cuối cùng} \\
X = A - AX - XA^2 = A - A^2.
\end{gathered}
$$

Do đó, không ma trận nào khác $$A - A^2$$ có thể thỏa mãn phương trình.

Chú ý rằng lập luận trên không chứng minh rằng ma trận $$X = A - A^2$$ thỏa mãn phương trình, vì các bước không thể làm theo thứ tự ngược lại. Điều đó phải được kiểm tra riêng. Thật vậy,

$$
\begin{gathered}
X + AX + XA^2 \\
= (A - A^2) + A(A - A^2) \\
{}+ (A - A^2)A^2 \\
= A - A^4 = A.
\end{gathered}
$$

Do đó, $$X = A - A^2$$ là nghiệm duy nhất của phương trình.

**Nhận xét.** Bằng cách nhân phương trình với $$A^n$$ từ bên trái và với $$A^k$$ từ bên phải, ta có thể thu được 9 phương trình khác nhau:

$$
\begin{gathered}
\begin{aligned}
&X + AX + XA^2 = A \\
&AX + A^2 X + AXA^2 = A^2 \\
&A^2 X + A^2 XA^2 = 0
\end{aligned} \\
\begin{aligned}
&XA + AXA = A^2 \\
&AXA + A^2 XA = 0 \\
&A^2 XA = 0
\end{aligned} \\
\begin{aligned}
&XA^2 + AXA^2 = 0 \\
&AXA^2 + A^2 XA^2 = 0 \\
&A^2 XA^2 = 0
\end{aligned}
\end{gathered}
$$

Các công thức này cho một hệ phương trình tuyến tính đối với chín ma trận $$X$$, $$AX$$, $$A^2 X$$, $$XA$$, $$AXA$$, $$A^2 XA$$, $$XA^2$$, $$AXA^2$$ và $$A^2 XA^2$$.

**Lời giải 2.** Ta dùng một cách tiếp cận khác để biểu diễn $$X$$ theo $$A$$. Nếu một ma trận $$X$$ nào đó thỏa mãn phương trình thì

$$
X = A - AX - XA^2.
$$

Ta thay thế đồng nhất thức này vào vế phải lặp đi lặp lại cho đến khi $$X$$ bị triệt tiêu ở mọi chỗ. Chú ý rằng theo điều kiện $$A^3 = 0$$, ta có 

$$
\begin{gathered} A^3 = A^4 = A^5 = A^3 X \\
= XA^4 = AXA^4 = A^3 XA^2 = 0 \end{gathered}
$$ , do đó

$$
\begin{gathered}
X = A - AX - XA^2 \\
= A - A(A - AX - XA^2) \\
\qquad{} - (A - AX - XA^2)A^2 \\
= A - (A^2 - A^2 X - AXA^2) \\
\qquad{} - (A^3 - AXA^2 - XA^4) \\
= A - A^2 + A^2 X + 2AXA^2 \\
= A - A^2 + A^2(A - AX - XA^2) \\
\qquad{} + 2A(A - AX - XA^2)A^2 \\
= A - A^2 + (A^3 - A^3 X - A^2 XA^2) \\
\qquad + 2(A^4 - A^2 XA^2 - AXA^4) \\
= A - A^2 - 3A^2 XA^2 \\
= A - A^2 \\
\qquad{} - 3A^2(A - AX - XA^2)A^2 \\
= A - A^2 \\
\qquad{} - 3(A^5 - A^3 XA^2 - A^2 XA^4) \\
= A - A^2.
\end{gathered}
$$

Để hoàn thành lời giải, ta phải kiểm tra rằng $$X = A - A^2$$ thực sự là một nghiệm. Bước này giống như trong Lời giải 1.

**Lời giải 3.** Đặt $$B = I - A + A^2$$, khi đó $$B$$ là ma trận nghịch đảo của $$I + A$$. Nhân với $$B$$ từ bên trái, phương trình tương đương với

$$
X + BXA^2 = BA. \tag{1}
$$

Bây giờ giả sử $$X$$ thỏa mãn phương trình. Nhân với $$A^2$$ từ bên phải và dùng $$A^3 = 0$$, ta được $$XA^2 = 0$$. Do đó phương trình rút gọn thành $$X = BA = A - A^2$$.

Mặt khác, $$X = BA$$ hiển nhiên thỏa mãn (1).
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Gợi ý:** Các tập $$X$$ và $$Y$$ thỏa mãn $$\min(Y) > \max(X)$$ được xác định duy nhất bởi $$X \cup Y$$.

**Lời giải 1.** Số cách chọn $$(X, Y)$$ là $$\binom{k + a}{k} \cdot \binom{n + k + a}{n}$$.

Số cách chọn như vậy thỏa mãn $$\min(Y) > \max(X)$$ bằng $$\binom{n + k + a}{n + k}$$, vì đây là số cách chọn tập $$n + k$$ phần tử $$X \cup Y$$, và hợp này cùng với điều kiện $$\min(Y) > \max(X)$$ xác định $$X$$ và $$Y$$ một cách duy nhất (chú ý đặc biệt rằng không phần tử nào của $$X$$ lớn hơn $$k + a$$). Do đó xác suất là

$$
\begin{gathered}
\frac{\binom{n + k + a}{n + k}}{\binom{k + a}{k} \cdot \binom{n + k + a}{n}} \\
= \frac{1}{\binom{n + k}{k}}
\end{gathered}
$$

trong đó có thể thấy đẳng thức bằng cách khai triển các hệ số nhị thức ở hai vế thành giai thừa và rút gọn.

Vì vế phải không phụ thuộc vào $$a$$, điều cần chứng minh được suy ra.

**Lời giải 2.** Gọi $$f$$ là song ánh tăng từ $$\{1, 2, \ldots, k + a\}$$ vào $$\{1, \ldots, k + a + n\} \setminus Y$$. Chú ý rằng $$\min(Y) > \max(X)$$ khi và chỉ khi $$\min(Y) > \max(f(X))$$.

Chú ý rằng

$$
\begin{gathered}
\bigl\{Z_n := Y,\ Z_k := f(X), \\
Z_a := f\bigl(\{1, 2, \ldots, k + a\} \setminus X\bigr)\bigr\}
\end{gathered}
$$

là một phân hoạch ngẫu nhiên của

$$
\{1, \ldots, n + k + a\} = Z_n \sqcup Z_k \sqcup Z_a
$$

thành một tập con $$n$$ phần tử, một tập con $$k$$ phần tử và một tập con $$a$$ phần tử.

Nếu cố định một tập con $$a$$ phần tử $$Z_a$$, thì xác suất có điều kiện để $$\min(Z_k) > \max(Z_n)$$ luôn bằng $$1/\binom{n + k}{k}$$. Do đó xác suất toàn phần cũng bằng $$1/\binom{n + k}{k}$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Josef Tkadlec.*

**Gợi ý:** Để có một cận trên, dùng việc một số khoảng trống sau $$n$$ bước vẫn còn nguyên sau một số bước tiếp theo.

**Lời giải.** Đặt $$d^\star = \sup\{d \mid d \text{ là số tốt}\}$$. Ta sẽ chỉ ra rằng $$d^\star = \ln(2) \doteq 0.693$$.

1. $$d^\star \leqslant \ln 2$$:

   Giả sử một số $$d$$ nào đó là tốt và gọi $$a_1, a_2, \ldots$$ là dãy minh chứng.

   Cố định một số nguyên $$n$$. Theo giả thiết, đoạn đầu $$a_1, \ldots, a_n$$ của dãy chia đoạn $$[0, d]$$ thành $$n + 1$$ phần, mỗi phần có độ dài không quá $$1/n$$.

   Gọi $$0 \leqslant \ell_1 \leqslant \ell_2 \leqslant \cdots \leqslant \ell_{n+1}$$ là độ dài của các phần này. Bây giờ với mỗi $$k = 1, \ldots, n$$, sau khi đặt thêm $$k$$ số hạng tiếp theo $$a_{n+1}, \ldots, a_{n+k}$$, ít nhất $$n + 1 - k$$ phần ban đầu này vẫn còn nguyên. Do đó $$\ell_{n+1-k} \leqslant \frac{1}{n + k}$$. Do đó

   $$
   \begin{gathered}
   d = \ell_1 + \cdots + \ell_{n+1} \\
   \leqslant \frac{1}{n} + \frac{1}{n + 1} \\
   {}+ \cdots + \frac{1}{2n}.
   \end{gathered}
   \tag{2}
   $$

   Khi $$n \to \infty$$, vế phải tiến đến $$\ln(2)$$, cho thấy $$d \leqslant \ln(2)$$.

   Do đó $$d^\star \leqslant \ln 2$$ như mong muốn.

2. $$d^\star \geqslant \ln 2$$:

   Nhận xét rằng

   $$
   \begin{gathered}
   \ln 2 = \ln 2n - \ln n \\
   = \sum_{i=1}^{n} \ln(n + i) - \ln(n + i - 1) \\
   = \sum_{i=1}^{n} \ln\biggl(1 + \frac{1}{n + i - 1}\biggr).
   \end{gathered}
   $$

   Hiểu các số hạng của tổng như các độ dài, ta xem tổng này như các độ dài của một phân hoạch đoạn $$[0, \ln 2]$$ thành $$n$$ phần. Hơn nữa, độ dài lớn nhất của các phần là $$\ln(1 + 1/n) < 1/n$$.

   Thay $$n$$ bằng $$n + 1$$ trong tổng thì giá trị của tổng không đổi, số hạng $$\ln(1 + 1/n)$$ bị bỏ đi, và hai số hạng sau được thêm vào:

   $$
   \begin{gathered}
   \ln\biggl(1 + \frac{1}{2n}\biggr) \\
{}+ \ln\biggl(1 + \frac{1}{2n + 1}\biggr) \\
   = \ln\biggl(1 + \frac{1}{n}\biggr).
   \end{gathered}
   $$

   Phép biến đổi này có thể thực hiện bằng cách thêm một điểm chia vào đoạn có độ dài $$\ln(1 + 1/n)$$.

   Tổng cộng, ta thu được một cách thêm các điểm chia lần lượt từng điểm một, luôn giữ điều kiện rằng khi ta có $$n - 1$$ điểm chia và $$n$$ đoạn chia, tất cả các đoạn chia đều nhỏ hơn $$1/n$$.

   Các số hạng đầu tiên của dãy được xây dựng sẽ là $$a_1 = \ln \frac{3}{2}$$, $$a_2 = \ln \frac{5}{4}$$, $$a_3 = \ln \frac{7}{4}$$, $$a_4 = \ln \frac{9}{8}$$, $$\ldots$$.

**Nhận xét.** Nhận xét này thực ra mô tả cùng một lời giải từ một cách xem khác và một số ý tưởng đằng sau nó. Nó có thể được xóa sau khi chấm bài xong. Đánh giá (2) khá tự nhiên. Để chứng minh vế phải tiến đến $$\ln 2$$, ta dùng một số đánh giá tích phân:

$$
\int_n^{2n+1} \frac{1}{x}\, dx = \ln(2n + 1) - \ln n.
$$

Ở đây ta có thể nhận thấy rằng

$$
\int_n^{2n} \frac{1}{x}\, dx = \ln 2
$$

không phụ thuộc vào $$n$$. Điều này có thể giúp ta trong việc xây dựng, vì đẳng thức trên có nghĩa là

$$
\begin{gathered}
I_1 = \int_n^{n+1} \frac{1}{x}\, dx = \int_{2n}^{2n+1} \frac{1}{x}\, dx \\
{}+ \int_{2n+1}^{2n+2} \frac{1}{x}\, dx = I_2 + I_3,
\end{gathered}
$$

do đó, đoạn có độ dài $$I_1$$ có thể được chia thành hai đoạn có độ dài $$I_2$$ và $$I_3$$. Thực ra, sau khi đặt điểm $$a_n$$ trong cách xây dựng với $$d = \ln 2$$, độ dài của $$n + 1$$ đoạn là

$$
\begin{gathered}
\int_{n+1}^{n+2} \frac{1}{x}\, dx,\ \int_{n+2}^{n+3} \frac{1}{x}\, dx, \\
\ldots,\ \int_{2n+1}^{2n+2} \frac{1}{x}\, dx
\end{gathered}
$$

với tổng độ dài

$$
d = \int_{n+1}^{2n+2} \frac{1}{x}\, dx = \ln 2.
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Camille Mau, Đại học Công nghệ Nanyang, Singapore.*

**Gợi ý:** Bắt đầu từ một đoạn thay cho $$\mathbb{R}$$ và dùng tính compact của nó. Hoặc nhớ lại các định lý được gọi là “định lý đặc trưng Lebesgue” và “định lý đặc trưng Baire”.

**Lời giải 1.** Vì $$g$$ cũng phụ thuộc vào $$\varepsilon$$, ta dùng ký hiệu $$g(x, \varepsilon)$$. Chỉ xét $$\varepsilon = 1/n$$ với $$n$$ nguyên dương là đủ để đạt được kết luận, do đó ta có thể dùng $$\min\{g(x, 1/m) \mid m \leqslant n\}$$ thay cho $$g(x, 1/n)$$ và như vậy giả sử $$g(x, \varepsilon)$$ giảm theo $$\varepsilon$$.

Với mọi $$x \in \mathbb{R}$$, chọn $$\delta_n(x) = \min\{1/n, g(x, 1/n)\}$$. Trong các lân cận $$\delta_n(x)$$ của mọi $$x$$, chọn (dùng tính compact địa phương của tập số thực) một phủ hữu hạn địa phương, tối tiểu theo quan hệ bao hàm $$\{U_i\}$$. Từ tính tối tiểu theo bao hàm suy ra rằng ta có thể đánh số $$U_i$$ với $$i \in \mathbb{Z}$$ sao cho $$U_i \cap U_j \neq \varnothing$$ chỉ khi $$\lvert i - j \rvert \leqslant 1$$ và việc đánh số đi từ trái sang phải trên trục số thực. Với một $$n$$ đã cho, gọi $$x_i$$ là tâm của $$U_i$$ và $$\delta_i = \delta_n(x_i)$$, sao cho $$U_i = (x_i - \delta_i, x_i + \delta_i)$$ và $$\delta_i < 1/n$$ với mọi $$i$$.

Bây giờ định nghĩa một hàm liên tục $$f_n : \mathbb{R} \to \mathbb{R}$$ sao cho nó bằng $$f(x_i)$$ trên $$U_i \setminus (U_{i-1} \cup U_{i+1})$$, và sao cho $$f_n$$ thay đổi liên tục giữa $$f(x_{i-1})$$ và $$f(x_i)$$ trên giao $$U_{i-1} \cap U_i$$.

Bây giờ ta chỉ ra rằng $$f_n \to f$$ từng điểm. Cố định một điểm $$x$$ và $$\varepsilon = 1/m > 0$$, và chọn

$$
n > \max \bigl\{1/g(x, \varepsilon),\, m\bigr\}.
$$

Xét cách xây dựng $$f_n$$ với một $$n$$ như vậy bất kỳ. Nhận xét rằng $$g(x, \varepsilon) > 1/n > \delta_i$$ và $$1/n < 1/m$$. Có hai trường hợp:

- $$x$$ thuộc duy nhất $$U_i$$. Khi đó dùng tính đơn điệu của $$g(x, \varepsilon)$$ theo $$\varepsilon$$, ta có

  $$
  \begin{gathered}
  \lvert x_i - x \rvert < \delta_i \\
\leqslant \min\biggl\{g\biggl(x_i, \frac{1}{n}\biggr), g(x, \varepsilon)\biggr\} \\
  \leqslant \min \bigl\{g(x_i, \varepsilon), g(x, \varepsilon)\bigr\}.
  \end{gathered}
  $$

  Do đó

  $$
  \begin{gathered}
\lvert f(x) - f_n(x) \rvert \\
= \lvert f(x) - f(x_i) \rvert < \varepsilon.
\end{gathered}
  $$

- $$x$$ thuộc $$U_{i-1} \cap U_i$$. Tương tự trường hợp trước,

  $$
  \begin{gathered}
\lvert f(x) - f(x_{i-1}) \rvert, \\
\lvert f(x) - f(x_i) \rvert < \varepsilon.
\end{gathered}
  $$

  Vì theo cách xây dựng, $$f_n(x)$$ nằm giữa $$f_n(x_{i-1}) = f(x_{i-1})$$ và $$f_n(x_i) = f(x_i)$$, ta có

  $$
  \lvert f(x) - f_n(x) \rvert < \varepsilon.
  $$

Ta có $$\lvert f(x) - f_n(x) \rvert < \varepsilon$$ đúng với $$n$$ đủ lớn, điều này chứng minh sự hội tụ từng điểm.

**Lời giải 2.** Lời giải này dùng định lý đặc trưng Baire: *Một hàm $$f : \mathbb{R} \to \mathbb{R}$$ là giới hạn từng điểm của các hàm liên tục khi và chỉ khi hạn chế của nó lên mọi tập con đóng khác rỗng của $$\mathbb{R}$$ có một điểm liên tục.*

Giả sử điều ngược lại, xét theo định lý trên: $$A \subseteq \mathbb{R}$$ là một tập đóng khác rỗng và $$f$$ không có điểm liên tục nào trong $$A$$. Ta coi như $$f$$ chỉ được xác định trên $$A$$.

Khi đó với mọi $$x \in A$$ tồn tại các số hữu tỷ $$p < q$$ sao cho $$\limsup_x f > q$$, $$\liminf_x f < p$$. Áp dụng định lý phạm trù Baire: *Nếu một không gian mêtric đầy đủ $$A$$ là hợp đếm được của các tập thì một trong các tập đó trù mật trong một hình cầu mêtric bán kính dương của $$A$$.* Suy ra tồn tại $$p$$ và $$q$$ dùng được cho một tập con $$B \subset A$$ trù mật trên một hình cầu nào đó (theo mêtric cảm sinh của trục số thực) $$A_1 \subset A$$. Từ đó cả hai tập $$Q = f^{-1}(q, \infty)$$ và $$P = f^{-1}(-\infty, p)$$ đều trù mật trong $$A_1$$.

Chọn $$\varepsilon = (q - p)/10$$ và tìm $$k$$ sao cho tập $$S = \{x : g(x) > 1/k\}$$ cũng trù mật trên một hình cầu nào đó $$A_2 \subset A_1$$. Chia $$S$$ thành các tập con gồm những điểm mà $$f(x) > (p + q)/2$$ và những điểm mà $$f(x) \leqslant (p + q)/2$$; một trong hai tập này lại trù mật ở đâu đó trong $$A_3$$, chẳng hạn tập thứ hai.

Bây giờ lấy một điểm bất kỳ $$y \in A_3 \cap Q$$ và một điểm $$x$$ rất gần $$y$$ (trong khoảng cách $$\min(1/k, g(y))$$) với $$g(x) > 1/k$$ nhưng $$f(x) \leqslant (p + q)/2$$. Cặp $$x, y$$ này mâu thuẫn với tính chất của $$f$$ trong đề bài.

**Lời giải 3.** Lời giải này dùng định lý đặc trưng Lebesgue: *Nếu $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số và, với mọi số thực $$c$$, các tập mức dưới và mức trên $$\{x \mid f(x) \geqslant c\}$$, $$\{x \mid f(x) \leqslant c\}$$ là giao đếm được của các tập mở, thì $$f$$ là giới hạn từng điểm của các hàm liên tục.*

Bây giờ lời giải suy ra từ công thức với một giao đếm được của các hợp các khoảng:

$$
\begin{gathered}
\{x \mid f(x) \geqslant c\} \\
= \bigcap_{n,k=1}^{\infty}\ \bigcup_{\substack{y \in \mathbb{R} \\ f(y) \geqslant c}} \\
\qquad \biggl(y - \min\biggl\{\frac{1}{k}, g\biggl(y, \frac{1}{n}\biggr)\biggr\}, \\
\qquad y + \min\biggl\{\frac{1}{k}, g\biggl(y, \frac{1}{n}\biggr)\}\biggr)
\end{gathered}
\tag{∗}
$$

và công thức tương tự cho $$\{x : f(x) \leqslant c\}$$. Còn phải chứng minh (∗).

Vế trái hiển nhiên nằm trong vế phải, chỉ cần đặt $$y = x$$.

Để chứng minh bao hàm ngược lại, giả sử điều ngược lại, rằng $$f(x) < c$$, nhưng $$x$$ nằm trong vế phải. Chọn một số nguyên dương $$n$$ sao cho $$f(x) < c - 1/n$$ và $$k$$ sao cho $$g(x, 1/n) > 1/k$$. Khi đó, vì $$x$$ thuộc vế phải, ta thấy tồn tại $$y$$ sao cho $$f(y) \geqslant c$$ và

$$
\begin{gathered}
\lvert x - y \rvert < \min\biggl\{g\biggl(y, \frac{1}{n}\biggr), \frac{1}{k}\biggr\} \\
\leqslant \min\biggl\{g\biggl(y, \frac{1}{n}\biggr), g\biggl(x, \frac{1}{n}\biggr)\biggr\},
\end{gathered}
$$

điều này cho $$f(x) \geqslant f(y) - 1/n \geqslant c - 1/n$$, mâu thuẫn.
</details>

<p class="mp-credit">Nguồn: IMC 2021 Online, First Day, August 3, 2021, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
