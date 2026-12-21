---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2014, Đại số"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2014-dai-so/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2014, Đại số</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỳ thi Olympic Toán học Sinh viên toàn quốc lần thứ 22, Trường Đại học Phạm Văn Đồng, Quảng Ngãi, 07–13/4/2014 &middot; Đề thi chính thức (đề chung trước khi chia bảng A/B) &middot; Đại số &middot; 5 bài (tự chọn 5a hoặc 5b)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Năm 2014 là kỳ thi cuối cùng thi theo **đề chung** (chưa chia hai bảng A và B). Ở môn Đại số (thời gian làm bài 180 phút), thí sinh làm 4 bài bắt buộc (Bài 1–4) và chọn một trong hai câu **5a** hoặc **5b**. Nguồn: [Thư viện Đề thi](https://thuviendethi.com/de-thi-olympic-toan-sinh-vien-nam-2014-mon-thi-dai-so-10125/) và [MOlympiad](https://www.molympiad.net/2018/03/de-thi-olympic-toan-sinh-vien-hoc-sinh-2014-dai-so.html).

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho bốn số thực $$a_1, a_2, a_3, a_4$$. Xét định thức cấp $$4$$:
$$D = \begin{vmatrix} 1 & a_1 & a_1(a_1 - 1) & a_1(a_1 - 1)(a_1 - 2) \\ 1 & a_2 & a_2(a_2 - 1) & a_2(a_2 - 1)(a_2 - 2) \\ 1 & a_3 & a_3(a_3 - 1) & a_3(a_3 - 1)(a_3 - 2) \\ 1 & a_4 & a_4(a_4 - 1) & a_4(a_4 - 1)(a_4 - 2) \end{vmatrix}.$$
1. Chứng minh rằng $$D = \prod_{1 \leq i < j \leq 4} (a_j - a_i)$$.
2. Chứng minh rằng nếu $$a_1, a_2, a_3, a_4$$ là các số nguyên thì tích $$\prod_{1 \leq i < j \leq 4} (a_j - a_i)$$ chia hết cho $$12$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho ba số thực đôi một phân biệt $$a_1, a_2, a_3$$ và ba số thực tùy ý $$b_1, b_2, b_3$$. Chứng minh rằng tồn tại duy nhất một đa thức $$P(x)$$ với hệ số thực có bậc không vượt quá $$5$$ sao cho
$$P(a_i) = P'(a_i) = b_i \qquad (i = 1, 2, 3).$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Ký hiệu $$\mathbb{R}[x]$$ là không gian vectơ các đa thức một biến với hệ số thực và $$\mathbb{R}_4[x]$$ là không gian con gồm các đa thức có bậc không vượt quá $$4$$.
1. Xét ánh xạ tuyến tính $$e \colon \mathbb{R}_4[x] \to \mathbb{R}_4[x]$$ xác định bởi
$$e(f) = f + f' + \frac{f''}{2!} + \frac{f^{(3)}}{3!} + \frac{f^{(4)}}{4!}.$$
Chứng minh rằng $$e$$ là một toán tử khả nghịch và tìm toán tử nghịch đảo $$e^{-1}$$.
2. Xét ánh xạ tuyến tính $$e \colon \mathbb{R}[x] \to \mathbb{R}[x]$$ xác định bởi
$$e(f) = \sum_{k=0}^{\infty} \frac{f^{(k)}}{k!}$$
(tổng thực chất là hữu hạn với mỗi đa thức $$f$$). Chứng minh rằng $$e$$ là một đẳng cấu tuyến tính trên $$\mathbb{R}[x]$$ và tìm ánh xạ ngược $$e^{-1}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Ký hiệu $$E_k$$ là ma trận đơn vị cấp $$k$$.
1. Cho các ma trận thực $$B \in M_{m \times n}(\mathbb{R})$$ và $$C \in M_{n \times m}(\mathbb{R})$$. Chứng minh rằng
$$\det \begin{pmatrix} E_m & B \\ C & E_n \end{pmatrix} = \det(E_n - CB) = \det(E_m - BC).$$
2. Cho các ma trận khối $$A \in M_m(\mathbb{R})$$, $$B \in M_{m \times n}(\mathbb{R})$$, $$C \in M_{n \times m}(\mathbb{R})$$, $$D \in M_n(\mathbb{R})$$, trong đó $$A$$ khả nghịch. Chứng minh công thức bổ sung Schur:
$$\det \begin{pmatrix} A & B \\ C & D \end{pmatrix} = \det(A) \det(D - C A^{-1} B).$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5a (Tự chọn).** Cho đa thức $$P(x) \in \mathbb{Q}[x]$$ có bậc $$n \geq 1$$. Giả sử $$P(x)$$ có một nghiệm thực $$a$$ với bội lớn hơn $$\frac{n}{2}$$. Chứng minh rằng $$a$$ là một số hữu tỉ.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5b (Tự chọn).** Cho hình vuông $$ABCD$$. Một con bọ bắt đầu từ đỉnh $$A$$ và mỗi bước di chuyển dọc theo một cạnh của hình vuông sang một đỉnh kề. Với mỗi số nguyên không âm $$n$$, gọi $$x_n$$ là số đường đi độ dài $$n$$ kết thúc tại $$A$$, $$y_n$$ là số đường đi độ dài $$n$$ kết thúc tại $$B$$ (hoặc tại $$D$$), và $$z_n$$ là số đường đi độ dài $$n$$ kết thúc tại $$C$$.
1. Lập hệ thức truy hồi liên hệ $$(x_n, y_n, z_n)$$ theo $$(x_{n-1}, y_{n-1}, z_{n-1})$$ với $$n \geq 1$$.
2. Tìm công thức tường minh cho $$x_n, y_n, z_n$$ theo $$n \geq 0$$.
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Hướng dẫn giải Bài 1</summary>

