---
layout: page
title: "IMC 2026, ngày thi thứ hai (30/7/2026)"
lang: vi
permalink: /de-thi/imc/imc-2026-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2026, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 30/7/2026 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 6 đến 10. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 6.**

**(a)** Có tồn tại một hàm khả vi $$f : \mathbb{R} \to \mathbb{R}$$ sao cho $$f'(f(x)) = x$$ với mọi $$x \in \mathbb{R}$$ không?

**(b)** Có tồn tại một hàm khả vi $$f : \mathbb{R} \to \mathbb{R}$$ sao cho $$f'(f(x)) = \lvert x \rvert$$ với mọi $$x \in \mathbb{R}$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Với mỗi hàm liên tục $$f : [0, 1] \to \mathbb{R}$$, gọi $$S(f)$$ là hợp của tất cả các đoạn thẳng trong mặt phẳng nối điểm $$(x, 0)$$ với điểm $$(f(x), 1)$$, trong đó $$x \in [0, 1]$$. Gọi $$A(f)$$ là diện tích của $$S(f)$$. Tìm cận dưới đúng của $$A(f)$$ trên tất cả các hàm liên tục $$f$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Cho $$n \geqslant 5$$, và giả sử $$A = (a_{ij})$$ là một ma trận thực đối xứng cỡ $$n \times n$$ sao cho

$$
a_{ii} = 0 \quad \text{và} \quad a_{ij} \in \{-1, 1\} \text{ với } i \neq j.
$$

Giả sử tích vô hướng của hai hàng phân biệt bất kỳ của $$A$$ đều có cùng một giá trị. Gọi $$\lambda_1, \ldots, \lambda_n$$ là các giá trị riêng của $$A$$. Chứng minh rằng

$$
\sum_{i=1}^{n} \lvert \lambda_i \rvert \geqslant 2n - 2
$$

và xác định tất cả các ma trận mà dấu bằng xảy ra.
</div>

<div class="textbook-statement" markdown="1">
**Bài 9.** Cho $$a_1, a_2, \ldots$$ là một dãy vô hạn các số thực dương thỏa mãn

$$
a_1 + a_2 + \cdots + a_{2n-1} = a_{2n}
$$

với mọi số nguyên dương $$n$$. Chứng minh rằng $$a_n \geqslant 2n - 1$$ với mọi số nguyên dương $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 10.** Một bàn cờ vô hạn kích thước $$d > 0$$ được tạo bằng cách tô màu phần trong của các ô vuông của một lưới ô vuông vô hạn có cạnh $$d$$ xen kẽ trắng và đen theo kiểu bàn cờ thông thường. Các điểm nằm trên các đường lưới không mang màu nào, và lưới có thể được tịnh tiến và quay tùy ý trong mặt phẳng.

Có đúng không rằng với mọi tập hữu hạn các điểm $$p_1, \ldots, p_n$$ trong mặt phẳng, tồn tại $$d \in (0, 1)$$ và một bàn cờ vô hạn kích thước $$d$$ sao cho tất cả các điểm $$p_i$$ nằm trong các ô trắng?
</div>

## Lời giải

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: Nikolaos Kolliopoulos, Đại học Cyprus.*

**Lời giải.**

**(a)** Không tồn tại hàm như vậy. Đẳng thức đã cho suy ra rằng hàm là đơn ánh. Vì hàm khả vi nên liên tục, do đó nó cũng đơn điệu ngặt, nghĩa là $$f'(x)$$ không thể nhận cả giá trị âm lẫn giá trị dương. Điều này rõ ràng mâu thuẫn với đẳng thức đã cho, nên không tồn tại hàm như vậy.

**(b)** Ta sẽ chỉ ra một ví dụ về hàm như vậy. Hợp lý khi tìm một hàm có dạng $$f(x) = k\lvert x \rvert^a$$ với $$k > 0$$ nào đó; hàm này khả vi khi $$a > 1$$, với $$f'(x) = (ka)\operatorname{sign}(x)\lvert x \rvert^{a-1}$$ với mọi $$x \in \mathbb{R}$$. Vì $$f(x) \geqslant 0$$ với mọi $$x \in \mathbb{R}$$, ta thấy

$$
f'(f(x)) = (ka)(k\lvert x \rvert^a)^{a-1} = ak^a \lvert x \rvert^{a^2 - a}
$$

