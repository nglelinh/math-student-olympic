---
layout: page
title: "Chương 3: Đại số tuyến tính I — Tài liệu ôn luyện IMC"
lang: vi
permalink: /tuyen-tap/imc-training/ch03-linear-algebra-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">Tài liệu ôn luyện IMC</a> / <strong>Chương 3: Đại số tuyến tính I</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chương 3 &middot; Trang 21–28
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Ngay cả những khái niệm rất cơ bản trong đại số tuyến tính cũng có thể tạo nên các bài toán thú vị và đầy thách thức. Hằng năm tại kỳ thi IMC đều có ít nhất một bài toán về lĩnh vực tưởng chừng đã quá quen thuộc này, và thường còn nhiều hơn thế. Do đó, việc nắm vững các khái niệm và kỹ thuật sau đây là hết sức cần thiết.

## 3.1 Hạng và số chiều hạt nhân

Ta bắt đầu bằng một số ký hiệu quen thuộc từ năm nhất đại học. Cho $$k$$ là một trường và $$V, W$$ là các $$k$$-không gian vectơ hữu hạn chiều. Với rất ít ngoại lệ, ta sẽ làm việc trên $$k \in \{\mathbb{R}, \mathbb{C}\}$$. Cho $$A : V \to W$$ là một ánh xạ tuyến tính.

**Định nghĩa 3.1.** Số chiều của ảnh của $$A$$ gọi là *hạng* của $$A$$, ký hiệu $$\operatorname{rk}(A)$$. Số chiều của hạt nhân của $$A$$ gọi là *số chiều hạt nhân* (nullity) của $$A$$, ký hiệu $$\operatorname{nul}(A)$$.

Hai đại lượng này thỏa mãn một số tính chất rất cơ bản sau đây.

**Mệnh đề 3.2.** *Cho $$A : V \to W$$ và $$B : W \to U$$ là các ánh xạ tuyến tính. Khi đó:*

- *$$\operatorname{rk}(A) \leqslant \min(\dim_k(V), \dim_k(W))$$.*
- *$$\operatorname{rk}(BA) \leqslant \min(\operatorname{rk}(A), \operatorname{rk}(B))$$.*
- *Nếu $$\operatorname{rk}(A) = \dim_k(W)$$ thì $$\operatorname{rk}(BA) = \operatorname{rk}(B)$$.*
- *Nếu $$\operatorname{rk}(B) = \dim_k(W)$$ thì $$\operatorname{rk}(BA) = \operatorname{rk}(A)$$.*
- *$$\operatorname{rk}(A + B) \leqslant \operatorname{rk}(A) + \operatorname{rk}(B)$$.*
- *$$\operatorname{rk}(A) + \operatorname{nul}(A) = \dim_k(V)$$.*
- *$$\operatorname{rk}(A) + \operatorname{rk}(B) \leqslant \operatorname{rk}(BA) + \dim_k(W)$$. (Bất đẳng thức Sylvester)*

Nếu ta chọn các cơ sở cho không gian nguồn và đích của ánh xạ tuyến tính $$A$$, ta có thể biểu diễn $$A$$ bởi một ma trận. Theo ngôn ngữ này, hạng của $$A$$ bằng số lớn nhất các cột độc lập tuyến tính, và cũng bằng số lớn nhất các hàng độc lập tuyến tính. Số này không đổi khi ta cộng bội của các cột khác vào một cột nào đó, và tương tự đối với hàng. Các bài toán IMC thường được phát biểu dưới dạng ma trận, nhưng việc tư duy bằng ngôn ngữ toán tử tuyến tính sẽ giúp ích rất nhiều vì nhiều kết quả trên trở nên trực quan hơn hẳn.

## 3.2 Ma trận đồng dạng và giao hoán

Ta tiếp tục với một mẹo nhỏ trông vô hại nhưng đôi khi vô cùng hữu ích. Nói chung các ma trận không giao hoán, nhưng trong một số tình huống đặc biệt ta được phép đổi chỗ chúng.

**Bổ đề 3.3.** *Cho $$A$$ và $$B$$ là các ma trận vuông cỡ $$n \times n$$. Khi đó*

$$AB = I_n \iff BA = I_n.$$

Ta cũng ghi nhận tính chất sau về hai ma trận giao hoán.

**Mệnh đề 3.4.** *Cho $$A$$ và $$B$$ là các ma trận $$n \times n$$ giao hoán với nhau, tức là $$AB = BA$$. Khi đó chúng có chung một vectơ riêng.*

