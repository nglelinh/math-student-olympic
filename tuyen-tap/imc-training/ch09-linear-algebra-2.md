---
layout: page
title: "Chương 9: Đại số tuyến tính II — Tài liệu ôn luyện IMC"
lang: vi
permalink: /tuyen-tap/imc-training/ch09-linear-algebra-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">Tài liệu ôn luyện IMC</a> / <strong>Chương 9: Đại số tuyến tính II</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chương 9 &middot; Trang 71–76
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Rất thường gặp tại kỳ thi IMC việc khai thác triệt để mối quan hệ tinh tế và sâu sắc giữa ma trận và đa thức của ma trận. Những ý tưởng này gắn bó chặt chẽ với lý thuyết trị riêng của mọi đại lượng liên quan, như ta sẽ tìm hiểu sau đây. Trong suốt chương này, ta chỉ làm việc trên các trường đóng đại số $$k$$.

## 9.1 Đa thức và trị riêng

Từ giờ trở đi, ta giả sử $$A : V \to V$$ là một tự đồng cấu tuyến tính trên một $$k$$-không gian vectơ $$V$$ có số chiều $$n \geqslant 1$$. Ta nhắc lại các định nghĩa sau.

**Định nghĩa 9.1.** Nhắc lại rằng một *vectơ riêng* $$v \neq 0$$ của ánh xạ tuyến tính $$A$$ là một vectơ sao cho $$Av = \lambda v$$ với một $$\lambda \in k$$ nào đó. Khi đó $$\lambda$$ được gọi là *trị riêng* tương ứng. *Đa thức đặc trưng* của $$A$$ được cho bởi $$p_A(x) = \det(xI_n - A)$$, là một đa thức monic (có hệ số cao nhất bằng $$1$$) bậc $$n$$. Theo cách xây dựng,

$$\lambda \text{ là trị riêng của } A \iff p_A(\lambda) = 0.$$

*Bội đại số* $$a(\lambda)$$ của trị riêng $$\lambda$$ được định nghĩa là bội của nghiệm $$x = \lambda$$ của $$p_A(x)$$. *Bội hình học* $$g(\lambda)$$ của trị riêng $$\lambda$$ được định nghĩa là số chiều của không gian riêng ứng với $$\lambda$$ của $$A$$; nói cách khác

$$g(\lambda) := \dim(E_\lambda) \quad \text{trong đó} \quad E_\lambda = \{v \in V \mid Av = \lambda v\}.$$

Các trị riêng của một ma trận tam giác trên hoặc tam giác dưới có thể được đọc trực tiếp từ đường chéo chính của nó. Định lý sau rất nổi tiếng.

**Định lý 9.2.** *(Cayley-Hamilton)* Ta có $$p_A(A) = 0$$.

Các bội $$a(\lambda)$$ và $$g(\lambda)$$ liên quan đến việc $$A$$ có chéo hóa được hay không; nhắc lại rằng điều đó có nghĩa là ta có thể tìm được một cơ sở của $$V$$ gồm các vectơ riêng của $$A$$.

**Mệnh đề 9.3.** *Cho $$A : V \to V$$ là một ánh xạ tuyến tính và $$\lambda$$ là một trị riêng của $$A$$. Khi đó $$g(\lambda) \leqslant a(\lambda)$$. Một ma trận chéo hóa được khi và chỉ khi $$g(\lambda) = a(\lambda)$$ với mọi trị riêng $$\lambda$$.*

Mệnh đề sau đôi khi rất hữu ích.

**Mệnh đề 9.4.** *Cho $$A : V \to V$$ là một ánh xạ tuyến tính và $$\lambda_1, \dots, \lambda_n$$ là các trị riêng của $$A$$ được kể theo bội đại số. Khi đó với mọi đa thức $$p \in k[X]$$, các trị riêng của ma trận $$p(A)$$ là $$p(\lambda_1), \dots, p(\lambda_n)$$.*

