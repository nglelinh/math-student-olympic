---
layout: page
title: "Chương 5: Đại số II (Số học) — Tài liệu ôn luyện IMC"
lang: vi
permalink: /tuyen-tap/imc-training/ch05-algebra-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">Tài liệu ôn luyện IMC</a> / <strong>Chương 5: Đại số II</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chương 5 &middot; Trang 39–46
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Chúng ta tiếp tục với một phần trình bày ngắn gọn về số học sơ cấp. Các bài toán IMC hiếm khi đòi hỏi kiến thức nâng cao của lĩnh vực sâu sắc và sôi động này, nên ta sẽ chỉ dừng lại ở một số khái niệm rất cơ bản.

## 5.1 Số học

Theo nghĩa đơn giản nhất, số học nghiên cứu các số tự nhiên và các tính chất của chúng. Ta liệt kê một vài tính chất rất cơ bản sau:

- Nếu $$d \mid m$$ và $$d \mid n$$ thì $$d \mid am + bn$$ với mọi $$a, b \in \mathbb{Z}$$.
- Nếu $$d \mid m$$ và $$m \mid n$$ thì $$d \mid n$$.
- Nếu $$p$$ là số nguyên tố và $$p \mid mn$$ thì $$p \mid m$$ hoặc $$p \mid n$$.
- Mọi số nguyên dương đều có duy nhất một phân tích ra thừa số nguyên tố.
- Nếu $$\gcd(m, n) = 1$$ thì $$\mathbb{Z}/mn\mathbb{Z} \cong \mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}$$. *(Định lý Thặng dư Trung Hoa — CRT)*

Một hàm số học rất quan trọng là hàm phi Euler $$\varphi : \mathbb{N} \to \mathbb{N}$$, được định nghĩa bởi $$\varphi(n) = \#(\mathbb{Z}/n\mathbb{Z})^\times$$. Các tính chất sau rất dễ chứng minh nhưng lại vô cùng quan trọng:

- Nếu $$p$$ là số nguyên tố và $$k \in \mathbb{N}$$ thì $$\varphi(p^k) = p^{k-1}(p - 1)$$.
- Nếu $$\gcd(m, n) = 1$$ thì theo định lý CRT, $$\varphi(mn) = \varphi(m)\varphi(n)$$.
- Với mọi $$n \in \mathbb{N}$$, ta có công thức trực tiếp

$$\varphi(n) = n \prod_{p \mid n} \frac{p - 1}{p}.$$

Kết quả sau đây suy ra trực tiếp từ định lý Lagrange trong lý thuyết nhóm.

**Mệnh đề 5.1 (Định lý nhỏ Fermat).** *Nếu $$\gcd(a, n) = 1$$ thì $$a^{\varphi(n)} \equiv 1 \pmod{n}$$. Đặc biệt, với mọi số nguyên tố $$p$$, ta có $$a^p \equiv a \pmod{p}$$ với mọi $$a \in \mathbb{Z}$$.*

Cuối cùng, kết quả sau gần như hiển nhiên từ việc $$(\mathbb{Z}/p\mathbb{Z})^\times$$ là một nhóm.

**Mệnh đề 5.2 (Wilson).** *Với mọi số nguyên tố $$p$$, ta có $$(p - 1)! \equiv -1 \pmod{p}$$.*

Để giải các bài toán số học, việc áp dụng số học môđun thường là một ý tưởng rất hiệu quả; đặc biệt là các lũy thừa của số nguyên thường thể hiện quy luật rất rõ rệt khi xét theo môđun thích hợp. Ngoài ra, ta cũng nên ghi nhớ ký hiệu Legendre:

$$\left(\frac{a}{p}\right) \equiv a^{(p-1)/2} \pmod{p} \in \{-1, 0, 1\}.$$

Ký hiệu này cho biết một số có phải là thặng dư bậc hai môđun $$p$$ hay không. Tính chất ấn tượng nhất của nó là luật thuận nghịch bậc hai.

**Định lý 5.3.** *Cho $$p$$ và $$q$$ là hai số nguyên tố lẻ phân biệt. Khi đó*

$$\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = (-1)^{(p-1)(q-1)/4}.$$

