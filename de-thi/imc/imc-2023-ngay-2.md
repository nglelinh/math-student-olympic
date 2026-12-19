---
layout: page
title: "IMC 2023, ngày thi thứ hai (3/8/2023)"
lang: vi
permalink: /de-thi/imc/imc-2023-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2023, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 3/8/2023 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 6 đến 10. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 6.** Ivan viết ma trận $$\begin{pmatrix} 2 & 3 \\ 2 & 4 \end{pmatrix}$$ lên bảng. Sau đó anh ấy thực hiện thao tác sau lên ma trận nhiều lần:

- anh ấy chọn một hàng hoặc một cột của ma trận, và
- anh ấy nhân hoặc chia từng phần tử của hàng hoặc cột đã chọn cho phần tử tương ứng của hàng hoặc cột còn lại.

Hỏi sau hữu hạn bước, Ivan có thể thu được ma trận $$\begin{pmatrix} 2 & 4 \\ 2 & 3 \end{pmatrix}$$ hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Gọi $$V$$ là tập tất cả các hàm liên tục $$f : [0, 1] \to \mathbb{R}$$, khả vi trên $$(0, 1)$$, có tính chất $$f(0) = 0$$ và $$f(1) = 1$$. Xác định tất cả $$\alpha \in \mathbb{R}$$ sao cho với mọi $$f \in V$$, tồn tại $$\xi \in (0, 1)$$ nào đó sao cho

$$
f(\xi) + \alpha = f'(\xi).
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Cho $$T$$ là một cây có $$n$$ đỉnh; tức là một đồ thị đơn liên thông trên $$n$$ đỉnh không chứa chu trình. Với mỗi cặp đỉnh $$u, v$$, ký hiệu $$d(u, v)$$ là khoảng cách giữa $$u$$ và $$v$$, tức là số cạnh trên đường đi ngắn nhất trong $$T$$ nối $$u$$ với $$v$$.

Xét các tổng

$$
\begin{gathered}
W(T) = \sum_{\substack{\{u, v\} \subseteq V(T) \\ u \neq v}} d(u, v) \\
\text{và} \\
H(T) = \sum_{\substack{\{u, v\} \subseteq V(T) \\ u \neq v}} \frac{1}{d(u, v)}.
\end{gathered}
$$

Chứng minh rằng

$$
W(T) \cdot H(T) \geqslant \frac{(n - 1)^3(n + 2)}{4}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 9.** Ta nói rằng một số thực $$V$$ là *tốt* nếu tồn tại hai tập con lồi đóng $$X, Y$$ của hình lập phương đơn vị trong $$\mathbb{R}^3$$, mỗi tập có thể tích $$V$$, sao cho với mỗi mặt phẳng trong ba mặt phẳng tọa độ (tức là các mặt phẳng được căng bởi hai trong ba trục tọa độ), hình chiếu của $$X$$ và $$Y$$ lên mặt phẳng đó rời nhau.

Tìm $$\sup\{V \mid V \text{ tốt}\}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 10.** Với mỗi số nguyên dương $$n$$, gọi $$f(n), g(n)$$ là các số nguyên dương nhỏ nhất sao cho

$$
1 + \frac{1}{1!} + \frac{1}{2!} + \ldots + \frac{1}{n!} = \frac{f(n)}{g(n)}.
$$

Xác định xem có tồn tại số nguyên dương $$n$$ sao cho $$g(n) > n^{0.999\, n}$$ hay không.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: Alex Avdiushenko, Đại học Neapolis Paphos, Síp.*

**Gợi ý:** Dựng một đại lượng bất biến không thay đổi trong quá trình Ivan thực hiện.

**Lời giải.** Ta chứng tỏ rằng xuất phát từ $$A = \begin{pmatrix} 2 & 3 \\ 2 & 4 \end{pmatrix}$$, Ivan không thể đạt tới ma trận $$B = \begin{pmatrix} 2 & 4 \\ 2 & 3 \end{pmatrix}$$.

Trước hết nhận xét rằng các thao tác được phép giữ nguyên tính dương của các phần tử: mọi ma trận mà Ivan có thể đạt tới đều chỉ có các phần tử dương.

