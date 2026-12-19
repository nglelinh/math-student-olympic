---
layout: page
title: "IMC 2008, ngày thi thứ nhất (27/7/2008)"
lang: vi
permalink: /de-thi/imc/imc-2008-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2008, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ nhất, 27/7/2008, Blagoevgrad, Bulgaria &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Tìm tất cả các hàm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ sao cho $$f(x) - f(y)$$ là số hữu tỉ với mọi số thực $$x$$ và $$y$$ thỏa mãn $$x - y$$ là số hữu tỉ.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Ký hiệu $$V$$ là không gian vectơ thực của tất cả các đa thức thực một biến, và cho $$P : V \to \mathbb{R}$$ là một ánh xạ tuyến tính. Giả sử rằng với mọi $$f, g \in V$$ thỏa mãn $$P(fg) = 0$$ thì $$P(f) = 0$$ hoặc $$P(g) = 0$$. Chứng minh rằng tồn tại các số thực $$x_0, c$$ sao cho $$P(f) = c f(x_0)$$ với mọi $$f \in V$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$p$$ là một đa thức với hệ số nguyên và cho $$a_1 < a_2 < \cdots < a_k$$ là các số nguyên.

a) Chứng minh rằng tồn tại $$a \in \mathbb{Z}$$ sao cho $$p(a_i)$$ chia hết $$p(a)$$ với mọi $$i = 1, 2, \ldots, k$$.

b) Có tồn tại $$a \in \mathbb{Z}$$ sao cho tích $$p(a_1) \cdot p(a_2) \cdots p(a_k)$$ chia hết $$p(a)$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Ta nói một bộ ba $$(a_1, a_2, a_3)$$ gồm các số thực không âm là *tốt hơn* (better) bộ ba $$(b_1, b_2, b_3)$$ nếu **hai trong ba** bất đẳng thức sau được thỏa mãn: $$a_1 > b_1$$, $$a_2 > b_2$$, $$a_3 > b_3$$. Ta gọi một bộ ba $$(x, y, z)$$ là *đặc biệt* (special) nếu $$x, y, z$$ không âm và $$x + y + z = 1$$. Tìm tất cả các số tự nhiên $$n$$ sao cho tồn tại một tập $$S$$ gồm $$n$$ bộ ba đặc biệt để với mọi bộ ba đặc biệt cho trước, luôn tìm được ít nhất một bộ ba *tốt hơn* trong $$S$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Có tồn tại một nhóm hữu hạn $$G$$ với một nhóm con chuẩn tắc $$H$$ sao cho $$\lvert \operatorname{Aut} H \rvert > \lvert \operatorname{Aut} G \rvert$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Với một hoán vị $$\sigma = (i_1, i_2, \ldots, i_n)$$ của $$(1, 2, \ldots, n)$$, định nghĩa $$D(\sigma) = \sum_{k=1}^n \lvert i_k - k \rvert$$. Gọi $$Q(n, d)$$ là số hoán vị $$\sigma$$ của $$(1, 2, \ldots, n)$$ có $$d = D(\sigma)$$. Chứng minh rằng $$Q(n, d)$$ là số chẵn với $$d \geqslant 2n$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Ta chứng minh các hàm cần tìm là $$f(x) = ax + b$$ với $$a \in \mathbb{Q}$$ và $$b \in \mathbb{R}$$. Các hàm này rõ ràng thỏa mãn điều kiện bài toán.

Giả sử hàm $$f(x)$$ thỏa mãn yêu cầu. Với mỗi số hữu tỉ $$q$$ cố định, xét hàm $$g_q(x) = f(x + q) - f(x)$$. Đây là một hàm liên tục chỉ nhận giá trị hữu tỉ, nên $$g_q$$ là hàm hằng.

Đặt $$a = f(1) - f(0)$$ và $$b = f(0)$$. Cho $$n$$ là số nguyên dương tùy ý và đặt $$r = f(1/n) - f(0)$$. Vì $$f(x + 1/n) - f(x) = f(1/n) - f(0) = r$$ với mọi $$x$$, ta có

$$
f(k/n) - f(0) = (f(1/n) - f(0)) + (f(2/n) - f(1/n)) + \cdots + (f(k/n) - f((k - 1)/n)) = kr
$$

và