Số nguyên tố $$2$$ có phần tinh tế hơn một chút: $$\left(\frac{2}{p}\right)$$ bằng $$1$$ khi và chỉ khi $$p \equiv \pm 1 \pmod{8}$$.

---

## 5.2 Ví dụ minh họa

**Ví dụ 5.4.** Cho $$p$$ là số nguyên tố và $$d > 1$$ là một ước của $$2^p - 1$$. Chứng minh rằng $$d > p$$.

*Lời giải.* Chỉ cần chứng minh mọi ước nguyên tố $$q$$ của $$2^p - 1$$ đều lớn hơn $$p$$. Giả sử $$q \mid 2^p - 1$$, tức là $$2^p \equiv 1 \pmod{q}$$. Điều này có nghĩa là cấp của phần tử $$2 \bmod q$$ trong nhóm $$(\mathbb{Z}/q\mathbb{Z})^\times$$ là ước của $$p$$. Vì cấp này khác $$1$$ nên nó phải bằng $$p$$. Mặt khác, cấp của một phần tử cũng phải chia hết cấp của nhóm, nên $$p \mid q - 1$$, và do đó $$p < q$$; phép chứng minh hoàn tất. $$\triangle$$

**Ví dụ 5.5.** Tìm tất cả các cặp số nguyên dương $$x, y \in \mathbb{N}$$ sao cho

$$1! + 2! + \dots + x! = y^2.$$

*Lời giải.* Lưu ý rằng $$5 \mid x!$$ với mọi $$x \geqslant 5$$. Điều này kéo theo rằng với mọi $$x \geqslant 4$$,

$$1! + 2! + \dots + x! \equiv 1 + 2 + 6 + 24 + 0 + \dots + 0 = 33 \equiv 3 \pmod{5}.$$

Tuy nhiên, $$3$$ không phải là số chính phương môđun $$5$$, nên không tồn tại nghiệm với $$x \geqslant 4$$. Kiểm tra trực tiếp các trường hợp $$x \leqslant 3$$, ta thu được duy nhất hai cặp nghiệm là $$(1, 1)$$ và $$(3, 3)$$. $$\triangle$$

**Ví dụ 5.6.** Cho $$m, n \in \mathbb{N}$$. Chứng minh rằng $$4mn - m - n$$ không phải là số chính phương.

*Lời giải.* Giả sử $$4mn - m - n = k^2$$ với $$k$$ là số nguyên. Khi đó ta có

$$16mn - 4m - 4n = 4k^2 \implies (4m - 1)(4n - 1) = (2k)^2 + 1.$$

Ta khẳng định rằng mọi ước nguyên tố $$p \mid (2k)^2 + 1$$ đều phải thỏa mãn $$p \equiv 1 \pmod{4}$$. Nếu điều này đúng, phép chứng minh hoàn tất vì $$(2k)^2 + 1$$ không thể có ước dạng $$4m - 1 \equiv -1 \pmod{4}$$. Thật vậy, với ước nguyên tố $$p$$ như vậy, ta có $$(2k)^2 \equiv -1 \pmod{p}$$, tức là $$-1$$ là số chính phương môđun $$p$$; do đó khẳng định suy ra từ lý thuyết về ký hiệu Legendre ở trên. $$\triangle$$

**Ví dụ 5.7.** Có bao nhiêu số nguyên tố có dạng $$3711\ldots 11$$?

*Lời giải.* Đặt $$a_n = 3711\ldots 11$$, trong đó có đúng $$n$$ chữ số $$1$$ ở cuối. Nhận xét đầu tiên là $$111 = 3 \cdot 37$$. Việc viết thêm ba chữ số $$1$$ vào cuối một số $$k$$ tương đương với phép biến đổi $$k \mapsto 1000k + 111$$. Đặc biệt, tính chia hết cho $$3$$ và $$37$$ được bảo toàn. Vì $$37 \mid a_0$$ nên $$37 \mid a_n$$ với mọi $$n$$ chia hết cho $$3$$. Tương tự, bằng cách xét tổng chữ số, ta thấy $$3 \mid 3711 = a_2$$ *(ghi chú: bản gốc ghi nhầm là $$a_1$$)*, nên $$3 \mid a_n$$ với mọi $$n \equiv 2 \pmod{3}$$. Ta chỉ còn cần xét trường hợp $$n \equiv 1 \pmod{3}$$. Tìm các ước nguyên tố nhỏ cho các số này, ta thấy

