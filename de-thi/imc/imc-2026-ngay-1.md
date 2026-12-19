---
layout: page
title: "IMC 2026, ngày thi thứ nhất (29/7/2026)"
lang: vi
permalink: /de-thi/imc/imc-2026-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2026, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 29/7/2026 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Chứng minh rằng phương trình $$\cos(\cos x) = \sin(\sin x)$$ không có nghiệm thực.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$n$$ là một số nguyên dương. Giả sử $$A$$ và $$B$$ là các ma trận $$n \times n$$ với các phần tử thực sao cho

$$
A^{\top} A + BB^{\top} = AB + BA,
$$

trong đó $$X^{\top}$$ là ma trận chuyển vị của ma trận $$X$$.

Điều này có suy ra $$AB = BA$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Xét một bộ $$n \geqslant 2$$ lá bài được đánh số $$1, 2, \ldots, n$$. Một phép trộn xen kẽ bộ bài được thực hiện như sau. Ta chia bộ bài thành hai chồng khác rỗng. Sau đó ta sắp xếp chồng thứ nhất theo thứ tự tăng dần, và chồng thứ hai theo thứ tự giảm dần. Cuối cùng, ta lần lượt lấy từng lá bài từ chồng thứ nhất và chồng thứ hai (bắt đầu từ chồng thứ nhất). Nếu một trong hai chồng hết bài, các lá bài còn lại của chồng kia được đặt vào cuối. Có thể nhận được bao nhiêu thứ tự cuối cùng khác nhau của bộ bài theo cách này?

*Ví dụ:* Giả sử $$n = 6$$, chồng thứ nhất là $$A = (1, 3)$$, và chồng thứ hai là $$B = (6, 5, 4, 2)$$. Khi đó thứ tự thu được sau phép trộn xen kẽ là $$(1, 6, 3, 5, 4, 2)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$x_1 > 0$$. Định nghĩa dãy $$\{x_n\}$$ bởi hệ thức truy hồi

$$
x_{n+1} = \arctan\left(\frac{x_1 + x_2 + \cdots + x_n}{n}\right) \quad \text{với mọi } n \geqslant 1.
$$

Tìm $$\lim_{n \to \infty} x_n \sqrt{\ln n}$$, trong đó $$\ln x$$ là lôgarit tự nhiên của $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Chứng minh rằng tồn tại một hằng số $$C > 0$$ sao cho với mọi cặp số nguyên dương $$A, B$$, tồn tại một đa thức thực $$p(x)$$ thỏa mãn

$$
p(0)^2 > \sum_{i=1}^{A} p(-i)^2 + \sum_{i=1}^{B} p(i)^2 \quad \text{và} \quad \deg p < C\sqrt{AB}.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: Alexander Slávik, Đại học Charles, Praha.*

**Lời giải.** Giả sử phản chứng rằng tồn tại $$x \in \mathbb{R}$$ sao cho $$\cos(\cos x) = \sin(\sin x)$$. Dùng $$\cos t = \sin\left(\frac{\pi}{2} - t\right)$$, ta viết lại đẳng thức này thành

$$
\sin\left(\frac{\pi}{2} - \cos x\right) = \sin(\sin x).
$$

Đặt

$$
A = \frac{\pi}{2} - \cos x \qquad \text{và} \qquad B = \sin x.
$$

Vì $$\sin x, \cos x \in [-1, 1]$$, ta có

$$
A \in \left[\frac{\pi}{2} - 1,\ \frac{\pi}{2} + 1\right] \qquad \text{và} \qquad B \in [-1, 1].
$$

Nghiệm tổng quát của $$\sin A = \sin B$$ là

$$
A - B = 2k\pi \qquad \text{hoặc} \qquad A + B = (2k + 1)\pi, \qquad k \in \mathbb{Z}.
$$

Các cận trên của $$A$$ và $$B$$ buộc $$k = 0$$. Do đó hoặc

$$
\frac{\pi}{2} - \cos x = \sin x
$$

hoặc

$$
\frac{\pi}{2} - \cos x = \pi - \sin x.
$$

Sau khi chuyển vế, hai phương trình này lần lượt trở thành

$$
\sin x + \cos x = \frac{\pi}{2}
$$

và

$$
\sin x - \cos x = \frac{\pi}{2}.
$$