Nó cũng có một chiều đảo, được phát biểu dưới đây và thường còn hữu ích hơn cả Định lý Cayley-Hamilton.

**Mệnh đề 9.5.** *Cho $$A : V \to V$$ là một ánh xạ tuyến tính và $$p \in k[X]$$ là một đa thức sao cho $$p(A) = 0$$. Khi đó mọi trị riêng của $$A$$ đều là nghiệm của $$p$$.*

Điều quan trọng cần lưu ý ở đây là không phải mọi nghiệm của $$p$$ đều nhất thiết là trị riêng của $$A$$, và bội của các nghiệm của $$p$$ cũng không nhất thiết trùng với bội của $$\lambda$$ với tư cách trị riêng của $$A$$. Tuy nhiên, tồn tại một *đa thức tối tiểu* $$\mu_A \in k[X]$$ của $$A$$ có tính chất

$$p(A) = 0 \iff \mu_A \mid p.$$

Khi đó đúng là mọi nghiệm của $$\mu_A$$ đều nhất thiết là một trị riêng thực sự của $$A$$, nhưng các bội vẫn có thể chưa trùng nhau. Cuối cùng, ta có kết quả sau.

**Mệnh đề 9.6.** *Một ma trận $$A$$ chéo hóa được khi và chỉ khi đa thức $$\mu_A \in k[X]$$ không có nghiệm bội (squarefree); tức là nó chỉ có các nghiệm đơn trong một bao đóng đại số của $$k$$.*

## 9.2 Vết và định thức

Hai khái niệm sau đây nắm giữ rất nhiều thông tin về một ma trận.

**Định nghĩa 9.7.** Cho $$A = (a_{ij})_{i,j=1}^n$$ là một ma trận cỡ $$n \times n$$. Ta định nghĩa

$$\operatorname{tr}(A) = \sum_{i=1}^n a_{ii} \quad \text{và} \quad \det(A) = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) \prod_{i=1}^n a_{i\sigma(i)}.$$

Các đại lượng này có những tính chất quen thuộc sau.

**Mệnh đề 9.8.** *Cho $$A$$ và $$B$$ là các ma trận cỡ $$n \times n$$. Khi đó các khẳng định sau đúng.*

- *Với mọi $$c \in k$$, ta có $$\operatorname{tr}(cA) = c\operatorname{tr}(A)$$ và $$\det(cA) = c^n \det(A)$$.*
- *Ta có $$\operatorname{tr}(AB) = \operatorname{tr}(BA)$$ và $$\det(AB) = \det(A)\det(B)$$.*
- *Đổi chỗ hai cột hoặc hai hàng của một ma trận sẽ nhân định thức với $$-1$$. Cộng một bội của một cột vào cột khác, hoặc cộng một bội của một hàng vào hàng khác, giữ nguyên định thức.*

**Mệnh đề 9.9.** *Với mọi tự đồng cấu tuyến tính $$A$$, ta có*

$$\operatorname{tr}(A) = \sum_{\lambda\text{ t.r.}} \lambda \quad \text{và} \quad \det(A) = \prod_{\lambda\text{ t.r.}} \lambda.$$

Nói cách khác, thông tin về các trị riêng của $$A$$ có thể cho ta thông tin quý giá về vết và định thức của nó. Nhắc lại rằng một ma trận $$A$$ được gọi là *lũy linh* (nilpotent) nếu $$A^k = 0$$ với một $$k \geqslant 0$$ nào đó. Ta có nhiều cách khác nhau để nhận biết các ma trận này.

**Mệnh đề 9.10.** *Với một ma trận $$A$$ cỡ $$n \times n$$, các điều kiện sau là tương đương:*

- *$$A$$ là ma trận lũy linh;*
- *$$A^n = 0$$;*
- *Mọi trị riêng của $$A$$ đều bằng $$0$$;*
- *$$\operatorname{tr}(A^k) = 0$$ với mọi $$1 \leqslant k \leqslant n$$.*