$$
f(-k/n) - f(0) = -(f(0) - f(-1/n)) - (f(-1/n) - f(-2/n)) - \cdots - (f(-(k - 1)/n) - f(-k/n)) = -kr
$$

với mọi $$k \geqslant 1$$. Trong trường hợp $$k = n$$, ta được $$a = f(1) - f(0) = nr$$, suy ra $$r = a/n$$ (đồng thời $$a \in \mathbb{Q}$$ vì $$1 - 0 \in \mathbb{Q}$$). Do đó $$f(k/n) - f(0) = kr = ak/n$$, tức là $$f(k/n) = a \cdot k/n + b$$ với mọi số nguyên $$k$$ và $$n > 0$$.

Như vậy $$f(x) = ax + b$$ với mọi số hữu tỉ $$x$$. Do $$f$$ liên tục và tập số hữu tỉ trù mật trong $$\mathbb{R}$$, đẳng thức này đúng với mọi số thực $$x$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải.** Ta có thể giả sử $$P \neq 0$$ (nếu $$P = 0$$ thì chọn $$c = 0$$).

Chọn $$f \in V$$ sao cho $$P(f) \neq 0$$. Khi đó $$P(f^2) \neq 0$$, nên $$P(f^2) = a P(f)$$ với một số thực $$a \neq 0$$. Từ $$0 = P(f^2 - af) = P(f(f - a))$$ ta suy ra $$P(f - a) = 0$$, do đó $$P(a) = P(f) \neq 0$$, tức $$P(1) \neq 0$$. Bằng cách chia cho $$P(1)$$, ta có thể giả sử $$P(1) = 1$$.

Đặt $$b = -P(X)$$ thì $$P(X + b) = 0$$. Thay $$P$$ bởi phiếm hàm tuyến tính $$\hat{P}$$ định nghĩa bởi

$$
\hat{P}(f(X)) = P(f(X + b)),
$$

ta có thể giả sử $$P(X) = 0$$.

Bây giờ ta chứng minh bằng quy nạp rằng $$P(X^k) = 0$$ với mọi $$k \geqslant 1$$. Giả sử điều này đúng với mọi $$1 \leqslant k < n$$. Đặt $$e = -P(X^n)$$ thì $$P(X^n + e) = 0$$. Từ giả thiết quy nạp ta có

$$
P\bigl((X + e)(X + 1)^{n-1}\bigr) = P(X^n + e) = 0,
$$

bởi vì mọi số hạng $$X^j$$ với $$1 \leqslant j < n$$ đều bị $$P$$ ánh xạ về $$0$$, chỉ còn lại hệ số của $$X^n$$ (bằng $$1$$) và hệ số tự do (bằng $$e$$). Do $$P(X + 1) = P(X) + P(1) = 1 \neq 0$$, giả thiết buộc $$P(X + e) = 0$$. Từ đó $$e = P(X + e) = 0$$ và $$P(X^n) = 0$$, hoàn tất bước quy nạp.

Từ $$P(1) = 1$$ và $$P(X^k) = 0$$ với mọi $$k \geqslant 1$$, ta suy ra ngay $$P(f) = f(0)$$ với mọi $$f \in V$$. Trở lại ánh xạ ban đầu ta được $$P(f) = c f(x_0)$$ với $$c = P(1)$$ và $$x_0 = -P(X)/P(1)$$.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** a) Khẳng định hiển nhiên nếu $$p(a_i) = 0$$ với một $$i$$ nào đó (chọn $$a = a_i$$), nên ta giả sử mọi $$p(a_i)$$ đều khác không.

Với hai số nguyên $$a_1, a_2$$, tồn tại các số nguyên $$s, t$$ sao cho $$s \mid p(a_1)$$, $$t \mid p(a_2)$$, $$st = \operatorname{lcm}(p(a_1), p(a_2))$$ và $$\gcd(s, t) = 1$$. Vì $$s$$ và $$t$$ nguyên tố cùng nhau, tồn tại các số nguyên $$m, n$$ sao cho

$$
a_1 + sn = a_2 + tm =: b_2.
$$