Tuy nhiên,

$$
\sin x \pm \cos x \leqslant \sqrt{2},
$$

điều này suy ra, chẳng hạn, từ

$$
\sin x \pm \cos x = \sqrt{2} \sin\left(x \pm \frac{\pi}{4}\right).
$$

Vì $$\sqrt{2} < \frac{\pi}{2}$$, không đẳng thức nào trong hai đẳng thức trên có thể xảy ra. Vậy phương trình $$\cos(\cos x) = \sin(\sin x)$$ không có nghiệm thực.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: Nikolaos Kolliopoulos, Đại học Cyprus.*

**Lời giải 1.** Gọi $$A = (a_{ij})_{i,j=1}^{n}$$ và $$B = (b_{ij})_{i,j=1}^{n}$$. Lấy vết của hai vế,

$$
\begin{aligned}
0 &= \operatorname{tr}\left(A^{\top} A + BB^{\top} - AB - BA\right) = \operatorname{tr}(A^{\top} A) + \operatorname{tr}(BB^{\top}) - \operatorname{tr}(AB) - \operatorname{tr}(BA) \\
&= \sum_{i,j=1}^{n} a_{ij}^2 + \sum_{i,j=1}^{n} b_{ji}^2 - 2\sum_{i,j=1}^{n} a_{ij} b_{ji} = \sum_{i,j=1}^{n} (a_{ij} - b_{ji})^2.
\end{aligned}
$$

Do đó $$a_{ij} = b_{ji}$$ với mọi $$i, j$$, nên $$B = A^{\top}$$.

Thay $$B = A^{\top}$$ trở lại điều kiện, ta được

$$
2BA = A^{\top} A + BB^{\top} = AB + BA,
$$

nên $$BA = AB$$, và đáp số là **có**.

*Nhận xét.* Nếu $$B = A^{\top}$$ và $$AB = BA$$ thì $$A^{\top} A = AA^{\top}$$, nên $$A$$ phải là một ma trận chuẩn tắc. Khi đó điều kiện được thỏa mãn vì

$$
A^{\top} A + BB^{\top} = AB + BA = 2AB.
$$

**Lời giải 2.** Nhận xét rằng đẳng thức cần xét có thể viết thành

$$
(A - B^{\top})^{\top}(A - B^{\top}) = AB - A^{\top} B^{\top},
$$

trong đó vế trái là một ma trận đối xứng và nửa xác định dương trên $$\mathbb{R}$$, nghĩa là nó chỉ có các giá trị riêng thực không âm. Mặt khác, với vế phải ta tính được

$$
\operatorname{tr}(AB - A^{\top} B^{\top}) = \operatorname{tr}(AB) - \operatorname{tr}(A^{\top} B^{\top}) = \operatorname{tr}(AB) - \operatorname{tr}(BA)^{\top} = 0.
$$

Do đó ma trận $$(A - B^{\top})^{\top}(A - B^{\top}) = AB - A^{\top} B^{\top}$$ phải có tất cả các giá trị riêng không âm của nó bằng $$0$$, và vì nó là một ma trận đối xứng với các phần tử thực nên là ma trận chéo hóa được, nó phải là ma trận không. Điều này có nghĩa là $$A - B^{\top} = 0$$, nên $$A = B^{\top}$$. Sau đó lời giải được hoàn tất như trong lời giải thứ nhất.
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: Daniel Volostnov, Đại học Neapolis Paphos, Cyprus.*

**Lời giải.** *Thiết lập.* Định nghĩa xâu tham chiếu $$S = ABAB \cdots$$ có độ dài $$n$$. Với một tập con $$Y$$ các lá bài thuộc chồng thứ nhất cho trước, gọi $$P(Y)$$ là thứ tự cuối cùng thu được, và gọi $$S_P \in \{A, B\}^n$$ là *xâu nguồn* của $$P(Y)$$: $$(S_P)_i = A$$ nếu lá bài ở vị trí $$i$$ của $$P$$ đến từ chồng $$A$$, và $$(S_P)_i = B$$ nếu ngược lại.

Với $$i \in \{1, 2, \ldots, n\}$$, định nghĩa

$$
B_i = \bigl\{ P(Y) \mid \text{chỉ số nhỏ nhất } j \text{ sao cho } (S_P)_j \neq S_j \text{ bằng } i \bigr\},
$$

