---
layout: page
title: "Chương 6: Tổ hợp I (Bài toán đếm) — Tài liệu ôn luyện IMC"
lang: vi
permalink: /tuyen-tap/imc-training/ch06-combinatorics-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">Tài liệu ôn luyện IMC</a> / <strong>Chương 6: Tổ hợp I</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chương 6 &middot; Trang 47–54
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Tổ hợp là một trong những chủ đề xuất hiện nhiều nhất trong các kỳ thi như IMO, và IMC cũng thường xuyên đưa ra những bài toán đếm thú vị hay các trò chơi toán học độc đáo. Chương này có rất ít lý thuyết; phần lớn các kỹ thuật đều hoàn toàn sơ cấp theo đúng tinh thần của tổ hợp, nhưng không vì thế mà ta đánh giá thấp chiều sâu, sự phong phú và độ phức tạp của lĩnh vực đầy thách thức này.

## 6.1 Các kỹ thuật đếm cơ bản

Nhiều bài toán tổ hợp đơn giản chỉ là đếm số cách thực hiện một việc nào đó, hoặc đếm số đối tượng thỏa mãn một tập hợp tính chất cho trước. Có nhiều kỹ thuật khác nhau để tiếp cận loại bài toán này; dưới đây là một vài gợi ý hữu ích khi giải các bài tập:

- Luôn thử làm bài toán dễ quản lý hơn bằng cách thay các giá trị nhỏ của tham số. Điều này giúp ta thử nghiệm và thường rất hữu ích để dự đoán kết quả hoặc hiểu sâu bản chất bài toán.
- Nếu bài toán tổ hợp phụ thuộc vào một số $$n \in \mathbb{N}$$, phép quy nạp thường là một hướng đi tự nhiên. Ý tưởng này đặc biệt mạnh nếu với $$k < n$$, kết luận cho $$k$$ mang lại thông tin về trường hợp $$n$$.
- Đôi khi việc đếm cùng một tập hợp theo hai cách khác nhau (đếm bằng hai cách) đem lại thông tin quý giá. Nhắc lại bổ đề bắt tay: trong một nhóm gồm $$n$$ người, một số cặp người bắt tay nhau, thì số người có số cái bắt tay lẻ phải là số chẵn. Thật vậy, điều này tương đương với việc tổng số lượt bắt tay (tính từ từng người) là chẵn; đếm theo từng cái bắt tay ta thu được cùng kết quả và suy ra điều phải chứng minh.
- Tìm kiếm song ánh thường rất hữu hiệu. Để chứng minh tập $$S$$ có lực lượng chẵn, ta có thể chỉ ra một phép đối hợp $$S \to S$$ không có điểm bất động, hoặc phân hoạch $$S$$ thành các tập con rời nhau $$A, B$$ có song ánh $$A \to B$$. Ngoài ra, một song ánh từ $$S$$ sang tập $$S'$$ gồm các đối tượng có định nghĩa khác đôi khi giúp việc đếm trở nên dễ dàng hơn nhiều.

## 6.2 Các kỹ thuật đếm nâng cao

Việc sử dụng thành thạo các hệ số nhị thức là rất quan trọng; hai tính chất cốt lõi nhất cần ghi nhớ là

$$\binom{n}{k} = \binom{n-1}{k} + \binom{n-1}{k-1} \qquad \text{và} \qquad (x + y)^n = \sum_{k=0}^{n} \binom{n}{k} x^k y^{n-k}.$$

Kết quả sau đây thường được gọi một cách thân mật là *nguyên lý trứng Phục sinh* (hay bài toán chia kẹo Euler).

**Mệnh đề 6.1.** *Xét một tập gồm $$n$$ quả trứng giống nhau. Ta muốn tô màu mỗi quả trứng bằng một trong $$k$$ màu khác nhau. Khi đó số tổ hợp màu khác nhau có thể tạo ra là*

$$\binom{n + k - 1}{k - 1}.$$

