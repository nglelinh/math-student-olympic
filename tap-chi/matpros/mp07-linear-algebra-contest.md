---
layout: smo_article
title: "Cuộc thi giải toán Đại số tuyến tính"
title_ru: "Конкурс задач по линейной алгебре"
authors: "Ban biên tập (các bài toán của E. B. Vinberg)"
issue: 7
year: 2003
pages: "175–176"
article_slug: "mp07-linear-algebra-contest"
lang: vi
permalink: /tap-chi/matpros/mp07-linear-algebra-contest/
---

## Giới thiệu cuộc thi

Phần lớn các bài toán trong cuộc thi này từng được **E. B. Vinberg** đề xuất cho sinh viên Đại học Độc lập Moscow (NMU) vào mùa xuân năm 1993. Cuộc thi do tạp chí *Математическое просвещение* (loạt 3, số 7, năm 2003, trang 175–176) tổ chức dành cho học sinh phổ thông và sinh viên năm thứ nhất, với hạn nộp bài là ngày 1 tháng 5 năm 2003; ban giám khảo ưu tiên các lời giải đơn giản và đẹp nhất. Nguồn: [MCCME PDF](https://old.mccme.ru/free-books/matpros/articles/%D0%9C%D0%9F-7/mp-07-lin.pdf).

## Đề bài

<div class="textbook-statement" markdown="1">
**Bài 1.** Chứng minh rằng mọi hình nón lồi ngũ diện (năm mặt) trong không gian Euclid ba chiều đều có thể biến đổi bằng một phép biến đổi tuyến tính về dạng sao cho mỗi cạnh đều vuông góc với mặt đối diện.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Hãy chỉ ra một danh sách hữu hạn các bộ ba không gian con của không gian $$K^n$$ có tính chất sau: với mọi không gian $$n$$ chiều $$V$$ trên trường $$K$$ và mọi bộ ba không gian con $$V_1, V_2, V_3$$ của $$V$$, luôn tồn tại một đẳng cấu tuyến tính $$V \to K^n$$ biến $$V_1, V_2, V_3$$ thành các không gian con của một trong các bộ ba đã chỉ ra.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Chứng minh rằng không tồn tại nhiều hơn $$\left\lfloor \frac{n^2}{4} \right\rfloor + 1$$ ma trận vuông cấp $$n$$ độc lập tuyến tính và đôi một giao hoán với nhau.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Một hàm hai biến thực $$f(x, y)$$ là một đa thức theo $$x$$ với mọi $$y$$ cố định, và là một đa thức theo $$y$$ với mọi $$x$$ cố định. Chứng minh rằng $$f$$ là một đa thức hai biến.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Cho $$\mathbf{A}$$ là một toán tử tuyến tính trên không gian Hermite $$V$$ sao cho các phần tử ma trận của toán tử $$(\exp t\mathbf{A}^*)(\exp t\mathbf{A})$$ đều là đa thức theo biến thực $$t$$. Chứng minh rằng không gian $$V$$ có thể phân tích thành tổng trực giao của hai không gian con $$\mathbf{A}$$-bất biến $$U$$ và $$W$$ sao cho toán tử thu hẹp $$\mathbf{A}\vert_U$$ lũy linh còn $$\mathbf{A}\vert_W$$ phản Hermite.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$\alpha$$ và $$\beta$$ là hai phép dời hình của không gian Euclid $$n$$ chiều thỏa mãn $$\alpha^3 = \beta^3 = (\alpha\beta)^2 = \mathrm{id}$$. Chứng minh rằng $$\alpha$$ và $$\beta$$ có chung một đường thẳng bất biến. *(Ghi chú: bản in gốc thiếu dấu bằng giữa $$\alpha^3$$ và $$\beta^3$$.)*
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Ta gọi một bộ ba $$(A, B, C)$$ các ma trận vuông cấp $$3$$ là *suy biến tuyệt đối* nếu mọi tổ hợp tuyến tính của chúng đều suy biến. Chứng minh rằng bằng một phép biến đổi dạng
$$(A, B, C) \mapsto (UAV,\, UBV,\, UCV),$$
trong đó $$U$$ và $$V$$ là các ma trận không suy biến, mọi bộ ba suy biến tuyệt đối đều có thể đưa về dạng thỏa mãn một trong các điều kiện sau *(bản in gốc ghi «một trong ba điều kiện» rồi liệt kê 4 trường hợp)*:
1. cột đầu tiên của cả ba ma trận đều bằng không;
2. góc dưới bên trái kích thước $$2 \times 2$$ của cả ba ma trận đều bằng không;
3. hàng cuối cùng của cả ba ma trận đều bằng không;
4. cả ba ma trận đều phản đối xứng.
</div>

## Gợi ý và nhận xét (biên soạn bổ sung)

<details markdown="1">
<summary>Gợi ý định hướng cho 7 bài toán</summary>

1. **Bài 1:** Chuyển sang bài toán cực trị trên nhóm $$SL_3(\mathbb{R})$$ (hoặc sử dụng tính đối ngẫu xạ ảnh trên mặt cầu đơn vị $$S^2$$): xét hàm năng lượng gắn với các vectơ chỉ phương đơn vị của 5 cạnh hoặc 5 pháp tuyến của 5 mặt nón để tìm vị trí trực giao đối xứng.
2. **Bài 2:** Dàn môđun tự do sinh bởi 3 phần tử có đúng 28 phần tử; phân tích không gian $$V$$ thành tổng trực tiếp các thành phần bất khả phân của biểu diễn quiver kiểu $$D_4$$ (định lý Gabriel cho đồ thị Dynkin $$D_4$$ có hữu hạn biểu diễn bất khả phân).
3. **Bài 3 (Định lý Schur, 1905):** Chặn trên đạt được bởi đại số giao hoán sinh bởi $$I$$ và các ma trận khối $$\begin{pmatrix} 0 & B \\ 0 & 0 \end{pmatrix}$$ với $$B$$ cỡ $$\lfloor n/2 \rfloor \times \lceil n/2 \rceil$$.
4. **Bài 4 (Định lý Carroll–Baire):** Đặt $$A_d = \{y \in \mathbb{R} \colon \deg_x f(\cdot, y) \leq d\}$$. Vì $$\mathbb{R} = \bigcup_{d=0}^{\infty} A_d$$ không đếm được nên tồn tại $$A_d$$ không đếm được; dùng nội suy Lagrange trên $$d + 1$$ giá trị của $$x$$ rồi đối chiếu bậc theo $$y$$.
5. **Bài 5:** Xét hàm đa thức $$p_v(t) = \langle e^{t\mathbf{A}} v, e^{t\mathbf{A}} v \rangle$$ với mọi $$v \in V$$. Nếu $$\mathbf{A}$$ có giá trị riêng $$\lambda$$ với $$\operatorname{Re}\lambda \neq 0$$ thì $$p_v(t)$$ tăng hoặc giảm hàm mũ theo $$t$$, mâu thuẫn. Vậy mọi giá trị riêng của $$\mathbf{A}$$ đều thuần ảo hoặc bằng $$0$$; phân tích theo không gian riêng suy rộng ứng với $$\lambda = 0$$ (lũy linh) và phần còn lại (chỉ có khối Jordan cấp $$1$$ và trực giao với nhau nhờ tính bị chặn đa thức, tức phản Hermite).
6. **Bài 6:** Nhóm $$G = \langle \alpha, \beta \rangle$$ là nhóm thương của nhóm thay phiên $$A_4$$ (cấp $$12$$). Mọi nhóm hữu hạn các phép dời hình đều có một điểm bất động chung (trọng tâm một quỹ đạo), đưa bài toán về biểu diễn trực giao của $$A_4$$ trên $$\mathbb{R}^n$$; mọi biểu diễn bất khả phân thực của $$A_4$$ có bậc $$1$$ hoặc $$3$$, và ta kiểm tra sự tồn tại đường thẳng bất biến (hoặc mặt phẳng/trục chung).
7. **Bài 7 (Phân loại không gian ma trận suy biến cấp 3 — Atkinson–Lloyd / Meshulam):** Các trường hợp 1, 2, 3 tương ứng với các không gian nén (compression spaces), còn trường hợp 4 là không gian ba chiều các ma trận phản đối xứng cấp $$3$$.

</details>