và đặt $$B_{n+1} = \bigl\{ P(Y) \mid S_P = S \bigr\}$$ (tức là xâu nguồn trùng khớp hoàn toàn với xâu tham chiếu).

Với mỗi $$i$$, gọi $$G_i$$ là đồ thị có hướng trên tập đỉnh $$\{1, 2, \ldots, n\}$$, trong đó có một cạnh từ $$x$$ đến $$y$$ khi $$P_x > P_y$$, mã hóa cấu trúc thứ tự tương đối chung cho mọi thứ tự trong $$B_i$$.

Từ đây về sau, giả sử $$i < j$$.

*Bước 1.* $$B_i \cap B_j = \varnothing$$ khi $$j - i$$ lẻ.

Xét các đồ thị $$G_i$$ và $$G_j$$, và nhìn vào các đỉnh $$n - 1$$ và $$n$$. Với $$i$$ và $$j$$ khác tính chẵn lẻ, cạnh giữa $$n - 1$$ và $$n$$ được định hướng ngược nhau trong $$G_i$$ và $$G_j$$. Nếu tồn tại một thứ tự chung trong $$B_i \cap B_j$$, nó sẽ đồng thời đòi hỏi $$P_{n-1} > P_n$$ và $$P_{n-1} < P_n$$, mâu thuẫn.

*Bước 2.* $$B_i \cap B_j = \varnothing$$ khi $$j - i$$ chẵn và $$j - i > 2$$.

Xét các đồ thị $$G_i$$ và $$G_j$$ tại các đỉnh $$i$$ và $$i + 2$$. Bằng lập luận như ở Bước 1, các cạnh giữa hai đỉnh này có hướng ngược nhau, dẫn đến mâu thuẫn.

*Bước 3.* $$B_{n+1}$$ tạo ra một phần giao đặc biệt duy nhất với $$B_n$$.

Tập $$B_{n+1}$$ có vai trò như các tập $$B_i$$ khác: Bước 1 và Bước 2 cũng áp dụng cho nó, nên $$B_{n+1}$$ rời nhau với mọi $$B_i$$ trừ có thể $$B_{n-1}$$ và $$B_n$$ (theo tính chẵn lẻ). Thực ra, $$B_{n+1}$$ và $$B_n$$ có chung đúng một thứ tự: dãy $$P = (1, n, 2, n - 1, \ldots)$$ được tạo ra bởi $$A = \{1, 2, \ldots, \lceil n/2 \rceil\}$$ và $$B = \{n, n - 1, \ldots, \lfloor n/2 \rfloor + 1\}$$. Đó là vì cạnh $$n - 1 \to n$$ không xuất hiện trong $$G_{n+1}$$, nên ràng buộc của đồ thị $$G_n$$ cũng được thỏa mãn. Không có thứ tự nào khác của $$B_{n+1}$$ nằm trong $$B_n$$.

Từ Bước 1–3 suy ra $$B_1 \cup B_2 \cup \cdots \cup B_{n+1} = \{P(Y) : Y \subseteq S\}$$, và các giao từng đôi khác rỗng duy nhất là $$D_i := B_i \cap B_{i+2}$$ với $$i = 1, \ldots, n - 1$$, cùng với thứ tự đặc biệt duy nhất $$\lvert B_n \cap B_{n+1} \rvert = 1$$.

*Bước 4.* Tính $$\lvert B_i \rvert$$.

Đồ thị $$G_i$$ gồm hai đường đi có hướng (“que tre”). Vì mỗi $$B_i$$ mã hóa tất cả các tập con $$Y$$ có thể mà xâu nguồn lần đầu lệch khỏi $$S$$ tại vị trí $$i$$, độ dài các que tre phụ thuộc vào tính chẵn lẻ của $$i$$:

- nếu $$i$$ lẻ: $$\lvert B_i \rvert = \binom{n}{(i - 1)/2}$$;
- nếu $$i$$ chẵn: $$\lvert B_i \rvert = \binom{n}{n - i/2 + 1}$$.

Vì tất cả các $$B_i$$ cùng nhau (với $$i = 1, \ldots, n + 1$$) phân hoạch tập các mã hóa bằng xâu nguồn của tất cả $$2^n$$ tập con, ta có