Định lý sau là trọng tâm của nhiều giáo trình đại số tuyến tính cơ bản.

**Định lý 3.5.** *Mọi ma trận đối xứng thực đều chéo hóa được. Thực tế, tồn tại một cơ sở trực giao gồm các vectơ riêng và mọi giá trị riêng đều là số thực.*

Khái niệm chéo hóa được liên quan mật thiết tới khái niệm *ma trận đồng dạng*: ta nói $$A$$ và $$B$$ đồng dạng nếu tồn tại ma trận khả nghịch $$P$$ sao cho $$B = PAP^{-1}$$. Các ma trận đồng dạng biểu diễn cùng một ánh xạ tuyến tính trong các cơ sở khác nhau. Do đó hầu hết mọi tính chất quan trọng của chúng đều trùng nhau: vết, định thức, giá trị riêng và hạng. Nếu $$v$$ là vectơ riêng của $$A$$ thì $$Pv$$ là vectơ riêng của $$PAP^{-1}$$. Kết quả sau còn chính xác hơn nữa.

**Mệnh đề 3.6.** *Ta có đẳng thức về đa thức đặc trưng: $$p_A = p_{PAP^{-1}}$$. Đặc biệt, $$p_{AB} = p_{BA}$$.*

Không phải mọi ma trận đều chéo hóa được, nhưng ta luôn có thể đưa chúng về dạng gần chéo.

**Bổ đề 3.7.** (Schur) *Với mọi ma trận vuông $$A$$, tồn tại một ma trận (unita) $$Q$$ sao cho $$QAQ^{-1}$$ là ma trận tam giác trên.*

Điều này có thể được làm mạnh hơn: ngay cả khi $$A$$ không chéo hóa được, ta luôn có thể đưa nó về dạng chuẩn Jordan. Đây là một dạng ma trận tam giác trên đặc biệt gồm các khối dạng

$$\begin{pmatrix} \lambda & 1 & 0 & \ldots & 0 & 0 \\ 0 & \lambda & 1 & \ldots & 0 & 0 \\ 0 & 0 & \lambda & \ldots & 0 & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\ 0 & 0 & 0 & \ldots & \lambda & 1 \\ 0 & 0 & 0 & \ldots & 0 & \lambda \end{pmatrix}$$

nằm trên đường chéo chính, còn mọi vị trí khác đều bằng $$0$$; trong đó các $$\lambda$$ là các giá trị riêng của $$A$$. Cuối cùng, đôi khi để chứng minh một mệnh đề cho ma trận $$A$$ tổng quát, ta có thể quy về trường hợp ma trận chéo hóa được.

Cụ thể, nếu bài toán yêu cầu chứng minh một đồng nhất thức đa thức trên toàn bộ hoặc một lớp ma trận nào đó, thì tập các ma trận chéo hóa được thường trù mật trong tập đó. Nếu đồng nhất thức đa thức đúng trên một tập con trù mật thì nó phải đúng trên toàn bộ không gian. Điều này giúp chứng minh nhanh hơn nhiều định lý quen thuộc và đôi khi hữu ích tại IMC, chẳng hạn sự kiện bất ngờ rằng mọi ma trận $$A$$ đều đồng dạng với chuyển vị $$A^\top$$ của nó.

## 3.3 Ví dụ

**Ví dụ 3.8.** Cho $$A$$ là ma trận thực cỡ $$n \times n$$ thỏa mãn $$A^3 = 0$$. Ký hiệu $$\mathbf{1}$$ là ma trận $$n \times n$$ gồm toàn các số $$1$$. Với những giá trị $$n$$ nào ta có thể kết luận rằng $$\det(A + \mathbf{1}) = 0$$?

**Lời giải:** Áp dụng bất đẳng thức Sylvester, ta suy ra

$$2\operatorname{rk}(A) \leqslant \operatorname{rk}(A^2) + n.$$

Áp dụng thêm một lần nữa, ta có

$$\operatorname{rk}(A) + \operatorname{rk}(A^2) \leqslant \operatorname{rk}(A^3) + n = n.$$

Cộng hai bất đẳng thức này lại cho ta

$$3\operatorname{rk}(A) + \operatorname{rk}(A^2) \leqslant \operatorname{rk}(A^2) + 2n \implies \operatorname{rk}(A) \leqslant 2n/3.$$

Rõ ràng $$\operatorname{rk}(\mathbf{1}) = 1$$, nên ta thu được