$$371 = 7 \cdot 53, \qquad \text{và} \qquad 371111 = 13 \cdot 28547.$$

Liệu các số nguyên tố này có quy luật tương tự như trên không? Chú ý rằng

$$111111 = 1001 \cdot 111 = (7 \cdot 11 \cdot 13) \cdot (3 \cdot 37).$$

Lập luận tương tự như trên, ta có $$7 \mid a_n \implies 7 \mid a_{n+6}$$ và $$13 \mid a_n \implies 13 \mid a_{n+6}$$. Vì $$7 \mid a_1$$ và $$13 \mid a_4$$, ta đã chỉ ra một ước nguyên tố thực sự cho mọi $$a_n$$. Do đó, không có số nguyên tố nào có dạng như trên. $$\triangle$$

---

## 5.3 Bài tập

**Bài 5.1.** Tìm tất cả $$n \in \mathbb{Z}$$ sao cho $$n^2 + 1$$ chia hết cho $$n + 1$$.

**Bài 5.2.** Cho $$p > 3$$ là số nguyên tố. Chứng minh rằng $$p^2 - 1$$ chia hết cho $$24$$.

**Bài 5.3.** Có tồn tại lũy thừa nào của $$2$$ tận cùng bằng bốn chữ số $$2012$$ hay không?

**Bài 5.4.** Tìm tất cả các số nguyên tố $$p$$ sao cho tồn tại các số nguyên tố $$q, q'$$ và $$r, r'$$ thỏa mãn $$p = q + q' = r - r'$$.

**Bài 5.5.** Tìm số nguyên dương $$m$$ lớn nhất sao cho với mọi $$n \in \mathbb{N}$$, số $$n(n + 1)(2n + 1)$$ chia hết cho $$m$$.

**Bài 5.6.** Cho số nguyên $$n \geqslant 2$$. Chữ số tận cùng của số Fermat $$2^{2^n} + 1$$ là bao nhiêu?

**Bài 5.7.** Tìm tất cả các cặp số nguyên dương $$k, \ell \in \mathbb{N}$$ sao cho $$k^2 = 2^\ell + 3$$.

**Bài 5.8.** Chứng minh rằng với mọi số nguyên dương $$n$$, số $$n^2 + 2n + 12$$ không chia hết cho $$121$$.

**Bài 5.9.** Một lưới ô vuông đơn vị kích thước $$m \times n$$ có phần viền ngoài chiếm đúng $$8\%$$ tổng số ô vuông. Diện tích của bảng có thể nhận những giá trị nào?

**Bài 5.10.** Cho $$p > 5$$ là số nguyên tố. Chứng minh rằng số gồm $$p - 1$$ chữ số $$1$$ viết liên tiếp chia hết cho $$p$$.

**Bài 5.11.** Cho $$a, b \in \mathbb{N}$$ nguyên tố cùng nhau. Chứng minh rằng $$\gcd(a + b, a^2 - ab + b^2) \in \{1, 3\}$$.

**Bài 5.12.** Tìm tất cả các bộ năm số nguyên tố $$p, q, r, s, t$$ thỏa mãn $$p^2 + q^2 = r^2 + s^2 + t^2$$.

**Bài 5.13.** Tìm tất cả các cặp số nguyên dương $$x, y \in \mathbb{Z}$$ sao cho $$1/x + 1/y = 1/14$$.

**Bài 5.14.** Tìm tất cả các nghiệm nguyên của phương trình $$x^{25} - y^{12} = x + 3$$.

**Bài 5.15.** Chứng minh rằng với mọi $$n \geqslant 2$$, số $$2^n - 1$$ không chia hết cho $$n$$.

**Bài 5.16.** Chứng minh rằng mọi hợp số nguyên dương đều có thể viết dưới dạng $$xy + yz + zx + 1$$ với $$x, y, z$$ là các số nguyên dương.