Đôi khi cách tự nhiên nhất để đếm một đại lượng là xây dựng nó từ các trường hợp nhỏ hơn, dẫn đến một *hệ thức truy hồi*. Không phải hệ thức truy hồi nào cũng giải được dưới dạng công thức đóng, nhưng trong trường hợp đặc biệt là hệ thức truy hồi tuyến tính, ta luôn có thể tìm được công thức đóng.

**Mệnh đề 6.2.** *Nếu dãy số $$(a_n)$$ được xác định bởi các giá trị ban đầu $$a_1, \dots, a_m$$ và*

$$a_n = c_1 a_{n-1} + \dots + c_m a_{n-m} \qquad \text{với mọi } n > m,$$

*hãy xét đa thức đặc trưng*

$$f(X) = X^m - c_1 X^{m-1} - \dots - c_m.$$

*Gọi $$\lambda_1, \dots, \lambda_m \in \mathbb{C}$$ là các nghiệm của $$f$$ và giả sử chúng đôi một phân biệt. Khi đó tồn tại duy nhất các hằng số $$C_1, \dots, C_m \in \mathbb{C}$$ sao cho*

$$a_n = C_1 \lambda_1^n + \dots + C_m \lambda_m^n \qquad \text{với mọi } n \geqslant 1.$$

Thông thường, ta áp dụng kết quả này cho các hệ thức truy hồi hai bước. Môđun lớn nhất trong các nghiệm quyết định tốc độ tăng của dãy số, và ngay cả với dãy số thực, một số $$\lambda_i$$ vẫn có thể là số phức. Kết quả này vẫn rất hữu ích ngay cả khi các $$\lambda_i$$ là số nguyên: chẳng hạn dãy

$$a_n = 5a_{n-1} - 6a_{n-2} \qquad \text{với } a_0 = 0 \text{ và } a_1 = 1$$

bắt đầu bằng $$0, 1, 5, 19, 65, \dots$$, rất khó đoán ra công thức tổng quát $$a_n = 3^n - 2^n$$ bằng mắt thường, nhưng mệnh đề trên cho kết quả ngay lập tức.

---

## 6.3 Ví dụ minh họa

**Ví dụ 6.3 (IMC 2012).** Với mỗi số nguyên dương $$n$$, gọi $$p(n)$$ là số cách khác nhau để viết $$n$$ thành tổng các số nguyên dương. Ví dụ, do

$$4 = 3 + 1 = 2 + 2 = 2 + 1 + 1 = 1 + 1 + 1 + 1,$$

ta có $$p(4) = 5$$. Chứng minh rằng với mọi $$n \geqslant 2$$, số cách viết $$n$$ thành tổng các số nguyên đều lớn hơn hẳn $$1$$ bằng đúng $$p(n) - p(n - 1)$$.

*Lời giải.* Gọi $$P_n$$ là tập các phân hoạch của $$n$$ thành tổng các số nguyên dương, và $$S_n$$ là tập các phân hoạch không chứa số $$1$$. Ta xây dựng một song ánh $$P_n \to P_{n-1} \cup S_n$$, từ đó suy ra ngay điều phải chứng minh. Thật vậy, mỗi phân hoạch trong $$P_n$$ hoặc có chứa số $$1$$, hoặc không. Trong trường hợp thứ nhất, ta bỏ một số $$1$$ đi để thu được một phần tử thuộc $$P_{n-1}$$. Trong trường hợp thứ hai, theo định nghĩa phân hoạch đó thuộc $$S_n$$. Ánh xạ ngược hoàn toàn hiển nhiên: thêm lại một số $$1$$ vào phần tử thuộc $$P_{n-1}$$, và giữ nguyên phần tử thuộc $$S_n$$. Song ánh đã được thiết lập. $$\triangle$$

**Ví dụ 6.4 (IMC 2022).** Ta tô tất cả các cạnh và đường chéo của một đa giác đều $$P$$ có $$43$$ đỉnh bằng màu đỏ hoặc xanh sao cho mỗi đỉnh là đầu mút của $$20$$ đoạn thẳng đỏ và $$22$$ đoạn thẳng xanh. Một tam giác tạo bởi các đỉnh của $$P$$ được gọi là *đơn sắc* nếu cả ba cạnh của nó có cùng màu. Giả sử có $$2022$$ tam giác xanh đơn sắc. Hỏi có bao nhiêu tam giác đỏ đơn sắc?

