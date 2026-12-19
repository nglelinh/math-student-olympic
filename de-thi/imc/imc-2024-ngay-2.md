---
layout: page
title: "IMC 2024, ngày thi thứ hai (8/8/2024)"
lang: vi
permalink: /de-thi/imc/imc-2024-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2024, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 8/8/2024 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 6 đến 10. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 6.** Chứng minh rằng với mọi hàm $$f : \mathbb{Q} \to \mathbb{Z}$$, tồn tại $$a, b, c \in \mathbb{Q}$$ sao cho $$a < b < c$$, $$f(b) \geqslant f(a)$$ và $$f(b) \geqslant f(c)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Cho $$n$$ là một số nguyên dương. Giả sử $$A$$ và $$B$$ là các ma trận khả nghịch cỡ $$n \times n$$ với các phần tử phức sao cho $$A + B = I$$ (trong đó $$I$$ là ma trận đơn vị) và

$$
(A^2 + B^2)(A^4 + B^4) = A^5 + B^5.
$$

Tìm tất cả các giá trị có thể có của $$\det(AB)$$ với $$n$$ đã cho.
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Định nghĩa dãy $$x_1, x_2, \ldots$$ bởi các số hạng đầu $$x_1 = 2$$, $$x_2 = 4$$ và hệ thức truy hồi

$$
x_{n+2} = 3x_{n+1} - 2x_n + \frac{2^n}{x_n} \quad \text{với } n \geqslant 1.
$$

Chứng minh rằng $$\displaystyle\lim_{n \to \infty} \frac{x_n}{2^n}$$ tồn tại và thỏa mãn

$$
\frac{1 + \sqrt{3}}{2} \leqslant \lim_{n \to \infty} \frac{x_n}{2^n} \leqslant \frac{3}{2}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 9.** Một ma trận $$A = (a_{ij})$$ được gọi là *đẹp* nếu nó có các tính chất sau:

**(i)** tập hợp tất cả các phần tử của $$A$$ là $$\{1, 2, \ldots, 2t\}$$ với một số nguyên $$t$$ nào đó;

**(ii)** các phần tử không giảm trong mỗi hàng và trong mỗi cột: $$a_{i,j} \leqslant a_{i,j+1}$$ và $$a_{i,j} \leqslant a_{i+1,j}$$;

**(iii)** các phần tử bằng nhau chỉ có thể xuất hiện trong cùng một hàng hoặc cùng một cột: nếu $$a_{i,j} = a_{k,\ell}$$ thì $$i = k$$ hoặc $$j = \ell$$;

**(iv)** với mỗi $$s = 1, 2, \ldots, 2t - 1$$, tồn tại $$i \neq k$$ và $$j \neq \ell$$ sao cho $$a_{i,j} = s$$ và $$a_{k,\ell} = s + 1$$.

Chứng minh rằng với mọi số nguyên dương $$m$$ và $$n$$, số ma trận đẹp cỡ $$m \times n$$ là số chẵn.

Chẳng hạn, hai ma trận đẹp cỡ $$2 \times 3$$ duy nhất là $$\begin{pmatrix} 1 & 1 & 1 \\ 2 & 2 & 2 \end{pmatrix}$$ và $$\begin{pmatrix} 1 & 1 & 3 \\ 2 & 4 & 4 \end{pmatrix}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 10.** Ta nói rằng một số nguyên dương không có ước chính phương $$n$$ là *gần nguyên tố* nếu

$$
n \mid x^{d_1} + x^{d_2} + \ldots + x^{d_k} - kx
$$

với mọi số nguyên $$x$$, trong đó $$1 = d_1 < d_2 < \ldots < d_k = n$$ là tất cả các ước dương của $$n$$. Giả sử $$r$$ là một số nguyên tố Fermat (tức là một số nguyên tố có dạng $$2^{2^m} + 1$$ với một số nguyên $$m \geqslant 0$$), $$p$$ là một ước nguyên tố của một số nguyên gần nguyên tố $$n$$, và $$p \equiv 1 \pmod{r}$$. Chứng minh rằng, với ký hiệu như trên, $$d_i \equiv 1 \pmod{r}$$ với mọi $$1 \leqslant i \leqslant k$$.

(Một số nguyên $$n$$ được gọi là *không có ước chính phương* nếu nó không chia hết cho $$d^2$$ với bất kỳ số nguyên $$d > 1$$ nào.)
</div>

## Lời giải

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: Mehdi Golafshan & Markus A. Whiteland, Đại học Liège, Liège.*