**Bài 5.17.** Chứng minh rằng

$$\frac{\gcd(m, n)}{n} \binom{n}{m}$$

là một số nguyên với mọi $$n \geqslant m \geqslant 1$$.

**Bài 5.18.** Cho $$n = 9^{2023}$$. Tìm $$\gcd(n^2 + 2, n^3 + 1)$$.

**Bài 5.19.** Tìm tất cả các cặp số nguyên $$x, y \in \mathbb{Z}$$ sao cho $$x^4 + y^3 = 2613527$$.

**Bài 5.20.** Cho $$u, v \in \mathbb{N}$$ nguyên tố cùng nhau. Chứng minh rằng tồn tại các số nguyên $$a, b > 1$$ và $$m, n \in \mathbb{N}$$ sao cho $$a^{n^u} = b^{m^v}$$ và $$a^u = b^v$$.

**Bài 5.21.** Tìm tất cả các số Fibonacci đồng thời có dạng $$2^{2^m} + 1$$.

**Bài 5.22.** Tìm ước thực sự lớn nhất của $$2015^5 + 2035^4 + 1$$.

**Bài 5.23.** Tìm tất cả các cặp số nguyên dương $$a, b \in \mathbb{N}$$ sao cho $$a^2 + 2b^2 = 2023$$.

**Bài 5.24.** Tìm tất cả các cặp số nguyên dương thỏa mãn $$3n^2 + 3n + 7 = m^3$$.

**Bài 5.25.** Giả sử $$\{a_1, \dots, a_n\}$$ và $$\{b_1, \dots, b_n\}$$ là hai hệ thặng dư đầy đủ của $$\mathbb{Z}/n\mathbb{Z}$$. Nếu $$\{a_1b_1, \dots, a_nb_n\}$$ cũng là một hệ thặng dư đầy đủ như vậy, chứng minh rằng $$n \in \{1, 2\}$$.

**Bài 5.26.** Tìm tất cả các tam giác vuông có độ dài các cạnh là số nguyên $$a < b < c$$ sao cho $$c - b = b - a$$.

**Bài 5.27.** Có bao nhiêu số nguyên tố có dạng $$10101\ldots 101$$?

**Bài 5.28.** Chứng minh rằng với mọi số nguyên dương $$n$$, ta có

$$n! = \prod_{i=1}^{n} \operatorname{lcm}(1, 2, \dots, \lfloor n/i \rfloor).$$

**Bài 5.29.** Tìm tất cả các bộ ba số nguyên $$x, y, z \in \mathbb{Z}$$ thỏa mãn $$x^2 + 10y^2 = 3z^2$$.

**Bài 5.30.** Tìm tất cả các bộ bốn số nguyên dương $$(m, n, x, y)$$ với $$\gcd(n, m) = 1$$ thỏa mãn $$(x^2 + y^2)^m = (xy)^n$$.

**Bài 5.31.** Cho $$p$$ là số nguyên tố lẻ. Chứng minh rằng hàm số

$$F : \mathbb{Z}/p\mathbb{Z} : n \mapsto 1 + 2n + 3n^2 + \dots + (p - 1)n^{p-2}$$

là một song ánh.

**Bài 5.32.** Cho $$S = \mathbb{Q} \setminus \{0, \pm 1\}$$ và hàm $$f : S \to S$$ xác định bởi $$f(x) = x - 1/x$$. Chứng minh rằng

$$\bigcap_{n=1}^{\infty} f^n(S) = \varnothing.$$

**Bài 5.33.** Tìm tất cả các cặp $$a, n \in \mathbb{N}$$ sao cho $$a^{n+1} - (a + 1)^n = 2001$$.

**Bài 5.34.** Xét dãy số $$(a_n)$$ xác định bởi $$a_0 = 1$$ và $$a_{2n+1} = a_n$$, $$a_{2n+2} = a_n + a_{n+1}$$ với mọi $$n \geqslant 0$$. Chứng minh rằng mọi số hữu tỷ dương đều có thể viết dưới dạng $$a_n / a_{n+1}$$ với một $$n \geqslant 0$$ nào đó.