Rõ ràng $$s \mid p(a_1 + sn) - p(a_1)$$ và $$t \mid p(a_2 + tm) - p(a_2)$$, nên $$s \mid p(b_2)$$ và $$t \mid p(b_2)$$, do đó $$st \mid p(b_2)$$. Như vậy cả $$p(a_1)$$ và $$p(a_2)$$ đều chia hết $$p(b_2)$$.

Tương tự, ta tìm được $$b_3$$ sao cho $$p(a_3) \mid p(b_3)$$ và $$p(b_2) \mid p(b_3)$$, suy ra $$p(a_1), p(a_2), p(a_3)$$ đều chia hết $$p(b_3)$$. Lập luận quy nạp cho ta sự tồn tại của $$a = b_k$$ thỏa mãn yêu cầu.

b) Câu trả lời là **không**. Đa thức $$p(x) = 2x^2 + 2$$ cho thấy phần thứ hai không đúng: với $$a_1 = 0$$ và $$a_2 = 1$$, ta có $$p(0) = 2$$, $$p(1) = 4$$, nhưng không có số nguyên $$a$$ nào để $$p(a) = 2(a^2 + 1)$$ chia hết cho $$p(0)p(1) = 8$$ (vì $$a^2 + 1 \not\equiv 0 \pmod{4}$$ với mọi $$a \in \mathbb{Z}$$).

*Nhận xét.* Trong phần a), ngay cả khi đòi hỏi $$p(a)$$ là một bội *khác không* của mọi $$p(a_i)$$ (khi $$p(a_i) \neq 0$$), khẳng định vẫn đúng: vì $$p$$ khác không nên trong các số $$p(a + np(a_1)p(a_2)\cdots p(a_k))$$ (đều chia hết cho mọi $$p(a_i)$$), tồn tại giá trị $$n$$ sao cho đa thức khác $$0$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Đáp số là $$n \geqslant 4$$.

Trước hết, ta chỉ ra tập gồm 4 bộ ba đặc biệt sau thỏa mãn yêu cầu:

$$
\left(0, \frac{8}{15}, \frac{7}{15}\right), \quad \left(\frac{2}{5}, 0, \frac{3}{5}\right), \quad \left(\frac{3}{5}, \frac{2}{5}, 0\right), \quad \left(\frac{2}{15}, \frac{11}{15}, \frac{2}{15}\right).
$$

Ta chứng minh mọi bộ ba đặc biệt $$(x, y, z)$$ đều tệ hơn (tức là có ít nhất một bộ ba trong 4 bộ này tốt hơn $$(x, y, z)$$). Giả sử $$(x, y, z)$$ không tệ hơn ba bộ ba đầu tiên:

- Không tệ hơn $$\left(0, \frac{8}{15}, \frac{7}{15}\right)$$ nghĩa là $$y \geqslant \frac{8}{15}$$ hoặc $$z \geqslant \frac{7}{15}$$.
- Không tệ hơn $$\left(\frac{2}{5}, 0, \frac{3}{5}\right)$$ nghĩa là $$x \geqslant \frac{2}{5}$$ hoặc $$z \geqslant \frac{3}{5}$$.
- Không tệ hơn $$\left(\frac{3}{5}, \frac{2}{5}, 0\right)$$ nghĩa là $$x \geqslant \frac{3}{5}$$ hoặc $$y \geqslant \frac{2}{5}$$.

Vì $$x + y + z = 1$$, ta chứng minh cả ba bất đẳng thức $$x \geqslant \frac{2}{5}$$, $$y \geqslant \frac{2}{5}$$, $$z \geqslant \frac{7}{15}$$ đều phải đúng:
- Nếu $$x < \frac{2}{5}$$, thì $$y \geqslant \frac{2}{5}$$ và $$z \geqslant \frac{3}{5}$$. Cùng với $$x + y + z = 1$$ và $$x \geqslant 0$$, ta suy ra $$x = 0, y = \frac{2}{5}, z = \frac{3}{5}$$. Khi đó bộ ba $$\left(0, \frac{2}{5}, \frac{3}{5}\right)$$ lại tệ hơn $$\left(\frac{2}{15}, \frac{11}{15}, \frac{2}{15}\right)$$ (vì $$\frac{2}{15} > 0$$ và $$\frac{11}{15} > \frac{2}{5}$$).
- Nếu $$y < \frac{2}{5}$$, thì $$x \geqslant \frac{3}{5}$$ và $$z \geqslant \frac{7}{15}$$, dẫn đến $$x + y + z > 1$$, mâu thuẫn.
- Nếu $$z < \frac{7}{15}$$, thì $$x \geqslant \frac{2}{5}$$ và $$y \geqslant \frac{8}{15}$$. Khi đó từ $$x + y + z = 1$$ ta được $$z \leqslant \frac{1}{15}$$ và $$y \leqslant \frac{3}{5}$$. Suy ra $$\left(\frac{2}{15}, \frac{11}{15}, \frac{2}{15}\right)$$ tốt hơn $$(x, y, z)$$ (do $$\frac{11}{15} > \frac{3}{5} \geqslant y$$ và $$\frac{2}{15} > \frac{1}{15} \geqslant z$$).