$$
\sum_{i=1}^{n+1} \lvert B_i \rvert = 2^n.
$$

*Bước 5.* Tính các phần giao $$\lvert D_i \rvert$$, trong đó $$D_i = B_i \cap B_{i+2}$$.

Từ Bước 1 và Bước 2, $$D_i \cap D_j = \varnothing$$ với $$i \neq j$$. Xét đồ thị hợp $$G'$$ của $$G_i$$ và $$G_{i+2}$$. Với $$i$$ lẻ, đồ thị $$G'$$ gần như giống $$G_{i+2}$$, chỉ khác là được thêm các cạnh $$i \to i + 1$$ và $$i + 1 \to i + 2$$, vốn cố định thứ tự tương đối của $$(i + 1)/2$$ đỉnh. Bỏ đi các đỉnh đã được xác định này, còn lại hai que tre, một trong đó có $$(i - 1)/2$$ đỉnh. Do đó với $$i$$ lẻ,

$$
\lvert D_i \rvert = \binom{n - (i + 1)/2}{(i - 1)/2}.
$$

Thay $$i = 2h + 1$$ ta được $$\lvert D_i \rvert = \binom{n - 1 - h}{h}$$.

Lập luận tương tự cho $$i = 2h + 2$$ chẵn cho $$\lvert D_i \rvert = \binom{n - 2 - h}{h}$$.

*Bước 6.* Ghép lại đáp số.

Theo nguyên lý bù trừ,

$$
N(n) = \sum_{i=1}^{n+1} \lvert B_i \rvert - 1 - \sum_{i=1}^{n-1} \lvert D_i \rvert,
$$

trong đó $$-1$$ tính cho phần giao đặc biệt duy nhất $$\lvert B_n \cap B_{n+1} \rvert = 1$$ ở Bước 3.

Tổng các $$\lvert B_i \rvert$$ bằng $$2^n$$ (Bước 4).

Tổng theo các $$D_i$$ có chỉ số lẻ ($$i = 1, 3, 5, \ldots$$): khi $$n$$ lẻ, tổng này bằng $$F_n - 1$$; khi $$n$$ chẵn, tổng này bằng $$F_n$$. Tương tự, tổng theo các $$D_i$$ có chỉ số chẵn ($$i = 2, 4, 6, \ldots$$): khi $$n$$ lẻ, tổng này bằng $$F_{n-1}$$; khi $$n$$ chẵn, tổng này bằng $$F_{n-1} - 1$$.

Trong cả hai trường hợp, tổng cộng là

$$
\sum_{i=1}^{n-1} \lvert D_i \rvert = F_n + F_{n-1} - 1 = F_{n+1} - 1.
$$

Vì vậy

$$
N(n) = 2^n - 1 - (F_{n+1} - 1) = 2^n - F_{n+1},
$$

trong đó $$F_{n+1} = F_n + F_{n-1}$$ là số Fibonacci thứ $$n + 1$$ (với $$F_1 = F_2 = 1$$).
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: Wanlong Han, Hà Nam, Trung Quốc.*

**Lời giải.** Đặt $$y_n = \frac{x_1 + x_2 + \cdots + x_n}{n}$$. Khi đó ta có hệ thức truy hồi:

$$
y_{n+1} = \frac{n y_n + x_{n+1}}{n + 1}, \tag{1}
$$

trong đó $$x_{n+1} = \arctan y_n$$. Bằng quy nạp toán học, $$x_n > 0$$ đúng với mọi số nguyên dương $$n$$.

Vì $$\arctan t < t$$ với mọi $$t > 0$$, suy ra $$x_{n+1} = \arctan y_n < y_n$$. Thay vào phương trình (1):

$$
y_{n+1} < \frac{n y_n + y_n}{n + 1} = \frac{(n + 1) y_n}{n + 1} = y_n,
$$

suy ra $$\{y_n\}$$ giảm ngặt. Vì $$y_n > 0$$ với mọi $$n$$, theo định lý hội tụ đơn điệu, $$\{y_n\}$$ hội tụ. Đặt $$\lim_{n \to \infty} y_n = y$$.

Hơn nữa, vì $$y_n > y_{n+1}$$, ta có