Với mỗi ma trận $$X = \begin{pmatrix} x_{11} & x_{12} \\ x_{21} & x_{22} \end{pmatrix}$$ có các phần tử dương, đặt $$L(X) = \begin{pmatrix} \log_2 x_{11} & \log_2 x_{12} \\ \log_2 x_{21} & \log_2 x_{22} \end{pmatrix}$$. Bằng cách lấy logarit các phần tử, các bước trong trò chơi của Ivan được thay bằng việc cộng hoặc trừ một hàng hoặc một cột vào hàng hoặc cột còn lại. Các phép biến đổi sơ cấp trên hàng và cột như vậy giữ nguyên định thức. Do đó, nếu các ma trận trong trò chơi là $$A = X_0, X_1, X_2, \ldots$$, thì ta có $$\det L(A) = \det L(X_1) = \det L(X_2) = \ldots$$, và chỉ cần kiểm tra rằng $$\det L(A) \neq \det L(B)$$.

Thật vậy,

$$
\begin{gathered}
\det L(A) = \log_2 2 \cdot \log_2 4 - \log_2 4 \cdot \log_2 3 \\
= \log_2(4/3) > 0
\end{gathered}
$$

và tương tự $$\det L(B) < 0$$, nên $$\det L(A) \neq \det L(B)$$.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: Mike Daas, Đại học Leiden.*

**Gợi ý:** Tìm một hàm $$h \in V$$ sao cho $$h' - h$$ là hằng số, rồi áp dụng định lý Rolle cho $$f - h$$. Cách khác, có thể áp dụng định lý giá trị trung bình Cauchy với một số hàm phụ.

**Lời giải 1.** Trước hết xét hàm

$$
\begin{gathered}
h(x) = \frac{e^x - 1}{e - 1}, \\
\text{hàm này có tính chất} \quad h'(x) = \frac{e^x}{e - 1}.
\end{gathered}
$$

Chú ý rằng $$h \in V$$ và $$h'(x) - h(x) = 1/(e - 1)$$ là hằng số. Vì vậy, $$\alpha = 1/(e - 1)$$ là giá trị duy nhất có thể thỏa mãn điều kiện của bài toán. Với $$f \in V$$ tùy ý, đặt

$$
\begin{gathered}
g(x) = f(x)e^{-x} + h(-x), \\
\text{với } g(0) = 0 \text{ và cũng có} \\
g(1) = e^{-1} + \frac{e^{-1} - 1}{e - 1} = 0.
\end{gathered}
$$

Ta tính được

$$
g'(x) = f'(x)e^{-x} - f(x)e^{-x} - h'(-x).
$$

Bây giờ áp dụng định lý Rolle cho $$g$$ trên đoạn $$[0, 1]$$; ta được một $$\xi \in (0, 1)$$ nào đó có tính chất

$$
\begin{gathered}
g'(\xi) = 0 \\
\implies f'(\xi)e^{-\xi} - f(\xi)e^{-\xi} - \frac{e^{-\xi}}{e - 1} = 0 \\
\implies f'(\xi) = f(\xi) + \frac{1}{e - 1},
\end{gathered}
$$

điều này cho thấy $$\alpha = 1/(e - 1)$$ thực sự thỏa mãn điều kiện của bài toán.

**Lời giải 2.** Nhận xét rằng biểu thức $$f'(x) - f(x)$$ xuất hiện trong đạo hàm của hàm $$F(x) = f(x) \cdot e^{-x}$$: $$F'(x) = \bigl(f'(x) - f(x)\bigr)e^{-x}$$.

Áp dụng định lý giá trị trung bình Cauchy cho $$F(x)$$ và hàm $$G(x) = -e^{-x}$$. Theo định lý, có $$\xi \in (0, 1)$$ nào đó sao cho

$$
\frac{F'(\xi)}{G'(\xi)} = \frac{F(1) - F(0)}{G(1) - G(0)}
$$

$$
f'(\xi) - f(\xi) = \frac{e^{-1} - 0}{-e^{-1} + 1} = \frac{1}{e - 1}.
$$

Điều này chứng minh tính chất cần thiết với $$a = \dfrac{1}{e - 1}$$.

Bây giờ ta chứng tỏ rằng không có $$\alpha$$ nào khác. Chọn $$f$$ và $$F$$ sao cho $$\dfrac{F'(x)}{G'(x)} = f'(x) - f(x) = \dfrac{1}{e - 1}$$ là hằng số. Điều đó có nghĩa là

$$
F'(x) = \frac{G'(x)}{e - 1} = \frac{e^{-x}}{e - 1},
$$