$$\operatorname{rk}(A + \mathbf{1}) \leqslant \operatorname{rk}(A) + \operatorname{rk}(\mathbf{1}) \leqslant 2n/3 + 1 < n$$

khi $$n > 3$$. Nếu một ma trận không có hạng tối đa thì nó không khả nghịch; do đó $$\det(A + \mathbf{1}) = 0$$ với mọi $$n > 3$$. Để thấy khẳng định không còn đúng với $$n \leqslant 3$$, bạn đọc có thể xét lần lượt các ma trận

$$A = (0), \quad A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}, \quad \text{và} \quad A = \begin{pmatrix} 0 & 1 & 1 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{pmatrix}.$$

Bài toán được giải quyết hoàn toàn. $$\triangle$$

**Ví dụ 3.9.** *(IMC 2003)* Cho $$A$$ và $$B$$ là các ma trận $$n \times n$$ thỏa mãn $$AB + A + B = 0$$. Chứng minh rằng $$A$$ và $$B$$ giao hoán và $$\operatorname{rk}(A) = \operatorname{rk}(B)$$.

**Lời giải:** Lưu ý rằng

$$AB + A + B = 0 \iff AB + A + B + I = I \iff (A + I)(B + I) = I.$$

Điều này có nghĩa $$A + I$$ và $$B + I$$ là nghịch đảo của nhau, do đó ta cũng có

$$(B + I)(A + I) = I \iff BA + A + B + I = I \iff BA + A + B = 0.$$

So sánh với phương trình đã cho suy ra $$AB = BA$$. Về đẳng thức hạng, lưu ý rằng

$$A(B + I) = AB + A = -B.$$

Vì $$A$$ và $$B$$ chỉ sai khác nhau một ma trận khả nghịch (và dấu trừ), hạng của chúng phải bằng nhau. $$\triangle$$

## 3.4 Bài tập

**Bài 3.1.** Cho hai số nguyên dương $$n > k$$ và các ma trận $$A_i$$ ($$i = 1, \ldots, k$$) cỡ $$n \times n$$ có $$\operatorname{rk}(A_i) = n - 1$$. Chứng minh rằng $$A_1 \cdots A_k \neq 0$$.

**Bài 3.2.** Cho $$A$$ và $$B$$ là hai ma trận lũy linh cùng cỡ. Chứng minh rằng nếu $$A$$ và $$B$$ giao hoán thì $$A + B$$ cũng lũy linh. Điều này có còn đúng nếu $$A$$ và $$B$$ không giao hoán không?

**Bài 3.3.** Cho ma trận $$A$$ thỏa mãn $$A^2 = I_n$$. Chứng minh rằng $$\operatorname{rk}(A + I) + \operatorname{rk}(A - I) = n$$. Chiều ngược lại có đúng không?

**Bài 3.4.** Tìm tất cả các ma trận khả nghịch $$A$$ có các phần tử thực không âm sao cho $$A^{-1}$$ cũng chỉ gồm các phần tử thực không âm.

**Bài 3.5.** Tính hạng của ma trận $$A$$ cỡ $$n \times n$$ có các phần tử $$a_{ij} = (i + j)^2$$.

**Bài 3.6.** Cho $$A$$ và $$B$$ là hai ma trận *phân biệt* thỏa mãn $$A^3 = B^3$$ và $$A^2 B = B^2 A$$. Ma trận $$A^2 + B^2$$ có thể khả nghịch không?

**Bài 3.7.** Cho $$P$$ và $$Q$$ là hai ma trận vuông cùng cỡ thỏa mãn $$P^2 + P = Q^2 + Q$$ sao cho $$P + Q + I$$ khả nghịch. Chứng minh rằng $$\operatorname{rk}(P) = \operatorname{rk}(Q)$$.

**Bài 3.8.** Cho $$A$$ là ma trận $$n \times n$$ với $$a_{ij} \in \{0, 1\}$$ với mọi $$1 \leqslant i, j \leqslant n$$. Giả sử $$a_{ii} = 0$$ và $$a_{ij} + a_{ji} = 1$$ với mọi $$i \neq j$$. Chứng minh rằng $$\operatorname{rk}(A) \geqslant n - 1$$.

**Bài 3.9.** Cho $$A$$ là ma trận $$3 \times 3$$ có các phần tử hữu tỷ. Giả sử $$A^8 = I_3$$. Chứng minh rằng thậm chí $$A^4 = I_3$$.