với mọi $$x \in \mathbb{R}$$. Vậy ta chỉ cần chọn $$a = \frac{\sqrt{5} + 1}{2} > 1$$, nghiệm của phương trình bậc hai $$a^2 - a = 1$$, khi đó $$\lvert x \rvert^{a^2 - a} = \lvert x \rvert$$ với mọi $$x \in \mathbb{R}$$; rồi chọn $$k = \frac{1}{a^a}$$ để $$ak^a = 1$$.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: David Preiss, Đại học Warwick, Vương quốc Anh.*

**Lời giải.** Với $$s \in [0, 1]$$, định nghĩa $$f_s(x) = x + s(f(x) - x)$$. Khi đó điểm $$(f_s(x), s)$$ nằm trên đoạn thẳng nối $$(x, 0)$$ với $$(f(x), 1)$$, nên nó thuộc $$S(f)$$. Vì $$f_s$$ liên tục, theo định lý giá trị trung gian, đoạn thẳng nối $$(f_s(0), s)$$ với $$(f_s(1), s)$$ (đoạn này có thể chỉ là một điểm) nằm trong $$S(f)$$. Do đó diện tích của $$S(f)$$ ít nhất là

$$
\int_0^1 \lvert f_s(1) - f_s(0) \rvert \, ds = \int_0^1 \lvert 1 - cs \rvert \, ds,
$$

trong đó $$c = f(0) - f(1) + 1$$. Tích phân sau cùng bằng $$1 - \frac{c}{2}$$ nếu $$c \leqslant 1$$, và bằng $$\frac{c}{2} + \frac{1}{c} - 1$$ nếu $$c \geqslant 1$$. Trong trường hợp thứ nhất, giá trị nhỏ nhất là $$\frac{1}{2}$$ (khi $$c = 1$$); trong trường hợp thứ hai, giá trị nhỏ nhất là $$\sqrt{2} - 1 < \frac{1}{2}$$ (khi $$c = \sqrt{2}$$). Vậy giá trị nhỏ nhất của diện tích $$S(f)$$ là $$\sqrt{2} - 1$$. Giá trị này đạt được, chẳng hạn khi $$f(x) = \left(1 - \sqrt{2}\right)x$$, vì trong trường hợp đó $$S(f)$$ đúng bằng hợp của các đoạn thẳng nối $$(f_s(0), s)$$ với $$(f_s(1), s)$$.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: Slobodan Filipovski, Đại học Primorska, Koper.*

**Lời giải.** Gọi $$c$$ là tích vô hướng chung của hai hàng phân biệt bất kỳ, và gọi $$J$$ là ma trận mà mọi phần tử đều bằng 1. Vì mỗi hàng có bình phương chuẩn bằng $$n - 1$$ và hai hàng phân biệt bất kỳ có tích vô hướng $$c$$, ta có

$$
A^2 = (n - 1 - c)I + cJ. \tag{1}
$$

Các giá trị riêng của vế phải là

$$
(n - 1)(c + 1) \quad \text{và} \quad n - 1 - c \text{ (với bội } n - 1\text{)}.
$$

Vì $$A$$ là ma trận thực đối xứng, ma trận $$A^2$$ nửa xác định dương. Do đó mọi giá trị riêng của $$A^2$$ đều không âm, suy ra $$c \geqslant -1$$. Ngoài ra, với $$i \neq j$$,

$$
c = \sum_{k=1}^{n} a_{ik} a_{jk} = \sum_{k \neq i,\, j} a_{ik} a_{jk} \leqslant n - 2,
$$

vì hai số hạng bị bỏ đi đều bằng 0 và mỗi số hạng còn lại không vượt quá 1. Do đó

$$
-1 \leqslant c \leqslant n - 2.
$$

Vì các giá trị riêng của $$A^2$$ là $$\lambda_1^2, \ldots, \lambda_n^2$$, ta được

$$
\sum_{i=1}^{n} \lvert \lambda_i \rvert = \sqrt{(n - 1)(c + 1)} + (n - 1)\sqrt{n - 1 - c}. \tag{2}
$$

Vế phải của (2) là một hàm lõm theo $$c$$ trên đoạn $$[-1, n - 2]$$, nên giá trị nhỏ nhất của nó đạt được tại một đầu mút. Tại hai đầu mút, các giá trị đó lần lượt là

$$
(n - 1)\sqrt{n} \quad \text{và} \quad 2n - 2.
$$

Vì $$n \geqslant 5$$, ta có $$(n - 1)\sqrt{n} > 2n - 2$$, do đó

$$
\sum_{i=1}^{n} \lvert \lambda_i \rvert \geqslant 2n - 2.
$$