$$
x_{n+1} = \arctan y_n > \arctan y_{n+1} = x_{n+2},
$$

nên $$\{x_n\}$$ cũng giảm ngặt và bị chặn dưới bởi $$0$$. Theo định lý hội tụ đơn điệu, $$\{x_n\}$$ hội tụ. Đặt $$\lim_{n \to \infty} x_n = x$$.

Lấy giới hạn hai vế của hệ thức truy hồi:

$$
x = \lim_{n \to \infty} x_{n+1} = \lim_{n \to \infty} \arctan\left(\frac{x_1 + x_2 + \cdots + x_n}{n}\right) = \arctan y.
$$

Hiển nhiên $$y = x$$. Vì bất đẳng thức được bảo toàn khi qua giới hạn, $$x \geqslant 0$$. Nếu $$x > 0$$ thì

$$
x = \arctan y = \arctan x < x,
$$

mâu thuẫn. Do đó $$x = 0$$, và vì thế $$y = 0$$.

Chú ý rằng

$$
\frac{x_{n+1}}{y_n} = \frac{\arctan y_n}{y_n} \to 1 \quad \text{khi } n \to \infty,
$$

nên $$x_n$$ và $$y_n$$ là hai vô cùng bé tương đương khi $$n \to \infty$$.

Theo định lý Stolz (dạng $$\infty/\infty$$):

$$
\lim_{n \to \infty} \frac{1/x_n^2}{\ln n} = \lim_{n \to \infty} \frac{1/y_n^2}{\ln n} = \lim_{n \to \infty} \frac{\frac{1}{y_{n+1}^2} - \frac{1}{y_n^2}}{\ln(n + 1) - \ln n}.
$$

Rút gọn tử số:

$$
\frac{1}{y_{n+1}^2} - \frac{1}{y_n^2} = \frac{y_n^2 - y_{n+1}^2}{y_n^2 y_{n+1}^2} = \frac{(y_n - y_{n+1})(y_n + y_{n+1})}{y_n^2 y_{n+1}^2}.
$$

Khi $$n \to \infty$$, $$y_{n+1} \sim y_n$$, nên $$y_n + y_{n+1} \sim 2y_n$$ và $$y_n^2 y_{n+1}^2 \sim y_n^4$$.

Với mẫu số:

$$
\ln(n + 1) - \ln n = \ln\left(1 + \frac{1}{n}\right) \sim \frac{1}{n} \qquad (n \to \infty).
$$

Như vậy

$$
\lim_{n \to \infty} \frac{\frac{1}{y_{n+1}^2} - \frac{1}{y_n^2}}{\ln(n + 1) - \ln n} = \lim_{n \to \infty} \frac{(y_n - y_{n+1}) \cdot 2y_n}{y_n^4} \cdot n = 2 \lim_{n \to \infty} \frac{n(y_n - y_{n+1})}{y_n^3}.
$$

Bây giờ tính $$y_n - y_{n+1}$$:

$$
y_n - y_{n+1} = y_n - \frac{n y_n + x_{n+1}}{n + 1} = \frac{(n + 1) y_n - n y_n - x_{n+1}}{n + 1} = \frac{y_n - x_{n+1}}{n + 1} = \frac{y_n - \arctan y_n}{n + 1}.
$$

Thay trở lại vào giới hạn:

$$
2 \lim_{n \to \infty} \frac{n \cdot \frac{y_n - \arctan y_n}{n + 1}}{y_n^3} = 2 \lim_{n \to \infty} \frac{n}{n + 1} \cdot \frac{y_n - \arctan y_n}{y_n^3}.
$$

Vì $$\frac{n}{n+1} \to 1$$ khi $$n \to \infty$$, và dùng khai triển Taylor $$t - \arctan t \sim \frac{t^3}{3}$$ khi $$t \to 0^{+}$$:

$$
2 \lim_{t \to 0^{+}} \frac{t - \arctan t}{t^3} = 2 \cdot \frac{1}{3} = \frac{2}{3}.
$$

Do đó

$$
\lim_{n \to \infty} \frac{1/x_n^2}{\ln n} = \frac{2}{3},
$$

và ta kết luận

$$
\lim_{n \to \infty} x_n \sqrt{\ln n} = \sqrt{\frac{3}{2}} = \frac{\sqrt{6}}{2}.
$$
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Géza Kós, Đại học Eötvös Loránd, Budapest.*