Do đó mọi bộ ba đặc biệt đều bị ít nhất một trong 4 bộ ba trên đánh bại. (Và với $$n > 4$$, chỉ cần bổ sung thêm các bộ ba đặc biệt tùy ý.)

Tiếp theo, ta chứng minh rằng với mọi tập $$S$$ gồm 3 bộ ba đặc biệt

$$
(x_1, y_1, z_1), \quad (x_2, y_2, z_2), \quad (x_3, y_3, z_3),
$$

luôn tồn tại một bộ ba đặc biệt không tệ hơn bộ ba nào trong $$S$$.

Đặt $$a = \min(x_1, x_2, x_3)$$, $$b = \min(y_1, y_2, y_3)$$, $$c = \min(z_1, z_2, z_3)$$. Giả sử $$a + b + c < 1$$ (nếu $$a + b + c = 1$$ thì cả ba bộ ba đều bằng $$(a, b, c)$$, hiển nhiên). Khi đó tập $$S_1$$ gồm 3 bộ ba

$$
\left(\frac{x_i - a}{1 - a - b - c},\, \frac{y_i - b}{1 - a - b - c},\, \frac{z_i - c}{1 - a - b - c}\right) \quad (i = 1, 2, 3)
$$

cũng là tập gồm 3 bộ ba đặc biệt có các giá trị nhỏ nhất theo mỗi tọa độ bằng $$0$$. Nếu $$(x, y, z)$$ là bộ ba đặc biệt không tệ hơn bộ ba nào trong $$S_1$$, thì

$$
\bigl((1 - a - b - c)x + a,\, (1 - a - b - c)y + b,\, (1 - a - b - c)z + c\bigr)
$$

cũng là bộ ba đặc biệt không tệ hơn bộ ba nào trong $$S$$. Do đó không mất tính tổng quát, ta giả sử $$a = b = c = 0$$.

Nếu một phần tử của $$S$$ có hai tọa độ bằng $$0$$, chẳng hạn $$(1, 0, 0)$$, thì chọn một trong hai bộ ba còn lại không tệ hơn bộ ba thứ ba: nó rõ ràng không tệ hơn chính nó và cũng không tệ hơn $$(1, 0, 0)$$ (vì một bộ ba không âm có tổng bằng 1 chỉ có thể có nhiều nhất một tọa độ lớn hơn tọa độ tương ứng khi hai tọa độ kia của $$(1, 0, 0)$$ là $$0$$ — sai, phải kiểm tra kỹ: bộ ba $$(x_2, y_2, z_2)$$ không tệ hơn $$(1, 0, 0)$$ chỉ khi $$y_2 = 0$$ hoặc $$z_2 = 0$$; nhưng trong lời giải gốc: "Note that one of the two remaining triples from $$S$$ is not worse than the other. This triple is also not worse than all triples from $$S$$ because any special triple is not worse than itself and the triple with two zeroes." Thật vậy, $$(1, 0, 0)$$ tốt hơn $$(x, y, z)$$ chỉ khi $$1 > x, 0 > y, 0 > z$$ — không thể vì $$y, z \geqslant 0$$! Nên đúng là không có bộ ba đặc biệt nào tệ hơn bộ ba có hai số $$0$$.)

Vậy giả sử mỗi bộ ba trong $$S$$ có nhiều nhất một tọa độ bằng $$0$$. Bằng cách hoán vị các bộ ba và các tọa độ (cùng lúc trên cả ba bộ ba), ta có thể giả sử $$x_1 = y_2 = z_3 = 0$$ và $$x_2 \geqslant x_3$$.

