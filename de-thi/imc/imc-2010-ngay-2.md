---
layout: page
title: "IMC 2010, ngày thi thứ hai (27/7/2010)"
lang: vi
permalink: /de-thi/imc/imc-2010-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2010, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 27/7/2010 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 1 đến 5. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** (a) Một dãy số thực $$x_1, x_2, \ldots$$ thỏa mãn

$$
x_{n+1} = x_n \cos x_n \qquad \text{với mọi } n \ge 1.
$$

Liệu dãy này có luôn hội tụ với mọi giá trị ban đầu $$x_1$$ hay không?

(b) Một dãy số thực $$y_1, y_2, \ldots$$ thỏa mãn

$$
y_{n+1} = y_n \sin y_n \qquad \text{với mọi } n \ge 1.
$$

Liệu dãy này có luôn hội tụ với mọi giá trị ban đầu $$y_1$$ hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho các số thực dương $$a_0, a_1, \ldots, a_n$$ thỏa mãn $$a_{k+1} - a_k \ge 1$$ với mọi $$k = 0, 1, \ldots, n - 1$$. Chứng minh rằng

$$
\left(1 + \frac{1}{a_0}\right)\left(1 + \frac{1}{a_1 - a_0}\right)\cdots\left(1 + \frac{1}{a_n - a_0}\right) \le \left(1 + \frac{1}{a_0}\right)\left(1 + \frac{1}{a_1}\right)\cdots\left(1 + \frac{1}{a_n}\right).
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Ký hiệu $$S_n$$ là nhóm các hoán vị của $$(1, 2, \ldots, n)$$. Giả sử $$G$$ là một nhóm con của $$S_n$$ sao cho với mọi $$\pi \in G \setminus \{e\}$$ tồn tại duy nhất một $$k \in \{1, 2, \ldots, n\}$$ thỏa mãn $$\pi(k) = k$$ (ở đây $$e$$ là phần tử đơn vị của $$S_n$$). Chứng minh rằng $$k$$ này là như nhau đối với mọi $$\pi \in G \setminus \{e\}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Cho $$A$$ là một ma trận đối xứng cỡ $$m \times m$$ trên trường hai phần tử $$\mathbb{F}_2$$ có tất cả các phần tử trên đường chéo chính bằng $$0$$. Chứng minh rằng với mọi số nguyên dương $$n$$, mỗi cột của ma trận $$A^n$$ đều chứa ít nhất một phần tử $$0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Giả sử hàm số $$f : \mathbb{R} \to \mathbb{R}$$ và các số thực $$a < b$$ thỏa mãn $$f(x) = 0$$ với mọi $$x \in (a, b)$$. Chứng minh rằng $$f(x) = 0$$ với mọi $$x \in \mathbb{R}$$ nếu

$$
\sum_{k=0}^{p-1} f\left(y + \frac{k}{p}\right) = 0
$$

với mọi số nguyên tố $$p$$ và mọi số thực $$y$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Đề bài chính thức không ghi người đề xuất.*

**Lời giải 1.** (a) **KHÔNG.** Ví dụ, với $$x_1 = \pi$$ ta có $$x_n = (-1)^{n-1}\pi$$, và dãy này phân kỳ.

(b) **CÓ.** Chú ý rằng $$\lvert y_n \rvert$$ là dãy không tăng và bị chặn dưới bởi $$0$$, nên hội tụ về một số $$a \ge 0$$ nào đó.

Nếu $$a = 0$$ thì $$\lim y_n = 0$$. Nếu $$a > 0$$, thì $$a = \lim \lvert y_{n+1} \rvert = \lim \lvert y_n \sin y_n \rvert = a \cdot \lvert \sin a \rvert$$, suy ra $$\sin a = \pm 1$$ và $$a = \bigl(k + \frac{1}{2}\bigr)\pi$$ với một số nguyên không âm $$k$$.

Vì $$\lvert y_n \rvert$$ không tăng, tồn tại chỉ số $$n_0$$ sao cho $$\bigl(k + \frac{1}{2}\bigr)\pi \le \lvert y_n \rvert < (k + 1)\pi$$ với mọi $$n > n_0$$. Khi đó mọi số $$y_{n_0+1}, y_{n_0+2}, \ldots$$ đều nằm trong hợp hai khoảng

$$
\left[\left(k + \frac{1}{2}\right)\pi, (k + 1)\pi\right) \qquad \text{và} \qquad \left(-(k + 1)\pi, -\left(k + \frac{1}{2}\right)\pi\right].
$$

