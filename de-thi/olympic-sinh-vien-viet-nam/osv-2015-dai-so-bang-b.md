---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2015, Đại số Bảng B"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2015-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2015, Đại số Bảng B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên toàn quốc lần thứ 23, Trường Đại học Kinh tế – Đại học Huế, 13–19/4/2015 &middot; Đề thi chính thức &middot; Đại số, Bảng B &middot; 5 bài (Bài 1–5 trên đề chung 7 bài)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Năm 2015 là kỳ thi đầu tiên áp dụng phân chia hai bảng A và B. Ở môn Đại số (thời gian làm bài 180 phút), đề thi chung gồm 7 bài: sinh viên **Bảng B** làm 5 bài **1, 2, 3, 4, 5**. Nguồn: [Kỷ yếu OTSV 2015 (Hội Toán học Việt Nam)](https://www.vms.org.vn/storage/attachments/OTSV2015_Ky_yeu.pdf).

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$\alpha, \beta, \gamma$$ là các nghiệm của phương trình $$x^3 - 2015x + 4 = 0$$. Hãy tìm hạng ma trận sau:
$$A = \begin{pmatrix} \alpha & \beta & \gamma \\ \gamma & \alpha & \beta \\ \beta & \gamma & \alpha \end{pmatrix}.$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$V$$ là một không gian véc tơ thực có số chiều bằng $$2015$$ và $$W \subset V$$ là một không gian con có số chiều bằng $$2014$$. Chứng minh rằng tồn tại một cơ sở của $$V$$ mà không có véc tơ nào nằm trong $$W$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Ký hiệu $$\mathbb{R}[X]$$ là không gian các đa thức một biến với hệ số thực, $$D : \mathbb{R}[X] \to \mathbb{R}[X]$$ là toán tử đạo hàm:
$$D : f(X) \mapsto f'(X).$$
Chứng minh rằng không tồn tại một ánh xạ $$\mathbb{R}$$-tuyến tính $$d : \mathbb{R}[X] \to \mathbb{R}[X]$$ sao cho $$d^2 = D$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Giả sử mỗi điểm trong mặt phẳng được tô bằng một trong hai màu, xanh hoặc đỏ. Chứng minh rằng luôn tồn tại một hình chữ nhật có các đỉnh cùng màu.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Với mỗi số tự nhiên $$n$$ ký hiệu
$$\binom{x}{n} = \frac{x(x - 1)\cdots(x - n + 1)}{n!}; \qquad \binom{x}{0} = 1.$$
1. Chứng minh rằng với mọi đa thức $$P(x)$$ bậc $$n$$ luôn tồn tại các hệ số $$c_0, \dots, c_n$$ sao cho
$$P(x) = c_0 \binom{x}{n} + c_1 \binom{x}{n - 1} + \cdots + c_{n - 1} \binom{x}{1} + c_n.$$
2. Cho $$(a_n)$$, $$n = 0, 1, \dots$$ là một dãy số thực. Giả thiết rằng với mọi $$n \geq 0$$, ta có
$$\sum_{i=0}^{2015} (-1)^i \binom{2015}{i} a_{n + i} = 0.$$
Chứng minh rằng tồn tại đa thức $$P(x)$$ thỏa mãn $$P(n) = a_n$$ với mọi $$n \geq 0$$.
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Hướng dẫn giải Bài 1</summary>

Theo định lý Viète cho phương trình $$x^3 - 2015x + 4 = 0$$, ta có $$\alpha + \beta + \gamma = 0$$, $$\alpha\beta + \beta\gamma + \gamma\alpha = -2015$$ và $$\alpha\beta\gamma = -4$$ (nên $$\alpha, \beta, \gamma \neq 0$$).

Tổng các cột của $$A$$ đều bằng $$\alpha + \beta + \gamma = 0$$, nên $$\det(A) = 0$$ và $$\operatorname{rank}(A) \leq 2$$. Xét định thức con cấp $$2$$ ở góc trên bên trái:
$$M = \det \begin{pmatrix} \alpha & \beta \\ \gamma & \alpha \end{pmatrix} = \alpha^2 - \beta\gamma.$$
Nhân với $$\alpha \neq 0$$ ta được $$\alpha M = \alpha^3 - \alpha\beta\gamma = \alpha^3 + 4 = 2015\alpha$$, suy ra $$M = 2015 \neq 0$$. Vậy **$$\operatorname{rank}(A) = 2$$**.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 2</summary>