*Lời giải.* Gọi một *góc* là tập gồm hai cạnh phân biệt của $$K_{43}$$ có chung một đỉnh. Ta nhận thấy một tam giác đơn sắc luôn chứa $$3$$ góc đơn sắc, còn một tam giác không đơn sắc luôn chứa $$1$$ góc đơn sắc và $$2$$ góc khác màu. Do đó ta xét đại lượng $$2M - P$$, với $$M$$ là số góc đơn sắc và $$P$$ là số góc khác màu. Vì mỗi góc nằm trong duy nhất một tam giác, ta có thể cộng đóng góp theo từng tam giác của $$K_{43}$$. Tam giác không đơn sắc đóng góp $$0$$, còn tam giác đơn sắc đóng góp $$6$$. Vậy

$$2M - P = 6 \#\{\text{tam giác đơn sắc}\}.$$

Xét một đỉnh $$v$$ bất kỳ. Gọi $$M_v$$ là số góc đơn sắc có đỉnh giữa là $$v$$ và $$P_v$$ là số góc khác màu có đỉnh giữa là $$v$$. Ta có

$$M_v = \frac{20 \cdot 19}{2} + \frac{22 \cdot 21}{2} = 421 \qquad \text{và} \qquad P_v = 20 \cdot 22 = 440.$$

Nói cách khác, với mọi đỉnh $$v$$ ta có $$2M_v - P_v = 402$$. Cộng lại theo tất cả $$43$$ đỉnh, ta được

$$2M - P = 43 \cdot 402.$$

Suy ra có tất cả $$43 \cdot 402 / 6 = 43 \cdot 67 = 2881$$ tam giác đơn sắc. Vì có $$2022$$ tam giác xanh nên số tam giác đỏ đơn sắc là $$859$$. $$\triangle$$

---

## 6.4 Bài tập

**Bài 6.1.** Có bao nhiêu tập con của $$\{1, 2, \dots, n\}$$ có số phần tử là số chẵn?

**Bài 6.2.** Với $$n \geqslant 2$$, gọi $$T_n$$ là số tập con khác rỗng $$S$$ của $$\{1, 2, \dots, n\}$$ sao cho trung bình cộng các phần tử của $$S$$ là một số nguyên. Chứng minh rằng $$T_n + n$$ là số chẵn.

**Bài 6.3.** Có bao nhiêu cách viết $$2023$$ thành tổng của $$42$$ số nguyên không âm? Của $$42$$ số nguyên dương? Của $$42$$ số nguyên dương lẻ?

**Bài 6.4.** Một quân tốt đặt trên lưới ô vuông vô hạn. Mỗi bước quân tốt di chuyển sang một trong bốn ô kề cạnh với ô hiện tại. Cho $$n \geqslant 1$$, hỏi có bao nhiêu lộ trình gồm $$2n$$ bước đưa quân tốt quay trở về vị trí xuất phát?

**Bài 6.5.** Có bao nhiêu hoán vị của $$\{1, 2, \dots, n\}$$ sao cho mỗi số đều nhỏ hơn hoặc lớn hơn tất cả các số đứng trước nó?

**Bài 6.6.** Cho $$k, n, \ell \in \mathbb{N}$$. Có bao nhiêu tập con $$S$$ kích thước $$k$$ của $$\{1, 2, \dots, n\}$$ sao cho với mọi $$a, b \in S$$ ta có $$\lvert a - b \rvert > \ell$$?

**Bài 6.7.** Có bao nhiêu dãy nhị phân (chỉ gồm các chữ số $$0$$ và $$1$$) độ dài $$n$$ không chứa ba chữ số $$0$$ liên tiếp hay ba chữ số $$1$$ liên tiếp nào?

**Bài 6.8.** Cho $$n, k \in \mathbb{N}$$. Hãy tính