**Bài 5.35.** Trên bảng viết ba số nguyên dương. Mỗi bước ta chọn hai số trên bảng, giả sử $$x$$ và $$y$$, xóa chúng đi và thay bằng $$2x$$ và $$y - x$$. Chứng minh rằng sau một số bước ta có thể viết được số $$0$$ lên bảng.

**Bài 5.36.** Cho $$S$$ là một tập hữu hạn các số nguyên lớn hơn $$1$$. Giả sử với mọi số nguyên $$n$$, tồn tại $$s \in S$$ sao cho $$\gcd(s, n) = 1$$ hoặc $$\gcd(s, n) = s$$. Chứng minh rằng tồn tại $$s, t \in S$$ sao cho $$\gcd(s, t)$$ là số nguyên tố.

**Bài 5.37.** Tìm tất cả các số nguyên dương $$n$$ sao cho nếu $$a, b$$ là các số nguyên dương thỏa mãn $$1/n = 1/a + 1/b$$ thì $$a \mid b$$ hoặc $$b \mid a$$.

**Bài 5.38.** Tìm số dư khi chia $$2^{2^n}$$ cho $$2^n - 1$$ nếu $$n$$ cũng là một lũy thừa của $$2$$. Điều gì xảy ra nếu $$n$$ là số nguyên tố?

**Bài 5.39.** Cho $$p$$ là số nguyên tố. Hãy tính $$\binom{2p}{p} \bmod p$$.

**Bài 5.40.** Tìm tất cả các cặp số nguyên $$k, m \in \mathbb{Z}$$ sao cho $$3 \cdot 2^k = m^3 + 5m + 6$$.

**Bài 5.41.** Với mỗi số nguyên tố $$p$$, hãy chỉ ra một số nguyên $$n$$ tường minh sao cho $$2^n + 3^n + 6^n - 1$$ chia hết cho $$p$$.

**Bài 5.42.** Cho $$m$$ và $$a$$ là các số nguyên dương sao cho $$a^5 + 1$$ chia hết cho $$m$$. Chứng minh rằng $$a + 1$$ chia hết cho $$m$$ hoặc $$\varphi(m)$$ chia hết cho $$5$$.

**Bài 5.43.** Có tồn tại số nguyên dương $$n$$ sao cho $$103 \mid n$$ và $$2^{2n+1} \equiv 2 \pmod{n}$$ hay không?

**Bài 5.44.** Cho $$p$$ và $$q \neq 5$$ là các số nguyên tố sao cho $$q \mid 2^p + 3^p$$. Chứng minh rằng $$q > 2p$$.

**Bài 5.45.** Số $$712! + 1$$ có phải là số nguyên tố không?

**Bài 5.46.** Cho $$n$$ là số nguyên dương, $$p$$ là số nguyên tố và $$d$$ là một ước của số $$(n + 1)^p - n^p$$. Chứng minh rằng $$d - 1$$ chia hết cho $$p$$.

**Bài 5.47.** Cho $$m, n \geqslant 3$$ là các số nguyên lẻ. Chứng minh rằng $$2^m - 1$$ không phải là ước của $$3^n - 1$$.

**Bài 5.48.** Cho $$x, y \geqslant 2$$ là các số nguyên dương thỏa mãn $$\gcd(x, y) = 1$$. Chứng minh rằng $$x^7 + y^7$$ chia hết cho $$7$$ hoặc chia hết cho một số nguyên tố đồng dư $$1$$ môđun $$7$$.

**Bài 5.49.** Bắt đầu từ số $$7^{1996}$$, ta lặp lại thao tác xóa chữ số đầu tiên rồi cộng nó vào số còn lại. Chứng minh rằng khi thu được một số có $$10$$ chữ số, có ít nhất hai chữ số bằng nhau.

**Bài 5.50.** Chứng minh rằng với mọi $$k \geqslant 1$$, số $$512 \cdot 12^k + 1$$ là hợp số.

**Bài 5.51.** Số $$2^{29}$$ là một số có $$9$$ chữ số và tất cả các chữ số của nó đều đôi một phân biệt. Chữ số nào không xuất hiện?