**Bài 3.10.** Cho $$A$$ là ma trận $$2 \times 2$$ hệ số nguyên. Giả sử $$A^n = I_2$$ với một số nguyên dương $$n$$ nguyên tố cùng nhau với $$6$$. Chứng minh rằng $$A = I_2$$.

**Bài 3.11.** Cho $$A$$ và $$B$$ là các ma trận phức cỡ $$2 \times 2$$ sao cho $$AB - BA = B^2$$. Chứng minh rằng $$A$$ và $$B$$ giao hoán.

**Bài 3.12.** Cho $$A$$ và $$B$$ là các ma trận phức cỡ $$2 \times 2$$ sao cho $$A^2 + B^2 = 2AB$$. Chứng minh rằng $$A$$ và $$B$$ giao hoán và có vết bằng nhau.

**Bài 3.13.** Cho $$A, B, C$$ là các ma trận $$n \times n$$ sao cho $$C$$ giao hoán với cả $$A$$ và $$B$$. Giả sử $$C^2 = I_n$$ và $$AB = 2(A + B)C$$. Chứng minh rằng $$A$$ và $$B$$ cũng giao hoán. Nếu thêm giả thiết $$A + B + C = 0$$, chứng minh rằng $$\operatorname{rk}(A - C) + \operatorname{rk}(B - C) = n$$.

**Bài 3.14.** ($$\ast$$) Cho ma trận $$A$$ cỡ $$3 \times 2$$ và ma trận $$B$$ cỡ $$2 \times 3$$ sao cho

$$AB = \begin{pmatrix} 8 & 2 & -2 \\ 2 & 5 & 4 \\ -2 & 4 & 5 \end{pmatrix}.$$

Hãy tìm $$BA$$.

**Bài 3.15.** Cho $$M$$ là một ma phương cỡ $$3 \times 3$$ xem như một ma trận. Chứng minh rằng với mọi số nguyên dương lẻ $$n$$, ma trận $$M^n$$ cũng là một ma phương.

**Bài 3.16.** ($$\ast$$) Gọi $$S$$ là tập các ma trận $$2 \times 2$$ có dạng

$$\begin{pmatrix} a & a + d \\ a + 2d & a + 3d \end{pmatrix}.$$

Tìm tất cả các ma trận $$M \in S$$ sao cho tồn tại $$k > 1$$ để $$M^k \in S$$.

## 3.5 Bài toán IMC

**Bài 3.17.** (1994) Cho số nguyên $$n \geqslant 2$$ và ma trận khả nghịch $$A$$ cỡ $$n \times n$$ có các phần tử thực dương. Chứng minh rằng $$A^{-1}$$ chứa tối đa $$n^2 - 2n$$ phần tử bằng không. Có bao nhiêu phần tử bằng không trong nghịch đảo của ma trận

$$\begin{pmatrix} 1 & 1 & 1 & 1 & \ldots & 1 \\ 1 & 2 & 2 & 2 & \ldots & 2 \\ 1 & 2 & 1 & 1 & \ldots & 1 \\ 1 & 2 & 1 & 2 & \ldots & 2 \\ \vdots & \vdots & \vdots & \vdots & \ddots & \vdots \\ 1 & 2 & 1 & 2 & \ldots & \ldots \end{pmatrix}?$$

**Bài 3.18.** (1994) Cho $$A$$ là một ma trận đường chéo và gọi $$d(\lambda)$$ (với $$\lambda \in \mathbb{R}$$) là số lần $$\lambda$$ xuất hiện trên đường chéo của $$A$$. Chứng minh rằng số chiều của không gian các ma trận $$B$$ giao hoán với $$A$$ bằng $$\sum d(\lambda)^2$$.

**Bài 3.19.** (1995) Cho $$X$$ là ma trận khả nghịch cỡ $$n \times n$$ có các cột $$X_1, X_2, \ldots, X_n$$. Gọi $$Y$$ là ma trận có các cột $$X_2, X_3, \ldots, X_n, 0$$. Chứng minh rằng ma trận $$A = YX^{-1}$$ và ma trận $$B = X^{-1}Y$$ đều có hạng $$n - 1$$ nhưng lại lũy linh.

**Bài 3.20.** (1995) Cho $$A$$ và $$B$$ là các ma trận thực cỡ $$n \times n$$ có tính chất tồn tại $$n + 1$$ số thực phân biệt $$t_0, \ldots, t_n$$ sao cho các ma trận $$A + t_i B$$ đều lũy linh với mọi $$0 \leqslant i \leqslant n$$. Chứng minh rằng cả $$A$$ và $$B$$ đều lũy linh.

