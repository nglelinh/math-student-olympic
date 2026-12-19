---
layout: page
title: "IMC 2015, ngày thi thứ nhất (29/7/2015)"
lang: vi
permalink: /de-thi/imc/imc-2015-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2015, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 29/7/2015 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Với mọi số nguyên $$n \ge 2$$ và hai ma trận thực $$A, B$$ cỡ $$n \times n$$ thỏa mãn phương trình

$$
A^{-1} + B^{-1} = (A + B)^{-1},
$$

chứng minh rằng $$\det(A) = \det(B)$$.

Kết luận tương tự có đúng cho các ma trận có phần tử phức hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Với mỗi số nguyên dương $$n$$, gọi $$f(n)$$ là số thu được bằng cách viết $$n$$ trong hệ nhị phân rồi thay mọi chữ số $$0$$ bằng $$1$$ và ngược lại. Ví dụ, $$n = 23$$ là $$10111$$ trong hệ nhị phân, nên $$f(23)$$ là $$1000$$ trong hệ nhị phân, do đó $$f(23) = 8$$. Chứng minh rằng

$$
\sum_{k=1}^{n} f(k) \le \frac{n^2}{4}.
$$

Khi nào dấu đẳng thức xảy ra?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$F(0) = 0$$, $$F(1) = \frac{3}{2}$$, và $$F(n) = \frac{5}{2} F(n-1) - F(n-2)$$ với mọi $$n \ge 2$$.

Hãy xác định xem $$\sum_{n=0}^{\infty} \frac{1}{F(2^n)}$$ có phải là số hữu tỉ hay không.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Hãy xác định xem có tồn tại 15 số nguyên $$m_1, \ldots, m_{15}$$ sao cho

$$
\sum_{k=1}^{15} m_k \cdot \arctan(k) = \arctan(16)
$$

hay không.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$n \ge 2$$, cho $$n+1$$ điểm $$A_1, A_2, \ldots, A_{n+1}$$ trong không gian Euclid $$n$$ chiều, không cùng nằm trên một siêu phẳng, và cho $$B$$ là một điểm nằm chặt bên trong bao lồi của $$A_1, A_2, \ldots, A_{n+1}$$. Chứng minh rằng $$\angle A_i B A_j > 90^\circ$$ xảy ra với ít nhất $$n$$ cặp $$(i, j)$$ thỏa mãn $$1 \le i < j \le n+1$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Đề xuất bởi Zbigniew Skoczylas, Đại học Công nghệ Wrocław.*

Nhân hai vế phương trình với $$(A + B)$$, ta được

$$
\begin{aligned}
I = (A + B)(A + B)^{-1} &= (A + B)(A^{-1} + B^{-1}) \\
&= AA^{-1} + AB^{-1} + BA^{-1} + BB^{-1} = I + AB^{-1} + BA^{-1} + I,
\end{aligned}
$$

suy ra

$$
AB^{-1} + BA^{-1} + I = 0.
$$

Đặt $$X = AB^{-1}$$; khi đó $$A = XB$$ và $$BA^{-1} = X^{-1}$$, nên ta có $$X + X^{-1} + I = 0$$. Nhân với $$(X - I)X$$, ta được

$$
0 = (X - I)X \cdot (X + X^{-1} + I) = (X - I) \cdot (X^2 + X + I) = X^3 - I.
$$

Do đó,

$$
\begin{aligned}
X^3 &= I \\
(\det X)^3 &= \det(X^3) = \det I = 1 \\
\det X &= 1 \quad (\text{vì } \det X \in \mathbb{R}) \\
\det A &= \det(XB) = \det X \cdot \det B = \det B.
\end{aligned}
$$

Trong trường hợp ma trận phức, mệnh đề **sai**. Đặt $$\omega = \frac{1}{2}(-1 + i\sqrt{3})$$. Rõ ràng $$\omega \notin \mathbb{R}$$ và $$\omega^3 = 1$$, nên $$0 = 1 + \omega + \omega^2 = 1 + \omega + \overline{\omega}$$.

