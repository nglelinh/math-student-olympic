---
layout: page
title: "IMC 1999, ngày thi thứ hai (Keszthely, 29/7–2/8/1999)"
lang: vi
permalink: /de-thi/imc/imc-1999-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1999, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, Keszthely, 29/7–2/8/1999 &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Giả sử trong một vành $$R$$ không nhất thiết giao hoán, bình phương của mọi phần tử đều bằng $$0$$. Chứng minh rằng $$abc + abc = 0$$ với mọi ba phần tử $$a, b, c \in R$$. *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Ta gieo một con xúc xắc (chọn một trong các số $$1, 2, \ldots, 6$$ với xác suất như nhau) $$n$$ lần. Tính xác suất để tổng các mặt gieo được chia hết cho $$5$$. *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Giả sử $$x_1, \ldots, x_n \ge -1$$ và $$\sum_{i=1}^{n} x_i^3 = 0$$. Chứng minh rằng $$\sum_{i=1}^{n} x_i \le \frac{n}{3}$$. *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Chứng minh rằng không tồn tại hàm $$f : (0, +\infty) \to (0, +\infty)$$ sao cho $$f^2(x) \ge f(x + y)(f(x) + y)$$ với mọi $$x, y > 0$$. *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Gọi $$S$$ là tập tất cả các từ tạo từ các chữ cái $$x, y, z$$, và xét một quan hệ tương đương $$\sim$$ trên $$S$$ thỏa mãn các điều kiện sau với mọi từ $$u, v, w \in S$$:

(i) $$uu \sim u$$;

(ii) nếu $$v \sim w$$ thì $$uv \sim uw$$ và $$vu \sim wu$$.

Chứng minh rằng mọi từ trong $$S$$ đều tương đương với một từ có độ dài không quá $$8$$. *(20 điểm)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$A$$ là một tập con của $$\mathbb{Z}_n = \mathbb{Z}/n\mathbb{Z}$$ gồm nhiều nhất $$\frac{1}{100}\ln n$$ phần tử. Định nghĩa hệ số Fourier thứ $$r$$ của $$A$$ với $$r \in \mathbb{Z}_n$$ bởi

$$
f(r) = \sum_{s \in A} \exp\left(\frac{2\pi i}{n} sr\right).
$$

Chứng minh rằng tồn tại $$r \ne 0$$ sao cho $$\vert f(r)\vert \ge \frac{\vert A\vert}{2}$$. *(20 điểm)*
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

**Lời giải.** Từ $$0 = (a + b)^2 = a^2 + b^2 + ab + ba = ab + ba$$, ta có $$ab = -(ba)$$ với mọi $$a, b \in R$$. Do đó

$$
abc = a(bc) = -((bc)a) = -(b(ca)) = (ca)b = c(ab) = -((ab)c) = -abc,
$$

nên $$abc + abc = 0$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Lời giải 1.** Với mọi số nguyên không âm $$n$$ và lớp đồng dư $$r$$ môđun $$5$$, gọi $$p_n^{(r)}$$ là xác suất để sau $$n$$ lần gieo, tổng số chấm đồng dư với $$r$$ môđun $$5$$. Hiển nhiên $$p_0^{(0)} = 1$$ và $$p_0^{(1)} = p_0^{(2)} = p_0^{(3)} = p_0^{(4)} = 0$$.

Hơn nữa, với mọi $$n > 0$$ ta có hệ thức truy hồi

$$
p_n^{(r)} = \sum_{i=1}^{6} \frac{1}{6} p_{n-1}^{(r-i)}. \tag{1}
$$

Từ (1) ta tính được vài giá trị nhỏ của $$n$$ và dự đoán $$p_n^{(r)} = \frac{1}{5} + \frac{4}{5 \cdot 6^n}$$ nếu $$n \equiv r \pmod{5}$$, và $$p_n^{(r)} = \frac{1}{5} - \frac{1}{5 \cdot 6^n}$$ trong trường hợp ngược lại. Dự đoán này được chứng minh dễ dàng bằng quy nạp từ (1). Đặt $$r = 0$$ ta được đáp số cần tìm.

**Lời giải 2.** Gọi $$S$$ là tập tất cả các dãy độ dài $$n$$ gồm các chữ số $$1, \ldots, 6$$. Ta chia hầu hết $$S$$ thành các nhóm gồm các dãy dạng

$$
\underbrace{66\ldots 6}_{k} X Y_1 \ldots Y_{n-k-1},
$$

trong đó $$X \in \{1, 2, 3, 4, 5\}$$, còn $$k$$ và các chữ số $$Y_1, \ldots, Y_{n-k-1}$$ cố định. Mỗi nhóm có đúng $$5$$ dãy, và tổng các chữ số của $$5$$ dãy này lập thành một hệ thặng dư đầy đủ môđun $$5$$.