**Bài 3.21.** (1995) Cho $$A$$ là ma trận thực cỡ $$n \times n$$ có tính chất mọi vectơ $$u \in \mathbb{R}^n$$ đều trực giao với $$Au$$. Chứng minh rằng $$A$$ là ma trận phản đối xứng.

**Bài 3.22.** (1996) Cho số nguyên dương $$n$$, tìm số nguyên $$k$$ lớn nhất sao cho tồn tại $$k$$ ma trận $$n \times n$$ đôi một giao hoán $$A_1, \ldots, A_k$$ thỏa mãn $$A_i^2 = I_n$$ với mọi $$1 \leqslant i \leqslant k$$.

**Bài 3.23.** (1997) Cho $$A$$ và $$B$$ là các ma trận thực cỡ $$n \times n$$ thỏa mãn $$A^2 + B^2 = AB$$. Chứng minh rằng nếu $$BA - AB$$ khả nghịch thì $$n$$ chia hết cho $$3$$.

**Bài 3.24.** (1998) Cho $$V = \mathbb{R}^{10}$$ và các không gian con $$U_1 \subset U_2 \subset V$$ với $$\dim(U_1) = 3$$ và $$\dim(U_2) = 6$$. Gọi $$\mathcal{E}$$ là không gian các ánh xạ tuyến tính $$T : V \to V$$ sao cho $$T(U_1) \subset U_1$$ và $$T(U_2) \subset U_2$$. Tính $$\dim(\mathcal{E})$$.

**Bài 3.25.** (1998) Cho $$V$$ là một không gian vectơ thực và các ánh xạ tuyến tính $$f, f_1, \ldots, f_k : V \to \mathbb{R}$$. Giả sử rằng $$f(x) = 0$$ mỗi khi $$f_1(x) = \ldots = f_k(x) = 0$$. Chứng minh rằng $$f$$ có thể viết thành một tổ hợp tuyến tính của $$f_1, \ldots, f_k$$.

**Bài 3.26.** (2002) Cho $$A$$ là một ma trận phức cỡ $$n \times n$$. Chứng minh rằng $$A\overline{A} = I_n$$ khi và chỉ khi tồn tại một ma trận khả nghịch $$S$$ sao cho $$A = S\overline{S}^{-1}$$.

**Bài 3.27.** (2004) Cho ma trận thực $$A$$ cỡ $$4 \times 2$$ và ma trận thực $$B$$ cỡ $$2 \times 4$$ sao cho

$$AB = \begin{pmatrix} 1 & 0 & -1 & 0 \\ 0 & 1 & 0 & -1 \\ -1 & 0 & 1 & 0 \\ 0 & -1 & 0 & 1 \end{pmatrix}.$$

Hãy tìm $$BA$$.

**Bài 3.28.** (2005) Cho $$A = (a_{ij})$$ là ma trận $$n \times n$$ xác định bởi $$a_{ij} = i + j$$. Tìm $$\operatorname{rk}(A)$$.

**Bài 3.29.** (2006) ($$\ast$$) Cho $$v_0 = 0$$ và $$v_1, \ldots, v_{n+1} \in \mathbb{R}^n$$ sao cho chuẩn $$\lvert v_i - v_j \rvert$$ là số hữu tỷ với mọi $$0 \leqslant i, j \leqslant n + 1$$. Chứng minh rằng $$v_1, \ldots, v_{n+1}$$ phụ thuộc tuyến tính trên $$\mathbb{Q}$$.

**Bài 3.30.** (2007) Cho số nguyên $$n \geqslant 2$$. Hạng nhỏ nhất có thể của một ma trận $$n \times n$$ có các phần tử chính là các số $$1, 2, \ldots, n^2$$ là bao nhiêu? Còn hạng lớn nhất có thể?

**Bài 3.31.** (2008) Với mỗi số nguyên dương $$k$$, tìm số nguyên dương $$n$$ nhỏ nhất sao cho tồn tại các ma trận thực $$A_1, \ldots, A_k$$ cỡ $$n \times n$$ thỏa mãn $$A_i^2 = 0$$ và $$A_i A_j = A_j A_i$$ với mọi $$1 \leqslant i, j \leqslant k$$, đồng thời $$A_1 \cdots A_k \neq 0$$.