Chọn $$A = I$$ và $$B$$ là một ma trận đường chéo có mọi phần tử trên đường chéo bằng $$\omega$$ hoặc $$\overline{\omega} = \omega^2$$ sao cho $$\det(B) \ne 1$$ (nếu $$n$$ không chia hết cho $$3$$ thì có thể chọn $$B = \omega I$$). Khi đó $$A^{-1} = I$$, $$B^{-1} = \overline{B}$$. Rõ ràng $$I + B + \overline{B} = 0$$ và

$$
(A + B)^{-1} = (-\overline{B})^{-1} = -B = I + \overline{B} = A^{-1} + B^{-1}.
$$

Theo cách chọn $$A$$ và $$B$$, ta có $$\det A = 1 \ne \det B$$.

</details>

<details markdown="1">
<summary>Bài 2</summary>

*Đề xuất bởi Stephan Wagner, Đại học Stellenbosch.*

Nếu $$r$$ và $$k$$ là các số nguyên dương với $$2^{r-1} \le k < 2^r$$ thì $$k$$ có $$r$$ chữ số nhị phân, do đó

$$
k + f(k) = \overline{\underbrace{11\ldots 1}_{r}}^{(2)} = 2^r - 1.
$$

Giả sử $$2^{s-1} - 1 \le n \le 2^s - 1$$. Khi đó

$$
\begin{aligned}
\frac{n(n+1)}{2} + \sum_{k=1}^{n} f(k) &= \sum_{k=1}^{n} (k + f(k)) \\
&= \sum_{r=1}^{s-1} \sum_{2^{r-1} \le k < 2^r} (k + f(k)) + \sum_{2^{s-1} \le k \le n} (k + f(k)) \\
&= \sum_{r=1}^{s-1} 2^{r-1} \cdot (2^r - 1) + (n - 2^{s-1} + 1) \cdot (2^s - 1) \\
&= \sum_{r=1}^{s-1} 2^{2r-1} - \sum_{r=1}^{s-1} 2^{r-1} + (n - 2^{s-1} + 1)(2^s - 1) \\
&= \frac{2}{3}(4^{s-1} - 1) - (2^{s-1} - 1) + (2^s - 1)n - 2^{2s-1} + 3 \cdot 2^{s-1} - 1 \\
&= (2^s - 1)n - \frac{1}{3} 4^s + 2^s - \frac{2}{3},
\end{aligned}
$$

và vì vậy

$$
\begin{aligned}
\frac{n^2}{4} - \sum_{k=1}^{n} f(k) &= \frac{n^2}{4} - \left((2^s - 1)n - \frac{1}{3} 4^s + 2^s - \frac{2}{3} - \frac{n(n+1)}{2}\right) \\
&= \frac{3}{4} n^2 - \left(2^s - \frac{3}{2}\right)n + \frac{1}{3} 4^s - 2^s + \frac{2}{3} \\
&= \frac{3}{4} \left(n - \frac{2^{s+1} - 2}{3}\right)\left(n - \frac{2^{s+1} - 4}{3}\right).
\end{aligned}
$$

Nhận xét rằng hiệu của hai nhân tử cuối nhỏ hơn $$1$$, và một trong hai số đó phải là số nguyên: $$\frac{2^{s+1} - 2}{3}$$ nguyên nếu $$s$$ chẵn, còn $$\frac{2^{s+1} - 4}{3}$$ nguyên nếu $$s$$ lẻ. Vì vậy, hoặc một trong hai nhân tử bằng $$0$$ (cho tích bằng $$0$$), hoặc cả hai nhân tử cùng dấu (cho tích dương chặt). Điều này chứng minh bài toán và cho thấy dấu đẳng thức xảy ra khi và chỉ khi

$$
n = \frac{2^{s+1} - 2}{3} \quad (s \text{ chẵn}) \qquad \text{hoặc} \qquad n = \frac{2^{s+1} - 4}{3} \quad (s \text{ lẻ}).
$$

</details>

<details markdown="1">
<summary>Bài 3</summary>

*Đề xuất bởi Gerhard Woeginger, Đại học Công nghệ Eindhoven.*