$$\sum_{j=0}^{k} \binom{k}{j}^2 \binom{n + 2k - j}{2k}.$$

**Bài 6.9.** Một tập con $$S \subset \{1, 2, \dots, n\}$$ được gọi là *trung bình* (mediocre) nếu mỗi khi $$a, b \in S$$ và $$a + b$$ chẵn thì $$(a + b)/2 \in S$$. Gọi $$A(n)$$ là số tập con trung bình của $$\{1, 2, \dots, n\}$$. Tìm tất cả $$n \geqslant 1$$ sao cho $$A(n + 2) + A(n) = 2A(n + 1) + 1$$.

**Bài 6.10.** Một nhóm gồm $$2n$$ sinh viên có chiều cao đôi một khác nhau cần chụp ảnh. Họ xếp thành hai hàng ngang, mỗi hàng $$n$$ người sao cho trong mỗi hàng, chiều cao tăng dần từ trái sang phải, và mỗi người ở hàng sau đều cao hơn người đứng ngay trước mình. Hỏi có bao nhiêu cách xếp hàng?

**Bài 6.11.** Xét dãy số $$(c_n)$$ xác định bởi $$c_1 = 1$$, $$c_{2n} = c_n$$ và $$c_{2n+1} = (-1)^n c(n)$$. Hãy tính

$$\sum_{n=1}^{2023} c(n)c(n + 2).$$

**Bài 6.12.** Với mỗi số nguyên dương $$n$$, gọi $$C(n)$$ là số cách viết $$n$$ thành tổng không tăng của các lũy thừa của $$2$$ sao cho mỗi lũy thừa được dùng không quá ba lần. Tìm $$C(n)$$.

**Bài 6.13.** Một quân xe di chuyển trên bàn cờ kích thước $$n \times 3$$. Có bao nhiêu lộ trình để quân xe đi từ ô góc dưới bên trái đến ô góc dưới bên phải sao cho đi qua mỗi ô của bàn cờ đúng một lần?

**Bài 6.14.** Một tập hợp số hữu hạn được gọi là *ích kỷ* nếu nó chứa chính số phần tử của nó. Tìm số tập con ích kỷ của $$\{1, 2, \dots, n\}$$ không chứa bất kỳ tập con ích kỷ nào khác.

**Bài 6.15.** Một *đường Dyck* độ dài $$n$$ là đường đi gồm các bước $$(1, 1)$$ và $$(1, -1)$$, bắt đầu tại $$(0, 0)$$, kết thúc tại $$(2n, 0)$$ và không bao giờ cắt xuống dưới trục $$x$$. Một *lượt quay về* (return) là một dãy cực đại các bước cùng hướng kết thúc trên trục $$x$$. Chứng minh rằng tồn tại một song ánh giữa các đường Dyck độ dài $$n$$ không có lượt quay về độ dài chẵn và các đường Dyck độ dài $$n - 1$$.

**Bài 6.16.** Với mỗi từ $$W$$ chỉ gồm hai chữ cái $$A$$ và $$B$$, gọi $$\Delta(W)$$ là hiệu giữa số chữ $$A$$ và số chữ $$B$$ trong $$W$$. Ta gọi $$W$$ là *cân bằng* nếu với mọi từ con liên tiếp $$W'$$ của $$W$$, ta có $$\Delta(W') \leqslant 2$$. Tìm số từ cân bằng độ dài $$n$$.

**Bài 6.17.** Với các số nguyên dương $$n, m$$, gọi $$f(n, m)$$ là số bộ $$n$$ số nguyên $$(x_1, \dots, x_n)$$ sao cho $$\lvert x_1 \rvert + \dots + \lvert x_n \rvert \leqslant m$$. Chứng minh rằng $$f(n, m) = f(m, n)$$.

**Bài 6.18.** Cho các số nguyên dương $$k < n$$. Chứng minh rằng số cách viết $$n$$ thành tổng của đúng $$k$$ số nguyên dương bằng số cách viết $$n$$ thành tổng các số nguyên dương sao cho số lớn nhất trong tổng bằng $$k$$.