Chọn một cơ sở $$\{e_1, e_2, \dots, e_{2014}\}$$ của không gian con $$W$$, rồi bổ sung thêm một véc tơ $$e_{2015} \in V \setminus W$$ để thu được cơ sở $$\{e_1, \dots, e_{2014}, e_{2015}\}$$ của $$V$$.

Xét hệ véc tơ mới: $$e'_i = e_i + e_{2015}$$ với $$i = 1, \dots, 2014$$ và $$e'_{2015} = e_{2015}$$.
- Hệ này độc lập tuyến tính (vì ma trận chuyển cơ sở là ma trận tam giác trên có đường chéo chính toàn $$1$$, định thức bằng $$1$$), do đó là một cơ sở của $$V$$.
- Không véc tơ nào thuộc $$W$$: hiển nhiên $$e'_{2015} = e_{2015} \notin W$$, và nếu $$e'_i = e_i + e_{2015} \in W$$ thì vì $$e_i \in W$$ ta suy ra $$e_{2015} \in W$$, vô lý.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 3</summary>

Giả sử tồn tại ánh xạ $$\mathbb{R}$$-tuyến tính $$d : \mathbb{R}[X] \to \mathbb{R}[X]$$ sao cho $$d^2 = D$$. Khi đó $$d$$ giao hoán với $$D$$ và $$D^2$$, nên không gian con $$2$$ chiều $$V = \ker(D^2) = \{aX + b : a, b \in \mathbb{R}\}$$ bất biến dưới $$d$$ và $$D$$. Gọi $$\delta, \Delta$$ là thu hẹp của $$d, D$$ lên $$V$$. Ta có $$\delta^4 = \Delta^2 = 0$$, nên $$\delta$$ là toán tử lũy linh trên không gian $$2$$ chiều $$V$$, suy ra $$\delta^2 = 0$$, hay $$\Delta = 0$$, mâu thuẫn với $$D(X) = 1 \neq 0$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 4</summary>

Xét lưới $$3$$ đường thẳng nằm ngang và $$9$$ đường thẳng thẳng đứng. Mỗi đường thẳng đứng có $$3$$ nút giao, mỗi nút có $$2$$ màu, nên có $$2^3 = 8$$ mẫu tô màu khác nhau. Theo nguyên lý Dirichlet tồn tại $$2$$ đường thẳng đứng có mẫu tô giống hệt nhau; trên mỗi đường đó có ít nhất $$2$$ trong $$3$$ nút cùng màu, tạo thành $$4$$ đỉnh cùng màu của một hình chữ nhật.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 5</summary>

1. Do $$\deg \binom{x}{k} = k$$ với mọi $$k = 0, \dots, n$$, hệ $$\left\{\binom{x}{0}, \binom{x}{1}, \dots, \binom{x}{n}\right\}$$ là cơ sở của không gian đa thức bậc $$\leq n$$, nên mọi đa thức $$P(x)$$ bậc $$n$$ đều biểu diễn được theo cơ sở này.
2. Quy nạp theo bậc sai phân $$m \geq 1$$ cho điều kiện $$\sum_{i=0}^m (-1)^i \binom{m}{i} a_{n+i} = 0$$: đặt $$b_n = a_{n+1} - a_n$$ hạ bậc từ $$m$$ xuống $$m - 1$$, dùng câu 1 khai triển đa thức $$Q(x)$$ thỏa mãn $$Q(n) = b_n$$ theo cơ sở $$\binom{x}{k}$$, rồi tích phân rời rạc bằng $$\binom{x+1}{k+1} - \binom{x}{k+1} = \binom{x}{k}$$ để dựng đa thức $$P(x)$$ bậc $$\leq 2014$$ thỏa mãn $$P(n) = a_n$$ với mọi $$n \geq 0$$.

</details>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
</style>