**Lời giải 1.** Phương trình đặc trưng của dãy truy hồi tuyến tính là $$x^2 - \frac{5}{2} x + 1 = 0$$, có hai nghiệm $$x_1 = 2$$ và $$x_2 = \frac{1}{2}$$. Do đó $$F(n) = a \cdot 2^n + b \cdot \left(\frac{1}{2}\right)^n$$ với các hằng số $$a, b$$ nào đó. Từ $$F(0) = 0$$ và $$F(1) = \frac{3}{2}$$, ta có $$a + b = 0$$ và $$2a + \frac{b}{2} = \frac{3}{2}$$. Giải ra $$a = 1$$ và $$b = -1$$, nên

$$
F(n) = 2^n - 2^{-n}.
$$

Nhận xét rằng

$$
\frac{1}{F(2^n)} = \frac{2^{2^n}}{(2^{2^n})^2 - 1} = \frac{1}{2^{2^n} - 1} - \frac{1}{(2^{2^n})^2 - 1} = \frac{1}{2^{2^n} - 1} - \frac{1}{2^{2^{n+1}} - 1},
$$

nên

$$
\sum_{n=0}^{\infty} \frac{1}{F(2^n)} = \sum_{n=0}^{\infty} \left(\frac{1}{2^{2^n} - 1} - \frac{1}{2^{2^{n+1}} - 1}\right) = \frac{1}{2^{2^0} - 1} = 1.
$$

Vậy tổng bằng $$1$$, là một **số hữu tỉ**.

**Lời giải 2.** Tương tự lời giải 1, ta tìm được $$F(n) = 2^n - 2^{-n}$$. Khi đó

$$
\begin{aligned}
\sum_{n=0}^{\infty} \frac{1}{F(2^n)} &= \sum_{n=0}^{\infty} \frac{1}{2^{2^n} - 2^{-2^n}} = \sum_{n=0}^{\infty} \frac{\left(\frac{1}{2}\right)^{2^n}}{1 - \left(\frac{1}{2}\right)^{2^{n+1}}} \\
&= \sum_{n=0}^{\infty} \left(\frac{1}{2}\right)^{2^n} \sum_{k=0}^{\infty} \left(\left(\frac{1}{2}\right)^{2^{n+1}}\right)^k = \sum_{n=0}^{\infty} \left(\frac{1}{2}\right)^{2^n} \sum_{k=0}^{\infty} \left(\frac{1}{2}\right)^{2k \cdot 2^n} \\
&= \sum_{n=0}^{\infty} \sum_{k=0}^{\infty} \left(\frac{1}{2}\right)^{2^n(2k+1)} = \sum_{m=1}^{\infty} \left(\frac{1}{2}\right)^m = 1.
\end{aligned}
$$

(Ở đây ta dùng sự kiện mỗi số nguyên dương $$m$$ có biểu diễn duy nhất dưới dạng $$m = 2^n(2k+1)$$ với các số nguyên không âm $$n$$ và $$k$$.)

Điều này chứng tỏ chuỗi hội tụ về $$1$$.

</details>

<details markdown="1">
<summary>Bài 4</summary>

*Đề xuất bởi Gerhard Woeginger, Đại học Công nghệ Eindhoven.*

Ta chứng minh rằng **không tồn tại** các số nguyên $$m_1, \ldots, m_{15}$$ như vậy.

Giả sử phương trình

$$
\sum_{k=1}^{15} m_k \cdot \arctan(k) = \arctan(16) \tag{1}
$$

được thỏa mãn bởi các số nguyên $$m_1, \ldots, m_{15}$$. Khi đó argument của số phức $$z_1 = 1 + 16i$$ trùng với argument của số phức

$$
z_2 = (1 + i)^{m_1} (1 + 2i)^{m_2} (1 + 3i)^{m_3} \cdots (1 + 15i)^{m_{15}}.
$$

Vì vậy tỉ số $$R = z_2 / z_1$$ là một số thực (khác $$0$$). Hơn nữa, vì $$\operatorname{Re} z_1 = 1$$ và $$\operatorname{Re} z_2$$ là số nguyên, nên $$R$$ là một số nguyên khác $$0$$.