**Lời giải 1.** Ta có thể thay $$f(x)$$ bởi hàm $$g(x) = f(1 - x)$$, nên không mất tính tổng quát ta có thể giả sử $$f(0) \leqslant f(1)$$.

Nếu $$f(1) \geqslant f(2)$$ thì ta có thể chọn $$(a, b, c) = (0, 1, 2)$$. Ngược lại ta có $$f(0) \leqslant f(1) < f(2)$$.

Nếu có $$x \in (1, 2)$$ nào đó sao cho $$f(x) \geqslant f(2)$$ thì ta có thể chọn $$(a, b, c) = (1, x, 2)$$; tương tự, nếu có $$x \in (1, 2)$$ nào đó với $$f(x) \leqslant f(1)$$ thì chọn $$(a, b, c) = (0, 1, x)$$. Do đó, trong các trường hợp còn lại ta có $$f(1) \leqslant f(x) \leqslant f(2)$$ với mọi $$x \in (1, 2)$$.

Bây giờ $$f$$ bị chặn trên khoảng $$[1, 2]$$, nên nó chỉ nhận hữu hạn giá trị trên khoảng này. Vì có vô hạn số hữu tỉ trong $$[0, 1]$$, nên có một giá trị $$y$$ được nhận vô hạn lần. Khi đó ta có thể chọn $$1 \leqslant a < b < c \leqslant 2$$ sao cho $$f(a) = f(b) = f(c) = y$$.

**Lời giải 2.** Giả sử phản chứng rằng có một hàm $$f$$ không thỏa mãn khẳng định: với mọi số hữu tỉ $$a, b, c$$ với $$a < b < c$$ ta có $$f(b) < f(a)$$ hoặc $$f(b) < f(c)$$.

Cho $$x$$ và $$y$$ là các số hữu tỉ tùy ý với $$x < y$$. Đặt $$I(x, y) = [x, y] \cap \mathbb{Q}$$. Trước hết ta nhận xét rằng $$\inf f(I(x, y)) = -\infty$$. Thật vậy, nếu cận dưới đúng là hữu hạn, thì vì tập $$f(I(x, y))$$ bị chặn ($$\sup f(I(x, y)) = \max\{f(x), f(y)\}$$) và do đó hữu hạn, nên có ba điểm có cùng giá trị qua $$f$$, điều này dẫn đến mâu thuẫn với giả thiết của ta về $$f$$.

Vậy, quay lại bài toán đang xét, cho $$x$$, $$b$$, $$y$$ là các số hữu tỉ tùy ý với $$x < b < y$$. Áp dụng nhận xét trên cho tập $$I(x, b)$$, tồn tại một điểm $$a \in I(x, b)$$ sao cho $$f(a) < f(b)$$. Tương tự, tồn tại một điểm $$c \in I(b, y)$$ sao cho $$f(c) < f(b)$$. Do đó ta có các điểm $$a, b, c$$ với $$a < b < c$$ và $$f(b) > \max\{f(a), f(c)\}$$, điều này mâu thuẫn với giả thiết của ta về $$f$$.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: Sergey Bondarev, Sergey Chernov, Đại học Tổng hợp Belarus, Minsk.*

**Gợi ý:** Tìm một đa thức $$p(x)$$ sao cho $$p(AB) = 0$$.

**Lời giải 1.** Trước hết nhận xét rằng $$AB = A(I - A) = A - A^2 = (I - A)A = BA$$, nên $$A$$ và $$B$$ giao hoán. Đặt $$C = AB = BA$$; khi đó

$$
\begin{aligned}
A^2 + B^2 &= (A + B)^2 - 2AB = I - 2C, \\
A^4 + B^4 &= (A + B)^4 - 4AB(A + B)^2 + 2A^2B^2 = I - 4C + 2C^2, \\
A^5 + B^5 &= (A + B)^5 - 5AB(A + B)^3 + 5A^2B^2(A + B) = I - 5C + 5C^2,
\end{aligned}
$$

nên

$$
\begin{aligned}
0 &= (A^5 + B^5) - (A^2 + B^2)(A^4 + B^4) = (I - 5C + 5C^2) - (I - 2C)(I - 4C + 2C^2) \\
&= 4C^3 - 5C^2 + C = 4C(C - I)(C - \tfrac{1}{4}I);
\end{aligned}
$$

vì $$C$$ khả nghịch, ta có

$$
(C - I)(C - \tfrac{1}{4}I) = 0.
$$