**Bài 5.52.** Tìm tất cả các số nguyên dương không thể viết dưới dạng tổng của hai hay nhiều số nguyên dương liên tiếp.

**Bài 5.53.** Có bao nhiêu số nguyên tố có dạng $$3811\ldots 11$$?

**Bài 5.54.** Tìm tất cả các cặp số nguyên $$x, y$$ thỏa mãn $$2x^6 + y^7 = 11$$.

**Bài 5.55.** Chứng minh rằng $$n^n + (n + 1)^{n+1}$$ là hợp số với vô số giá trị của $$n$$.

**Bài 5.56.** Chứng minh rằng số $$10101$$ là hợp số trong mọi cơ số $$b \geqslant 2$$.

**Bài 5.57.** Tìm tất cả các số nguyên dương chẵn có thể viết dưới dạng tổng của hai hợp số lẻ.

**Bài 5.58.** Tập hợp các số nguyên dương $$n$$ sao cho $$2^n - 8$$ chia hết cho $$n$$ là hữu hạn hay vô hạn?

**Bài 5.59.** Xét dãy số $$(a_n)$$ xác định bởi $$a_0 = 1$$ và $$a_{n+1} = 2^{a_n}$$ với mọi $$n \geqslant 0$$. Chứng minh rằng $$a_n \equiv a_{n-1} \pmod{n}$$ với mọi $$n \geqslant 2$$.

**Bài 5.60.** Chứng minh rằng tồn tại vô số hợp số $$n$$ sao cho $$3^{n-1} - 2^{n-1}$$ chia hết cho $$n$$.

**Bài 5.61.** Gọi $$A$$ là tổng các chữ số thập phân của $$4444^{4444}$$ và $$B$$ là tổng các chữ số của $$A$$. Tìm tổng các chữ số của $$B$$.

**Bài 5.62.** Cho $$a, b, c \in \mathbb{N}$$ sao cho $$a^2 - bc$$ là số chính phương. Chứng minh rằng $$2a + b + c$$ không phải là số nguyên tố.

**Bài 5.63.** Chứng minh rằng với mọi số nguyên dương $$n$$, số $$10^{10^{10^n}} + 10^{10^n} + 10^n - 1$$ không phải là số nguyên tố.

**Bài 5.64.** Xét tập hợp $$S = \{2^k - 3 \mid k \in \{2, 3, \dots\}\}$$. Chứng minh rằng tồn tại một tập con vô hạn $$T \subset S$$ sao cho mọi cặp phần tử phân biệt của $$T$$ đều nguyên tố cùng nhau.

**Bài 5.65. (∗)** Cho số nguyên $$n > 1$$ sao cho $$n \mid 3^n + 4^n$$. Chứng minh rằng $$7 \mid n$$.

**Bài 5.66. (∗)** Tìm tất cả các số nguyên tố $$p$$ sao cho số nghiệm nguyên $$x, y \in \mathbb{Z}$$ với $$0 \leqslant x, y < p$$ của phương trình $$y^2 \equiv x^3 - x \pmod{p}$$ bằng đúng $$p$$.

---

## 5.4 Các bài toán IMC

**Bài 5.67. (1994)** Cho $$n \in \mathbb{N}$$ và $$S$$ là một tập hợp gồm $$2n - 1$$ số vô tỷ phân biệt. Chứng minh rằng tồn tại $$n$$ phần tử phân biệt $$x_1, \dots, x_n \in S$$ sao cho với mọi số hữu tỷ không âm $$a_1, \dots, a_n$$ thỏa mãn $$a_1 + \dots + a_n > 0$$, số $$a_1x_1 + \dots + a_nx_n$$ là số vô tỷ.

**Bài 5.68. (1996)** Cho $$y$$ là số thực sao cho $$\cosh(y)$$ là một số nguyên. Chứng minh rằng $$\cosh(ny)$$ là số nguyên với mọi $$n \in \mathbb{N}$$. Từ đó suy ra rằng nếu $$\cosh(ny)$$ và $$\cosh((n + 1)y)$$ đều là số hữu tỷ với một $$n \geqslant 1$$ nào đó thì $$\cosh(my)$$ là số hữu tỷ với mọi $$m \in \mathbb{N}$$.