Ngoại trừ duy nhất dãy $$66\ldots 6$$, mọi dãy đều thuộc đúng một nhóm. Do đó số dãy có tổng chữ số chia hết cho $$5$$ là $$\frac{1}{5}(6^n - 1) + 1$$ nếu $$5 \mid n$$, và $$\frac{1}{5}(6^n - 1)$$ nếu $$5 \nmid n$$.

Vậy xác suất cần tìm là $$\frac{1}{5} + \frac{4}{5 \cdot 6^n}$$ nếu $$n$$ chia hết cho $$5$$, và $$\frac{1}{5} - \frac{1}{5 \cdot 6^n}$$ trong trường hợp ngược lại.

**Lời giải 3.** Với mỗi số nguyên dương $$k$$, gọi $$p_k$$ là xác suất để tổng số chấm bằng $$k$$. Xét hàm sinh

$$
f(x) = \sum_{k=1}^{\infty} p_k x^k = \left(\frac{x + x^2 + x^3 + x^4 + x^5 + x^6}{6}\right)^n.
$$

Ta cần tính $$\sum_{k=1}^{\infty} p_{5k}$$. Đặt $$\varepsilon = \cos\frac{2\pi}{5} + i\sin\frac{2\pi}{5}$$ là căn bậc $$5$$ nguyên thủy của đơn vị. Khi đó

$$
\sum_{k=1}^{\infty} p_{5k} = \frac{f(1) + f(\varepsilon) + f(\varepsilon^2) + f(\varepsilon^3) + f(\varepsilon^4)}{5}.
$$

Hiển nhiên $$f(1) = 1$$, và $$f(\varepsilon^j) = \frac{\varepsilon^{jn}}{6^n}$$ với $$j = 1, 2, 3, 4$$. Do đó $$f(\varepsilon) + f(\varepsilon^2) + f(\varepsilon^3) + f(\varepsilon^4)$$ bằng $$\frac{4}{6^n}$$ nếu $$5 \mid n$$ và bằng $$\frac{-1}{6^n}$$ nếu $$5 \nmid n$$. Vậy xác suất là $$\frac{1}{5} + \frac{4}{5 \cdot 6^n}$$ nếu $$5 \mid n$$, và $$\frac{1}{5} - \frac{1}{5 \cdot 6^n}$$ trong trường hợp còn lại.
</details>

<details markdown="1">
<summary>Bài 3</summary>

**Lời giải.** Với mọi $$x \ge -1$$, ta có bất đẳng thức

$$
0 \le x^3 - \frac{3}{4} x + \frac{1}{4} = (x + 1)\left(x - \frac{1}{2}\right)^2.
$$

Thay lần lượt $$x = x_1, \ldots, x_n$$ rồi cộng lại:

$$
0 \le \sum_{i=1}^{n} \left(x_i^3 - \frac{3}{4} x_i + \frac{1}{4}\right) = \sum_{i=1}^{n} x_i^3 - \frac{3}{4} \sum_{i=1}^{n} x_i + \frac{n}{4} = -\frac{3}{4} \sum_{i=1}^{n} x_i + \frac{n}{4},
$$

suy ra $$\sum_{i=1}^{n} x_i \le \frac{n}{3}$$.

*Nhận xét.* Đẳng thức xảy ra khi và chỉ khi $$n = 9k$$, trong đó có $$k$$ số bằng $$-1$$ và $$8k$$ số bằng $$\frac{1}{2}$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Lời giải.** Giả sử tồn tại hàm $$f$$ như vậy. Bất đẳng thức ban đầu viết lại thành

$$
f(x) - f(x + y) \ge f(x) - \frac{f^2(x)}{f(x) + y} = \frac{f(x)y}{f(x) + y}.
$$

Rõ ràng $$f$$ là hàm giảm. Cố định $$x > 0$$ và chọn $$n \in \mathbb{N}$$ sao cho $$nf(x + 1) \ge 1$$. Với mỗi $$k = 0, 1, \ldots, n - 1$$, ta có

$$
f\left(x + \frac{k}{n}\right) - f\left(x + \frac{k + 1}{n}\right) \ge \frac{f\left(x + \frac{k}{n}\right)}{nf\left(x + \frac{k}{n}\right) + 1} \ge \frac{1}{2n}.
$$

Cộng các bất đẳng thức này lại thu được $$f(x + 1) \le f(x) - \frac{1}{2}$$. Từ đó suy ra $$f(x + 2m) \le f(x) - m$$ với mọi $$m \in \mathbb{N}$$. Chọn $$m \ge f(x)$$ ta được mâu thuẫn với điều kiện $$f(x) > 0$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

**Lời giải.** Trước hết ta chứng minh bổ đề sau: *Nếu một từ $$u \in S$$ chứa ít nhất một lần mỗi chữ cái $$x, y, z$$, và $$v \in S$$ là một từ bất kỳ, thì tồn tại từ $$w \in S$$ sao cho $$uvw \sim u$$.*

Nếu $$v$$ chỉ có một chữ cái, giả sử là $$x$$, viết $$u = u_1 x u_2$$ và chọn $$w = u_2$$. Khi đó