Dấu bằng chỉ có thể xảy ra khi $$c = n - 2$$. Theo (1),

$$
A^2 = I + (n - 2)J. \tag{3}
$$

Suy ra $$A$$ giao hoán với $$J$$. Do đó $$A\mathbf{1} = r\mathbf{1}$$ với một số thực $$r$$ nào đó, trong đó $$\mathbf{1}$$ là vectơ mà mọi thành phần đều bằng 1. Áp dụng (3) cho $$\mathbf{1}$$ ta được

$$
r^2 \mathbf{1} = A^2 \mathbf{1} = (n - 1)^2 \mathbf{1},
$$

nên $$r = \pm(n - 1)$$. Vì mỗi hàng chứa đúng $$n - 1$$ phần tử bằng $$\pm 1$$, tổng của một hàng chỉ có thể bằng $$\pm(n - 1)$$ nếu tất cả các phần tử ngoài đường chéo của hàng đó bằng nhau. Do đó mỗi hàng gồm toàn số 1 hoặc toàn số $$-1$$. Theo tính đối xứng, tất cả các hàng có cùng dấu, và do đó

$$
A = J - I \quad \text{hoặc} \quad A = I - J.
$$

Ngược lại, hai ma trận này lần lượt có phổ

$$
\{n - 1, -1, \ldots, -1\} \quad \text{và} \quad \{-(n - 1), 1, \ldots, 1\},
$$

và trong cả hai trường hợp, tổng các giá trị tuyệt đối của các giá trị riêng bằng $$2n - 2$$.
</details>

<details markdown="1">
<summary>Bài 9</summary>

*Người đề xuất: Ilya I. Bogdanov, MIPT, Moskva và Aleksandr Kuznetsov, SPbU, Saint Petersburg.*

**Lời giải 1.** Áp dụng điều kiện với $$n = 1$$ ta được $$a_1 = 1$$, nên bất đẳng thức cần chứng minh đúng với $$n = 1$$.

Đặt $$\delta_n = a_{n+1} - a_n$$. Ta nói chỉ số $$i$$ là *chính quy* nếu $$a_{i+1} \geqslant 2i + 1$$; ngược lại $$i$$ là *không chính quy*. Mục tiêu của ta là chứng minh rằng mọi chỉ số đều chính quy.

Ta nói dãy của ta là *$$\mu$$-tốt* nếu $$\delta_i \geqslant \mu$$ với mọi chỉ số không chính quy $$i$$. Ta sẽ chứng minh rằng dãy của ta là $$\mu$$-tốt với mọi $$\mu < 2$$. Từ đó suy ra bất đẳng thức cần chứng minh; thật vậy, nếu không, chọn chỉ số không chính quy nhỏ nhất $$n$$, ta được $$a_{n+1} - a_n < (2n + 1) - (2n - 1) = 2$$, nên dãy sẽ không $$\mu$$-tốt với một $$\mu < 2$$ nào đó.

Chú ý rằng $$a_{2n+1} - a_{2n} = a_{2n} + a_{2n+1} > 0$$, nên $$a_{n+1} > a_n$$ với mọi $$n$$, do đó dãy là $$0$$-tốt. Bây giờ khẳng định cần chứng minh suy ra từ Bổ đề dưới đây.

**Bổ đề.** Nếu dãy $$(a_n)$$ của ta là $$\mu$$-tốt với $$0 \leqslant \mu < 2$$ nào đó, thì nó cũng là $$\nu$$-tốt với $$\nu = \frac{\mu}{2} + 1$$.

*Chứng minh.* Xét một chỉ số không chính quy $$n$$ bất kỳ. Chú ý rằng $$a_k - a_{n+1} \geqslant (k - n - 1)\mu$$ với mọi $$k > n + 1$$; thật vậy, nếu tất cả các chỉ số $$n + 1, n + 2, \ldots, k - 1$$ đều không chính quy, thì điều này suy ra từ việc $$(a_n)$$ là $$\mu$$-tốt. Ngược lại, gọi $$i$$ là chỉ số chính quy lớn nhất không vượt quá $$k - 1$$. Khi đó

$$
\begin{aligned}
a_k - a_{n+1} &= (a_k - a_{i+1}) + (a_{i+1} - a_{n+1}) \\
&\geqslant \mu(k - i - 1) + \big((2i + 1) - (2n + 1)\big) \\
&= \mu(k - i - 1) + 2(i - n) > \mu(k - n - 1),
\end{aligned}
$$