**Bài 6.19.** Cho các số nguyên dương $$k < n$$. Tìm số tập con kích thước $$k$$ của $$\{1, 2, \dots, n\}$$ không chứa hai số nguyên liên tiếp nào.

**Bài 6.20. (∗)** Cho $$n \geqslant 3$$ và một đường tròn có $$n + 1$$ điểm đánh dấu, trong đó có một điểm đặc biệt. Ta gán song ánh các nhãn từ $$\{0, 1, \dots, n\}$$ cho các điểm sao cho điểm đặc biệt mang nhãn $$0$$. Cách gán nhãn được gọi là *đẹp* nếu với mọi $$0 \leqslant a < b < c < d \leqslant n$$ thỏa mãn $$a + d = b + c$$, dây cung nối hai điểm nhãn $$a, d$$ không cắt dây cung nối hai điểm nhãn $$b, c$$. Gọi $$M$$ là số cách gán nhãn đẹp và $$N$$ là số cặp có thứ tự $$(x, y)$$ với $$x, y > 0$$, $$\gcd(x, y) = 1$$ và $$x + y \leqslant n$$. Chứng minh rằng $$M = N + 1$$.

**Bài 6.21. (∗)** Gọi $$P$$ là tập các đường đi từ $$(0, 0)$$ đến $$(n, n)$$ chỉ gồm các bước độ dài $$1$$ đi lên hoặc sang phải. Với mỗi đường $$p \in P$$, gọi $$a(p)$$ là số điểm trên $$p$$ có dạng $$(i, i)$$ với $$0 \leqslant i \leqslant n$$. Hãy tính

$$\sum_{p \in P} a(p).$$

**Bài 6.22. (∗)** Cho $$S$$ là một tập hữu hạn gồm $$m$$ phần tử. Với mỗi hàm $$f : S \to S$$, ký hiệu $$f^n$$ là hợp $$n$$ lần của $$f$$ với chính nó. Ta gọi $$f$$ là *nhàm chán* nếu tồn tại $$n \geqslant 1$$ sao cho $$f^n = f^{n+1}$$. Tìm số hàm nhàm chán.

**Bài 6.23. (∗)** Với mỗi số nguyên dương $$n$$, gọi $$p(n)$$ là tập các phân hoạch của $$n$$ thành tổng các số nguyên dương. Với mỗi phân hoạch $$\pi \in p(n)$$, gọi $$S(\pi)$$ là số số hạng xuất hiện trong $$\pi$$. Chứng minh rằng $$\sum_{\pi \in p(n)} S(\pi) = \#p(n - 2)$$.

**Bài 6.24. (∗)** Chứng minh rằng số phân hoạch của $$n$$ bằng số phân hoạch của $$2n$$ thành đúng $$n$$ phần.

**Bài 6.25. (∗)** Chứng minh rằng số cách viết $$n$$ thành tổng các số nguyên dương phân biệt bằng số cách viết $$n$$ thành tổng các số nguyên dương lẻ.

**Bài 6.26. (∗)** Gọi $$p(n)$$ là số phân hoạch của $$n$$. Chứng minh rằng với $$n \geqslant 2$$, ta có $$p(n) \geqslant 2p(n - 1) + p(n - 2)$$.

**Bài 6.27. (∗)** Với mỗi số nguyên dương $$n$$, gọi $$p(n)$$ là tập các phân hoạch của $$n$$ thành tổng các số nguyên dương. Với mỗi phân hoạch $$\pi \in p(n)$$, gọi $$f(\pi)$$ là số chữ số $$1$$ xuất hiện trong $$\pi$$ và $$g(\pi)$$ là số số hạng phân biệt trong $$\pi$$. Chứng minh rằng

$$\sum_{\pi \in p(n)} f(\pi) = \sum_{\pi \in p(n)} g(\pi).$$