Tùy theo tính chẵn lẻ của $$k$$, trên một trong hai khoảng này hàm $$\sin$$ nhận giá trị dương (ký hiệu là $$I_+$$), còn trên khoảng kia nhận giá trị âm (ký hiệu là $$I_-$$). Nếu $$y_n \in I_-$$ với $$n > n_0$$ thì $$y_n$$ và $$y_{n+1} = y_n \sin y_n$$ trái dấu, nên $$y_{n+1} \in I_+$$. Nếu $$y_n \in I_+$$ với $$n > n_0$$ thì $$y_n$$ và $$y_{n+1}$$ cùng dấu, nên $$y_{n+1} \in I_+$$. Trong cả hai trường hợp đều có $$y_{n+1} \in I_+$$.

Vậy các số $$y_{n_0+2}, y_{n_0+3}, \ldots$$ đều nằm trong $$I_+$$, tức là cùng dấu. Vì $$\lvert y_n \rvert$$ hội tụ nên dãy $$(y_n)$$ cũng hội tụ.

**Lời giải 2 cho phần (b).** Tương tự lời giải 1, $$\lvert y_n \rvert \to a$$ với một số thực $$a \ge 0$$.

Chú ý rằng $$t \sin t = (-t)\sin(-t) = \lvert t \rvert \sin \lvert t \rvert$$ với mọi $$t \in \mathbb{R}$$, nên $$y_{n+1} = \lvert y_n \rvert \sin \lvert y_n \rvert$$ với mọi $$n \ge 2$$. Nhờ tính liên tục của hàm $$t \mapsto t\sin t$$, ta được $$\lim_{n \to \infty} y_{n+1} = \lvert a \rvert \sin \lvert a \rvert$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Đề bài chính thức không ghi người đề xuất.*

**Lời giải.** Ta dùng quy nạp theo $$n$$. Với quy ước tích rỗng bằng $$1$$, đẳng thức xảy ra khi $$n = 0$$.

Giả sử bất đẳng thức đúng với $$n$$, ta chứng minh nó đúng với $$n + 1$$. Bất đẳng thức cho $$n + 1$$ có thể viết thành tổng của hai bất đẳng thức:

$$
\left(1 + \frac{1}{a_0}\right)\left(1 + \frac{1}{a_1 - a_0}\right)\cdots\left(1 + \frac{1}{a_n - a_0}\right) \le \left(1 + \frac{1}{a_0}\right)\cdots\left(1 + \frac{1}{a_n}\right)
$$

(chính là giả thiết quy nạp) và

$$
\frac{1}{a_0}\left(1 + \frac{1}{a_1 - a_0}\right)\cdots\left(1 + \frac{1}{a_n - a_0}\right)\cdot\frac{1}{a_{n+1} - a_0} \le \left(1 + \frac{1}{a_0}\right)\cdots\left(1 + \frac{1}{a_n}\right)\cdot\frac{1}{a_{n+1}}. \tag{1}
$$

Vậy chỉ cần chứng minh (1). Để chứng minh (1), ta lại dùng quy nạp theo $$n$$.

Với $$n = 0$$, cần kiểm tra

$$
\frac{1}{a_0}\cdot\frac{1}{a_1 - a_0} \le \left(1 + \frac{1}{a_0}\right)\frac{1}{a_1}.
$$

Nhân hai vế với $$a_0 a_1 (a_1 - a_0)$$, bất đẳng thức tương đương với

$$
a_1 \le (a_0 + 1)(a_1 - a_0) \iff a_0 \le a_0 a_1 - a_0^2 \iff 1 \le a_1 - a_0,
$$

đúng theo giả thiết.

Cho bước quy nạp từ $$n$$ lên $$n + 1$$, chỉ cần chứng minh

$$
\left(1 + \frac{1}{a_{n+1} - a_0}\right)\frac{a_{n+1} - a_0}{a_{n+2} - a_0} \le \left(1 + \frac{1}{a_{n+1}}\right)\frac{a_{n+1}}{a_{n+2}}.
$$

Nhân hai vế với $$(a_{n+2} - a_0)a_{n+2}$$, bất đẳng thức tương đương với

$$
(a_{n+1} - a_0 + 1)a_{n+2} \le (a_{n+1} + 1)(a_{n+2} - a_0) \iff a_0 \le a_0 a_{n+2} - a_0 a_{n+1} \iff 1 \le a_{n+2} - a_{n+1},
$$

cũng đúng theo giả thiết.

**Nhận xét 1.** Từ lời giải trên dễ thấy dấu bằng xảy ra khi và chỉ khi $$a_{k+1} - a_k = 1$$ với mọi $$k$$.

**Nhận xét 2.** Đề bài cũng là hệ quả trực tiếp của đồng nhất thức

$$
\sum_{i=0}^n \frac{1}{x_i} \prod_{j \ne i}\left(1 + \frac{1}{x_j - x_i}\right) + 1 = \prod_{i=0}^n \left(1 + \frac{1}{x_i}\right).
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Đề bài chính thức không ghi người đề xuất.*

**Lời giải.** Xét tác động của nhóm $$G$$ lên tập $$X = \{1, \ldots, n\}$$. Ký hiệu