$$
F(x) = \frac{1 - e^{-x}}{e - 1},
$$

$$
f(x) = F(x) \cdot e^x = \frac{e^x - 1}{e - 1}.
$$

Với cách chọn này ta có $$f(0) = 0$$ và $$f(1) = 1$$, nên $$f \in V$$, và $$f'(x) - f(x) \equiv \dfrac{1}{e - 1}$$ với mọi $$x$$, nên với hàm này giá trị duy nhất có thể có của $$\alpha$$ là $$\dfrac{1}{e - 1}$$.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: Slobodan Filipovski, Đại học Primorska, Koper.*

**Gợi ý:** Có $$n - 1$$ cặp $$u, v$$ với $$d(u, v) = 1$$; trong mọi trường hợp khác $$d(u, v) \geqslant 2$$.

**Lời giải.** Đặt $$k = \binom{n}{2}$$ và cho $$x_1 \leqslant x_2 \leqslant \ldots \leqslant x_k$$ là các khoảng cách giữa các cặp đỉnh trong cây $$T$$. Khi đó

$$
\begin{gathered}
W(T) \cdot H(T) = (x_1 + x_2 + \ldots + x_k) \\
\cdot \left(\frac{1}{x_1} + \frac{1}{x_2} + \ldots + \frac{1}{x_k}\right).
\end{gathered}
$$

Vì cây có đúng $$n - 1$$ cạnh, nên có đúng $$n - 1$$ cặp đỉnh cách nhau khoảng cách một, tức là $$x_1 = x_2 = \ldots = x_{n-1} = 1$$. Do đó

$$
\begin{gathered}
W(T) \cdot H(T) \\
= (n - 1 + x_n + x_{n+1} + \ldots + x_k) \\
\cdot \left(n - 1 + \frac{1}{x_n} + \frac{1}{x_{n+1}} + \ldots + \frac{1}{x_k}\right) \\
= (n - 1)^2 \\
+ (n - 1)\left(\left(x_n + \frac{1}{x_n}\right) + \ldots + \left(x_k + \frac{1}{x_k}\right)\right) \\
+ (x_n + \ldots + x_k)\left(\frac{1}{x_n} + \ldots + \frac{1}{x_k}\right).
\end{gathered}
$$

Từ bất đẳng thức Cauchy ta có

$$
\begin{gathered}
(x_n + \ldots + x_k)\left(\frac{1}{x_n} + \ldots + \frac{1}{x_k}\right) \\
\geqslant (1 + 1 + \ldots + 1)^2 = (k - n + 1)^2 \\
= \frac{(n - 1)^2(n - 2)^2}{4}.
\end{gathered}
$$

Đẳng thức xảy ra khi và chỉ khi $$x_n = x_{n+1} = \ldots = x_k$$.

Bây giờ ta tìm giá trị nhỏ nhất của biểu thức $$\left(x_n + \dfrac{1}{x_n}\right) + \ldots + \left(x_k + \dfrac{1}{x_k}\right)$$, trong đó $$x_i \in [2, n - 1]$$. Rõ ràng giá trị nhỏ nhất đạt được khi $$x_n = x_{n+1} = \ldots = x_k = 2$$. Do đó ta có

$$
\begin{gathered}
W(T) \cdot H(T) \\
\geqslant (n - 1)^2 + (n - 1)\left(\left(2 + \frac{1}{2}\right)(k - n + 1)\right) \\
+ \frac{(n - 1)^2(n - 2)^2}{4} \\
= \frac{(n - 1)^3(n + 2)}{4}.
\end{gathered}
$$

Đẳng thức xảy ra khi $$x_1 = \ldots = x_{n-1} = 1$$ và $$x_n = x_{n+1} = \ldots = x_k = 2$$, tức là giá trị nhỏ nhất đạt được với cây mà $$n - 1$$ cặp đỉnh cách nhau khoảng cách một, và $$k - (n - 1) = \frac{(n-1)(n-2)}{2}$$ cặp còn lại cách nhau khoảng cách hai. Cây duy nhất thỏa mãn các điều kiện này là đồ thị hình sao $$S_n$$. Trong trường hợp này ta có