Do đó, đa thức $$p(x) = (x - 1)(x - \tfrac{1}{4})$$ triệt tiêu ma trận $$C = AB$$, và vì thế mọi giá trị riêng của $$C$$ đều là nghiệm của $$p(x)$$, nên các giá trị riêng có thể có là $$1$$ và $$\tfrac{1}{4}$$. Định thức là tích của $$n$$ giá trị riêng, nên

$$
\det(AB) = \det C \in \left\{1, \tfrac{1}{4}, \tfrac{1}{4^2}, \ldots, \tfrac{1}{4^n}\right\}.
$$

Bây giờ ta chứng tỏ rằng các giá trị này thực sự có thể đạt được. Nếu

$$
A = \operatorname{diag}\Big(\underbrace{\tfrac{1}{2}, \ldots, \tfrac{1}{2}}_{k}, \underbrace{e^{i\pi/3}, \ldots, e^{i\pi/3}}_{n-k}\Big) \quad \text{và} \quad B = \operatorname{diag}\Big(\underbrace{\tfrac{1}{2}, \ldots, \tfrac{1}{2}}_{k}, \underbrace{e^{-i\pi/3}, \ldots, e^{-i\pi/3}}_{n-k}\Big),
$$

thì $$A + B = I$$, $$AB = \operatorname{diag}\Big(\underbrace{\tfrac{1}{4}, \ldots, \tfrac{1}{4}}_{k}, \underbrace{1, \ldots, 1}_{n-k}\Big)$$ và $$\det(AB) = \tfrac{1}{4^k}$$.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: Karen Keryan, Đại học Tổng hợp Yerevan & Đại học Hoa Kỳ tại Armenia, Armenia.*

**Gợi ý:** Chứng minh rằng $$2x_n \leqslant x_{n+1} \leqslant 2x_n + n$$.

**Lời giải.** Ta chứng minh bằng quy nạp rằng $$x_{n+1} \geqslant 2x_n$$. Điều này đúng với $$n = 1$$. Giả sử nó đúng với $$n$$. Khi đó theo giả thiết quy nạp ta có $$x_n \geqslant 2x_{n-1} \geqslant \ldots \geqslant 2^{n-1}x_1 > 0$$ và

$$
x_{n+2} = 2x_{n+1} + (x_{n+1} - 2x_n) + \frac{2^n}{x_n} \geqslant 2x_{n+1}.
$$

Tương tự ta chứng minh rằng $$x_{n+1} \leqslant 2x_n + n$$. Lại nữa, điều này đúng với $$n = 1$$. Giả sử bất đẳng thức đúng với $$n$$. Khi đó dùng $$x_n \geqslant 2^n$$ và giả thiết quy nạp ta thu được

$$
x_{n+2} \leqslant 3x_{n+1} - 2x_n + 1 \leqslant 2x_{n+1} + (2x_n + n) - 2x_n + 1 = 2x_{n+1} + n + 1.
$$

Dùng các bất đẳng thức trước ta thu được rằng dãy $$y_n = \dfrac{x_n}{2^n}$$ tăng, và $$y_{n+1} \leqslant y_n + \dfrac{n}{2^n} \leqslant \ldots \leqslant y_1 + \sum_{k=1}^{n} \dfrac{k}{2^k} < \infty$$, do đó $$\displaystyle\lim_{n \to \infty} y_n = \frac{x_n}{2^n} = c$$ tồn tại.

Hệ thức truy hồi có dạng sau đối với $$y_n$$:

$$
4y_{n+2} - 2y_{n+1} = 4y_{n+1} - 2y_n + \frac{1}{2^n \cdot y_n}.
$$

Cộng các đẳng thức trên với $$n = 1, \ldots, m$$ ta thu được

$$
4y_{m+2} - 2y_{m+1} = 4y_2 - 2y_1 + \sum_{n=1}^{m} \frac{1}{2^n \cdot y_n} = 2 + \sum_{n=1}^{m} \frac{1}{2^n \cdot y_n} \tag{1}
$$

Bây giờ dùng các sự kiện $$y_1 = 1$$, $$y_n$$ tăng và $$\displaystyle\lim_{n \to \infty} y_n = c$$ ta thu được $$1 \leqslant y_n \leqslant c$$. Do đó

$$
\frac{1}{c} \leqslant \sum_{n=1}^{\infty} \frac{1}{2^n \cdot y_n} \leqslant 1.
$$

Vậy từ (1) ta có