**Bài 6.28. (∗)** Một *phân hoạch hoàn hảo* của $$n \in \mathbb{N}$$ là một dãy $$a_1 \geqslant \dots \geqslant a_k$$ sao cho $$\sum_i a_i = n$$ và mọi $$1 \leqslant m \leqslant n$$ đều có thể viết một cách duy nhất thành tổng của một số phần tử $$a_i$$ (hai $$a_i$$ bằng nhau được xem là không phân biệt). Một *phân tích nhân tử có thứ tự* của $$n \in \mathbb{N}$$ là một bộ có thứ tự các số nguyên dương lớn hơn $$1$$ có tích bằng $$n$$. Chứng minh rằng số phân hoạch hoàn hảo của $$n$$ bằng số phân tích nhân tử có thứ tự của $$n + 1$$.

**Bài 6.29. (∗)** Một tam giác đều cạnh $$n$$ được chia thành $$n^2$$ tam giác đều nhỏ cạnh $$1$$ theo cách tự nhiên. Tìm số hình bình hành có thể vẽ trên lưới này.

**Bài 6.30. (∗)** Với $$n \in \mathbb{N}$$, gọi $$\pi(n)$$ là số tập hợp các số nguyên dương có tổng bằng $$n$$. Gọi $$\pi_2(n)$$ là số tập hợp như vậy có chứa ít nhất một lũy thừa của $$2$$ (ở đây ta xem $$1$$ là một lũy thừa của $$2$$). Chứng minh rằng $$\pi_2(n + 1) = \pi(n)$$.

**Bài 6.31. (∗)** Gọi $$a_n$$ là số dãy nhị phân độ dài $$n$$ không có ba phần tử liên tiếp nào bằng $$0, 1, 0$$. Gọi $$b_n$$ là số dãy nhị phân độ dài $$n$$ không có bốn phần tử liên tiếp nào bằng $$0, 0, 1, 1$$ hoặc $$1, 1, 0, 0$$. Chứng minh rằng $$b_{n+1} = 2a_n$$.

**Bài 6.32. (∗)** Cho số nguyên dương $$n$$. Mỗi điểm $$(x, y) \in \mathbb{Z}_{\geqslant 0}^2$$ với $$x + y \leqslant n$$ được tô đỏ hoặc xanh sao cho nếu $$(x, y)$$ đỏ thì mọi $$(x', y')$$ với $$x' \leqslant x$$ và $$y' \leqslant y$$ cũng đỏ. Gọi $$A$$ là số cách chọn $$n$$ điểm xanh có hoành độ phân biệt và $$B$$ là số cách chọn $$n$$ điểm xanh có tung độ phân biệt. Chứng minh rằng $$A = B$$.

**Bài 6.33. (∗)** Cho các số nguyên dương $$k \geqslant n$$ với $$k + n$$ chẵn. Xét một hàng gồm $$2n$$ bóng đèn ban đầu đều tắt. Mỗi bước ta bật/tắt công tắc của đúng một bóng đèn. Gọi $$N$$ là số dãy $$k$$ bước kết thúc ở trạng thái $$n$$ đèn đầu bật và $$n$$ đèn sau tắt. Gọi $$M$$ là số dãy $$k$$ bước kết thúc ở trạng thái $$n$$ đèn đầu bật và $$n$$ đèn sau không bị đụng tới lần nào. Tìm giá trị của $$N/M$$.

---

## 6.5 Các bài toán IMC

**Bài 6.34. (1998)** Tìm số hàm số $$f : \{1, 2, \dots, n\} \to \{1, 2, \dots, n\}$$ sao cho $$f(k) \leqslant f(k + 1)$$ và $$f(k) = f(f(k + 1))$$ với mọi $$1 \leqslant k \leqslant n - 1$$.

**Bài 6.35. (1999)** Ta gieo một con xúc xắc cân đối $$n$$ lần. Tính xác suất để tổng các mặt xuất hiện chia hết cho $$5$$.

**Bài 6.36. (2002)** Cho số nguyên dương $$n$$, đặt $$a_k = 1/\binom{n}{k}$$ và $$b_k = 2^{k-n}$$ với mọi $$1 \leqslant k \leqslant n$$. Chứng minh rằng

$$\frac{a_1 - b_1}{1} + \frac{a_2 - b_2}{2} + \dots + \frac{a_n - b_n}{n} = 0.$$