$$
\begin{gathered}
W(S_n) \cdot H(S_n) = (n - 1)^2 \cdot \frac{(n - 1)(n + 2)}{4} \\
= \frac{(n - 1)^3(n + 2)}{4}.
\end{gathered}
$$
</details>

<details markdown="1">
<summary>Bài 9</summary>

*Người đề xuất: Josef Tkadlec và Arseniy Akopyan.*

**Gợi ý:** Hai khối có thể được thay bằng một cặp đối xứng qua trung điểm của hình lập phương.

**Lời giải.** Ta chứng minh rằng $$\sup\{V \mid V \text{ tốt}\} = 1/4$$.

Ta sẽ dùng hình lập phương đơn vị $$U = [-1/2, 1/2]^3$$.

Khi $$\varepsilon \to 0$$, các hình hộp song song với các trục $$X = [-1/2, -\varepsilon] \times [-1/2, -\varepsilon] \times [-1/2, 1/2]$$ và $$Y = [\varepsilon, 1/2] \times [\varepsilon, 1/2] \times [-1/2, 1/2]$$ cho thấy $$\sup\{V\} \geqslant 1/4$$.

Để chứng minh cận còn lại, xét hai khối lồi thỏa mãn điều kiện $$X, Y$$. Với mọi điểm $$P = [x, y, z] \in U$$ có $$xyz \neq 0$$, gọi $$\overline{P} = \{[\pm x, \pm y, \pm z]\}$$ là tập gồm 8 điểm (điểm $$P$$ ban đầu và 7 điểm "đối xứng" của nó). Nếu với mỗi $$P$$ như vậy ta có $$\lvert \overline{P} \cap (X \cup Y) \rvert \leqslant 4$$, thì kết luận suy ra bằng cách lấy tích phân. Giả sử ngược lại và cho $$P$$ là một điểm với $$\lvert \overline{P} \cap (X \cup Y) \rvert \geqslant 5$$. Dưới đây ta sẽ hoàn tất chứng minh bằng cách lập luận rằng:

(1) ta có thể thay một trong hai khối (khối "dày") bằng ảnh đối xứng của khối kia qua gốc tọa độ, và

(2) với các cặp khối đối xứng như vậy, thực tế ta có $$\lvert \overline{P} \cap (X \cup Y) \rvert \leqslant 4$$ với mọi $$P$$.

Để chứng minh Khẳng định (1), ta nói rằng một khối lồi là *dày* nếu mỗi hình chiếu trong ba hình chiếu của nó chứa gốc tọa độ. Ta khẳng định rằng một trong hai khối $$X, Y$$ là dày. Đây là một phép xét trường hợp ngắn trên 8 điểm của $$\overline{P}$$. Vì $$\lvert \overline{P} \cap (X \cup Y) \rvert \geqslant 5$$, theo nguyên lý Dirichlet, ta tìm được một cặp điểm trong $$\overline{P} \cap (X \cup Y)$$ đối xứng qua gốc tọa độ. Nếu cả hai điểm thuộc một khối (chẳng hạn thuộc $$X$$), thì do $$X$$ lồi, gốc tọa độ thuộc $$X$$, nên $$X$$ dày. Ngược lại, đánh số $$\overline{P}$$ là $$ABCDA'B'C'D'$$. Không mất tính tổng quát, $$A \in X$$, $$C' \in Y$$ là cặp điểm trong $$\overline{P}$$ đối xứng qua gốc tọa độ. Không mất tính tổng quát, ít nhất 3 điểm của $$\overline{P}$$ thuộc $$X$$. Vì $$X, Y$$ có các hình chiếu rời nhau, ta có $$C, B', D' \not\in X$$, nên không mất tính tổng quát $$B, D \in X$$. Khi đó $$Y$$ không thể chứa điểm nào khác của $$\overline{P}$$ (ngoài $$C'$$), nên $$X$$ phải chứa ít nhất 4 điểm của $$\overline{P}$$ và do đó $$A' \in X$$. Nhưng khi đó mỗi hình chiếu của $$X$$ chứa gốc tọa độ, nên $$X$$ thực sự dày.

