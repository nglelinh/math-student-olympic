---
layout: page
title: "IMC 2021, ngày thi thứ hai (4/8/2021)"
lang: vi
permalink: /de-thi/imc/imc-2021-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2021, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 4/8/2021 &middot; 4 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 4 bài, đánh số từ 5 đến 8. Dưới đây là đề bài và lời giải chính thức của cả 4 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$A$$ là một ma trận thực cỡ $$n \times n$$ và giả sử rằng với mọi số nguyên dương $$m$$, tồn tại một ma trận đối xứng thực $$B$$ sao cho

$$
2021 B = A^m + B^2.
$$

Chứng minh rằng $$\lvert \det A \rvert \leqslant 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Với một số nguyên tố $$p$$, gọi $$\mathrm{GL}_2(\mathbb{Z}/p\mathbb{Z})$$ là nhóm các ma trận $$2 \times 2$$ khả nghịch gồm các số dư theo môđun $$p$$, và gọi $$S_p$$ là nhóm đối xứng (nhóm tất cả các hoán vị) trên $$p$$ phần tử. Chứng minh rằng không tồn tại đồng cấu nhóm đơn ánh $$\varphi : \mathrm{GL}_2(\mathbb{Z}/p\mathbb{Z}) \to S_p$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Cho $$D \subseteq \mathbb{C}$$ là một tập mở chứa đĩa đơn vị đóng $$\{z : \lvert z \rvert \leqslant 1\}$$. Cho $$f : D \to \mathbb{C}$$ là một hàm chỉnh hình, và cho $$p(z)$$ là một đa thức monic. Chứng minh rằng

$$
\lvert f(0) \rvert \leqslant \max_{\lvert z \rvert = 1} \lvert f(z) p(z) \rvert.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Cho $$n$$ là một số nguyên dương. Có thể chọn nhiều nhất bao nhiêu vectơ đơn vị phân biệt trong $$\mathbb{R}^n$$ sao cho trong ba vectơ bất kỳ trong số đó, ít nhất hai vectơ vuông góc với nhau?
</div>

## Lời giải

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: Rafael Filipe dos Santos, Instituto Militar de Engenharia, Rio de Janeiro.*

**Gợi ý:** Định thức là tích các giá trị riêng.

**Lời giải.** Gọi $$B_m$$ là ma trận $$B$$ tương ứng phụ thuộc vào $$m$$:

$$
2021 B_m = A^m + B_m^2.
$$

Với $$m = 1$$, ta được $$A = 2021 B_1 - B_1^2$$. Vì $$B_1$$ là ma trận thực và đối xứng nên $$A$$ cũng vậy. Do đó $$A$$ chéo hóa được và mọi giá trị riêng của $$A$$ đều thực.

Bây giờ cố định một số nguyên dương $$m$$ và gọi $$\lambda$$ là một giá trị riêng thực bất kỳ của $$A$$. Xét dạng chéo của cả $$A$$ và $$B_m$$, ta biết rằng tồn tại một giá trị riêng thực $$\mu$$ của $$B_m$$ sao cho

$$
\begin{gathered}
2021 \mu = \lambda^m + \mu^2 \\
\Rightarrow\ \mu^2 - 2021 \mu + \lambda^m = 0.
\end{gathered}
$$

Phương trình cuối là một phương trình bậc hai có nghiệm thực. Do đó biệt thức không âm:

$$
\begin{gathered}
2021^2 - 4\lambda^m \geqslant 0 \\
\Rightarrow\ \lambda^m \leqslant \frac{2021^2}{4}.
\end{gathered}
$$

Nếu $$\lvert \lambda \rvert > 1$$, cho $$m$$ chẵn đủ lớn thì ta gặp mâu thuẫn. Do đó $$\lvert \lambda \rvert \leqslant 1$$.

Cuối cùng, vì $$\det A$$ là tích các giá trị riêng của $$A$$ và mỗi giá trị riêng có giá trị tuyệt đối nhỏ hơn hoặc bằng 1, ta được $$\lvert \det A \rvert \leqslant 1$$ như mong muốn.

**Lời giải.** Một lời giải khác có thể tìm thấy trong bài báo s2002
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: Thiago Landim, Đại học Sorbonne, Paris.*

**Gợi ý:** Trước hết tìm xem đơn cấu phải tác động thế nào lên các phần tử cấp $$p$$.

**Lời giải.** Với $$p = 2$$, chỉ cần chú ý rằng $$\mathrm{GL}_2(\mathbb{Z}/2\mathbb{Z})$$ có nhiều hơn $$2 = \lvert S_2 \rvert$$ phần tử.

Từ đây trở đi, cho $$p$$ là một số nguyên tố lẻ và giả sử tồn tại một đồng cấu như vậy.

Ma trận

$$
A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}
$$

có cấp $$p$$ và giao hoán với ma trận

$$
B = \begin{pmatrix} -1 & 0 \\ 0 & -1 \end{pmatrix}
$$

có cấp 2, do đó $$AB$$ có cấp $$2p$$. Nhưng không có hoán vị nào trong $$S_p$$ có cấp $$2p$$, vì chỉ các $$p$$-chu trình mới có cấp chia hết cho $$p$$, và cấp của chúng đúng bằng $$p$$.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: Lars Hörmander.*

**Gợi ý:** Áp dụng nguyên lý môđun cực đại hoặc công thức Cauchy cho một hàm thích hợp $$f(z) q(z)$$.