**Bài 6.37. (2002)** Với mỗi $$n \geqslant 1$$, đặt

$$a_n = \sum_{k=0}^{\infty} \frac{k^n}{k!} \qquad \text{và} \qquad b_n = \sum_{k=0}^{\infty} (-1)^k \frac{k^n}{k!}.$$

Chứng minh rằng $$a_n \cdot b_n$$ là một số nguyên.

**Bài 6.38. (2005)** Với mỗi số nguyên $$n \geqslant 3$$, gọi $$S_n$$ là tập các bộ $$n$$ số thuộc $$\{0, 1, 2\}$$. Gọi $$A_n$$ là tập con của $$S_n$$ gồm các bộ không có ba số hạng liên tiếp nào bằng nhau, và $$B_n$$ là tập con của $$S_n$$ gồm các bộ không có hai số $$0$$ liên tiếp. Chứng minh rằng $$\lvert A_{n+1} \rvert = 3\lvert B_n \rvert$$.

**Bài 6.39. (2013)(∗)** Xét một vòng cổ tròn gồm $$2013$$ hạt. Mỗi hạt được tô màu trắng hoặc xanh lá. Một cách tô được gọi là *tốt* nếu trong mọi $$21$$ hạt liên tiếp đều có ít nhất một hạt xanh lá. Chứng minh rằng số cách tô tốt là một số lẻ (hai cách tô khác nhau ở một số hạt nhưng có thể chuyển về nhau qua phép quay hoặc lật vẫn tính là hai cách khác nhau).

**Bài 6.40. (2014)(∗)** Cho đường gấp khúc khép kín $$A_1 A_2 \ldots A_{3n}$$ gồm $$3n$$ đoạn thẳng trong mặt phẳng Euclid. Giả sử không có ba đỉnh nào thẳng hàng và với mỗi $$1 \leqslant i \leqslant 3n$$, tam giác $$A_i A_{i+1} A_{i+2}$$ định hướng ngược chiều kim đồng hồ và $$\angle A_i A_{i+1} A_{i+2} = 60^\circ$$ (quy ước $$A_{3n+1} = A_1$$, $$A_{3n+2} = A_2$$). Chứng minh rằng số giao điểm tự cắt của đường gấp khúc không vượt quá $$3n^2/2 - 2n + 1$$.

**Bài 6.41. (2015)** Xét tất cả $$26^{26}$$ từ độ dài $$26$$ lập từ bảng chữ cái Latin. Định nghĩa *trọng số* của một từ là $$1/(k + 1)$$, trong đó $$k$$ là số chữ cái không được dùng trong từ đó. Chứng minh rằng tổng trọng số của tất cả các từ bằng $$3^{75}$$.

**Bài 6.42. (2016)** Cho số nguyên dương $$k$$. Với mỗi số nguyên $$n \geqslant 0$$, gọi $$f(n)$$ là số nghiệm nguyên $$(x_1, \dots, x_k) \in \mathbb{Z}^k$$ của bất phương trình $$\lvert x_1 \rvert + \dots + \lvert x_k \rvert \leqslant n$$. Chứng minh rằng với mọi $$n \geqslant 1$$, ta có $$f(n - 1)f(n + 1) \leqslant f(n)^2$$.

**Bài 6.43. (2018)** Cho $$\Omega = \{(x, y, z) \in \mathbb{Z}^3 \mid y + 1 \geqslant x \geqslant y \geqslant z \geqslant 0\}$$. Một con ếch di chuyển giữa các điểm của $$\Omega$$ bằng các bước nhảy độ dài $$1$$. Với mỗi số nguyên dương $$n$$, tìm số đường đi để con ếch đến $$(n, n, n)$$ từ $$(0, 0, 0)$$ sau đúng $$3n$$ bước nhảy.