$$
uvw = (u_1 x u_2) x u_2 = u_1 ((x u_2)(x u_2)) \sim u_1 (x u_2) = u.
$$

Trong trường hợp tổng quát, gọi các chữ cái của $$v$$ là $$a_1, \ldots, a_k$$. Ta lần lượt chọn các từ $$w_1, \ldots, w_k$$ sao cho $$(u a_1) w_1 \sim u$$, $$(u a_1 a_2) w_2 \sim u a_1$$, ..., $$(u a_1 \ldots a_k) w_k \sim u a_1 \ldots a_{k-1}$$. Khi đó $$u \sim u a_1 w_1 \sim u a_1 a_2 w_2 w_1 \sim \cdots \sim u a_1 \ldots a_k w_k \ldots w_1 = uv(w_k \ldots w_1)$$, nên $$w = w_k \ldots w_1$$ thỏa mãn.

Xét bây giờ một từ bất kỳ $$a$$ có nhiều hơn $$8$$ chữ cái. Ta chứng minh $$a$$ tương đương với một từ ngắn hơn. Nếu $$a$$ có dạng $$uvvw$$ thì độ dài giảm được ngay vì $$uvvw \sim uvw$$. Do đó ta giả sử $$a$$ không chứa hai khối liên tiếp giống nhau.

Viết $$a = bcd$$, trong đó $$b$$ và $$d$$ lần lượt là $$4$$ chữ cái đầu tiên và $$4$$ chữ cái cuối cùng của $$a$$. Ta chứng minh $$a \sim bd$$.

Dễ kiểm tra cả $$b$$ và $$d$$ đều phải chứa đủ ba chữ cái $$x, y, z$$ (nếu không thì chúng đã có dạng $$uvvw$$ rút gọn được). Theo bổ đề, tồn tại từ $$e$$ sao cho $$b(cd)e \sim b$$, và tồn tại từ $$f$$ sao cho $$def \sim d$$. Khi đó

$$
a = bcd \sim bc(def) \sim bc(dedef) = (bcde)(def) \sim bd.
$$

*Nhận xét.* Đương nhiên chỉ cần chỉ ra với mỗi từ độ dài $$9$$ một từ ngắn hơn tương đương. Giả sử chữ cái đầu là $$x$$ và thứ hai là $$y$$, có $$18$$ từ độ dài $$9$$ không viết được dưới dạng $$uvvw$$. Với $$5$$ từ có lời giải $$2$$ bước, ví dụ:

$$
xyxzyzx\underline{zy} \sim xy\underline{xzyz\,xzyz}y \sim xyx\underline{zy\,zy} \sim xyxzy.
$$

Với $$13$$ từ còn lại cần nhiều bước hơn; chẳng hạn với $$a = xyzyxzxyz$$, lời giải của Nayden Kambouchev (Đại học Sofia) rút gọn như sau:

$$
xyzyxzx\underline{yz} \sim xyzyxz\underline{xyzy}z \sim xyzyxzxy\underline{zyx}yzyz \sim \underline{xyzyxzxyzyxz}yx\underline{yz\,yz} \sim xy\underline{zyx\,zyx}yz \sim xyzyxyz.
$$
</details>

<details markdown="1">
<summary>Bài 6</summary>

**Lời giải.** Đặt $$A = \{a_1, \ldots, a_k\}$$. Xét $$n$$ bộ $$k$$ số phức

$$
\left(\exp\frac{2\pi i a_1 t}{n}, \ldots, \exp\frac{2\pi i a_k t}{n}\right) \in \mathbb{C}^k, \qquad t = 0, 1, \ldots, n - 1.
$$

Mỗi tọa độ nằm trên đường tròn đơn vị $$\vert z\vert = 1$$. Chia đường tròn thành $$6$$ cung bằng nhau; khi đó tập các bộ $$k$$ số phức được phân hoạch thành $$6^k$$ lớp. Do điều kiện $$k \le \frac{1}{100}\ln n$$, ta có $$n > 6^k$$, nên theo nguyên lý Dirichlet tồn tại $$t_1 < t_2$$ sao cho hai bộ tương ứng nằm cùng một lớp.

Đặt $$r = t_2 - t_1 \ne 0$$. Khi đó với mọi $$j = 1, \ldots, k$$,

$$
\operatorname{Re}\exp\frac{2\pi i a_j r}{n} = \cos\left(\frac{2\pi a_j t_2}{n} - \frac{2\pi a_j t_1}{n}\right) \ge \cos\frac{\pi}{3} = \frac{1}{2}.
$$

Do đó

$$
\vert f(r)\vert \ge \operatorname{Re} f(r) \ge \frac{k}{2} = \frac{\vert A\vert}{2}.
$$
</details>

<p class="mp-credit">Nguồn: IMC 1999 (6th IMC), Keszthely, Hungary, Day 2, July 29–August 2, 1999, Problems and Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