- Nếu $$z_2 \geqslant z_1$$, thì bộ ba thứ hai $$(x_2, 0, z_2)$$ không tệ hơn hai bộ ba kia (so với bộ 1: $$x_2 \geqslant x_3$$ chưa dùng, mà $$x_2 > 0 = x_1$$ và $$z_2 \geqslant z_1$$, nên bộ 2 thắng bộ 1; so với bộ 3: $$x_2 \geqslant x_3$$ và $$z_2 > 0 = z_3$$, nên bộ 2 không tệ hơn bộ 3!). Vậy chọn $$(x_2, 0, z_2)$$.
- Ngược lại giả sử $$z_1 \geqslant z_2$$. Nếu $$y_1 \geqslant y_3$$, thì bộ ba thứ nhất $$(0, y_1, z_1)$$ không tệ hơn cả bộ 2 và bộ 3. Vậy chọn $$(0, y_1, z_1)$$.
- Cuối cùng giả sử $$z_1 \geqslant z_2$$ và $$y_3 \geqslant y_1$$ (kết hợp $$x_2 \geqslant x_3$$). Xét ba cặp số $$(x_2, y_1)$$, $$(z_1, x_3)$$, $$(y_3, z_2)$$. Tổng cả 6 số này bằng $$(x_2 + y_2 + z_2) + (x_1 + y_1 + z_1) + (x_3 + y_3 + z_3) = 3$$, nên tồn tại ít nhất một cặp có tổng không quá $$1$$:
  - Nếu $$x_2 + y_1 \leqslant 1$$, chọn $$(x_2, 1 - x_2, 0)$$.
  - Nếu $$z_1 + x_3 \leqslant 1$$, chọn $$(1 - z_1, 0, z_1)$$.
  - Nếu $$y_3 + z_2 \leqslant 1$$, chọn $$(0, y_3, 1 - y_3)$$.

Trong cả ba trường hợp đều thu được một bộ ba đặc biệt không tệ hơn bất kỳ bộ ba nào trong $$S$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Có. Xét nhóm giao hoán $$H = \mathbb{F}_2^3$$, trong đó $$\mathbb{F}_2 \cong \mathbb{Z}/2\mathbb{Z}$$ là trường hai phần tử. Nhóm tự đẳng cấu của $$H$$ là nhóm tuyến tính tổng quát $$\mathrm{GL}_3(\mathbb{F}_2)$$, có số phần tử là

$$
(8 - 1)(8 - 2)(8 - 4) = 7 \cdot 6 \cdot 4 = 168.
$$

Một trong các tự đẳng cấu của $$H$$ là phép dịch vòng $$\phi : (x_1, x_2, x_3) \mapsto (x_2, x_3, x_1)$$, có cấp $$3$$.

Đặt $$T = \{a^0, a^1, a^2\}$$ là nhóm cyclic cấp $$3$$ (viết theo lối nhân); $$T$$ tác động lên $$H$$ bởi $$\tau(a) = \phi$$. Gọi $$G = H \rtimes_\tau T$$ là tích nửa trực tiếp của $$H$$ và $$T$$. Nói cách khác, $$G$$ là nhóm cấp $$24$$ gồm các phần tử

$$
G = \{b a^i : b \in H,\ i \in \mathbb{Z}/3\mathbb{Z}\}, \quad ab = \phi(b)a.
$$

Nhóm $$G$$ có $$1$$ phần tử đơn vị $$e$$ cấp $$1$$ và $$7$$ phần tử $$b \in H \setminus \{e\}$$ cấp $$2$$.

Nếu $$g = ba$$, ta có $$g^2 = baba = b\phi(b)a^2 \neq e$$ và

$$
g^3 = b\phi(b)a^2 ba = b\phi(b)a\phi(b)a^2 = b\phi(b)\phi^2(b)a^3 = \psi(b),
$$

trong đó đồng cấu $$\psi : H \to H$$ được xác định bởi $$\psi(x_1, x_2, x_3) = (x_1 + x_2 + x_3)(1, 1, 1)$$. Rõ ràng $$g^3 = \psi(b) = e$$ với $$4$$ phần tử $$b \in H$$ (tức $$b \in \ker \psi$$), và $$g^6 = \psi^2(b) = e$$ với $$4$$ phần tử $$b \notin \ker \psi$$.