như mong muốn.

Do đó

$$
\delta_n(2a_{n+1} - \delta_n) = a_{n+1}^2 - a_n^2 = a_{2n} + a_{2n+1} \geqslant 2a_{n+1} + (2n - 1)\mu.
$$

Bất đẳng thức này dễ dàng suy ra $$\delta_n > 1$$, nên đặc biệt $$a_{n+1} > 2$$. Khi đó hàm $$f(x) = x(2a_{n+1} - x)$$ tăng trên $$x \in [0, 2]$$, và để chứng minh $$\delta_n \geqslant \nu$$, chỉ cần chỉ ra rằng $$f(\nu) \leqslant 2a_{n+1} + (2n - 1)\mu$$. Bất đẳng thức này viết lại thành

$$
\mu a_{n+1} - \left(\frac{\mu}{2} + 1\right)^2 \leqslant (2n - 1)\mu \iff \mu(a_{n+1} - 2n - 1) \leqslant \left(\frac{\mu}{2}\right)^2 - 1.
$$

Bất đẳng thức cuối này đúng, vì vế trái âm, còn vế phải dương.

**Lời giải 2.** Trước hết, ta chứng minh rằng bất đẳng thức cần tìm đúng theo nghĩa tiệm cận, cụ thể là:

**Bổ đề.** $$\liminf_{n \to \infty} \frac{a_n}{2n - 1} \geqslant 1.$$

*Chứng minh.* Gọi $$A$$ là giới hạn dưới này. Rõ ràng dãy đơn điệu tăng. Khi đó $$a_{2n} = a_1 + a_2 + \cdots + a_{2n-1} \geqslant n a_n$$, do đó $$A \geqslant \frac{1}{2} > 0$$.

Cho $$\varepsilon > 0$$. Ta biết $$a_n \geqslant (A - \varepsilon)(2n - 1)$$ với mọi $$n$$ đủ lớn. Khi đó, từ bất đẳng thức

$$
\begin{aligned}
a_{2n} &= a_1 + a_2 + \cdots + a_{2n-1} \\
&\geqslant (A - \varepsilon)(1 + 3 + \ldots + 4n - 3) + O(1) \\
&= (A - \varepsilon)(2n - 1)^2 + O(1)
\end{aligned}
$$

ta được $$A^2 \geqslant A - \varepsilon$$. Cho $$\varepsilon$$ dần tới 0, ta được $$A \geqslant 1$$.

Ta thực hiện phép thế $$b_n = a_n - (2n - 1)$$. Hệ thức truy hồi trở thành

$$
b_n\big(b_n + 2(2n - 1)\big) = b_1 + \ldots + b_{2n-1},
$$

và bổ đề suy ra $$\liminf_{n \to \infty} \frac{b_n}{2n - 1} \geqslant 0$$. Xét $$B = \inf_n \frac{b_n}{2n - 1}$$. Nếu $$B < 0$$, thì cận dưới đúng đạt được tại một $$k \in \mathbb{N}$$ nào đó, tức là $$b_k = B(2k - 1)$$ (nếu không, ta gặp mâu thuẫn với bổ đề). Khi đó

$$
\begin{aligned}
B(B + 2)(2k - 1)^2 &= b_k\big(b_k + 2(2k - 1)\big) = b_1 + \ldots + b_{2k-1} \\
&> B(1 + 3 + \ldots + 4k - 3) = B(2k - 1)^2.
\end{aligned}
$$

Điều này suy ra $$B < -1$$. Mặt khác, $$a_n > 0$$ suy ra $$B > -1$$, và ta gặp mâu thuẫn.

**Lời giải 2** (theo Dan Carmon). Trước hết nhận xét rằng $$a_1 = a_1^2$$, nên $$a_1 = 1$$ do tính dương. Suy ra $$a_{2n} = \sum_{i=1}^{2n-1} a_i \geqslant a_1 = 1$$, nên $$a_n \geqslant 1 = (2n - 1)^0$$ với mọi $$n$$. Áp dụng lại kỹ thuật đó ta được $$a_{2n} = \sum_{i=1}^{2n-1} a_i \geqslant 2n - 1$$, nên $$a_n \geqslant \sqrt{2n - 1} = (2n - 1)^{1/2}$$. Áp dụng kỹ thuật này nhiều lần, ta sẽ chứng minh khẳng định sau bằng quy nạp theo $$m$$:

**Khẳng định.** Cho $$m \geqslant 0$$, và đặt $$c_m = 1 - 2^{-m}$$. Khi đó tồn tại một hằng số $$C_m > 0$$ sao cho $$a_n \geqslant C_m (2n - 1)^{c_m}$$ với mọi $$n \geqslant 1$$.

Hơn nữa, ta sẽ có một hệ thức truy hồi cho $$C_m$$, và chỉ ra rằng $$\lim_{m \to \infty} C_m = 1$$. Từ đó suy ra $$a_n \geqslant \lim_{m \to \infty} C_m (2n - 1)^{c_m} = 2n - 1$$, đúng như điều cần chứng minh.

*Chứng minh.* Ta đã thiết lập trường hợp $$m = 0, 1$$ ($$c_0 = 0$$, $$c_1 = \frac{1}{2}$$) với $$C_0 = C_1 = 1$$. Cho $$m \geqslant 1$$ và giả sử $$a_n \geqslant C_m (2n - 1)^{c_m}$$ với mọi $$n$$. Viết $$c = c_m$$ và $$C = C_m$$ cho gọn. Vì $$c < 1$$, hàm $$x^c$$ lõm, và do đó $$x^c \geqslant \frac{c}{2} \int_{x-1}^{x+1} t^c \, dt$$. Vậy

$$
\begin{aligned}
a_{2n} &= \sum_{k=1}^{2n-1} a_k \geqslant C \sum_{k=1}^{2n-1} (2k - 1)^c \geqslant \frac{c}{2} \sum_{k=1}^{2n-1} \int_{2k-2}^{2k} t^c \, dt \\
&= \frac{C}{2} \int_0^{4n-2} t^c \, dt = \frac{C}{2} \cdot \frac{(4n - 2)^{c+1}}{c + 1} = \frac{2C}{1 + c}(2n - 1)^{1+c}.
\end{aligned}
$$

Nhớ rằng $$c = c_m = 1 - 2^{-m}$$, nên $$\frac{1 + c}{2} = c_{m+1}$$. Lấy căn bậc hai hai vế của bất đẳng thức trên ta được

$$
a_n \geqslant \sqrt{\frac{2 - 2^{-m}}{1 - 2^{-m-1}}}\, C_m \cdot (2n - 1)^{c_{m+1}}. \tag{1}
$$

Điều này hoàn thành bước quy nạp với $$C_{m+1} = B_m \sqrt{C_m}$$, trong đó $$B_m = \sqrt{\frac{2 - 2^{-m}}{1 - 2^{-m-1}}}$$.

Nhận xét rằng $$B_m \to 1$$ khi $$m \to \infty$$ (vì $$2^{-m} \to 0$$), và dãy $$C_m$$ được tạo bằng cách liên tiếp lấy trung bình (nhân) số hạng trước đó với các số hạng của $$B_m$$. Một kết quả đã biết (một bài tập chuẩn trong giải tích 1) nói rằng điều này suy ra $$C_m$$ cũng hội tụ, và hội tụ về cùng giới hạn với $$B_m$$, như ta đã khẳng định. Điều này có thể chứng minh trực tiếp bằng các phép tính giới hạn; một cách khác là áp dụng định lý Cesàro về trung bình nhân cho dãy $$D_k$$ định nghĩa bởi $$D_1 = C_1$$, $$D_k = B_{\lceil \log_2 k \rceil}$$ (tức là các phần tử đầu tiên là $$C_1, B_1, B_2, B_2, B_3, B_3, B_3, B_3, B_4, \ldots$$), dãy này rõ ràng có cùng giới hạn với $$B_m$$, và mỗi $$C_m$$ chính là trung bình nhân của $$2^{m-1}$$ phần tử đầu tiên của $$D_k$$.
</details>

<details markdown="1">
<summary>Bài 10</summary>

*Người đề xuất: David Hruška, Viện Hàn lâm Khoa học Séc, Praha.*

**Lời giải.** Ta chứng minh rằng khẳng định là đúng.

Định lý xấp xỉ Dirichlet một chiều chuẩn nói rằng, với mọi số thực $$\alpha$$ và số nguyên dương $$Q$$, tồn tại các số nguyên $$p, q$$ với $$1 \leqslant q \leqslant Q$$ và $$\lvert q\alpha - p \rvert < \frac{1}{Q}$$. Ta cần dạng đồng thời của định lý này, đôi khi gọi là xấp xỉ Dirichlet nhiều chiều. Vai trò của nó ở đây là xấp xỉ tất cả các tọa độ cùng một lúc bằng cùng một hệ số nhân $$K$$:

**Bổ đề.** Với các số thực $$\alpha_1, \ldots, \alpha_m$$ và một số nguyên dương $$Q$$, tồn tại một số nguyên $$K$$ với $$1 \leqslant K \leqslant Q^m$$ sao cho

$$
\lvert K\alpha_j - p_j \rvert < \frac{1}{Q} \qquad (j = 1, \ldots, m)
$$

với các số nguyên $$p_1, \ldots, p_m$$ thích hợp.

*Chứng minh.* Xét $$Q^m + 1$$ điểm

$$
\big(\{k\alpha_1\}, \ldots, \{k\alpha_m\}\big) \in [0, 1)^m, \qquad k = 0, 1, \ldots, Q^m.
$$

Chia $$[0, 1)^m$$ thành $$Q^m$$ khối lập phương nửa mở có cạnh $$\frac{1}{Q}$$. Theo nguyên lý Dirichlet, hai trong số $$Q^m + 1$$ điểm đó nằm trong cùng một khối; gọi chỉ số của chúng là $$k < \ell$$. Với $$K = \ell - k$$, trừ từng tọa độ của hai điểm ta được các số nguyên $$p_1, \ldots, p_m$$ thỏa mãn các bất đẳng thức cần tìm, và bổ đề được chứng minh.

Gọi các điểm là $$(x_1, y_1), \ldots, (x_N, y_N)$$ và áp dụng bổ đề với $$m = 2N$$ và $$Q = 5$$. Ta được một số nguyên $$1 \leqslant K \leqslant 5^{2N}$$ và các số nguyên $$p_i, q_i$$ sao cho

$$
\lvert Kx_i - p_i \rvert < \frac{1}{5}, \qquad \lvert Ky_i - q_i \rvert < \frac{1}{5} \qquad (i = 1, \ldots, N).
$$

Như vậy, sau khi nhân với cùng một số nguyên $$K$$, mọi tọa độ đều “gần” một số nguyên.

Lấy một bàn cờ có các cạnh song song với trục tọa độ, kích thước

$$
d = \frac{1}{2K} \leqslant \frac{1}{2} < 1,
$$

được tịnh tiến một đoạn $$\frac{d}{2}$$ theo mỗi tọa độ, tức là gốc tọa độ là tâm của một ô vuông, và ta tô ô vuông đó màu trắng. Khi đó các đường lưới thỏa mãn $$\frac{x}{d} + \frac{1}{2} \in \mathbb{Z}$$ và $$\frac{y}{d} + \frac{1}{2} \in \mathbb{Z}$$, và một điểm $$(x, y)$$ không nằm trên đường lưới nào có màu trắng khi và chỉ khi

$$
\left\lfloor \frac{x}{d} + \frac{1}{2} \right\rfloor + \left\lfloor \frac{y}{d} + \frac{1}{2} \right\rfloor \equiv 0 \pmod{2}.
$$

Viết $$Kx_i = p_i + \delta_i$$ với $$\lvert \delta_i \rvert < \frac{1}{5}$$. Việc chọn $$d = \frac{1}{2K}$$ làm cho số hạng chính $$2p_i$$ là số chẵn, còn phép tịnh tiến $$\frac{d}{2}$$ giữ sai số nhỏ nằm trong cùng một ô vuông. Thật vậy,

$$
\frac{x_i}{d} + \frac{1}{2} = 2Kx_i + \frac{1}{2} = 2p_i + \underbrace{2\delta_i + \frac{1}{2}}_{=:\, \varepsilon_i}.
$$

Vì $$\lvert 2\delta_i \rvert < \frac{2}{5}$$, ta có

$$
0 < \varepsilon_i < 1,
$$

nên

$$
\left\lfloor \frac{x_i}{d} + \frac{1}{2} \right\rfloor = 2p_i,
$$

là số chẵn. Lập luận tương tự cho

$$
\left\lfloor \frac{y_i}{d} + \frac{1}{2} \right\rfloor = 2q_i,
$$

cũng là số chẵn. Do đó tổng của hai chỉ số ô là số chẵn, nên mọi điểm đều nằm trong một ô trắng. Các bất đẳng thức ngặt $$0 < \varepsilon_i < 1$$ cũng cho thấy không có điểm nào nằm trên một đường lưới.
</details>

<p class="mp-credit">Nguồn: IMC 2026, Second Day, July 30, 2026, Problems và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