Cuối cùng, đôi khi rất hữu ích khi không quên rằng $$\operatorname{tr}(A^\top) = \operatorname{tr}(A)$$ và $$\det(A^\top) = \det(A)$$. Ta kết thúc bằng cách nhắc lại phép chuyển vị là phép toán phản hiệp biến; nói cách khác, $$(AB)^\top = B^\top A^\top$$ với mọi cặp ma trận vuông $$A$$ và $$B$$.

## 9.3 Các ví dụ

**Ví dụ 9.11.** *(IMC 2011)* Tìm tất cả các ma trận thực $$A$$ cỡ $$3 \times 3$$ thỏa mãn $$\operatorname{tr}(A) = 0$$ và đồng thời $$A^2 + A^\top = I_3$$.

**Lời giải:** Ta có phương trình $$A^\top = I - A^2$$. Lấy chuyển vị của phương trình ban đầu, ta được

$$(A^\top)^2 + A = I \implies (I - A^2)^2 + A = I \implies A^4 - 2A^2 + A = 0.$$

Điều này có nghĩa là mọi trị riêng của $$A$$ phải là nghiệm của đa thức

$$X^4 - 2X^2 + X = X(X^3 - 2X + 1) = X(X - 1)(X^2 + X - 1).$$

Nói cách khác, nếu $$\lambda$$ là một trị riêng của $$A$$ thì

$$\lambda \in S := \left\{0, 1, \frac{-1 \pm \sqrt{5}}{2}\right\}.$$

Điều tương tự cũng đúng với ma trận $$A^\top$$, và do đó mọi trị riêng của $$I - A^\top$$ đều phải nằm trong tập

$$1 - S = \left\{1, 0, \frac{1 \pm \sqrt{5}}{2}\right\}.$$

Nhưng vì $$I - A^\top = A^2$$, đây cũng là các trị riêng có thể có của $$A^2$$. Tuy nhiên, các trị riêng duy nhất có thể của ma trận này nằm trong

$$S^2 = \left\{0, 1, \frac{3 \pm \sqrt{5}}{2}\right\}.$$

Do đó, các trị riêng duy nhất có thể của $$A$$ chỉ có thể là $$0$$ và $$1$$. Nhưng khi đó

$$2\operatorname{tr}(A) = \operatorname{tr}(A^2) + \operatorname{tr}(A^\top) = \operatorname{tr}(I) = 3;$$

điều này dẫn đến mâu thuẫn. Vậy không tồn tại ma trận $$A$$ nào thỏa mãn. $$\triangle$$

**Ví dụ 9.12.** *(IMC 2009)* Cho $$A$$ và $$B$$ là hai ma trận vuông cùng cỡ thỏa mãn phương trình $$A^2 B + B A^2 = 2ABA$$. Chứng minh rằng $$AB - BA$$ là ma trận lũy linh.

**Lời giải:** Ta có thể viết lại phương trình đã cho thành

$$A(AB - BA) = (AB - BA)A;$$

nói cách khác, $$A$$ và $$AB - BA$$ giao hoán với nhau. Khi đó, với mọi số nguyên dương $$k$$, ta có

$$\begin{aligned}
\operatorname{tr}\!\left((AB - BA)^{k+1}\right) &= \operatorname{tr}\!\left(AB(AB - BA)^k - BA(AB - BA)^k\right) \\
&= \operatorname{tr}\!\left(AB(AB - BA)^k\right) - \operatorname{tr}\!\left(B(AB - BA)^k A\right) \\
&= \operatorname{tr}\!\left(AB(AB - BA)^k\right) - \operatorname{tr}\!\left(AB(AB - BA)^k\right) = 0;
\end{aligned}$$

trong đó ta đã sử dụng tính chất tuần hoàn của vết. Vì $$\operatorname{tr}\!\left((AB - BA)^k\right) = 0$$ với mọi số nguyên dương $$k$$, suy ra $$AB - BA$$ là ma trận lũy linh, điều phải chứng minh. $$\triangle$$