Như vậy $$G$$ có $$8$$ phần tử cấp $$3$$ (là $$ba$$ và $$ba^2$$ với $$b \in \ker \psi$$), và $$8$$ phần tử cấp $$6$$ (là $$ba$$ và $$ba^2$$ với $$b \notin \ker \psi$$). Điều đó liệt kê hết cả $$24$$ phần tử của $$G$$.

Chọn cố định một phần tử $$b_0 \in H \setminus \ker \psi$$; dễ thấy $$G$$ được sinh bởi $$b_0$$ và $$a$$. Vì mỗi tự đẳng cấu của $$G$$ hoàn toàn được xác định bởi ảnh của $$b_0$$ (một trong $$7$$ phần tử cấp $$2$$) và ảnh của $$a$$ (một trong $$8$$ phần tử cấp $$3$$), nên

$$
\lvert \operatorname{Aut} G \rvert \leqslant 7 \cdot 8 = 56 < 168 = \lvert \operatorname{Aut} H \rvert.
$$

*Nhận xét.* $$G$$ và $$H$$ có thể biểu diễn tương đương như các nhóm con của $$S_6$$: $$H = \langle (12), (34), (56) \rangle$$ và $$G = \langle (135)(246), (12) \rangle$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Xét định thức cỡ $$n \times n$$:

$$
\Delta(x) = \begin{vmatrix}
1 & x & \ldots & x^{n-1} \\
x & 1 & \ldots & x^{n-2} \\
\vdots & \vdots & \ddots & \vdots \\
x^{n-1} & x^{n-2} & \ldots & 1
\end{vmatrix},
$$

trong đó phần tử ở hàng $$i$$, cột $$j$$ là $$x^{\lvert i - j \rvert}$$. Theo định nghĩa của định thức, ta có

$$
\Delta(x) = \sum_{(i_1, \ldots, i_n) \in S_n} (-1)^{\operatorname{inv}(i_1, \ldots, i_n)} x^{D(i_1, \ldots, i_n)},
$$

với $$S_n$$ là tập tất cả các hoán vị của $$(1, 2, \ldots, n)$$ và $$\operatorname{inv}(i_1, \ldots, i_n)$$ là số nghịch thế trong dãy $$(i_1, \ldots, i_n)$$. Do đó $$Q(n, d)$$ có cùng tính chẵn lẻ với hệ số của $$x^d$$ trong $$\Delta(x)$$.

Còn lại là tính $$\Delta(x)$$. Để khử các phần tử dưới đường chéo chính, lấy hàng thứ $$n$$ trừ đi $$x$$ lần hàng thứ $$(n - 1)$$; tiếp theo lấy hàng thứ $$(n - 1)$$ trừ đi $$x$$ lần hàng thứ $$(n - 2)$$, v.v.; cuối cùng lấy hàng thứ $$2$$ trừ đi $$x$$ lần hàng thứ $$1$$. Ta được

$$
\Delta(x) = \begin{vmatrix}
1 & x & \ldots & x^{n-2} & x^{n-1} \\
x & 1 & \ldots & x^{n-3} & x^{n-2} \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
x^{n-2} & x^{n-3} & \ldots & 1 & x \\
x^{n-1} & x^{n-2} & \ldots & x & 1
\end{vmatrix} = \begin{vmatrix}
1 & x & \ldots & x^{n-2} & x^{n-1} \\
0 & 1 - x^2 & \ldots & x^{n-3} - x^{n-1} & x^{n-2} - x^n \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
0 & 0 & \ldots & 1 - x^2 & x - x^3 \\
0 & 0 & \ldots & 0 & 1 - x^2
\end{vmatrix} = (1 - x^2)^{n-1}.
$$

Với $$d \geqslant 2n$$, hệ số của $$x^d$$ trong $$(1 - x^2)^{n-1}$$ bằng $$0$$ (vì bậc của đa thức là $$2n - 2 < 2n$$), do đó $$Q(n, d)$$ là số chẵn.
</details>

<p class="mp-credit">Nguồn: IMC 2008, Blagoevgrad, Bulgaria, Day 1, July 27, 2008, Problems and Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