$$
G_x = \{g \in G : g(x) = x\} \qquad \text{và} \qquad Gx = \{g(x) : g \in G\}
$$

lần lượt là nhóm ổn định (*stabilizer*) và quỹ đạo (*orbit*) của $$x \in X$$. Giả thiết bài toán phát biểu rằng

$$
G = \bigcup_{x \in X} G_x \tag{1}
$$

và

$$
G_x \cap G_y = \{e\} \qquad \text{với mọi } x \ne y. \tag{2}
$$

Ta cần chứng minh $$G_x = G$$ với một $$x \in X$$ nào đó.

Gọi $$Gx_1, \ldots, Gx_k$$ là các quỹ đạo phân biệt của tác động. Khi đó (1) viết được thành

$$
G = \bigcup_{i=1}^k \bigcup_{y \in Gx_i} G_y. \tag{3}
$$

Theo định lý quỹ đạo – ổn định,

$$
\lvert Gx \rvert = \frac{\lvert G \rvert}{\lvert G_x \rvert}. \tag{4}
$$

Hơn nữa, nếu $$y \in Gx$$ thì $$Gy = Gx$$ nên $$\lvert Gy \rvert = \lvert Gx \rvert$$, suy ra

$$
\lvert G_y \rvert = \frac{\lvert G \rvert}{\lvert Gy \rvert} = \frac{\lvert G \rvert}{\lvert Gx \rvert} = \lvert G_x \rvert \qquad \text{với mọi } y \in Gx. \tag{5}
$$

Kết hợp (3), (2), (4) và (5), ta được

$$
\lvert G \rvert - 1 = \lvert G \setminus \{e\} \rvert = \sum_{i=1}^k \sum_{y \in Gx_i} \lvert G_y \setminus \{e\} \rvert = \sum_{i=1}^k \frac{\lvert G \rvert}{\lvert G_{x_i} \rvert}\bigl(\lvert G_{x_i} \rvert - 1\bigr),
$$

suy ra

$$
1 - \frac{1}{\lvert G \rvert} = \sum_{i=1}^k \left(1 - \frac{1}{\lvert G_{x_i} \rvert}\right). \tag{6}
$$

Nếu tồn tại hai chỉ số phân biệt $$i, j \in \{1, \ldots, k\}$$ sao cho $$\lvert G_{x_i} \rvert \ge 2$$ và $$\lvert G_{x_j} \rvert \ge 2$$ thì

$$
\sum_{i=1}^k \left(1 - \frac{1}{\lvert G_{x_i} \rvert}\right) \ge \left(1 - \frac{1}{2}\right) + \left(1 - \frac{1}{2}\right) = 1 > 1 - \frac{1}{\lvert G \rvert},
$$

mâu thuẫn với (6). Vậy có thể giả sử

$$
\lvert G_{x_1} \rvert = \cdots = \lvert G_{x_{k-1}} \rvert = 1.
$$

Khi đó (6) cho $$\lvert G_{x_k} \rvert = \lvert G \rvert$$, tức là $$G_{x_k} = G$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Đề bài chính thức không ghi người đề xuất.*

**Lời giải.** Ký hiệu $$e_k$$ ($$1 \le k \le m$$) là vectơ $$m$$ chiều trên $$\mathbb{F}_2$$ có phần tử thứ $$k$$ bằng $$1$$ và tất cả các phần tử khác bằng $$0$$. Gọi $$u$$ là vectơ có tất cả các phần tử đều bằng $$1$$. Cột thứ $$k$$ của $$A^n$$ là $$A^n e_k$$, nên ta cần chứng minh $$A^n e_k \ne u$$ với mọi $$1 \le k \le m$$ và $$n \ge 1$$.

Với mọi cặp vectơ $$x = (x_1, \ldots, x_m)$$ và $$y = (y_1, \ldots, y_m)$$, xét dạng song tuyến tính $$(x, y) = x^T y = x_1 y_1 + \cdots + x_m y_m$$ trên $$\mathbb{F}_2$$. Ta có $$(x, x) = (x, u)$$ với mọi $$x \in \mathbb{F}_2^m$$ (vì $$x_i^2 = x_i$$ trong $$\mathbb{F}_2$$). Ngoài ra, $$(w, Aw) = w^T A w = 0$$ với mọi vectơ $$w$$, vì $$A$$ đối xứng và các phần tử trên đường chéo bằng $$0$$.

**Bổ đề.** Giả sử $$v \in \mathbb{F}_2^m$$ thỏa mãn $$A^n v = u$$ với một $$n \ge 1$$ nào đó. Khi đó $$(v, v) = 0$$.

*Chứng minh.* Quy nạp theo $$n$$.

- Nếu $$n$$ lẻ, viết $$n = 2k + 1$$ và đặt $$w = A^k v$$. Khi đó