$$
2c = \lim_{m \to \infty}(4y_{m+2} - 2y_{m+1}) = 2 + \sum_{n=1}^{\infty} \frac{1}{2^n \cdot y_n} \in \left[2 + \frac{1}{c},\, 3\right].
$$

Vậy ta có $$2c^2 \geqslant 2c + 1$$ và $$2c \leqslant 3$$. Nhớ rằng $$c \geqslant 1$$. Do đó $$1 + \sqrt{3} \leqslant 2c \leqslant 3$$, điều này hoàn tất chứng minh.
</details>

<details markdown="1">
<summary>Bài 9</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp Saint Petersburg.*

**Lời giải.** Định nghĩa một *bảng Young chuẩn* có dạng $$m \times n$$ là một ma trận cỡ $$m \times n$$ có tập các phần tử $$\{1, 2, \ldots, mn\}$$, tăng trong mỗi hàng và trong mỗi cột như trong (ii).

Gọi hai bảng Young chuẩn $$Y_1, Y_2$$ là *bạn bè*, nếu chúng khác nhau bởi một phép hoán đổi hai số liên tiếp $$x, x + 1$$ (các vị trí của $$x$$ và $$x + 1$$ không được kề nhau, vì một phép hoán đổi như vậy giữ nguyên tính đơn điệu theo hàng và theo cột).

Với một ma trận đẹp $$A$$ cỡ $$m \times n$$ ta dựng một bảng Young chuẩn $$Y_A$$ có dạng $$m \times n$$ như sau: nếu $$A$$ có $$n_i$$ phần tử bằng $$i$$ ($$i = 1, 2, \ldots, 2t$$), ta thay chúng bởi các số từ $$n_1 + \ldots + n_{i-1} + 1$$ đến $$n_1 + \ldots + n_i$$ sao cho vẫn giữ tính đơn điệu.

Chú ý rằng $$Y_A$$ của ta có đúng $$2t - 1$$ bạn bè, trong đó $$2t$$ là số phần tử phân biệt của $$A$$, và hơn nữa, mỗi bảng Young chuẩn có số bạn bè lẻ ứng với duy nhất một ma trận đẹp. Còn lại chỉ cần áp dụng bổ đề bắt tay (tức là tổng các bậc bằng hai lần số cạnh trong đồ thị này).
</details>

<details markdown="1">
<summary>Bài 10</summary>

*Người đề xuất: Tigran Hakobyan, Đại học Tổng hợp Yerevan, Vanadzor, Armenia.*

**Lời giải.** Trước hết ta chứng minh các khẳng định sau.

**Bổ đề 1.** Nếu $$n$$ là số gần nguyên tố thì $$\gcd(n, \varphi(n)) = 1$$.

*Chứng minh.* Giả sử phản chứng rằng $$\gcd(n, \varphi(n)) > 1$$, khi đó có các số nguyên tố $$p$$ và $$q$$ chia hết $$n$$ sao cho $$p \equiv 1 \pmod{q}$$. Với $$0 \leqslant i \leqslant p - 2$$, gọi $$h_i$$ là số ước dương của $$n$$ đồng dư với $$i$$ theo môđun $$p - 1$$, và tương tự, với $$0 \leqslant j \leqslant q - 1$$, gọi $$\nu_j$$ là số ước dương của $$n$$ đồng dư với $$j$$ theo môđun $$q$$. Nhận xét rằng đa thức $$F_n(x) = x^{d_1} + x^{d_2} + \ldots + x^{d_k} - kx$$ xác định hàm không trên $$\mathbb{F}_p$$ do điều kiện của bài toán. Mặt khác, $$F_n(x) = (h_1 - k)x + \sum_{i \neq 1} h_i x^i$$ trong $$\mathbb{F}_p[x]$$, nên $$p \mid h_i$$ với mọi $$0 \leqslant i \leqslant p - 2$$, $$i \neq 1$$. Suy ra $$2^{\omega(n)-1} = \nu_0 = h_0 + h_q + h_{2q} + \ldots \equiv 0 \pmod{p}$$, điều này là mâu thuẫn (ở đây $$\omega(n)$$ là số ước nguyên tố phân biệt của $$n$$). Do đó giả sử của ta là sai và bổ đề được chứng minh. $$\square$$

**Bổ đề 2.** Cho $$q$$ là một số nguyên tố và cho $$h$$ là một số nguyên dương nguyên tố cùng nhau với $$q - 1$$. Nếu $$l$$ là cấp của $$h$$ theo môđun $$q - 1$$, thì tồn tại $$a \in \mathbb{F}_q$$ sao cho $$a^{h^l} = a$$ và