**Lời giải.**

Đặt $$q(z) = z^n \cdot \overline{p\left(1/\overline{z}\right)}$$, hay viết rõ hơn, nếu

$$
p(z) = z^n + a_{n-1} z^{n-1} + \cdots + a_0,
$$

đặt

$$
q(z) = 1 + \overline{a_{n-1}} z + \cdots + \overline{a_0} z^n.
$$

Chú ý rằng với $$\lvert z \rvert = 1$$, ta có $$1/\overline{z} = \overline{z}$$ và do đó $$\lvert q(z) \rvert = \lvert p(z) \rvert$$. Do đó, theo nguyên lý môđun cực đại hoặc công thức Cauchy cho tích của $$f$$ và $$q$$, suy ra

$$
\begin{gathered}
\lvert f(0) \rvert = \lvert f(0) q(0) \rvert \\
\leqslant \max_{\lvert z \rvert = 1} \lvert f(z) q(z) \rvert \\
= \max_{\lvert z \rvert = 1} \lvert f(z) p(z) \rvert.
\end{gathered}
$$
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: Alexander Polyanskii, MIPT, Moskva; dựa trên các kết quả của Paul Erdős và Moshe Rosenfeld.*

**Gợi ý:** Làm việc với ma trận Gram của các vectơ này.

**Lời giải 1.** $$2n$$ là số lớn nhất.

Một ví dụ gồm $$2n$$ vectơ trong tập hợp được cho bởi một cơ sở và các vectơ đối của nó. Trong phần còn lại của bài, ta chứng minh rằng không thể có $$2n + 1$$ vectơ trong tập hợp.

Xét ma trận Gram $$A$$ với các phần tử $$a_{ij} = e_i \cdot e_j$$. Hạng của nó không quá $$n$$, các giá trị riêng của nó thực và không âm. Đặt $$B = A - I_{2n+1}$$, đây là cùng ma trận đó nhưng với các số 0 trên đường chéo. Các giá trị riêng của $$B$$ thực, lớn hơn hoặc bằng $$-1$$, và bội của $$-1$$ ít nhất là $$n + 1$$.

Ma trận $$C = B^3$$ có các phần tử trên đường chéo như sau:

$$
c_{ii} = \sum_{i \neq j \neq k \neq i} a_{ij} a_{jk} a_{ki}.
$$

Đề bài suy ra rằng trong mỗi số hạng của biểu thức này, ít nhất một thừa số bằng 0. Do đó $$\operatorname{tr} C = 0$$. Gọi $$x_1, \ldots, x_m$$ là các giá trị riêng dương của $$B$$; số lượng của chúng là $$m \leqslant n$$ như đã nói ở trên. Từ $$\operatorname{tr} B = \operatorname{tr} C$$, ta suy ra (có tính đến việc các giá trị riêng nằm giữa $$-1$$ và 0 thỏa mãn $$\lambda^3 \geqslant \lambda$$):

$$
x_1 + \cdots + x_m \geqslant x_1^3 + \cdots + x_m^3
$$

Áp dụng $$\operatorname{tr} C = 0$$ một lần nữa và chú ý rằng $$C$$ có giá trị riêng $$-1$$ với bội ít nhất $$n + 1$$, ta được

$$
x_1^3 + \cdots + x_m^3 \geqslant n + 1.
$$

Cũng suy ra rằng

$$
\begin{gathered}
\bigl(x_1 + \cdots + x_m\bigr)^3 \\
\geqslant \bigl(x_1^3 + \cdots + x_m^3\bigr) (n + 1)^2.
\end{gathered}
$$

Theo bất đẳng thức Hölder, ta được

$$
\begin{gathered}
\bigl(x_1^3 + \cdots + x_m^3\bigr) m^2 \\
\geqslant \bigl(x_1 + \cdots + x_m\bigr)^3,
\end{gathered}
$$

điều này mâu thuẫn với $$m \leqslant n$$.

**Lời giải 2.** Gọi $$P_i$$ là phép chiếu lên vectơ thứ $$i$$, $$i = 1, \ldots, N$$. Khi đó hệ thức của ta được viết là $$\operatorname{tr}(P_i P_j P_k) = 0$$ với $$i, j, k$$ phân biệt. Xét toán tử $$Q = \sum_{i=1}^{N} P_i$$; nó nửa xác định dương, gọi $$t_1, \ldots, t_n$$ là các giá trị riêng của nó, $$\sum t_i = \operatorname{tr} Q = N$$. Ta được

$$
\begin{gathered}
\sum t_i^3 = \operatorname{tr} Q^3 \\
= N + 6 \sum_{i < j} \operatorname{tr} P_i P_j \\
= N + 3\bigl(\operatorname{tr} Q^2 - N\bigr) \\
= 3 \sum t_i^2 - 2N
\end{gathered}
$$

(ta đã dùng các đồng nhất thức hiển nhiên như $$\operatorname{tr} P_i P_j P_i = \operatorname{tr} P_i^2 P_j = \operatorname{tr} P_i P_j$$). Nhưng $$(t_i - 2)^2 (t_i + 1) = t_i^3 - 3t_i^2 + 4 \geqslant 0$$, do đó $$-2N = \sum t_i^3 - 3t_i^2 \geqslant -4n$$ và $$N \leqslant 2n$$.
</details>

<p class="mp-credit">Nguồn: IMC 2021 Online, Second Day, August 4, 2021, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>