Chú ý rằng nếu $$X$$ dày thì không hình chiếu nào trong ba hình chiếu của $$Y$$ chứa gốc tọa độ. Xét ảnh đối xứng $$Y' = -Y$$ của $$Y$$ qua gốc tọa độ. Khi đó $$(Y, Y')$$ là một cặp thỏa mãn điều kiện có cùng thể tích với $$(X, Y)$$: hai khối $$Y$$ và $$Y'$$ rõ ràng có thể tích bằng nhau là $$V$$ và có các hình chiếu rời nhau (do tính lồi, vì các hình chiếu của $$Y$$ không chứa gốc tọa độ). Điều này chứng minh Khẳng định (1).

Khẳng định (2) suy ra từ một phép xét trường hợp nhỏ tương tự trên bộ 8 điểm $$\overline{P}$$: Phản chứng, giả sử $$\lvert \overline{P} \cap Y' \rvert = \lvert \overline{P} \cap Y \rvert \geqslant 3$$. Không mất tính tổng quát $$A \in Y'$$. Khi đó $$C' \in Y$$, nên $$C, B', D' \not\in Y'$$, nên không mất tính tổng quát $$B, D \in Y'$$. Khi đó $$B', D' \in Y$$, mâu thuẫn với việc $$(Y, Y')$$ thỏa mãn điều kiện.

**Nhận xét.** Có thêm các ví dụ với $$V \to 1/4$$, chẳng hạn $$X$$ là hợp của hai hình chóp tam giác có đáy $$ACD'$$ – một hình có đỉnh $$D$$, một hình có đỉnh tại gốc tọa độ (và $$Y$$ đối xứng với $$X$$ qua gốc tọa độ).

**Nhận xét.** Từ "lồi" là quan trọng. Chẳng hạn, trong hình lập phương $$3 \times 3 \times 3$$, ta có thể đặt $$X$$ là một hình lập phương con $$2 \times 2 \times 2$$, và $$Y$$ là hình chữ L ba chiều (không lồi) gồm 7 hình lập phương đơn vị. Điều này cho thấy nếu không có tính lồi thì ta có $$V \geqslant 7/27 > 1/4$$.
</details>

<details markdown="1">
<summary>Bài 10</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp Saint Petersburg.*

**Lời giải.** Ta chứng tỏ rằng tồn tại một số $$n$$ như vậy.

Đặt $$\varepsilon = 10^{-10}$$. Gọi một số nguyên tố $$p$$ là *đặc biệt*, nếu với một $$k \in \{1, 2, \ldots, p - 1\}$$ nào đó, tồn tại ít nhất $$\varepsilon \cdot k$$ số nguyên dương $$j \leqslant k$$ sao cho $$p$$ chia hết $$f(j)$$.

**Bổ đề.** Chỉ có hữu hạn số nguyên tố đặc biệt.

*Chứng minh.* Cho $$p$$ là một số nguyên tố đặc biệt, và $$p$$ chia hết $$f(j)$$ với ít nhất $$\varepsilon \cdot k$$ giá trị $$j \in \{1, 2, \ldots, k\}$$. Chú ý rằng nếu $$p$$ chia hết $$f(j)$$ và $$f(j + r)$$, thì $$p$$ chia hết

$$
\begin{gathered}
(j + r)!\left(\frac{f(j + r)}{g(j + r)} - \frac{f(j)}{g(j)}\right) \\
= 1 + (j + r) + (j + r)(j + r - 1) \\
+ \ldots + (j + r) \ldots (j + 2)
\end{gathered}
$$

là một đa thức bậc $$r - 1$$ theo $$j$$. Vậy, với $$r$$ cố định, biểu thức này đồng dư với 0 theo môđun $$p$$ với nhiều nhất $$r - 1$$ giá trị của $$j$$. Xét $$\geqslant \varepsilon \cdot k$$ giá trị $$j \in \{1, 2, \ldots, k\}$$ của ta và xét các khoảng cách giữa các $$j$$ liên tiếp. Số các khoảng cách lớn hơn $$2/\varepsilon$$ không vượt quá $$\varepsilon \cdot k/2$$ (vì tổng tất cả các khoảng cách nhỏ hơn $$k$$). Do đó, ít nhất $$\varepsilon \cdot k/2 - 1$$ khoảng cách không vượt quá $$2/\varepsilon$$. Nhưng số các khoảng cách nhỏ như vậy bị chặn trên bởi một hằng số (không phụ thuộc vào $$k$$) theo nhận xét trên. Do đó, $$k$$ bị chặn, và vì $$p$$ chia hết $$f(1)f(2) \ldots f(k)$$, nên $$p$$ cũng bị chặn.