**Bài 5.69. (1997)(∗)** Cho số thực $$\alpha \in (1, 2)$$. Chứng minh rằng $$\alpha$$ có duy nhất một biểu diễn dưới dạng tích vô hạn

$$\alpha = \left(1 + \frac{1}{n_1}\right)\left(1 + \frac{1}{n_2}\right)\cdots$$

trong đó mỗi $$n_i$$ là một số nguyên dương thỏa mãn $$n_i^2 \leqslant n_{i+1}$$ với mọi $$i \geqslant 1$$. Chứng minh thêm rằng $$\alpha$$ là số hữu tỷ khi và chỉ khi tồn tại $$m \geqslant 1$$ sao cho $$n_{k+1} = n_k^2$$ với mọi $$k \geqslant m$$.

**Bài 5.70. (2003)** Tìm tất cả các cặp số nguyên dương $$(a, b)$$ sao cho tập $$\mathbb{N}$$ các số nguyên dương có thể phân hoạch thành hai tập $$A$$ và $$B$$ thỏa mãn $$a \cdot A = b \cdot B$$.

**Bài 5.71. (2006)** Tìm số lượng các số nguyên dương $$x < 10^{2006}$$ sao cho $$x^2 - x$$ chia hết cho $$10^{2006}$$.

**Bài 5.72. (2006)** Chứng minh rằng tồn tại vô số cặp số nguyên dương nguyên tố cùng nhau $$(m, n)$$ sao cho phương trình $$(x + m)^3 = nx$$ có ba nghiệm nguyên phân biệt.

**Bài 5.73. (2007)** Cho $$x, y, z \in \mathbb{Z}$$ sao cho $$S = x^4 + y^4 + z^4$$ chia hết cho $$29$$. Chứng minh rằng $$S$$ thậm chí chia hết cho $$29^4$$.

**Bài 5.74. (2008)** Cho $$n$$ là số nguyên dương. Chứng minh rằng $$2^{n-1}$$ chia hết

$$\sum_{0 \leqslant k < n/2} \binom{n}{2k + 1} 5^k.$$

**Bài 5.75. (2010)** Cho $$a, b \in \mathbb{Z}$$ và giả sử $$n$$ là số nguyên dương sao cho tập $$\mathbb{Z} \setminus \{ax^n + by^n \mid x, y \in \mathbb{Z}\}$$ hữu hạn. Chứng minh rằng $$n = 1$$.

**Bài 5.76. (2012)** Xác định xem tập các số nguyên dương $$n$$ sao cho $$n! + 1$$ là ước của $$(2012n)!$$ là hữu hạn hay vô hạn.

**Bài 5.77. (2013)** Cho $$p, q \in \mathbb{N}$$ thỏa mãn $$\gcd(p, q) = 1$$. Chứng minh rằng

$$\sum_{k=0}^{pq-1} (-1)^{\lfloor k/p \rfloor + \lfloor k/q \rfloor} = \begin{cases} 0 & \text{nếu } pq \text{ chẵn;} \\ 1 & \text{nếu } pq \text{ lẻ.} \end{cases}$$

**Bài 5.78. (2013)(∗)** Có tồn tại một tập con vô hạn $$M \subset \mathbb{N}$$ sao cho với mọi $$a, b \in M$$, tổng $$a + b$$ không chia hết cho bình phương của số nguyên nào lớn hơn $$1$$ (square-free) hay không?

**Bài 5.79. (2014)** Cho $$n > 6$$ là một số hoàn hảo và $$n = p_1^{e_1} \cdots p_k^{e_k}$$ là phân tích thừa số nguyên tố của nó với $$p_1 < \dots < p_k$$. Chứng minh rằng $$e_1$$ phải là số chẵn.

**Bài 5.80. (2014)** Với mỗi số nguyên dương $$x$$, gọi $$d_n(x)$$ là chữ số thập phân thứ $$n$$ của nó. Giả sử đối với một dãy $$(a_n)$$, chỉ có hữu hạn số $$0$$ trong dãy $$(d_n(a_n))$$. Chứng minh rằng có vô số số nguyên dương không xuất hiện trong dãy $$(a_n)$$.