$$
(v, v) = (v, u) = (v, A^n v) = v^T A^{2k+1} v = (A^k v, A^{k+1} v) = (w, Aw) = 0.
$$

- Nếu $$n$$ chẵn, viết $$n = 2k$$ và giả sử bổ đề đúng với mọi giá trị nhỏ hơn $$n$$. Đặt $$w = A^k v$$; khi đó $$A^k w = A^n v = u$$, nên theo giả thiết quy nạp $$(w, w) = 0$$. Do đó

$$
(v, v) = (v, u) = v^T A^n v = v^T A^{2k} v = (A^k v)^T (A^k v) = (A^k v, A^k v) = (w, w) = 0.
$$

Bổ đề được chứng minh.

Bây giờ giả sử phản chứng $$A^n e_k = u$$ với một $$1 \le k \le m$$ và $$n \ge 1$$. Theo bổ đề ta phải có $$(e_k, e_k) = 0$$, mâu thuẫn vì $$(e_k, e_k) = 1 \ne 0$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Đề bài chính thức không ghi người đề xuất.*

**Lời giải.** Lấy một số nguyên $$N > 1$$ sẽ chọn sau, và xét tập hợp các đa thức thực

$$
J_N = \left\{ c_0 + c_1 x + \cdots + c_n x^n \in \mathbb{R}[x] \;\middle\vert\; \forall x \in \mathbb{R},\; \sum_{k=0}^n c_k f\left(x + \frac{k}{N}\right) = 0 \right\}.
$$

Chú ý rằng $$0 \in J_N$$, mọi tổ hợp tuyến tính của các phần tử thuộc $$J_N$$ đều thuộc $$J_N$$, và nếu $$P(x) \in J_N$$ thì $$x P(x) \in J_N$$. Do đó $$J_N$$ là một iđêan của vành $$\mathbb{R}[x]$$.

Theo giả thiết bài toán, với mọi ước nguyên tố $$p$$ của $$N$$, ta có $$\frac{x^N - 1}{x^{N/p} - 1} \in J_N$$. Vì $$\mathbb{R}[x]$$ là vành chính (do thuật toán Euclid), ước chung lớn nhất của các đa thức này cũng thuộc $$J_N$$. Các nghiệm phức của $$\frac{x^N - 1}{x^{N/p} - 1}$$ là những căn bậc $$N$$ của đơn vị có bậc không chia hết $$N/p$$. Giao của tất cả các tập nghiệm đó chính là tập các căn nguyên thủy bậc $$N$$ của đơn vị. Do đó

$$
\gcd\left\{ \frac{x^N - 1}{x^{N/p} - 1} : p \mid N \right\} = \Phi_N(x)
$$

là đa thức cyclotomic thứ $$N$$. Vậy $$\Phi_N \in J_N$$, và đa thức này có bậc $$\varphi(N)$$.

Bây giờ chọn $$N$$ sao cho $$\frac{\varphi(N)}{N} < b - a$$. Đã biết $$\liminf_{N \to \infty} \frac{\varphi(N)}{N} = 0$$, nên luôn tồn tại $$N$$ như vậy. Viết $$\Phi_N(x) = a_0 + a_1 x + \cdots + a_{\varphi(N)} x^{\varphi(N)}$$ với $$a_{\varphi(N)} = 1$$ và $$\lvert a_0 \rvert = 1$$. Từ $$\Phi_N \in J_N$$ ta có

$$
\sum_{k=0}^{\varphi(N)} a_k f\left(x + \frac{k}{N}\right) = 0 \qquad \text{với mọi } x \in \mathbb{R}.
$$

Nếu $$x \in \left[b, b + \frac{1}{N}\right)$$, thì

$$
f(x) = -\sum_{k=0}^{\varphi(N) - 1} a_k f\left(x - \frac{\varphi(N) - k}{N}\right).
$$

Ở vế phải, mọi điểm $$x - \frac{\varphi(N) - k}{N}$$ đều nằm trong $$(a, b)$$, nên vế phải bằng $$0$$, suy ra $$f(x) = 0$$ với mọi $$x \in \left[b, b + \frac{1}{N}\right)$$. Hoàn toàn tương tự (dùng $$\lvert a_0 \rvert = 1$$), ta thu được $$f(x) = 0$$ với mọi $$x \in \left(a - \frac{1}{N}, a\right]$$. Vậy $$f = 0$$ trên khoảng $$\left(a - \frac{1}{N}, b + \frac{1}{N}\right)$$. Tiếp tục lặp lại quá trình này, ta suy ra $$f$$ triệt tiêu trên toàn bộ $$\mathbb{R}$$.
</details>

<p class="mp-credit">Nguồn: IMC 2010, Blagoevgrad, Bulgaria, Day 2, July 27, 2010, imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