Bây giờ ta muốn chặn dưới tích $$g(1)g(2) \ldots g(n)$$ (với một số nguyên $$n$$ lớn). Cho $$p \leqslant n$$ là một số nguyên tố không đặc biệt. Mục tiêu trước mắt của ta là chứng minh rằng

$$
\begin{gathered}
\nu_p\bigl(g(1)g(2) \ldots g(n)\bigr) \\
\geqslant (1 - \varepsilon)\nu_p(1! \cdot 2! \cdot \ldots \cdot n!)
\end{gathered} \tag{1}
$$

Chia các số $$p, p + 1, \ldots, n$$ thành các khoảng có độ dài $$p$$ (có thể trừ khoảng cuối ngắn hơn): $$\{p, p + 1, \ldots, 2p - 1\}, \ldots, \{p\lfloor n/p \rfloor, \ldots, n\}$$. Chú ý rằng trong mỗi khoảng $$\Delta = [a \cdot p,\, a \cdot p + k]$$, mọi giai thừa $$x!$$ với $$x \in \Delta$$ đều có cùng định giá $$p$$-adic, ký hiệu nó là $$T = \nu_p\bigl((ap)!\bigr)$$. Ta khẳng định rằng ít nhất $$(1 - \varepsilon)(k + 1)$$ định giá của $$g(x)$$, $$x \in \Delta$$, bằng cùng một số $$T$$. Thật vậy, nếu $$j = 0$$ hoặc $$1 \leqslant j \leqslant k$$ và $$f(j)$$ không chia hết cho $$p$$, thì

$$
\begin{gathered}
\frac{1}{(ap)!} + \frac{1}{(ap + 1)!} + \ldots + \frac{1}{(ap + j)!} \\
= \frac{1}{(ap)!} \cdot \frac{A}{B}
\end{gathered}
$$

trong đó $$A \equiv f(j) \pmod{p}$$, $$B \equiv g(j) \pmod{p}$$, nên tổng này có cùng định giá $$p$$-adic với $$1/(ap)!$$, vốn nhỏ hơn hẳn định giá của tổng $$\sum_{i=0}^{ap-1} 1/i!$$, điều này cho $$\nu_p\bigl(g(ap + j)\bigr) = \nu_p\bigl((ap)!\bigr)$$. Dùng điều này cho mọi đoạn $$\Delta$$, ta được (1).

Bây giờ, dùng (1) cho tất cả các số nguyên tố không đặc biệt, ta được

$$
A \cdot g(1)g(2) \ldots g(n) \geqslant (1! \cdot 2! \cdot \ldots \cdot n!)^{1 - \varepsilon},
$$

trong đó $$A = \prod_{p,k} p^{\nu_p(g(k))}$$, $$p$$ chạy qua các số nguyên tố không đặc biệt, $$k$$ từ 1 đến $$n$$. Vì $$\nu_p(g(k)) \leqslant \nu_p(k!) = \sum_{i=1}^{\infty} \lfloor k/p^i \rfloor \leqslant k$$, ta được

$$
A \leqslant \Bigl(\prod_{p} p\Bigr)^{1 + 2 + \ldots + n} \leqslant C^{n^2}
$$

với một hằng số $$C$$ nào đó. Nhưng nếu ta có $$g(n) \leqslant n^{0.999n} \leqslant e^n n!^{0.999}$$ với mọi $$n$$, thì

$$
\begin{gathered}
\log\bigl(A \cdot g(1)g(2) \ldots g(n)\bigr) \\
\leqslant O(n^2) + 0.999 \log(1! \cdot 2! \cdot \ldots \cdot n!) \\
< (1 - \varepsilon)\log(1! \cdot 2! \cdot \ldots \cdot n!)
\end{gathered}
$$

với $$n$$ lớn, mâu thuẫn.
</details>

<p class="mp-credit">Nguồn: IMC 2023, Second Day, August 3, 2023, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