Xét bình phương mô-đun của $$z_1$$ và $$z_2$$, ta thu được

$$
(1 + 16^2) R^2 = \prod_{k=1}^{15} (1 + k^2)^{m_k}.
$$

Chú ý rằng $$p = 1 + 16^2 = 257$$ là một số nguyên tố (số nguyên tố Fermat thứ tư), điều này dẫn đến mâu thuẫn ngay lập tức nhờ định giá $$p$$-adic: mọi ước nguyên tố ở vế phải đều nhỏ hơn chặt $$p$$ (vì $$k < 16$$ kéo theo $$1 + k^2 < p$$), trong khi ở vế trái số nguyên tố $$p$$ xuất hiện với số mũ lẻ.

</details>

<details markdown="1">
<summary>Bài 5</summary>

*Đề xuất bởi Géza Kós, Đại học Eötvös, Budapest.*

Đặt $$\mathbf{v}_i = \overrightarrow{BA_i}$$. Điều kiện $$\angle A_i B A_j > 90^\circ$$ tương đương với $$\mathbf{v}_i \cdot \mathbf{v}_j < 0$$. Vì $$B$$ là một điểm trong của đơn hình, tồn tại các trọng số dương $$w_1, \ldots, w_{n+1} > 0$$ sao cho

$$
\sum_{i=1}^{n+1} w_i \mathbf{v}_i = \mathbf{0}.
$$

Ta dựng một đồ thị trên tập đỉnh $$\{1, \ldots, n+1\}$$. Nối hai đỉnh $$i$$ và $$j$$ bằng một cạnh nếu $$\mathbf{v}_i \cdot \mathbf{v}_j < 0$$. Ta chứng minh đồ thị này liên thông. Vì mọi đồ thị liên thông trên $$n+1$$ đỉnh có ít nhất $$n$$ cạnh, điều này sẽ chứng minh bài toán.

Giả sử phản chứng rằng đồ thị không liên thông; khi đó tập đỉnh có thể được phân hoạch thành hai tập rời nhau khác rỗng $$V$$ và $$W$$ sao cho $$V \cup W = \{1, 2, \ldots, n+1\}$$. Do không có cạnh nối giữa $$V$$ và $$W$$, ta có $$\mathbf{v}_i \cdot \mathbf{v}_j \ge 0$$ với mọi $$i \in V$$ và $$j \in W$$.

Xét

$$
0 = \left(\sum_{i \in V \cup W} w_i \mathbf{v}_i\right)^2 = \left(\sum_{i \in V} w_i \mathbf{v}_i\right)^2 + \left(\sum_{i \in W} w_i \mathbf{v}_i\right)^2 + 2 \sum_{i \in V} \sum_{j \in W} w_i w_j (\mathbf{v}_i \cdot \mathbf{v}_j).
$$

Chú ý rằng mọi số hạng ở vế phải đều không âm. Hơn nữa, $$\sum_{i \in V} w_i \mathbf{v}_i \ne \mathbf{0}$$ và $$\sum_{i \in W} w_i \mathbf{v}_i \ne \mathbf{0}$$, nên có ít nhất hai số hạng dương chặt, mâu thuẫn.

*Nhận xét 1.* Số $$n$$ trong đề bài là chặt; nếu $$\mathbf{v}_{n+1} = (1, 1, \ldots, 1)$$ và $$\mathbf{v}_i = (\underbrace{0, \ldots, 0}_{i-1}, -1, \underbrace{0, \ldots, 0}_{n-i})$$ với $$i = 1, \ldots, n$$ thì $$\mathbf{v}_i \cdot \mathbf{v}_j < 0$$ chỉ xảy ra khi $$i = n+1$$ hoặc $$j = n+1$$.

*Nhận xét 2.* Nguồn gốc của bài toán: `http://math.stackexchange.com/questions/476640/n-simplex-in-an-intersection-of-n-balls/789390`.

</details>

<p class="mp-credit">Nguồn: IMC 2015, Blagoevgrad, Bulgaria, Day 1, July 29, 2015, đề bài và lời giải chính thức, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