## 9.4 Bài tập

**Bài 9.1.** *Cho $$P$$ là một ma trận vuông có tính chất tổng các phần tử trên mỗi cột đều bằng $$1$$. Chứng minh rằng $$1$$ là một trị riêng của $$P$$.*

**Bài 9.2.** *Chứng minh rằng không tồn tại các ma trận vuông $$A$$ và $$B$$ thỏa mãn $$AB - BA = I$$.*

**Bài 9.3.** *Cho $$A$$ là một ma trận thực cỡ $$n \times n$$ thỏa mãn $$A^2 + I_n = 0$$. Tất cả các giá trị có thể có của $$\det(A)$$ là gì?*

**Bài 9.4.** *Cho $$A$$ là một ma trận thực cỡ $$n \times n$$ với $$n$$ lẻ. Ma trận $$A - A^\top$$ có thể khả nghịch không?*

**Bài 9.5.** *Một ma trận thực $$A$$ cỡ $$3 \times 3$$ thỏa mãn*

$$A^2 = \begin{pmatrix} 4 & 4 & 0 \\ 0 & 4 & 0 \\ 0 & 0 & 1 \end{pmatrix}.$$

*Tìm tất cả các giá trị có thể có của $$\operatorname{tr}(A)$$.*

**Bài 9.6.** *Cho $$A$$ là một ma trận vuông có tính chất $$\operatorname{tr}(X) = 0 \implies \operatorname{tr}(AX) = 0$$. Chứng minh rằng $$A$$ là một ma trận đường chéo.*

**Bài 9.7.** *Cho $$a, b, p_1, \dots, p_n$$ là các số thực với $$a \neq b$$. Đặt*

$$f(x) = (p_1 - x) \cdots (p_n - x).$$

*Chứng minh rằng*

$$\det \begin{pmatrix} p_1 & a & \cdots & a & a \\ b & p_2 & \cdots & a & a \\ \vdots & \vdots & \ddots & \vdots & \vdots \\ b & b & \cdots & p_{n-1} & a \\ b & b & \cdots & b & p_n \end{pmatrix} = \frac{bf(a) - af(b)}{b - a}.$$

**Bài 9.8.** *Cho $$A$$ là một ma trận thực cỡ $$n \times n$$ có tính chất $$a_{ii} = 1$$ và $$a_{ij} + a_{ji} = 1$$ với mọi $$1 \leqslant i, j \leqslant n$$. Chứng minh rằng $$\det(A) > 0$$.*

**Bài 9.9. (*)** *Với mỗi số có $$n^2$$ chữ số, ta ký hiệu $$f(m)$$ là định thức của ma trận thu được bằng cách viết các chữ số của $$m$$ theo thứ tự dọc theo các hàng. Chẳng hạn,*

$$f(8617) = \det \begin{pmatrix} 8 & 6 \\ 1 & 7 \end{pmatrix} = 50.$$

*Tính tổng các giá trị của $$f(m)$$ khi $$m$$ chạy qua tất cả các số nguyên dương có $$n^2$$ chữ số.*

**Bài 9.10. (*)** *Cho $$A$$ là ma trận cỡ $$n \times n$$ được xác định bởi $$a_{i,i+1} = a_{i+1,i} = i + 1$$ và $$a_{ii} = i^2 + 1$$ với mọi $$1 \leqslant i < n$$, và cuối cùng $$a_{nn} = n^2$$, các phần tử còn lại đều bằng $$0$$. Tính $$\det(A)$$.*

**Bài 9.11. (*)** *Cho $$A, B$$ là các ma trận thực cỡ $$n \times n$$. Ký hiệu $$A_k$$ là ma trận $$A$$ sau khi thay cột thứ nhất của $$A$$ bởi cột thứ $$k$$ của $$B$$, và định nghĩa $$B_k$$ tương tự. Chứng minh rằng*

$$\det(AB) = \sum_{k=1}^n \det(A_k B_k).$$