**Bài 6.44. (2019)** Cho $$x_1, \dots, x_n$$ là các số thực và $$S = \{1, 2, \dots, n\}$$. Với mọi $$I \subset S$$, đặt $$s(I) = \sum_{i \in I} x_i$$. Giả sử hàm $$I \mapsto s(I)$$ nhận ít nhất $$1.8^n$$ giá trị phân biệt khi $$I$$ chạy qua tất cả các tập con của $$S$$. Chứng minh rằng số tập con $$I \subset S$$ sao cho $$s(I) = 2019$$ không vượt quá $$1.7^n$$.

**Bài 6.45. (2020)** Cho số nguyên dương $$n$$. Tính số từ $$w$$ độ dài $$n$$ lập từ bảng chữ cái $$\{a, b, c, d\}$$ sao cho $$w$$ chứa số chẵn chữ $$a$$ và số chẵn chữ $$b$$.

**Bài 6.46. (2021)** Cho các số nguyên dương cố định $$n, k$$ và số nguyên $$a \geqslant 0$$. Chọn ngẫu nhiên đều một tập con $$X$$ gồm $$k$$ phần tử của $$\{1, 2, \dots, k + a\}$$, và độc lập với đó, chọn ngẫu nhiên đều một tập con $$Y$$ gồm $$n$$ phần tử của $$\{1, 2, \dots, k + n + a\}$$. Chứng minh rằng xác suất để $$\min(Y) > \max(X)$$ không phụ thuộc vào giá trị của $$a$$.

**Bài 6.47. (2022)** Cho $$p$$ là số nguyên tố. Một con bọ chét ở tại điểm $$0$$ trên trục số thực. Mỗi phút, nó có ba lựa chọn: đứng yên, sang trái $$1$$ đơn vị, hoặc sang phải $$1$$ đơn vị. Sau $$p - 1$$ phút, nó muốn quay lại vị trí $$0$$. Gọi $$f(p)$$ là số chiến lược để thực hiện điều đó. Tìm $$f(p) \bmod p$$.

**Bài 6.48. (2022)(∗)** Cho các số nguyên $$n, k \geqslant 3$$ và đường tròn $$S$$. Chọn ngẫu nhiên độc lập và đều $$n$$ điểm xanh và $$k$$ điểm đỏ trên $$S$$. Gọi $$F$$ là giao của bao lồi các điểm đỏ và bao lồi các điểm xanh. Gọi $$m$$ là số đỉnh của đa giác lồi $$F$$ (quy ước $$m = 0$$ nếu $$F$$ rỗng). Tính kỳ vọng của $$m$$.

**Bài 6.49. (2023)(∗)** Cố định các số nguyên dương $$n, k$$ với $$2 \leqslant k \leqslant n$$ và một tập $$M$$ gồm $$n$$ loại quả. Một hoán vị là một dãy $$x = (x_1, x_2, \dots, x_n)$$ sao cho $$\{x_1, \dots, x_n\} = M$$. Ivan thích một số (ít nhất một) trong các hoán vị này. Anh nhận ra rằng với mỗi hoán vị yêu thích $$x$$, tồn tại $$k$$ chỉ số $$i_1 < i_2 < \dots < i_k$$ sao cho với mọi $$1 \leqslant j < k$$, nếu đổi chỗ $$x_{i_j}$$ và $$x_{i_{j+1}}$$ thì ta lại thu được một hoán vị yêu thích khác. Chứng minh rằng Ivan thích ít nhất $$k!$$ hoán vị.

**Bài 6.50. (2023)(∗)** Cho $$T$$ là một cây gồm $$n$$ đỉnh (đồ thị đơn liên thông không có chu trình). Với mỗi cặp đỉnh $$u, v$$, gọi $$d(u, v)$$ là khoảng cách giữa $$u$$ và $$v$$ (số cạnh trên đường đi ngắn nhất nối $$u$$ với $$v$$). Xét hai tổng

$$W(T) = \sum_{\substack{\{u, v\} \subset V(T) \\ u \neq v}} d(u, v) \qquad \text{và} \qquad H(T) = \sum_{\substack{\{u, v\} \subset V(T) \\ u \neq v}} \frac{1}{d(u, v)}.$$

Chứng minh rằng

$$W(T) \cdot H(T) \geqslant \frac{(n - 1)^3(n + 2)}{4}.$$

</article>