1. Ký hiệu bốn cột của $$D$$ là $$C_1, C_2, C_3, C_4$$. Ta thấy:
   - $$a_i(a_i - 1) = a_i^2 - a_i$$, nên thay $$C_3 \leftarrow C_3 + C_2$$ ta thu được cột $$C_3' = (a_1^2, a_2^2, a_3^2, a_4^2)^T$$.
   - $$a_i(a_i - 1)(a_i - 2) = a_i^3 - 3a_i^2 + 2a_i$$, nên thay $$C_4 \leftarrow C_4 + 3C_3' - 2C_2$$ ta thu được cột $$C_4' = (a_1^3, a_2^3, a_3^3, a_4^3)^T$$.

   Các phép biến đổi sơ cấp trên không làm thay đổi định thức, nên $$D$$ chính là định thức Vandermonde cấp $$4$$:
   $$D = \begin{vmatrix} 1 & a_1 & a_1^2 & a_1^3 \\ 1 & a_2 & a_2^2 & a_2^3 \\ 1 & a_3 & a_3^2 & a_3^3 \\ 1 & a_4 & a_4^2 & a_4^3 \end{vmatrix} = \prod_{1 \leq i < j \leq 4} (a_j - a_i).$$

2. Khi $$a_1, a_2, a_3, a_4 \in \mathbb{Z}$$, với mỗi $$i = 1, 2, 3, 4$$ thì $$a_i(a_i - 1)$$ là tích của $$2$$ số nguyên liên tiếp nên chia hết cho $$2! = 2$$, và $$a_i(a_i - 1)(a_i - 2)$$ là tích của $$3$$ số nguyên liên tiếp nên chia hết cho $$3! = 6$$. Rút thừa số chung $$2$$ ở cột 3 và $$6$$ ở cột 4 ra ngoài định thức $$D$$, ta được:
   $$D = 2 \cdot 6 \cdot \begin{vmatrix} 1 & a_1 & \binom{a_1}{2} & \binom{a_1}{3} \\ 1 & a_2 & \binom{a_2}{2} & \binom{a_2}{3} \\ 1 & a_3 & \binom{a_3}{2} & \binom{a_3}{3} \\ 1 & a_4 & \binom{a_4}{2} & \binom{a_4}{3} \end{vmatrix} = 12 \cdot k \qquad (k \in \mathbb{Z}),$$
   suy ra $$\prod_{1 \leq i < j \leq 4} (a_j - a_i)$$ chia hết cho $$12$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 2</summary>