## 9.5 Các bài toán IMC

**Bài 9.12. (1994)** *Cho $$\alpha \in \mathbb{R}^\times$$ và $$A, B$$ là các ma trận thực cỡ $$n \times n$$ thỏa mãn tính chất $$AB - BA = \alpha A$$. Chứng minh rằng với mọi $$k \geqslant 1$$, ta có $$A^k B - B A^k = \alpha k A^k$$ và dùng điều này để chứng minh $$A$$ là ma trận lũy linh.*

**Bài 9.13. (1997)** *Cho $$M$$ là một ma trận khả nghịch cỡ $$2n \times 2n$$, được biểu diễn dưới dạng khối*

$$M = \begin{pmatrix} A & B \\ C & D \end{pmatrix} \quad \text{và} \quad M^{-1} = \begin{pmatrix} E & F \\ G & H \end{pmatrix}.$$

*Chứng minh rằng $$\det(M) \cdot \det(H) = \det(A)$$.*

**Bài 9.14. (1997)** *Cho $$f : \operatorname{Mat}_{n \times n}(\mathbb{R}) \to \mathbb{R}$$ là một ánh xạ tuyến tính. Chứng minh rằng tồn tại duy nhất một ma trận $$C$$ sao cho $$f(A) = \operatorname{tr}(AC)$$ với mọi $$A \in \operatorname{Mat}_{n \times n}(\mathbb{R})$$. Chứng minh rằng nếu hơn nữa $$f(AB) = f(BA)$$ với mọi $$A, B \in \operatorname{Mat}_{n \times n}(\mathbb{R})$$, thì $$f(A) = \lambda \cdot \operatorname{tr}(A)$$ với mọi $$A \in \operatorname{Mat}_{n \times n}(\mathbb{R})$$.*

**Bài 9.15. (1999)** *Chứng minh rằng với mọi số nguyên dương $$n$$, tồn tại một ma trận thực $$A$$ cỡ $$n \times n$$ thỏa mãn $$A^3 = A + I_n$$. Chứng minh rằng mọi ma trận như vậy đều phải thỏa mãn $$\det(A) > 0$$.*

**Bài 9.16. (2000)** *Cho $$A$$ và $$B$$ là hai ma trận vuông cùng cỡ và giả sử $$\operatorname{rk}(AB - BA) = 1$$. Chứng minh rằng $$(AB - BA)^2 = 0$$.*

**Bài 9.17. (2002)** *Cho $$A$$ là ma trận cỡ $$n \times n$$ được xác định bởi $$a_{ij} = (-1)^{i+j}$$ nếu $$i \neq j$$, và $$a_{ii} = 2$$ với mọi $$1 \leqslant i, j \leqslant n$$. Tính $$\det(A)$$.*

**Bài 9.18. (2003)** *Cho $$A$$ là một ma trận cỡ $$n \times n$$ thỏa mãn phương trình $$3A^3 = A^2 + A + I_n$$. Chứng minh rằng dãy $$A^k$$ hội tụ đến một ma trận lũy đẳng (idempotent).*

**Bài 9.19. (2005)** *Cho trước $$n \geqslant 1$$, tìm số chiều lớn nhất có thể của một không gian con $$V$$ của không gian tất cả các ma trận thực cỡ $$n \times n$$ có tính chất $$\operatorname{tr}(AB) = 0$$ với mọi $$A, B \in V$$.*

**Bài 9.20. (2007)** *Có tồn tại các ma trận thực $$A, B, C$$ cỡ $$2 \times 2$$ sao cho*

$$\det(xA + yB + zC) = x^2 + y^2 + z^2 \quad \text{với mọi } x, y, z \in \mathbb{R}?$$

**Bài 9.21. (2007)** *Cho $$n > 1$$ là một số nguyên dương lẻ và $$A$$ là ma trận được định nghĩa bởi $$a_{ii} = 2$$ và $$a_{ij} = 2$$ nếu $$i - j \equiv \pm 2 \pmod{n}$$, các phần tử khác đều bằng $$0$$. Tính $$\det(A)$$.*