**Bài 5.81. (2015)** Với mỗi số nguyên dương $$n$$, gọi $$f(n)$$ là số thu được bằng cách viết $$n$$ trong hệ nhị phân rồi thay mọi chữ số $$0$$ bằng $$1$$ và ngược lại. Chứng minh rằng $$4 \sum_{k=1}^{n} f(k) \leqslant n^2$$. Khi nào dấu bằng xảy ra?

**Bài 5.82. (2015)** Xác định xem có tồn tại $$15$$ số nguyên $$m_1, \dots, m_{15}$$ sao cho

$$\sum_{k=1}^{15} m_k \cdot \arctan(k) = \arctan(16)$$

hay không.

**Bài 5.83. (2017)** Với mỗi số nguyên dương $$m$$, gọi $$P(m)$$ là tích tất cả các ước dương của $$m$$. Với mỗi số nguyên dương $$n$$, định nghĩa dãy $$a_1(n), a_2(n), \dots$$ bởi $$a_1(n) = n$$ và $$a_{k+1}(n) = P(a_k(n))$$. Chứng minh rằng với mọi tập con $$S \subset \{1, 2, \dots, 2007\}$$, tồn tại số nguyên dương $$n$$ sao cho với mọi $$1 \leqslant k \leqslant 2007$$, số $$a_k(n)$$ là số chính phương khi và chỉ khi $$k \in S$$.

**Bài 5.84. (2018)(∗)** Cho $$p < q$$ là hai số nguyên tố. Giả sử trong một đa giác lồi $$P_1 P_2 \ldots P_{pq}$$ tất cả các góc đều bằng nhau và độ dài các cạnh là các số nguyên dương đôi một phân biệt. Chứng minh rằng

$$\lvert P_1 P_2 \rvert + \lvert P_2 P_3 \rvert + \dots + \lvert P_k P_{k+1} \rvert \geqslant \frac{k^3 + k}{2}$$

với mọi số nguyên $$1 \leqslant k \leqslant p$$.

**Bài 5.85. (2019)** Gọi $$C$$ là tập hợp các hợp số nguyên dương. Với mỗi $$n \in C$$, gọi $$a_n$$ là số nguyên dương $$k$$ nhỏ nhất sao cho $$k!$$ chia hết cho $$n$$. Xác định xem chuỗi sau có hội tụ hay không:

$$\sum_{n \in C} \left(\frac{a_n}{n}\right)^n.$$

**Bài 5.86. (2020)** Tìm tất cả các số nguyên tố $$p$$ sao cho tồn tại duy nhất một số nguyên $$1 \leqslant a \leqslant p$$ thỏa mãn $$a^3 - 3a + 1$$ chia hết cho $$p$$.

**Bài 5.87. (2022)** Cho $$p > 2$$ là số nguyên tố. Chứng minh rằng tồn tại một hoán vị $$(x_1, x_2, \dots, x_{p-1})$$ của $$\{1, 2, \dots, p - 1\}$$ sao cho $$x_1 x_2 + x_2 x_3 + \dots + x_{p-2} x_{p-1} \equiv 2 \pmod{p}$$.

**Bài 5.88. (2023)(∗)** Cho $$p$$ là số nguyên tố và $$k$$ là số nguyên dương. Giả sử các số $$a_i = i^k + i$$ với $$i = 0, 1, \dots, p - 1$$ lập thành một hệ thặng dư đầy đủ môđun $$p$$. Tập hợp các số dư có thể có khi chia $$a_2$$ cho $$p$$ là gì?

**Bài 5.89. (2023)(∗)** Với mỗi số nguyên dương $$n$$, gọi $$f(n)$$ và $$g(n)$$ là các số nguyên dương nhỏ nhất sao cho

$$1 + \frac{1}{1!} + \frac{1}{2!} + \dots + \frac{1}{n!} = \frac{f(n)}{g(n)}.$$

Xác định xem có tồn tại số nguyên dương $$n$$ nào sao cho $$g(n) > n^{0.999n}$$ hay không.

</article>