**Lời giải.** Không mất tính tổng quát, ta có thể giả sử $$A \geqslant B$$.

Gọi $$k$$ là một số nguyên lẻ thỏa mãn $$\sqrt{7AB} \leqslant k \leqslant \sqrt{7AB} + 2$$, và xét đa thức Chebyshev $$T_k(x)$$. Đặt $$\omega = \arccos \frac{A - B}{A + B}$$, và gọi $$u_0 = \cos \omega_0$$ là nghiệm lớn nhất của $$T_k(x)$$ trong đoạn $$\left[-1, \frac{A - B}{A + B}\right]$$. Vì $$k$$ lẻ, ta có $$T_k(0) = 0$$, nên $$u_0 \geqslant 0$$. Hơn nữa, $$\omega \leqslant \omega_0 < \omega + \frac{\pi}{k}$$.

Đa thức cần tìm sẽ được dựng như sau:

$$
p(x) = \frac{T_k\left(u_0 + \frac{1 + u_0}{A} x\right)}{x}.
$$

Chú ý rằng với mọi $$x \in [-A, B]$$ ta có

$$
\begin{gathered}
u_0 + \frac{1 + u_0}{A} x \geqslant u_0 + \frac{1 + u_0}{A}(-A) = -1\\[2pt]
\text{và} \\
u_0 + \frac{1 + u_0}{A} x \leqslant \frac{A - B}{A + B} + \frac{1 + \frac{A - B}{A + B}}{A} B = 1.
\end{gathered}
$$

Do đó, với $$x \in [-A, B]$$ ta có $$\left\lvert T_k\left(u_0 + \frac{1 + u_0}{A} x\right) \right\rvert \leqslant 1$$ và $$\lvert p(x) \rvert \leqslant \frac{1}{\lvert x \rvert}$$, và vì thế

$$
\sum_{i=1}^{A} \lvert p(-i) \rvert^2 + \sum_{i=1}^{B} \lvert p(i) \rvert^2 < 2 \sum_{i=1}^{\infty} \frac{1}{i^2} = \frac{\pi^2}{3} < 4.
$$

Từ $$\cos(kt) = T_k(\cos t)$$ ta được $$-k \sin(kt) = T_k'(\cos t) \cdot (-\sin t)$$, nên

$$
T_k'(u_0) = T_k'(\cos \omega_0) = k \frac{\sin(k \omega_0)}{\sin \omega_0} = \pm \frac{k}{\sin \omega_0}.
$$

Vì $$\omega_0 \leqslant \min\left(\omega + \frac{\pi}{k}, \frac{\pi}{2}\right)$$,

$$
\begin{aligned}
\sin \omega_0 &< \sin\left(\omega + \frac{\pi}{k}\right) \leqslant \sin \omega + \frac{\pi}{k} = \sqrt{1 - \cos^2 \omega} + \frac{\pi}{\sqrt{7AB}} \\
&= \sqrt{1 - \left(\frac{A - B}{A + B}\right)^2} + \frac{\pi/\sqrt{7}}{\sqrt{AB}} = \frac{2\sqrt{AB}}{A + B} + \frac{\pi/\sqrt{7}}{\sqrt{AB}} < 3\sqrt{\frac{B}{A}}.
\end{aligned}
$$

Do đó

$$
\lvert p(0) \rvert \geqslant \frac{1}{A} \lvert T_k'(u_0) \rvert = \frac{1}{A} \cdot \frac{k}{\sin \omega_0} > \frac{\sqrt{7AB}}{A \cdot 3 \sqrt{\frac{B}{A}}} = \frac{\sqrt{7}}{3} > 2,
$$

nên quả thật

$$
\lvert p(0) \rvert^2 > 4 > \sum_{i=1}^{A} \lvert p(-i) \rvert^2 + \sum_{i=1}^{B} \lvert p(i) \rvert^2.
$$

Bậc của $$p$$ là

$$
\deg p = k - 1 < \sqrt{7AB} + 1 \leqslant 8\sqrt{AB}.
$$

Vậy $$C = 8$$ là một hằng số thích hợp.
</details>

<p class="mp-credit">Nguồn: IMC 2026, First Day, July 29, 2026, Problems và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