**Bài 9.22. (2008)(*)** *Cho $$n$$ là một số nguyên dương và xét ma trận $$A$$ được xác định bởi $$a_{ij} = 1$$ nếu $$i + j$$ là số nguyên tố và $$a_{ij} = 0$$ trong trường hợp ngược lại. Chứng minh rằng $$\lvert \det(A) \rvert$$ là một số chính phương.*

**Bài 9.23. (2013)** *Cho $$A$$ và $$B$$ là hai ma trận thực đối xứng mà tất cả các trị riêng đều lớn hơn hẳn $$1$$. Cho $$\lambda$$ là một trị riêng của $$AB$$. Chứng minh rằng $$\lvert \lambda \rvert > 1$$.*

**Bài 9.24. (2014)** *Tìm tất cả các cặp số thực $$(a, b)$$ sao cho tồn tại duy nhất một ma trận thực đối xứng $$M$$ cỡ $$2 \times 2$$ thỏa mãn $$\operatorname{tr}(M) = a$$ và $$\det(M) = b$$.*

**Bài 9.25. (2014)** *Cho $$A$$ là một ma trận thực đối xứng với các trị riêng $$\lambda_1, \dots, \lambda_n$$. Chứng minh rằng*

$$\sum_{1 \leqslant i < j \leqslant n} a_{ii} a_{jj} \geqslant \sum_{1 \leqslant i < j \leqslant n} \lambda_i \lambda_j.$$

*Khi nào đẳng thức xảy ra?*

**Bài 9.26. (2015)** *Cho $$n \geqslant 2$$ và $$A, B$$ là các ma trận thực cỡ $$n \times n$$ thỏa mãn phương trình $$A^{-1} + B^{-1} = (A + B)^{-1}$$. Chứng minh rằng $$\det(A) = \det(B)$$. Kết luận tương tự có còn đúng nếu $$A$$ và $$B$$ được phép là các ma trận phức hay không?*

**Bài 9.27. (2017)** *Những số phức nào có thể xuất hiện làm trị riêng của một ma trận vuông thực $$A$$ thỏa mãn $$A^2 = A^\top$$?*

**Bài 9.28. (2020)** *Cho $$A$$ và $$B$$ là các ma trận thực cỡ $$n \times n$$ sao cho $$\operatorname{rk}(AB - BA + I) = 1$$. Chứng minh rằng $$\operatorname{tr}(ABAB) - \operatorname{tr}(A^2 B^2) = n(n - 1)/2$$.*

**Bài 9.29. (2021)** *Cho $$A$$ là một ma trận vuông thực có tính chất với mọi $$m \geqslant 1$$, tồn tại một ma trận thực đối xứng $$B$$ sao cho $$2021B = A^m + B^2$$. Chứng minh rằng $$\lvert \det(A) \rvert \leqslant 1$$.*

**Bài 9.30. (2022)** *Cho $$n$$ là một số nguyên dương. Tìm tất cả các ma trận thực $$A$$ cỡ $$n \times n$$ chỉ có các trị riêng thực thỏa mãn $$A + A^k = A^\top$$ với một số nguyên $$k \geqslant n$$ nào đó.*

**Bài 9.31. (2024)** *Ivan viết ma trận $$\begin{pmatrix} 2 & 3 \\ 2 & 4 \end{pmatrix}$$ lên bảng. Sau đó anh ấy thực hiện phép biến đổi sau nhiều lần:*

- *chọn một hàng hoặc một cột của ma trận, và*
- *nhân hoặc chia từng phần tử tương ứng của hàng hoặc cột đã chọn với hàng hoặc cột còn lại.*

*Liệu Ivan có thể thu được ma trận $$\begin{pmatrix} 2 & 4 \\ 2 & 3 \end{pmatrix}$$ sau hữu hạn bước hay không?*

</article>