**Bài 3.32.** (2009) Cho $$A, B$$ và $$C$$ là các ma trận $$n \times n$$ với $$A$$ khả nghịch. Giả sử $$C(A - B) = A^{-1}B$$. Chứng minh rằng $$(A - B)C = BA^{-1}$$.

**Bài 3.33.** (2010) ($$\ast$$) Cho $$A$$ là một ma trận đối xứng trên $$\mathbb{F}_2$$ có tất cả các phần tử trên đường chéo chính đều bằng không. Chứng minh rằng với mỗi số nguyên dương $$n$$, mỗi cột của $$A^n$$ chứa ít nhất một số không.

**Bài 3.34.** (2012) Cho số nguyên dương $$n$$. Tìm hạng nhỏ nhất có thể của một ma trận $$n \times n$$ chỉ có các số không trên đường chéo chính và các số dương ở mọi vị trí khác.

**Bài 3.35.** (2013) ($$\ast$$) Cho $$v_1, \ldots, v_n$$ là các vectơ đơn vị trong $$\mathbb{R}^n$$. Chứng minh rằng tồn tại một vectơ đơn vị $$u$$ sao cho $$\lvert \langle u, v_i \rangle \rvert \leqslant 1/\sqrt{n}$$ với mọi $$1 \leqslant i \leqslant n$$.

**Bài 3.36.** (2016) Cho số nguyên dương $$n$$. Ta nói một tập các ma trận $$n \times n$$ dạng $$\{A_1, \ldots, A_k\}$$ là *thú vị* nếu $$A_i^2 \neq 0$$ với mọi $$1 \leqslant i \leqslant k$$ và $$A_i A_j = 0$$ với mọi $$i \neq j$$. Chứng minh rằng kích thước lớn nhất có thể của một tập thú vị chính là $$n$$.

**Bài 3.37.** (2018) Tìm tất cả các số hữu tỷ $$a$$ sao cho ma trận

$$\begin{pmatrix} a & -a & -1 & 0 \\ a & -a & 0 & -1 \\ 1 & 0 & a & -a \\ 0 & 1 & a & -a \end{pmatrix}$$

là bình phương của một ma trận có tất cả các phần tử hữu tỷ.

**Bài 3.38.** (2018) Cho số nguyên dương $$k$$. Tìm số nguyên dương $$n$$ nhỏ nhất có tính chất tồn tại $$k$$ vectơ khác không $$v_1, \ldots, v_k \in \mathbb{R}^n$$ sao cho với hai chỉ số bất kỳ $$i, j$$ thỏa mãn $$\lvert i - j \rvert > 1$$, hai vectơ $$v_i$$ và $$v_j$$ trực giao. Đáp số thay đổi thế nào nếu ta yêu cầu $$v_i$$ và $$v_j$$ trực giao khi và chỉ khi $$\lvert i - j \rvert > 1$$?

**Bài 3.39.** (2019) Tìm tất cả các số nguyên dương $$n$$ sao cho tồn tại các ma trận thực khả nghịch $$A, B$$ cỡ $$n \times n$$ thỏa mãn $$AB - BA = B^2 A$$.

**Bài 3.40.** (2021) Cho ma trận thực $$A$$ cỡ $$n \times n$$ thỏa mãn $$A^3 = 0$$. Tìm tất cả các ma trận $$X$$ sao cho $$X + AX + XA^2 = A$$.

**Bài 3.41.** (2021) Cho số nguyên tố $$p$$. Chứng minh rằng không tồn tại đơn cấu nhóm từ $$GL_2(\mathbb{Z}/p\mathbb{Z})$$ vào nhóm đối xứng $$S_p$$.

**Bài 3.42.** (2022) Cho $$A_1, \ldots, A_k$$ là các ma trận $$n \times n$$ thỏa mãn $$A_i^2 = A_i$$ và $$A_i A_j = -A_j A_i$$ với mọi $$1 \leqslant i < j \leqslant k$$. Chứng minh rằng tồn tại một chỉ số $$i$$ sao cho $$\operatorname{rk}(A_i) \leqslant n/k$$.

**Bài 3.43.** (2022) Cho $$A, B$$ và $$C$$ là các ma trận phức cỡ $$n \times n$$ thỏa mãn

$$A^2 = B^2 = C^2 \quad \text{và} \quad B^3 = ABC + 2I.$$

Chứng minh rằng $$A^6 = I$$.

</article>