$$
a - a^h + a^{h^2} - \ldots + (-1)^{l-1} a^{h^{l-1}} \neq 0.
$$

*Chứng minh.* Nhận xét rằng $$a^{h^l} = a$$ với mọi $$a \in \mathbb{F}_q$$ vì $$q - 1 \mid h^l - 1$$. Mặt khác, các số $$h^0, h^1, \ldots, h^{l-1}$$ cho các số dư khác nhau khi chia cho $$q - 1$$, và do đó đa thức

$$
f(x) = x - x^h + x^{h^2} - \ldots + (-1)^{l-1} x^{h^{l-1}}
$$

xác định một hàm trên $$\mathbb{F}_q$$ không đồng nhất bằng không. Do đó sự tồn tại của một phần tử có các tính chất cần thiết được chứng minh. $$\square$$

**Bổ đề 3.** Nếu $$n$$ là số gần nguyên tố thì với mọi số nguyên tố $$p$$ và $$q$$ chia hết $$n$$, cấp của $$p$$ theo môđun $$q - 1$$ là một số lẻ.

*Chứng minh.* Nhận xét rằng nhờ Bổ đề 1, cấp $$l$$ của $$p$$ theo môđun $$q - 1$$ được xác định, và giả sử phản chứng rằng $$l$$ là một số chẵn. Theo Bổ đề 2, tồn tại $$a \in \mathbb{F}_q$$ sao cho $$a^{p^l} = a$$ và $$f(a) \neq 0$$, trong đó $$f(x) = x - x^p + x^{p^2} - \ldots + (-1)^{l-1} x^{p^{l-1}}$$. Xét dãy $$(a_i)_{i=0}^{l} \subset \mathbb{F}_q$$ được định nghĩa bởi $$a_0 = a$$ và $$a_{i+1} = -a_i^p$$ với $$0 \leqslant i \leqslant l - 1$$. Chú ý rằng vì $$l$$ chẵn theo giả sử, ta có $$a_l = a_0^{p^l} = a_0$$. Suy ra

$$
\sum_{i=0}^{l-1} \sum_{d \mid n} a_i^d = \sum_{i=0}^{l-1} \left(\sum_{d \mid \frac{n}{p}} a_i^d + \sum_{d \mid \frac{n}{p}} a_i^{pd}\right) = \sum_{i=0}^{l-1} \sum_{d \mid \frac{n}{p}} \left(a_{i+1}^d + a_i^{pd}\right) = 0,
$$

vì $$d$$ luôn lẻ do là ước của $$n$$ (Nhớ rằng $$\gcd(n, \varphi(n)) = 1$$ nhờ Bổ đề 1, nên $$n$$ lẻ, trừ trường hợp tầm thường $$n = 2$$), và $$a_{i+1} = -a_i^p$$ với mọi $$0 \leqslant i \leqslant l - 1$$. Mặt khác, theo điều kiện của bài toán, $$\sum_{d \mid n} a_i^d = k a_i$$ trong $$\mathbb{F}_q$$ với mọi $$i$$, điều này cho thấy

$$
k f(a) = k \sum_{i=0}^{l-1} a_i = \sum_{i=0}^{l-1} k a_i = \sum_{i=0}^{l-1} \sum_{d \mid n} a_i^d = 0
$$

trong $$\mathbb{F}_q$$, điều này là không thể, vì $$f(a) \neq 0$$ theo cách dựng và $$k = 2^{\omega(n)-1}$$ nguyên tố cùng nhau với $$q$$. Mâu thuẫn thu được cho thấy giả sử của ta là sai và kết thúc chứng minh bổ đề. $$\square$$

Quay lại bài toán. Giả sử $$p \mid n$$ là số nguyên tố và $$r = 2^{2^m} + 1$$ là một số nguyên tố Fermat sao cho $$p \equiv 1 \pmod{r}$$. Nếu $$q$$ là một ước nguyên tố bất kỳ của $$n$$, thì theo Bổ đề 3 ta có $$q^l \equiv 1 \pmod{p - 1}$$ với một số lẻ $$l$$ nào đó, nên $$q^l \equiv 1 \pmod{r}$$ và do đó $$q = q^{\gcd(l,\, r-1)} \equiv 1 \pmod{r}$$. Vậy $$d \equiv 1 \pmod{r}$$ với mọi ước $$d$$ của $$n$$. $$\square$$
</details>

<p class="mp-credit">Nguồn: IMC 2024, Second Day, August 8, 2024, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
