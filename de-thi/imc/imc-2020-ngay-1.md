---
layout: page
title: "IMC 2020, ngày thi thứ nhất (26/7/2020)"
lang: vi
permalink: /de-thi/imc/imc-2020-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2020, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 26/7/2020 &middot; 4 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 4 bài, đánh số từ 1 đến 4. Dưới đây là đề bài và lời giải chính thức của cả 4 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$n$$ là một số nguyên dương. Tính số từ $$w$$ (dãy hữu hạn các chữ cái) thỏa mãn cả ba tính chất sau:

(1) $$w$$ gồm $$n$$ chữ cái, tất cả đều thuộc bảng chữ cái $$\{\mathtt{a}, \mathtt{b}, \mathtt{c}, \mathtt{d}\}$$;

(2) $$w$$ chứa một số chẵn chữ cái $$\mathtt{a}$$;

(3) $$w$$ chứa một số chẵn chữ cái $$\mathtt{b}$$.

(Ví dụ, với $$n = 2$$ có 6 từ như vậy: $$\mathtt{aa}$$, $$\mathtt{bb}$$, $$\mathtt{cc}$$, $$\mathtt{dd}$$, $$\mathtt{cd}$$ và $$\mathtt{dc}$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$A$$ và $$B$$ là các ma trận thực cỡ $$n \times n$$ sao cho

$$
\operatorname{rk}(AB - BA + I) = 1
$$

trong đó $$I$$ là ma trận đơn vị cỡ $$n \times n$$.

Chứng minh rằng

$$
\begin{gathered}
\operatorname{trace}(\mathrm{ABAB}) - \operatorname{trace}(\mathrm{A}^2 \mathrm{B}^2) \\
= \frac{1}{2} \mathrm{n}(\mathrm{n} - 1).
\end{gathered}
$$

($$\operatorname{rk}(M)$$ là hạng của ma trận $$M$$, tức là số lớn nhất các cột độc lập tuyến tính trong $$M$$. $$\operatorname{trace}(\mathbb{M})$$ là vết của $$M$$, tức là tổng các phần tử trên đường chéo của $$M$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$d \geqslant 2$$ là một số nguyên. Chứng minh rằng tồn tại một hằng số $$C(d)$$ sao cho điều sau đúng: Với mọi khối đa diện lồi $$K \subset \mathbb{R}^d$$ đối xứng qua gốc tọa độ, và mọi $$\varepsilon \in (0, 1)$$, tồn tại một khối đa diện lồi $$L \subset \mathbb{R}^d$$ có nhiều nhất $$C(d) \varepsilon^{1-d}$$ đỉnh sao cho

$$
(1 - \varepsilon) K \subseteq L \subseteq K.
$$

(Với một số thực $$\alpha$$, một tập $$T \subset \mathbb{R}^d$$ có phần trong khác rỗng là một *khối đa diện lồi có nhiều nhất $$\alpha$$ đỉnh*, nếu $$T$$ là bao lồi của một tập $$X \subset \mathbb{R}^d$$ có nhiều nhất $$\alpha$$ điểm, tức là 

$$
\begin{gathered} T = \bigl\{\textstyle\sum_{x \in X} t_x x \mid t_x \geqslant 0, \\ \textstyle\sum_{x \in X} t_x = 1\bigr\} \end{gathered} .
$$

 Với một số thực $$\lambda$$, đặt $$\lambda K = \{\lambda x \mid x \in K\}$$. Một tập $$T \subset \mathbb{R}^d$$ *đối xứng qua gốc tọa độ* nếu $$(-1)T = T$$.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Một đa thức $$p$$ với hệ số thực thỏa mãn phương trình $$p(x + 1) - p(x) = x^{100}$$ với mọi $$x \in \mathbb{R}$$. Chứng minh rằng $$p(1 - t) \geqslant p(t)$$ với $$0 \leqslant t \leqslant 1/2$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Armend Sh. Shabani, Đại học Prishtina.*

**Lời giải 1.** Đặt $$N = \{1, 2, \ldots, n\}$$. Xét một từ $$w$$ thỏa mãn các điều kiện và gọi $$A, B, C, D \subset N$$ lần lượt là các tập vị trí của các chữ cái $$\mathtt{a}$$, $$\mathtt{b}$$, $$\mathtt{c}$$ và $$\mathtt{d}$$ trong $$w$$. Theo định nghĩa của các từ, ta có $$A \sqcup B \sqcup C \sqcup D = N$$. Các tập $$A$$ và $$B$$ bị ràng buộc phải có số phần tử chẵn.

Để xây dựng tất cả các từ $$w$$ phù hợp, trước hết chọn tập $$S = A \cup B$$; theo các điều kiện, $$\lvert S \rvert = \lvert A \rvert + \lvert B \rvert$$ phải là số chẵn. Đã biết rằng một tập $$n$$ phần tử (với $$n \geqslant 1$$) có $$2^{n-1}$$ tập con có số phần tử chẵn, do đó có $$2^{n-1}$$ khả năng cho $$S$$.

Nếu $$S = \varnothing$$ thì ta có thể chọn $$C \subset N$$ tùy ý, và khi đó tập $$D = S \setminus C$$ được xác định $$D$$ duy nhất. Vì $$N$$ có $$2^n$$ tập con, ta có $$2^n$$ lựa chọn cho tập $$C$$ và do đó có $$2^n$$ từ $$w$$ phù hợp với $$S = \varnothing$$.

Ngược lại, nếu $$k = \lvert S \rvert > 0$$, ta phải chọn một tập con tùy ý $$C$$ của $$N \setminus S$$ và một tập con có số phần tử chẵn $$A$$ của $$S$$; khi đó $$D = (N \setminus S) \setminus C$$ và $$B = S \setminus A$$ được xác định, và $$\lvert B \rvert = \lvert S \rvert - \lvert A \rvert$$ sẽ tự động là số chẵn. Ta có $$2^{n-k}$$ lựa chọn cho $$C$$ và $$2^{k-1}$$ lựa chọn độc lập cho $$A$$; do đó với mỗi tập $$S$$ khác rỗng có số phần tử chẵn, ta có $$2^{n-k} \cdot 2^{k-1} = 2^{n-1}$$ từ phù hợp.

Số tập $$S$$ khác rỗng có số phần tử chẵn là $$2^{n-1} - 1$$, do đó tổng số từ thỏa mãn các điều kiện là

$$
\begin{gathered}
1 \cdot 2^n + (2^{n-1} - 1) \cdot 2^{n-1} \\
= 4^{n-1} + 2^{n-1}.
\end{gathered}
$$

**Lời giải 2.** Gọi $$a_n$$ là số từ có độ dài $$n$$ trên $$\mathcal{A} = \{\mathtt{a}, \mathtt{b}, \mathtt{c}, \mathtt{d}\}$$ sao cho $$\mathtt{a}$$ và $$\mathtt{b}$$ xuất hiện một số chẵn lần. Tiếp theo, ta định nghĩa các dãy sau cho số từ có độ dài $$n$$, tất cả trên $$\mathcal{A}$$.

- $$b_n$$ - số từ có số lẻ chữ $$\mathtt{a}$$ và số chẵn chữ $$\mathtt{b}$$
- $$c_n$$ - số từ có số chẵn chữ $$\mathtt{a}$$ và số lẻ chữ $$\mathtt{b}$$
- $$d_n$$ - số từ có số lẻ chữ $$\mathtt{a}$$ và số lẻ chữ $$\mathtt{b}$$

Ta sẽ gọi chúng lần lượt là các từ A, từ B, từ C và từ D. Rõ ràng $$a_1 = 2$$ và

$$
a_n + b_n + c_n + d_n = 4^n.
$$

Trước hết, ta tìm một hệ thức truy hồi cho $$a_n$$. Nếu một từ A có độ dài $$n$$ bắt đầu bằng $$\mathtt{c}$$ hoặc $$\mathtt{d}$$, thì phần tiếp theo có thể là một từ A bất kỳ có độ dài $$n - 1$$, đóng góp $$2a_{n-1}$$. Nếu một từ A có độ dài $$n$$ bắt đầu bằng $$\mathtt{a}$$, thì phần tiếp theo có thể là một từ bất kỳ có độ dài $$n - 1$$ chứa số lẻ chữ $$\mathtt{a}$$ và số chẵn chữ $$\mathtt{b}$$, do đó đóng góp $$b_{n-1}$$. Nếu một từ A có độ dài $$n$$ bắt đầu bằng $$\mathtt{b}$$, thì phần tiếp theo có thể là một từ bất kỳ có độ dài $$n - 1$$ chứa số chẵn chữ $$\mathtt{a}$$ và số lẻ chữ $$\mathtt{b}$$, do đó đóng góp $$c_{n-1}$$. Do đó ta có hệ thức truy hồi sau:

$$
a_n = 2a_{n-1} + b_{n-1} + c_{n-1}. \tag{1}
$$

Tiếp theo, ta tìm một hệ thức truy hồi cho $$b_n$$.

Nếu một từ B có độ dài $$n$$ bắt đầu bằng $$\mathtt{c}$$ hoặc $$\mathtt{d}$$, thì phần tiếp theo có thể là một từ B bất kỳ có độ dài $$n - 1$$, đóng góp $$2b_{n-1}$$. Nếu một từ B có độ dài $$n$$ bắt đầu bằng $$\mathtt{a}$$, thì phần tiếp theo có thể là một từ bất kỳ có độ dài $$n - 1$$ chứa số chẵn chữ $$\mathtt{a}$$ và số chẵn chữ $$\mathtt{b}$$, đóng góp $$a_{n-1}$$. Nếu một từ B có độ dài $$n$$ bắt đầu bằng $$\mathtt{b}$$, thì phần tiếp theo có thể là một từ bất kỳ có độ dài $$n - 1$$ chứa số lẻ chữ $$\mathtt{a}$$ và số lẻ chữ $$\mathtt{b}$$, đóng góp $$d_{n-1} = 4^{n-1} - a_{n-1} - b_{n-1} - c_{n-1}$$. Do đó ta có hệ thức truy hồi sau:

$$
b_n = b_{n-1} + 4^{n-1} - c_{n-1}. \tag{2}
$$

Bây giờ nhận xét rằng $$b_k = c_k$$ với mọi $$k$$, vì khi đồng thời thay các chữ $$\mathtt{a}$$ bằng $$\mathtt{b}$$ và ngược lại, ta được một từ C từ một từ B. Do đó (2) cho $$b_n = 4^{n-1}$$. Bây giờ (1) cho

$$
a_n = 2 \cdot a_{n-1} + 2 \cdot 4^{n-2}.
$$

Giải hệ thức truy hồi cuối cùng (ví dụ, chia cho $$2^n$$ ta được $$x_n := a_n 2^{-n}$$ thỏa mãn $$x_n - x_{n-1} = 2^{n-3}$$, và còn lại là cộng các lũy thừa liên tiếp của 2) ta được

$$
a_n = 2^{n-1} + 4^{n-1}.
$$

**Lời giải 3.** Xét tổng

$$
\begin{gathered}
\Bigl((\mathtt{a} + \mathtt{b} + \mathtt{c} + \mathtt{d})^n \\ {}+ (-\mathtt{a} - \mathtt{b} + \mathtt{c} + \mathtt{d})^n \\
{}+ (-\mathtt{a} + \mathtt{b} + \mathtt{c} + \mathtt{d})^n \\
{}+ (\mathtt{a} - \mathtt{b} + \mathtt{c} + \mathtt{d})^n\Bigr) / 4.
\end{gathered}
\tag{∗}
$$

Khai triển các dấu ngoặc như

$$
\begin{gathered}
(\mathtt{a} + \mathtt{b} + \mathtt{c} + \mathtt{d})^n \\ = (\mathtt{a} + \mathtt{b} + \mathtt{c} + \mathtt{d}) \cdot (\mathtt{a} + \mathtt{b} + \mathtt{c} + \mathtt{d}) \\ {}\ldots (\mathtt{a} + \mathtt{b} + \mathtt{c} + \mathtt{d}),
\end{gathered}
$$

ta được một tổng các tích $$x_1 \ldots x_n$$, $$x_i \in \{\mathtt{a}, \mathtt{b}, \mathtt{c}, \mathtt{d}\}$$, tương ứng một cách tự nhiên với các từ có độ dài $$n$$ trên bảng chữ cái $$\{\mathtt{a}, \mathtt{b}, \mathtt{c}, \mathtt{d}\}$$. Xét các số hạng khác trong tử số một cách tương tự.

Nếu một từ $$x_1 \ldots x_n$$ chứa $$A, B, C, D$$ chữ cái $$\mathtt{a}$$, $$\mathtt{b}$$, $$\mathtt{c}$$ và $$\mathtt{d}$$ tương ứng, ta được $$\mathtt{a}^A \mathtt{b}^B \mathtt{c}^C \mathtt{d}^D$$ với hệ số

$$
\begin{gathered}
\frac{1 + (-1)^{A+B} + (-1)^A + (-1)^B}{4} \\
= \frac{(1 + (-1)^A)(1 + (-1)^B)}{4} \\
= \begin{cases} 1, & \text{nếu } A \text{ và } B \text{ chẵn} \\ 0, & \text{trong trường hợp còn lại.} \end{cases}
\end{gathered}
$$

Do đó, bằng cách thay $$\mathtt{a} = \mathtt{b} = \mathtt{c} = \mathtt{d} = 1$$ vào (∗), ta được đáp số $$(4^n + 2^{n+1})/4 = 4^{n-1} + 2^{n-1}$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Rustam Turdibaev, Viện Toán học V. I. Romanovskiy.*

**Lời giải.** Đặt $$X = AB - BA$$. Nhận xét quan trọng đầu tiên là

$$
\begin{gathered}
\operatorname{trace}(\mathrm{X}^2) = \operatorname{trace}(\mathrm{ABAB} - \mathrm{ABBA} \\
{}- \mathrm{BAAB} + \mathrm{BABA}) \\
= 2\operatorname{trace}(\mathrm{ABAB}) - 2\operatorname{trace}(\mathrm{A}^2 \mathrm{B}^2)
\end{gathered}
$$

vì vết có tính chất vòng. Vậy ta cần chứng minh rằng $$\operatorname{trace}(\mathrm{X}^2) = \mathrm{n}(\mathrm{n} - 1)$$.

Theo giả thiết, $$X + I$$ có hạng một, do đó ta có thể viết $$X + I = v^t w$$ với hai vectơ $$v, w$$. Vậy

$$
\begin{gathered}
X^2 = (v^t w - I)^2 \\ = I - 2v^t w + v^t w v^t w \\
= I + (w v^t - 2) v^t w.
\end{gathered}
$$

Bây giờ theo định nghĩa của $$X$$, ta có $$\operatorname{trace}(\mathrm{X}) = 0$$ và do đó $$w v^t = \operatorname{trace}(\mathrm{w}\mathrm{v}^t) = \operatorname{trace}(\mathrm{v}^t \mathrm{w}) = \mathrm{n}$$, nên thật vậy

$$
\begin{gathered} \operatorname{trace}(\mathrm{X}^2) = \mathrm{n} + (\mathrm{n} - 2)\mathrm{n} \\ = \mathrm{n}(\mathrm{n} - 1). \end{gathered}
$$

Một cách khác để dùng điều kiện hạng một là thông qua giá trị riêng: Vì $$X + I$$ có hạng một, nó có giá trị riêng $$0$$ với bội $$n - 1$$. Do đó $$X$$ có giá trị riêng $$-1$$ với bội $$n - 1$$. Vì $$\operatorname{trace}(\mathrm{X}) = 0$$, giá trị riêng còn lại của $$X$$ phải là $$n - 1$$. Do đó

$$
\begin{gathered}
\operatorname{trace}(\mathrm{X}^2) = (\mathrm{n} - 1)^2 + (\mathrm{n} - 1) \cdot 1^2 \\
= \mathrm{n}(\mathrm{n} - 1).
\end{gathered}
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Fedor Petrov, Đại học Tổng hợp St. Petersburg.*

**Lời giải [bằng các khái niệm sơ cấp]** Gọi $$\{p_1, \ldots, p_m\}$$ là một họ tối đại theo quan hệ bao hàm gồm các điểm trên biên $$\partial K$$ của $$K$$ sao cho các bản sao vị tự $$K_i := p_i + \frac{\varepsilon}{2} K$$ có phần trong rời nhau từng đôi một. Ta khẳng định rằng bao lồi $$L := \operatorname{conv}\{p_1, \ldots, p_m\}$$ thỏa mãn tất cả các điều kiện.

Trước hết, chú ý rằng do $$K$$ lồi, ta có $$aK + bK = (a + b)K$$ với $$a, b > 0$$. Suy ra $$K_i \subset (1 + \frac{\varepsilon}{2})K$$. Mặt khác, nếu $$k \in K$$, $$a > 0$$ và và $$ak \in K_i$$, thì

$$
\begin{gathered} p_i \in ak - \frac{\varepsilon}{2}K = ak + \frac{\varepsilon}{2}K \\ \subset \Bigl(a + \frac{\varepsilon}{2}\Bigr)K, \end{gathered}
$$

và vì $$p_i$$ là một điểm biên của $$K$$, ta được $$a + \frac{\varepsilon}{2} \geqslant 1$$, $$a \geqslant 1 - \frac{\varepsilon}{2}$$. Điều này có nghĩa là tất cả các $$K_i$$ nằm giữa $$(1 - \frac{\varepsilon}{2})K$$ và $$(1 + \frac{\varepsilon}{2})K$$. Vì phần trong của chúng rời nhau, bằng cách đếm thể tích ta được

$$
\begin{gathered} m \Bigl(\frac{\varepsilon}{2}\Bigr)^d \leqslant \Bigl(1 + \frac{\varepsilon}{2}\Bigr)^d \\ {}- \Bigl(1 - \frac{\varepsilon}{2}\Bigr)^d \leqslant (3/2)^d \varepsilon \end{gathered}
$$

(vì $$F(\varepsilon) = (1 + \frac{\varepsilon}{2})^d - (1 - \frac{\varepsilon}{2})^d$$ là một đa thức theo $$\varepsilon$$ không có số hạng tự do, với các hệ số không âm có tổng bằng $$(3/2)^d - (1/2)^d$$), do đó $$m \leqslant 3^d \varepsilon^{1-d}$$.

Rõ ràng $$L \subseteq K$$, do đó còn phải chứng minh $$(1 - \varepsilon)K \subseteq L$$. Giả sử điều ngược lại: tồn tại một điểm $$p \in (1 - \varepsilon)K \setminus L$$. Tách $$p$$ khỏi $$L$$ bằng một siêu phẳng: Chọn một phiếm hàm tuyến tính $$\ell$$ sao cho $$\ell(p) > \max_{x \in L} \ell(x) = \max_i \ell(p_i)$$. Chọn $$x \in K$$ sao cho $$\ell(x) =: a$$ là lớn nhất có thể. Chú ý rằng theo cách xây dựng của ta, $$x + \frac{\varepsilon}{2}K$$ có một điểm chung với một $$K_i$$ nào đó: tồn tại một điểm $$z \in \bigl(x + \frac{\varepsilon}{2}K\bigr) \cap \bigl(p_i + \frac{\varepsilon}{2}K\bigr)$$. Ta có

$$
\ell(p_i) + \frac{\varepsilon}{2}a \geqslant \ell(z) \geqslant \ell(x) - \frac{\varepsilon}{2}a,
$$

và do đó $$\ell(p_i) \geqslant a(1 - \varepsilon)$$. Vì $$p \in (1 - \varepsilon)K$$, ta được $$\ell(p) \leqslant a(1 - \varepsilon)$$. Mâu thuẫn.

**Lời giải [bằng ngôn ngữ không gian Banach]** Trang bị cho $$\mathbb{R}^d$$ chuẩn $$\lVert \cdot \rVert$$ có hình cầu đơn vị là $$K$$, gọi không gian Banach này là $$V$$. Chọn một tập tối đại theo quan hệ bao hàm $$X \subset \partial K$$ mà khoảng cách giữa hai điểm bất kỳ của nó $$\geqslant \varepsilon$$. Đặt $$L = \operatorname{conv} X$$.

Bao hàm $$L \subseteq K$$ suy ra từ tính lồi của $$K$$. Nếu bao hàm $$(1 - \varepsilon)K \subseteq L$$ không đúng thì định lý Hahn–Banach cho một phiếm hàm tuyến tính đơn vị $$\lambda \in V^*$$ sao cho $$\max\{\lambda(L)\} = \max\{\lambda X\} \leqslant 1 - \varepsilon$$. Khi đó điểm $$x \in K$$, nơi đạt được giá trị lớn nhất $$\max\{\lambda(K)\} = 1$$ (nhờ số chiều hữu hạn và tính compact), nằm trong $$\partial K$$ và, như $$\lambda$$ cho thấy, cách mọi điểm khác của $$L$$ và $$X$$ một khoảng $$\geqslant \varepsilon$$, mâu thuẫn với tính tối đại theo bao hàm của $$X$$.

Cận trên cho lực lượng $$\lvert X \rvert$$ được thu được bằng cách nhận xét rằng các hình cầu bán kính $$\varepsilon/2$$ có tâm tại các điểm của $$X$$ rời nhau từng đôi một và nằm trong hiệu của các hình cầu $$(1 + \varepsilon/2)K \setminus (1 - \varepsilon/2)K$$, có thể tích bằng $$\bigl((1 + \varepsilon/2)^d - (1 - \varepsilon/2)^d\bigr) \operatorname{vol} K$$, còn thể tích của mỗi hình cầu nhỏ là $$\varepsilon^d/2^d \operatorname{vol} K$$. Do đó

$$
\lvert X \rvert \leqslant \frac{(2 + \varepsilon)^d - (2 - \varepsilon)^d}{\varepsilon^d} = O(\varepsilon^{1-d}).
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Daniil Klyuev, Đại học Tổng hợp St. Petersburg.*

**Lời giải 1.** Đặt $$h(z) = p(1 - \bar z) - p(z)$$ với $$z$$ phức. Với $$t \in \mathbb{R}$$, ta có $$h(it) = p(1 + it) - p(it) = t^{100}$$, $$h(1/2 + it) = 0$$.

Nếu $$p(z) = c_n z^n + \ldots + c_0$$, $$c_n \neq 0$$, ta có

$$
\begin{gathered}
h(a + it) = p((1 - a) + it) \\ {}- p(a + it) \\
= (1 - 2a)\bigl(n c_n i^{n-1} t^{n-1} + Q(t, a)\bigr)
\end{gathered}
$$

với một đa thức $$Q$$ nào đó có bậc nhiều nhất $$n - 2$$ theo biến $$t$$. Thay $$a = 0$$ ta được $$n = 101$$, $$c_n = 1/101$$.

Tiếp theo, với $$\lvert t \rvert$$ lớn, ta thấy $$\operatorname{Re} h(a + it) > 0$$ với $$0 \leqslant a < 1/2$$.

Do đó, theo nguyên lý cực đại cho hàm điều hòa $$\operatorname{Re} h$$ và hình chữ nhật $$[0, 1/2] \times [-N, N]$$ với $$N$$ đủ lớn, ta kết luận rằng $$\operatorname{Re} h$$ không âm trong hình chữ nhật này, đặc biệt trên $$[0, 1/2]$$, như ta cần.

**Lời giải 2.** Đặt $$p(x) = \sum_{j=0}^{m} a_j x^j$$. Khi đó

$$
\begin{gathered}
p(x + 1) - p(x) \\ = \sum_{j=0}^{m} a_j \bigl((x + 1)^j - x^j\bigr) \\
= a_1 + a_2(2x + 1) \\
{}+ \cdots \\
{}+ a_m \biggl(m x^{m-1} + \binom{m}{2} x^{m-2} \\ \qquad{} + \cdots + 1\biggr).
\end{gathered}
$$

Điều này suy ra $$m = 101$$, $$m a_m = 1$$ nên $$a_{101} = \frac{1}{101}$$, $$(m - 1)a_{m-1} + a_m \binom{m}{2} = 0$$ nên $$a_{100} = -\frac{1}{2}$$, v.v. Với $$j \geqslant 1$$, $$a_j$$ được xác định duy nhất, còn $$a_0$$ có thể chọn tùy ý.

Đẳng thức $$p_{2n}\bigl(\frac{1}{2}\bigr) = 0$$ đúng vì $$0 = p_{2n}\bigl(\frac{1}{2}\bigr) + p_{2n}\bigl(1 - \frac{1}{2}\bigr) = 2p_{2n}\bigl(\frac{1}{2}\bigr)$$. Cho $$n \geqslant 1$$ là một số nguyên và cho $$p_n$$ là một đa thức sao cho $$p_n(x + 1) - p_n(x) = x^n$$ với mọi $$x$$ và $$p_n(0) = 0 = p_n(1)$$. Các nhận xét trên chứng minh tính duy nhất của $$p_n$$. Ta có $$p_1(x) = \frac{1}{2}x^2 - \frac{1}{2}x$$. Ngoài ra 

$$
\begin{gathered} p'_n(x + 1) - p'_n(x) = n x^{n-1} \\ = n\bigl(p_{n-1}(x + 1) - p_{n-1}(x)\bigr) \end{gathered} .
$$

 Do đó $$p'_n(x) = n p_{n-1}(x) + c_{n-1}$$ với một hằng số $$c_{n-1}$$ được chọn thích hợp. Ta sẽ chứng minh rằng

$$
\begin{gathered}
\text{(1)}\quad p_{2n-1}(x) - p_{2n-1}(1 - x) = 0, \\
p_{2n}(x) + p_{2n}(1 - x) = 0,\quad c_{2n} = 0, \\
p''_{2n}(x) = 2n(2n - 1) p_{2n-2}(x)
\end{gathered}
$$

với $$n = 1, 2, \ldots$$ và với mọi $$x$$. Tính toán đơn giản cho thấy $$p_1(x) - p_1(1 - x) = 0$$. Ta có 

$$
\begin{gathered} (p_2(x) + p_2(1 - x))' = 2p_1(x) + c_1 \\ {}- (2p_1(1 - x) + c_1) = 0 \end{gathered} ,
$$

 do đó ánh xạ $$x \mapsto p_2(x) + p_2(1 - x)$$ là hằng, nên 

$$
\begin{gathered} p_2(x) + p_2(1 - x) \\ = p_2(0) + p_2(1 - 0) = 0 \end{gathered} .
$$

 Nếu hai đẳng thức đầu đúng với một $$n$$ nào đó thì 

$$
\begin{gathered} (p_{2n+1}(x) - p_{2n+1}(1 - x))' \\ = (2n + 1)p_{2n}(x) + c_{2n} \\ {}+ (p_{2n}(1 - x) + c_{2n}) = 2c_{2n} \end{gathered} ,
$$

 do đó tồn tại $$b \in \mathbb{R}$$ sao cho $$p_{2n+1}(x) - p_{2n+1}(1 - x) = 2c_{2n} x + b$$ với mọi $$x$$. $$p_{2n+1}(0) - p_{2n+1}(1 - 0) = 0$$ và $$p_{2n+1}(1) - p_{2n+1}(1 - 1) = 0$$ nên $$2c_{2n} = 0 = b$$. Điều này chứng minh $$p_{2n+1}(x) - p_{2n+1}(1 - x) = 0$$ với mọi $$x$$. Bằng cách tương tự, ta sẽ chứng minh đẳng thức thứ hai: 

$$
\begin{gathered} (p_{2n+2}(x) + p_{2n+2}(1 - x))' \\ = (2n + 2)p'_{2n+1}(x) + c_{2n+1} \\ {}- (2n + 2)\bigl(p'_{2n+1}(1 - x) \\ \qquad{} + c_{2n+1}\bigr) = 0 \end{gathered} ,
$$

 do đó ánh xạ $$x \mapsto p_{2n+2}(x) + p_{2n+2}(1 - x)$$ là hằng, nên 

$$
\begin{gathered} p_{2n+2}(x) + p_{2n+2}(1 - x) \\ = p_{2n+2}(0) + p_{2n+2}(1 - 0) = 0 \end{gathered}
$$

 với mọi $$x$$. Bây giờ 

$$
\begin{gathered} p''_{2n+2}(x) \\ = ((2n + 2)p_{2n+1}(x) + c_{2n+1})' \\ = (2n + 2)p'_{2n+1}(x) \\ = (2n + 2)((2n + 1)p_{2n}(x) + c_{2n}) \\ = (2n + 2)(2n + 1)p_{2n}(x) \end{gathered} .
$$

 Vì $$p'_2(x) = 2p_1(x) + c_1 = x^2 - x + c_1$$, ta được $$p''_2(x) = 2x - 1 < 0$$ với $$x < \frac{1}{2}$$. Hàm $$p_2$$ lõm ngặt trên $$[0, \frac{1}{2}]$$ và $$p_2(0) = 0 = p_2\bigl(\frac{1}{2}\bigr)$$. Do đó $$p_2(x) > 0$$ với $$x \in (0, \frac{1}{2})$$. Điều này cùng với đẳng thức $$p_4(x) = 12p_2(x)$$ suy ra $$p_4$$ lồi ngặt trên $$[0, \frac{1}{2}]$$, nên vì $$p_4(0) = 0 = p_4\bigl(\frac{1}{2}\bigr)$$, ta kết luận $$p_4(x) < 0$$ với $$x \in (0, \frac{1}{2})$$. Quy nạp dễ dàng cho thấy với $$x \in (0, \frac{1}{2})$$, ta có $$p_{2n}(x) > 0$$ khi $$n$$ lẻ và $$p_{2n}(x) < 0$$ khi $$n$$ chẵn. Nếu $$t \in (0, \frac{1}{2})$$ thì theo (1) ta được $$p_{100}(1 - t) - p_{100}(t) = -2p_{100}(t) > 0$$ như yêu cầu.
</details>

<p class="mp-credit">Nguồn: IMC 2020 Online, Day 1, July 26, 2020, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