Xét ánh xạ tuyến tính $$\Phi \colon \mathbb{R}_5[x] \to \mathbb{R}^6$$ xác định bởi
$$\Phi(P) = \bigl(P(a_1),\, P'(a_1),\, P(a_2),\, P'(a_2),\, P(a_3),\, P'(a_3)\bigr).$$
Ta có $$\dim \mathbb{R}_5[x] = 6 = \dim \mathbb{R}^6$$, nên $$\Phi$$ là song ánh khi và chỉ khi $$\ker \Phi = \{0\}$$.

Giả sử $$P \in \ker \Phi$$, tức là $$P(a_i) = P'(a_i) = 0$$ với mọi $$i = 1, 2, 3$$. Khi đó mỗi $$a_i$$ là nghiệm bội ít nhất $$2$$ của $$P(x)$$. Vì $$a_1, a_2, a_3$$ đôi một phân biệt nên $$P(x)$$ chia hết cho đa thức
$$(x - a_1)^2 (x - a_2)^2 (x - a_3)^2$$
có bậc $$6$$. Do $$\deg P \leq 5$$, điều này buộc $$P(x) \equiv 0$$. Vậy $$\ker \Phi = \{0\}$$, suy ra $$\Phi$$ là đẳng cấu tuyến tính và với mọi $$(b_1, b_2, b_3)$$ tồn tại duy nhất đa thức $$P \in \mathbb{R}_5[x]$$ thỏa mãn yêu cầu đề bài.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 3</summary>

1. Đặt $$D(f) = f'$$ là toán tử đạo hàm trên $$\mathbb{R}_4[x]$$. Khi đó $$D^5 = 0$$ ($$D$$ lũy linh) và
   $$e = I + D + \frac{D^2}{2!} + \frac{D^3}{3!} + \frac{D^4}{4!}.$$
   Trong cơ sở chính tắc $$\{1, x, x^2, x^3, x^4\}$$, ma trận của $$e$$ là ma trận tam giác trên với các phần tử trên đường chéo chính đều bằng $$1$$, nên $$\det(e) = 1 \neq 0$$, suy ra $$e$$ khả nghịch. Hơn nữa, theo công thức Taylor cho mọi đa thức $$f \in \mathbb{R}_4[x]$$:
   $$e(f)(x) = \sum_{k=0}^{4} \frac{f^{(k)}(x)}{k!} \cdot 1^k = f(x + 1).$$
   Do đó ánh xạ ngược là $$e^{-1}(f)(x) = f(x - 1) = \sum_{k=0}^{4} \frac{(-1)^k}{k!} f^{(k)}(x)$$.

2. Tương tự, với mọi đa thức $$f \in \mathbb{R}[x]$$ có bậc $$d$$, đạo hàm $$f^{(k)} = 0$$ với mọi $$k > d$$ nên tổng $$e(f)$$ hữu hạn và theo khai triển Taylor quanh $$x$$:
   $$e(f)(x) = \sum_{k=0}^{d} \frac{f^{(k)}(x)}{k!} = f(x + 1).$$
   Xét ánh xạ tuyến tính $$T \colon \mathbb{R}[x] \to \mathbb{R}[x]$$ cho bởi $$T(f)(x) = f(x - 1) = \sum_{k=0}^{\infty} \frac{(-1)^k}{k!} f^{(k)}(x)$$. Ta có
   $$(e \circ T)(f)(x) = f((x + 1) - 1) = f(x), \qquad (T \circ e)(f)(x) = f((x - 1) + 1) = f(x).$$
   Vậy $$e$$ là đẳng cấu tuyến tính trên $$\mathbb{R}[x]$$ với ánh xạ ngược $$e^{-1}(f)(x) = f(x - 1)$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 4</summary>

1. Sử dụng nhân ma trận khối, ta có hai phân tích tam giác khối:
   $$\begin{pmatrix} E_m & 0 \\ -C & E_n \end{pmatrix} \begin{pmatrix} E_m & B \\ C & E_n \end{pmatrix} = \begin{pmatrix} E_m & B \\ 0 & E_n - CB \end{pmatrix},$$
   $$\begin{pmatrix} E_m & B \\ C & E_n \end{pmatrix} \begin{pmatrix} E_m & 0 \\ -C & E_n \end{pmatrix} = \begin{pmatrix} E_m - BC & B \\ 0 & E_n \end{pmatrix}.$$
   Lấy định thức hai vế của cả hai đẳng thức (chú ý $$\det \begin{pmatrix} E_m & 0 \\ -C & E_n \end{pmatrix} = 1$$), ta thu được ngay
   $$\det \begin{pmatrix} E_m & B \\ C & E_n \end{pmatrix} = \det(E_n - CB) = \det(E_m - BC).$$

2. Vì $$A$$ khả nghịch, ta nhân trái với ma trận tam giác khối dưới có định thức bằng $$1$$:
   $$\begin{pmatrix} E_m & 0 \\ -C A^{-1} & E_n \end{pmatrix} \begin{pmatrix} A & B \\ C & D \end{pmatrix} = \begin{pmatrix} A & B \\ 0 & D - C A^{-1} B \end{pmatrix}.$$
   Lấy định thức hai vế ta nhận được công thức bổ sung Schur:
   $$\det \begin{pmatrix} A & B \\ C & D \end{pmatrix} = \det(A) \det(D - C A^{-1} B).$$

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 5a (Tự chọn)</summary>

Gọi $$Q(x) \in \mathbb{Q}[x]$$ là đa thức tối tiểu của $$a$$ trên $$\mathbb{Q}$$ (tồn tại vì $$a$$ là nghiệm của $$P(x) \in \mathbb{Q}[x]$$). Do $$Q(x)$$ bất khả quy trên $$\mathbb{Q}$$ và có hệ số hữu tỉ nên $$Q(x)$$ không có nghiệm bội ($$\gcd(Q, Q') = 1$$).

Gọi $$k > \frac{n}{2}$$ là bội của nghiệm $$a$$ trong $$P(x)$$. Ta chứng minh bằng quy nạp rằng $$Q(x)^k \mid P(x)$$ trong $$\mathbb{Q}[x]$$:
- Vì $$Q(a) = P(a) = 0$$ và $$Q$$ tối tiểu nên $$Q(x) \mid P(x)$$, viết $$P(x) = Q(x) P_1(x)$$ với $$P_1 \in \mathbb{Q}[x]$$.
- Do $$a$$ là nghiệm đơn của $$Q(x)$$ nên bội của $$a$$ trong $$P_1(x)$$ là $$k - 1$$. Lặp lại quá trình trên $$k$$ lần, ta suy ra $$Q(x)^k \mid P(x)$$.

So sánh bậc ta được:
$$k \deg Q \leq \deg P = n.$$
Vì $$k > \frac{n}{2}$$, suy ra $$\deg Q \leq \frac{n}{k} < 2$$, tức là $$\deg Q = 1$$. Do $$Q(x) \in \mathbb{Q}[x]$$ bậc $$1$$ nhận $$a$$ làm nghiệm, ta kết luận $$a \in \mathbb{Q}$$.

</details>

<details markdown="1">
<summary>Hướng dẫn giải Bài 5b (Tự chọn)</summary>

1. Do tính đối xứng của hình vuông $$ABCD$$ qua đường chéo $$AC$$, số đường đi độ dài $$n$$ kết thúc tại $$B$$ bằng số đường đi độ dài $$n$$ kết thúc tại $$D$$ và đều bằng $$y_n$$. Xét bước đi cuối cùng (với $$n \geq 1$$):
   - Để kết thúc tại $$A$$ ở bước $$n$$, ở bước $$n - 1$$ con bọ phải ở $$B$$ hoặc $$D$$, nên $$x_n = 2y_{n-1}$$.
   - Để kết thúc tại $$B$$ ở bước $$n$$, ở bước $$n - 1$$ con bọ phải ở $$A$$ hoặc $$C$$, nên $$y_n = x_{n-1} + z_{n-1}$$.
   - Để kết thúc tại $$C$$ ở bước $$n$$, ở bước $$n - 1$$ con bọ phải ở $$B$$ hoặc $$D$$, nên $$z_n = 2y_{n-1}$$.

   Điều kiện đầu ứng với $$n = 0$$ là $$x_0 = 1, y_0 = 0, z_0 = 0$$.

2. Từ hệ thức truy hồi, với mọi $$n \geq 1$$ ta có $$x_n = z_n = 2y_{n-1}$$. Với $$n \geq 2$$:
   $$y_n = x_{n-1} + z_{n-1} = 4y_{n-2}.$$
   Kiểm tra các giá trị đầu: $$y_0 = 0$$, $$y_1 = x_0 + z_0 = 1$$. Suy ra với mọi $$k \geq 0$$:
   $$y_{2k} = 0, \qquad y_{2k+1} = 4^k = 2^{2k}.$$
   Thay lại vào $$x_n = z_n = 2y_{n-1}$$ (cho $$n \geq 1$$), ta thu được công thức tường minh:
   - Với $$n = 0$$: $$x_0 = 1,\; y_0 = 0,\; z_0 = 0$$.
   - Với $$n = 2k$$ ($$k \geq 1$$): $$x_{2k} = z_{2k} = 2 \cdot 2^{2k-2} = 2^{2k-1},\; y_{2k} = 0$$.
   - Với $$n = 2k + 1$$ ($$k \geq 0$$): $$x_{2k+1} = z_{2k+1} = 0,\; y_{2k+1} = 2^{2k}$$.

</details>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
</style>
