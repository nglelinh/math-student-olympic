---
layout: smo_article
title: "Mã sửa lỗi và các kỳ Olympic"
title_ru: "Коды и олимпиады"
authors: "S. B. Gashkov"
issue: 23
year: 2019
pages: "145–173"
article_slug: "mp23-codes-and-olympiads"
lang: vi
permalink: /tap-chi/matpros/mp23-codes-and-olympiads/
---

## § 1. Mở đầu

> *Toán học ứng dụng là khi bạn đi tìm lời giải cho một bài toán, còn toán học thuần túy là khi bạn đi tìm một bài toán cho lời giải.*
> — Finn, «Anna và Hiệp sĩ Đen»

Hãy để bạn đọc tự thử giải ít nhất một vài bài toán nêu dưới đây. Một số trong đó dưới dạng này hay dạng khác đã từng được đề nghị tại các kỳ Olympic khác nhau[^1] (trong ngoặc ghi rõ kỳ thi, và có thể tìm thấy các bài này trong [2, 8–11]). Chúng có điểm gì chung?

<div class="textbook-statement" markdown="1">
**Bài 1 (MMO 1954, vòng hai, 10.5).** Xét tất cả các số thập phân có mười chữ số được viết bằng các chữ số $$1$$ và $$2$$. Hãy chia chúng thành hai lớp sao cho tổng của hai số bất kỳ thuộc cùng một lớp có ít nhất hai chữ số $$3$$ trong cách viết thập phân của nó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2 (MMO 1967, vòng hai, 8.3).** Để mã hóa các bức điện tín, cần chia tất cả các «từ» độ dài mười — gồm mười dấu chấm và dấu gạch — thành hai nhóm sao cho hai từ bất kỳ trong cùng một nhóm khác nhau ở ít nhất ba vị trí. Hãy chỉ ra một cách chia như vậy hoặc chứng minh rằng không tồn tại cách chia đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3 (Olympic CHLB Đức, 1970/71, vòng hai).** Trong bộ lạc Mumbo-Yumbo, tất cả các tên đều phân biệt, gồm các chữ cái A và B, có độ dài $$n$$ và khác nhau ít nhất ba chữ cái. Chứng minh rằng bộ lạc có không quá $$2^n / (n + 1)$$ người. Cận này có thể đạt được không? Ở bộ lạc láng giềng ABBA, các tên khác nhau ít nhất hai chữ cái. Chứng minh rằng bộ lạc có không quá $$2^{n-1}$$ người. Cận này có thể đạt được không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Tập hợp gồm tất cả các bộ có thứ tự độ dài $$n$$ lấy giá trị $$k$$-phân $$(x_1, \ldots, x_n)$$, $$x_i \in \{0, \ldots, k - 1\}$$, được gọi là *bàn cờ $$k$$-phân $$n$$ chiều*. Ta nói rằng một quân xe đặt ở ô có tọa độ $$(x_1, \ldots, x_n)$$ kiểm soát (ăn được) mọi ô $$(x_1, \ldots, x_{i-1}, y, x_{i+1}, \ldots, x_n)$$, $$y = 0, \ldots, k - 1$$, $$i = 1, \ldots, n$$. Ký hiệu $$m(n, k)$$ là số quân xe ít nhất để kiểm soát toàn bộ các ô của bàn cờ. Chứng minh rằng:

a) $$m(2, k) = k$$;

b) (VMO 1971, 9.6, 10.6) $$m(3, k) = \lfloor k^2 / 2 \rfloor$$;

c) $$m(n, k) \leqslant k^n / ((k - 1)n + 1)$$;

d) nếu $$k$$ là lũy thừa của một số nguyên tố, thì bất đẳng thức ở câu c) trở thành đẳng thức khi $$n = 1 + k + \cdots + k^i$$, $$i = 1, 2, \ldots$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5 (chiếc quạt thần kỳ của Édouard Lucas[^2]).** Khán giả được mời nghĩ một số từ $$1$$ đến $$31$$. Ảo thuật gia đề nghị người đó cho biết số đã nghĩ có mặt trên những nan quạt nào và không có mặt trên những nan quạt nào.

- Trên nan thứ nhất ghi tất cả các số lẻ.
- Trên nan thứ hai — các số $$2, 3, 6, 7, 10, 11, 14, 15, 18, 19, 22, 23, 26, 27, 30, 31$$.
- Trên nan thứ ba — các số $$4, 5, 6, 7, 12, 13, 14, 15, 20, 21, 22, 23, 28, 29, 30, 31$$.
- Trên nan thứ tư — các số $$8, 9, 10, 11, 12, 13, 14, 15, 24, 25, 26, 27, 28, 29, 30, 31$$.
- Trên nan cuối cùng — tất cả các số từ $$16$$ đến $$31$$.

Làm thế nào ảo thuật gia đoán được số đã nghĩ?
</div>

<div class="textbook-statement" markdown="1">
**Bài 6 (định lý Zarankiewicz[^3]).** Gọi $$k = k_{a, b}(n, m)$$ là số lượng chữ số $$1$$ lớn nhất trong một bảng kích thước $$n$$ hàng và $$m$$ cột gồm các số $$0$$ và $$1$$, không chứa $$a$$ hàng và $$b$$ cột mà tại giao của chúng toàn là số $$1$$. Khi đó $$k$$ là số lớn nhất sao cho[^4]

$$
n \binom{k/n}{b} \leqslant (a - 1) \binom{m}{b}.
$$
</div>

Tất cả các bài toán này đều thuộc về một lĩnh vực thú vị của toán học ứng dụng hiện đại — *lý thuyết mã hóa*. Cách giải chúng sẽ trở nên rõ ràng khi đọc các mục tương ứng của bài viết này.

## § 2. Mã là gì?

> *Ban đầu, ông tin chắc rằng trước mắt mình chính là một mật mã, bởi lẽ việc các nhà giả kim và phù thủy gọi hồn thuở xưa thường dùng mật thư từ lâu đã là điều ai cũng biết: có lẽ những kẻ đi tìm chân lý ấy hoặc muốn giấu bí mật khỏi đối thủ, hoặc muốn che mắt giới giáo quyền đa nghi.*
> — John Glasby, «Chiếc gương đen»

Một *mã nhị phân* $$C$$ có *độ dài khối* $$n$$ là một tập hợp bất kỳ các bộ nhị phân độ dài $$n$$ (còn gọi là các *từ mã*)[^5]. *Khoảng cách* giữa hai từ $$a, b$$ là số vị trí mà hai từ này khác nhau. Ví dụ, $$d(a, b) = 3$$ trong trường hợp $$a = (11001)$$, $$b = (00011)$$. Hiển nhiên với mọi $$a, b, c \in B^n$$ ta có bất đẳng thức tam giác $$d(a, b) + d(b, c) \geqslant d(a, c)$$, cùng hai điều kiện nữa: $$d(a, b) = d(b, a)$$ và $$d(a, b) = 0$$ chỉ khi $$a = b$$. *Khoảng cách tối thiểu* của mã $$C$$ là số $$d(C) = \min_{a, b \in C,\, a \neq b} d(a, b)$$, bằng khoảng cách nhỏ nhất giữa hai từ phân biệt của nó. Trong Bài 3, thực chất ta đang nói đến một mã có khoảng cách tối thiểu không nhỏ hơn $$3$$ và một mã có khoảng cách tối thiểu không nhỏ hơn $$2$$. Trong Bài 2 cũng xuất hiện hai mã có khoảng cách không nhỏ hơn $$3$$. Bài 1 giải rất dễ nếu nhận ra mối liên hệ của nó với một mã có khoảng cách tối thiểu $$2$$.

Đối với việc mã hóa sửa lỗi, chỉ những mã có khoảng cách lớn hơn $$1$$ mới đáng quan tâm. Chẳng hạn, mã $$C$$ gồm tất cả các bộ có *trọng lượng* chẵn. *Trọng lượng* của một bộ là số vị trí khác $$0$$ trong bộ đó. Mã này (nó cho lời giải nửa sau của Bài 3) có thể dùng để phát hiện một lỗi. Giả sử cần truyền qua một kênh liên lạc không tin cậy một từ nhị phân $$x = (x_1, \ldots, x_{n-1})$$. Biết rằng trong từ nhận được có thể xảy ra một lỗi (thay ký hiệu nhị phân $$0$$ hoặc $$1$$ thành ký hiệu ngược lại). Nếu truyền chính xác từ $$x$$ thì không thể phát hiện lỗi. Nhưng nếu thêm vào từ $$x$$ một ký hiệu kiểm tra $$c_n = x_1 \oplus \cdots \oplus x_{n-1}$$ (trong đó $$\oplus$$ là phép cộng theo môđun $$2$$[^6]) rồi truyền từ đã mã hóa

$$
c = (c_1, \ldots, c_n) = (x_1, \ldots, x_{n-1}, c_n),
$$

thì rất dễ phát hiện lỗi, vì nếu không có lỗi thì $$c_1 \oplus \cdots \oplus c_n = 0$$, còn nếu có một lỗi thì tổng này bằng $$1$$. Mã nêu trên được gọi là *mã kiểm tra tính chẵn lẻ*[^7].

Một *mã tuyến tính nhị phân* độ dài $$n$$ là tập hợp các vectơ nhị phân độ dài $$n$$ sao cho tổng theo từng thành phần theo môđun $$2$$ của hai vectơ bất kỳ thuộc mã luôn thuộc mã. Số chữ số $$1$$ trong tổng môđun $$2$$ của hai vectơ hiển nhiên bằng khoảng cách giữa hai vectơ đó. Mã tuyến tính nhị phân có thể được xem như một không gian vectơ trên trường hai phần tử $$\{0, 1\}$$. Số chiều của không gian này gọi là *số chiều* của mã. Phần đơn giản nhất của lý thuyết chúng chỉ là cách phát biểu lại các định lý đại số tuyến tính. Trong các Bài 9, 10 thực chất chính là nói về mã tuyến tính (và số chiều của chúng).

Ta có thể xét không chỉ mã nhị phân mà cả mã $$q$$-phân với $$q > 2$$. Khoảng cách giữa hai vectơ $$q$$-phân $$x, y$$ là số $$\rho(x, y)$$ tọa độ mà hai vectơ đó không trùng nhau. Khoảng cách định nghĩa như vậy khi $$q = 2$$ trùng với khoảng cách ở trên, và thỏa mãn bất đẳng thức tam giác $$\rho(x, y) \leqslant \rho(x, z) + \rho(y, z)$$. *Khoảng cách mã* là khoảng cách nhỏ nhất giữa hai từ mã khác nhau.

Nếu mã có khoảng cách mã $$d = 2t + 1$$ thì nó có thể sửa được tới $$t$$ lỗi. Thật vậy, nếu khi truyền từ mã $$x$$ xảy ra không quá $$t$$ lỗi thì ta nhận được từ bị nhiễu $$x'$$ sao cho $$\rho(x', x) \leqslant t$$. Từ $$x'$$ có thể khôi phục duy nhất từ mã, vì nếu hai từ mã khác nhau $$x, y$$ đều biến thành cùng một từ $$z$$ sau không quá $$t$$ lỗi, thì theo bất đẳng thức tam giác

$$
2t + 1 = d \leqslant \rho(x, y) \leqslant \rho(x, z) + \rho(y, z) \leqslant 2t,
$$

mâu thuẫn. Việc khôi phục từ mã từ từ bị nhiễu gọi là *giải mã*[^8].

Nếu khoảng cách mã bằng $$d$$ thì mã phát hiện được $$d - 1$$ lỗi (nếu từ nhận được là từ mã thì không có lỗi, vì muốn sang từ mã khác cần ít nhất $$d$$ lỗi, trong khi theo giả thiết có không quá $$d - 1$$ lỗi; còn nếu từ nhận được không phải là từ mã thì chắc chắn có lỗi).

Một bài toán thú vị là với mọi $$n, d$$, tìm mã $$q$$-phân có *lực lượng*[^9] lớn nhất với độ dài khối $$n$$ và khoảng cách $$d$$. Ký hiệu lực lượng đó là $$m_q(n, d)$$. Với $$d = 2t + 1$$ lẻ bất kỳ, dễ dàng thu được cận trên sau (từ đó suy ra lời giải nửa đầu của Bài 3 và câu c) của Bài 4):

**Định lý 1 (cận Hamming – Rao[^10], cận xếp cầu).** *Với mọi $$n, q, d = 2t + 1$$,*

$$
m_q(n, d) \leqslant \frac{q^n}{\displaystyle\sum_{i=0}^{t} \binom{n}{i}(q - 1)^i}.
$$

*Đặc biệt, khi $$q = 2$$,*

$$
m_2(n, d) \leqslant \frac{2^n}{\displaystyle\sum_{i=0}^{t} \binom{n}{i}}.
$$

*Chứng minh.* Xét các quả cầu bán kính $$t$$ có tâm là các từ mã. Chúng đôi một không giao nhau, và mỗi quả cầu gồm $$\sum_{i=0}^{t} \binom{n}{i}(q - 1)^i$$ bộ (mỗi bộ trong quả cầu được xác định duy nhất bởi không quá $$t$$ vị trí khác với tâm, và giá trị tại mỗi vị trí đó có $$q - 1$$ cách chọn). Do đó tổng số từ trong tất cả các quả cầu bằng

$$
m_q(n, d) \left( \sum_{i=0}^{t} \binom{n}{i}(q - 1)^i \right),
$$

nhưng không thể vượt quá $$q^n$$ — tổng số từ $$q$$-phân độ dài $$n$$, từ đó suy ra bất đẳng thức cần chứng minh. $$\square$$

Các mã đạt được cận này được gọi là *mã hoàn hảo* (hay *mã xếp chặt*, vì chúng tạo ra một cách xếp chặt hình lập phương $$q$$-phân nhiều chiều bằng các quả cầu).

Cận dưới xếp cầu được Gilbert[^11] chỉ ra.

**Định lý 2.** *Với mọi $$n, q, d$$,*

$$
m_q(n, d) \geqslant \frac{q^n}{\displaystyle\sum_{i=0}^{d-1} \binom{n}{i}(q - 1)^i}.
$$

*Đặc biệt, khi $$q = 2$$,*

$$
m_2(n, d) \geqslant \frac{2^n}{\displaystyle\sum_{i=0}^{d-1} \binom{n}{i}}.
$$

*Chứng minh.* Xét một mã cực đại có khoảng cách $$d$$ (lực lượng của nó theo định nghĩa bằng $$m_q(n, d)$$) và dựng quả cầu bán kính $$d - 1$$ có tâm tại mỗi từ mã. Như đã chỉ ra ở trên, lực lượng của mỗi quả cầu như vậy bằng $$\sum_{i=0}^{d-1} \binom{n}{i}(q - 1)^i$$. Hợp của các quả cầu này phải phủ toàn bộ hình lập phương $$q$$-phân (một đỉnh không bị phủ sẽ cách mọi tâm cầu, tức là mọi từ mã, một khoảng không nhỏ hơn $$d$$, nên có thể bổ sung nó vào mã mà không làm giảm khoảng cách nhưng tăng lực lượng, mâu thuẫn với tính cực đại), do đó

$$
m_q(n, d) \left( \sum_{i=0}^{d-1} \binom{n}{i}(q - 1)^i \right) \geqslant q^n,
$$

từ đó suy ra đánh giá cần tìm.[^12] $$\square$$

Ý tưởng chứng minh các cận xếp cầu đã được biết từ lâu trong hình học[^13] và cũng được dùng trong lý thuyết xấp xỉ[^14]. Những ý tưởng này cũng sớm đi vào các tuyển tập bài toán Olympic.

<div class="textbook-statement" markdown="1">
**Bài 7.** Chứng minh rằng trên một chiếc bàn kích thước $$12 \times 22$$ có thể đặt ít nhất $$74$$ đồng xu bán kính đơn vị (không chồng lên nhau).
</div>

<div class="textbook-statement" markdown="1">
**Bài 8 (câu hỏi đầu — MMO 1958, vòng hai, 8.5, 9.4).** Ký hiệu $$a$$ là số lượng lớn nhất các hình tròn đường kính $$1$$ đôi một không giao nhau có tâm nằm trong đa giác $$M$$, $$b$$ là số lượng nhỏ nhất các hình tròn bán kính $$1$$ đủ để phủ toàn bộ đa giác $$M$$, và $$c$$ là số lượng lớn nhất các hình tròn bán kính $$1$$ đôi một không giao nhau có tâm nằm trong đa giác $$M$$. Số nào lớn hơn: $$a$$ hay $$b$$? $$b$$ hay $$c$$?
</div>

<div class="textbook-statement" markdown="1">
**Bài 9 (MMO 1980, 9.2).** Trên bảng điều khiển có một số nút bấm dùng để điều khiển một bảng đèn. Khi bấm một nút bất kỳ, một số bóng đèn trên bảng đổi trạng thái (mỗi nút gắn với một tập bóng đèn riêng, các tập này có thể giao nhau). Chứng minh rằng số trạng thái mà bảng đèn có thể đạt được bằng một lũy thừa của $$2$$. (Hai trạng thái được coi là khác nhau nếu chúng khác nhau ở trạng thái của ít nhất một bóng đèn.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 10.** Một ủy ban lập ra $$N$$ danh sách, và nhận thấy rằng với hai danh sách bất kỳ luôn tồn tại danh sách thứ ba thu được bằng cách hợp hai danh sách đó lại rồi gạch bỏ những phần tử có mặt trong cả hai. Chứng minh rằng $$N$$ kém một lũy thừa của $$2$$ đúng $$1$$ đơn vị.
</div>

## § 3. Các cận cho mã có khoảng cách lớn

> *Tuy nhiên, mọi nỗ lực tìm chìa khóa mật mã của ông đều liên tiếp thất bại, và rồi Smith nhận ra mình đã bám theo một giả định sai ngay từ đầu.*
> — John Glasby, «Chiếc gương đen»

Đối với mã nhị phân trong trường hợp khoảng cách lớn, đánh giá ở Định lý 1 trở nên rất lỏng và có thể làm chặt hơn đáng kể. Ta có các khẳng định sau (ký hiệu $$m(n, d) = m_2(n, d)$$).

**Bổ đề 1.** *Ta có bất đẳng thức $$m(n, d) \leqslant 2 m(n - 1, d)$$.*

*Chứng minh.* Trong một mã có lực lượng $$m(n, d)$$, ít nhất một nửa số từ mã có cùng thành phần thứ $$n$$ (bằng $$0$$ hoặc bằng $$1$$). Nếu bỏ thành phần đó đi, ta nhận được một mã có lực lượng không nhỏ hơn $$m(n, d)/2$$ và khoảng cách không nhỏ hơn $$d$$. $$\square$$

**Bổ đề 2.** *Nếu $$d$$ lẻ thì $$m(n, d) = m(n + 1, d + 1)$$.*

*Chứng minh.* Thêm vào mỗi từ của một mã cực đại độ dài $$n$$, khoảng cách $$d$$ một thành phần nữa sao cho trọng lượng của từ thu được là chẵn (ta xét *mã mở rộng*). Lực lượng của mã không đổi, còn khoảng cách giữa hai từ bất kỳ trở thành số chẵn. Vì khoảng cách không giảm nên nó không nhỏ hơn $$d + 1$$ (và bằng $$d + 1$$ tại những cặp trước đó có khoảng cách $$d$$). Do đó $$m(n, d) \leqslant m(n + 1, d + 1)$$.

Ngược lại, giả sử ta có mã lực lượng $$m(n + 1, d + 1)$$. Lấy hai từ trong đó cách nhau $$d + 1$$ và chọn một thành phần mà hai từ này khác nhau. Bỏ thành phần đó ở mọi từ mã, ta được mã lực lượng $$m(n + 1, d + 1)$$, độ dài $$n$$ và khoảng cách tối thiểu $$(d + 1) - 1 = d$$. Suy ra $$m(n, d) \geqslant m(n + 1, d + 1)$$, từ đó có đẳng thức cần chứng minh. $$\square$$

**Định lý 3 (cận Plotkin[^15]).**
1. *Khi $$2d > n \geqslant d$$,*

   $$
   m(n, d) \leqslant 2 \left\lfloor \frac{d}{2d - n} \right\rfloor;
   $$

2. *khi $$2d = n$$ ta có $$m(n, d) \leqslant 2n$$;*
3. *khi $$d$$ lẻ và $$2d + 1 > n \geqslant d$$,*

   $$
   m(n, d) \leqslant 2 \left\lfloor \frac{d + 1}{2d + 1 - n} \right\rfloor;
   $$

4. *khi $$2d + 1 = n$$ ta có $$m(n, d) \leqslant 2n + 2$$.*

*Chứng minh.* Xét mã cực đại lực lượng $$m = m(n, d)$$ có khoảng cách $$d$$ và đánh giá tổng $$R$$ của các khoảng cách theo từng cặp từ mã. Hiển nhiên $$R \geqslant dm(m - 1)/2$$, trong đó đẳng thức chỉ có thể xảy ra đối với *mã cách đều* (các khoảng cách giữa mọi cặp từ đều bằng nhau). Nếu ký hiệu $$h_i$$ là số từ mã có thành phần thứ $$i$$ bằng $$1$$, thì $$R = \sum_{i=1}^{n} h_i(m - h_i)$$ (số cặp từ khác nhau ở thành phần thứ $$i$$ là $$h_i(m - h_i)$$). Theo bất đẳng thức giữa trung bình nhân và trung bình cộng, $$h_i(m - h_i) \leqslant m^2 / 4$$, nên với $$h_i$$ nguyên ta có $$h_i(m - h_i) \leqslant \lfloor m^2 / 4 \rfloor$$ và $$R \leqslant n \lfloor m^2 / 4 \rfloor$$. Do đó

$$
\frac{dm(m - 1)}{2} \leqslant \frac{nm^2}{4}.
$$

Vậy khi $$2d > n$$, nếu $$m$$ chẵn thì

$$
m \leqslant \frac{2d}{2d - n} \leqslant 2 \left\lfloor \frac{d}{2d - n} \right\rfloor,
$$

còn nếu $$m$$ lẻ thì

$$
m + 1 \leqslant \frac{2d}{2d - n} \leqslant 2 \left\lfloor \frac{d}{2d - n} \right\rfloor.
$$

(Chú ý: nếu $$m$$ lẻ thì $$h_i(m - h_i) \leqslant (m^2 - 1)/4$$, suy ra $$dm(m - 1)/2 \leqslant n(m^2 - 1)/4$$, và sau khi rút gọn cho $$(m - 1)/2$$ ta được $$m + 1 \leqslant 2d / (2d - n)$$; nếu $$m$$ chẵn thì dùng $$dm(m - 1)/2 \leqslant nm^2/4$$.)

Khi $$2d = n$$, theo Bổ đề 1 ta có

$$
m = m(2d, d) \leqslant 2 m(2d - 1, d) \leqslant 4 \left\lfloor \frac{d}{2d - (2d - 1)} \right\rfloor = 4d = 2n.
$$

Nếu $$d$$ lẻ, thì khi $$2d + 1 > n$$, theo Bổ đề 2,

$$
m(n, d) = m(n + 1, d + 1) \leqslant 2 \left\lfloor \frac{d + 1}{2d + 1 - n} \right\rfloor,
$$

còn khi $$2d + 1 = n$$,

$$
m = m(2d + 1, d) = m(2d + 2, d + 1) \leqslant 4(d + 1) = 2(n + 1). \qquad \square
$$

V. I. Levenshtein[^16] đã chứng minh (xem chẳng hạn [6, 7, 14]) rằng các dấu bằng trong các đánh giá trên có thể đạt được khi và chỉ khi tồn tại *ma trận Hadamard* với mọi cấp $$n$$ chia hết cho $$4$$. Về ma trận Hadamard, xem mục 3.1.

<div class="textbook-statement" markdown="1">
**Bài 11 (dựa trên MMO 1993, 10.5).** Trong một sách phân loại thực vật, mỗi loài cây được mô tả bởi $$100$$ dấu hiệu nhị phân. Sách phân loại được gọi là *tốt* nếu hai loài cây bất kỳ khác nhau ở nhiều hơn một nửa số dấu hiệu. Chứng minh rằng một sách phân loại tốt mô tả: a) không quá $$50$$ loài cây; b) không quá $$34$$ loài cây.
</div>

<div class="textbook-statement" markdown="1">
**Bài 12.** Trong một sách phân loại thực vật, mỗi loài cây được mô tả bởi $$128$$ dấu hiệu nhị phân. Sách phân loại được gọi là *chính xác* nếu hai loài cây bất kỳ khác nhau ở ít nhất một nửa số dấu hiệu. Chứng minh rằng một sách phân loại chính xác mô tả không quá $$256$$ loài cây, và hãy chỉ ra rằng tồn tại một sách như vậy chứa đúng $$256$$ loài cây.
</div>

<div class="textbook-statement" markdown="1">
**Bài 13.** (i) (MMO 1948, vòng hai, lớp 9–10, bài 4). Có thể vẽ nhiều nhất bao nhiêu tia xuất phát từ một điểm trong không gian ba chiều sao cho mọi góc tạo bởi hai tia bất kỳ đều là góc tù?

(ii) Ta nói rằng hai bộ số $$(a_1, \ldots, a_n)$$ và $$(b_1, \ldots, b_n)$$ độ dài $$n$$ tạo thành một «góc tù» nếu $$a_1 b_1 + \cdots + a_n b_n < 0$$. Chứng minh rằng nếu hai bộ bất kỳ trong $$m$$ bộ đều tạo thành góc tù thì $$m \leqslant n + 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 14 (VMO 1970, 9.4).** Từ các chữ số $$1$$ và $$2$$ lập ra $$5$$ số có $$n$$ chữ số sao cho hai số bất kỳ trùng nhau đúng ở $$m$$ vị trí, nhưng không có vị trí nào mà cả năm số đều trùng nhau. Chứng minh rằng $$2/5 \leqslant m/n \leqslant 3/5$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 15.** Từ các chữ số $$0$$ và $$1$$ lập ra $$N = 2k + 1$$ số phân biệt có $$n$$ chữ số sao cho hai số bất kỳ trùng nhau đúng ở $$m$$ vị trí. Chứng minh rằng

$$
\frac{m}{n} \leqslant \frac{N + 1}{2N},
$$

còn nếu $$N = 2k$$ thì

$$
\frac{m}{n} \leqslant \frac{N}{2(N - 1)}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 16.** Từ các chữ số $$0$$ và $$1$$ lập ra $$N$$ số phân biệt có $$n$$ chữ số, trong đó không có vị trí nào mà cả $$N$$ số đều trùng nhau. Chứng minh rằng $$m/n \geqslant 2/N$$.
</div>

### 3.1. Ma trận Hadamard

> *Tấm bản đồ bằng vàng giờ đầy những lỗ tròn, trông hệt như pho mát Thụy Sĩ. Tất cả đều nằm tại các nút lưới tọa độ của ngài Descartes, nhưng không phải nút nào cũng bị đục. Kết quả là một sự pha trộn kỳ lạ giữa trật tự và ngẫu nhiên; có lẽ một văn bản in rõ ràng nhưng đã mã hóa cũng trông như vậy.*
> — Neal Stephenson, «Hệ thống của Thế giới»

Jacques Hadamard (nhà toán học Pháp lỗi lạc, 1865–1963) đã đi đến các ma trận này khi giải bài toán cực trị: trong số tất cả các ma trận kích thước $$n \times n$$ có các phần tử có giá trị tuyệt đối không vượt quá $$1$$, hãy tìm ma trận có định thức lớn nhất. Hóa ra nếu $$n$$ chia hết cho $$4$$ (hoặc bằng $$2$$) thì ma trận đó chỉ gồm các số $$\pm 1$$, trong đó tích vô hướng của hai hàng (phân biệt) bất kỳ và của hai cột (phân biệt) bất kỳ đều bằng $$0$$. *Tích vô hướng* của hai vectơ $$x = (x_1, \ldots, x_n)$$ và $$y = (y_1, \ldots, y_n)$$ là số $$x_1 y_1 + \cdots + x_n y_n$$. Các vectơ có tích vô hướng bằng $$0$$ gọi là *trực giao*. Những ma trận có các tính chất trên được gọi là *ma trận Hadamard*. Dễ chứng minh rằng đổi dấu toàn bộ một hàng sẽ biến ma trận Hadamard thành một ma trận Hadamard khác[^17]. Điều tương tự cũng đúng cho các cột. Vì vậy đôi khi người ta thêm vào định nghĩa ma trận Hadamard điều kiện hàng trên cùng và cột ngoài cùng bên trái toàn là số $$1$$.

Từ điều kiện mọi hàng đều trực giao với hàng trên cùng toàn số $$1$$ suy ra rằng ở tất cả các hàng còn lại số lượng $$+1$$ và $$-1$$ bằng nhau, do đó $$n$$ chẵn. Trong lý thuyết mã hóa người ta dùng các ma trận thu được từ ma trận Hadamard bằng cách thay $$-1$$ bởi $$0$$. Thay $$0$$ và $$1$$ bằng bé trai và bé gái rồi giải Bài 18, bạn đọc dễ dàng chứng minh rằng nếu kích thước $$n > 2$$ của ma trận Hadamard thì $$n$$ phải chia hết cho $$4$$.

Người ta đã nghĩ ra nhiều phương pháp khéo léo để xây dựng ma trận Hadamard, nhưng giả thuyết rằng với mọi $$n$$ chia hết cho $$4$$ đều tồn tại ma trận Hadamard cấp $$n$$ cho đến nay vẫn chưa được chứng minh.

Ở đây chúng tôi chỉ trình bày một cách xây dựng đơn giản nhất, cho phép dựng ma trận Hadamard với mọi $$n = 2^k$$. Với $$n = 2$$, hiển nhiên ma trận Hadamard có dạng

$$
A_2 = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}.
$$

Nếu ma trận $$A_{2^k}$$ cỡ $$2^k \times 2^k$$ đã được dựng, thì ma trận $$A_{2^{k+1}}$$ được ghép từ bốn khối cỡ $$2^k \times 2^k$$ như sau:

$$
A_{2^{k+1}} = \begin{pmatrix} A_{2^k} & A_{2^k} \\ A_{2^k} & -A_{2^k} \end{pmatrix}.
$$

<div class="textbook-statement" markdown="1">
**Bài 17.** Chứng minh bằng quy nạp rằng dãy ma trận vừa xây dựng thực sự gồm toàn ma trận Hadamard[^18].
</div>

Bây giờ bạn đọc có thể dễ dàng giải ý cuối cùng của Bài 12.

<div class="textbook-statement" markdown="1">
**Bài 18 (VMO 1983, 9.5).** Một nhóm trẻ mẫu giáo xếp thành hàng đôi nối đuôi nhau. Hóa ra trong mỗi hàng dọc số bé trai và số bé gái bằng nhau, và số cặp gồm một bé trai và một bé gái bằng số cặp còn lại. Chứng minh rằng số trẻ em trong nhóm chia hết cho $$8$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 19 (MMO 1959, vòng hai, 7.5).** Cho các số $$x_i = \pm 1$$, $$i = 1, \ldots, n$$. Chứng minh rằng nếu $$x_1 x_2 + x_2 x_3 + \cdots + x_{n-1} x_n + x_n x_1 = 0$$ thì $$n$$ chia hết cho $$4$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 20 (MMO 1971, vòng hai, 10.1).** Tại các đỉnh của một $$n$$-giác đều người ta đặt các số $$1$$ hoặc $$-1$$. Nếu quay đa giác một góc bất kỳ $$2k\pi / n$$, $$k = 1, \ldots, n - 1$$, nhân các số ở các đỉnh trùng nhau rồi cộng tất cả các tích đó lại thì kết quả bằng $$0$$. Chứng minh rằng $$n$$ là bình phương của một số nguyên.
</div>

Trong Bài 20[^19], như bây giờ không khó đoán ra, thực chất cũng đang nói về ma trận Hadamard, hay chính xác hơn là các ma trận Hadamard có thêm tính chất vòng (circulant). Tại kỳ Olympic người ta cũng yêu cầu tìm tất cả các ma trận như vậy. Ban giám khảo không biết đáp số của bài toán đó, và bài toán mang tên «vấn đề Zelevinsky»[^20]. Trước đó nữa, nó đã nổi tiếng với tên gọi *bài toán Ryser về ma trận Hadamard vòng*. Cho đến nay nó vẫn chưa được giải quyết.

### 3.2. Mã cân bằng cách đều

Ẩn sau thuật ngữ này là một khái niệm khá đơn giản, thực chất xuất hiện trong bài toán sau (đã được xét trong [4]).

<div class="textbook-statement" markdown="1">
**Bài 21.** Cho $$10$$ tập hợp, mỗi tập gồm $$4$$ phần tử, trong đó hợp của hai tập bất kỳ có đúng $$7$$ phần tử. Hợp của cả $$10$$ tập hợp có thể có bao nhiêu phần tử? Hãy chỉ ra tất cả các giá trị có thể có.
</div>

**Đáp số:** $$1 + 3 \cdot 10 = 31$$ và $$1 + 3 + 3^2 = 13$$.

Giả sử hợp của các tập này gồm $$m$$ phần tử. Cho tương ứng mỗi tập hợp với một bộ gồm các số $$0$$ và $$1$$ có $$4$$ chữ số $$1$$ tại các vị trí ứng với phần tử của tập đó, ta được một tập các đỉnh của hình lập phương nhị phân $$m$$ chiều nằm trên lớp thứ tư (tức là có trọng lượng $$4$$). Giả thiết bài toán có nghĩa là khoảng cách giữa mọi cặp đỉnh này đều bằng $$7$$ (mỗi cặp giao nhau đúng $$1$$ phần tử, nên hiệu đối xứng có $$6$$ phần tử — ghi chú: trong bản gốc in là $$7$$ nhưng thực ra hai tập $$4$$ phần tử có hợp $$7$$ phần tử thì giao nhau $$1$$ phần tử và khoảng cách Hamming là $$6$$). Các mã nằm trên cùng một lớp, tức gồm các bộ cùng trọng lượng, gọi là *mã cân bằng* (mã trọng lượng không đổi), còn các mã có khoảng cách giữa hai từ bất kỳ đều bằng nhau gọi là *mã cách đều*. Bài toán mô tả tất cả các mã cân bằng cách đều là cực kỳ khó.

<div class="textbook-statement" markdown="1">
**Bài 22.** Chứng minh rằng một mã cách đều cực đại có độ dài mã $$n = q^2 + q + 1$$, trọng lượng $$q + 1$$ và khoảng cách $$2q + 1$$ (tức $$2q$$) có lực lượng không quá $$q^2 + q + 1$$. Dấu bằng xảy ra khi và chỉ khi tồn tại mặt phẳng xạ ảnh cấp $$q$$.
</div>

## § 4. Ví dụ đơn giản nhất về mã sửa một lỗi

> *Mọi thứ nên được làm cho đơn giản nhất có thể, nhưng không được đơn giản hơn.*
> — Albert Einstein

Claude Shannon[^21] đã đề xướng ý tưởng mã hóa chống nhiễu (mã hóa sửa lỗi). Xét một ví dụ về mã sửa một lỗi (trường hợp riêng không tầm thường đơn giản nhất của mã Hamming). Giả sử cần truyền một từ nhị phân $$(x_1, x_2, x_3, x_4)$$. Thêm vào đó các ký hiệu kiểm tra $$x_5 = x_1 + x_3 + x_4$$, $$x_6 = x_1 + x_2 + x_4$$, $$x_7 = x_1 + x_2 + x_3$$ (dấu $$+$$ ở đây ký hiệu phép cộng theo môđun $$2$$; các ký hiệu $$x_1, x_2, x_3, x_4$$ gọi là *ký hiệu thông tin*). Quy trình tính các ký hiệu kiểm tra từ các ký hiệu thông tin rồi lập thành từ mã (thông điệp đã mã hóa) được gọi là *mã hóa* (ánh xạ từ thông điệp gốc sang từ mã cũng gọi như vậy).

Theo ngôn ngữ ma trận, trong ví dụ đang xét việc mã hóa quy về việc nhân ma trận $$M$$ với vectơ chuyển vị $$(x_1, x_2, x_3, x_4)^T$$ (tức là vectơ viết thành cột):

$$
\begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
1 & 0 & 1 & 1 \\
1 & 1 & 0 & 1 \\
1 & 1 & 1 & 0
\end{pmatrix}
\begin{pmatrix}
x_1 \\ x_2 \\ x_3 \\ x_4
\end{pmatrix}
=
\begin{pmatrix}
x_1 \\ x_2 \\ x_3 \\ x_4 \\ x_5 \\ x_6 \\ x_7
\end{pmatrix}.
$$

Ta truyền thông điệp đã mã hóa $$c = (x_1, \ldots, x_7)$$ và nhận được thông điệp bị nhiễu $$r = c + e$$, trong đó $$e = (e_1, \ldots, e_7)$$ là *vectơ lỗi*. Trong ví dụ của ta nó có trọng lượng $$1$$, vì theo giả thiết lỗi (nếu xảy ra) chỉ có thể xảy ra ở một vị trí. Ví dụ, có thể $$e = e_3 = (0, 0, 1, 0, 0, 0, 0)$$. Khi đó

$$
r = c + e = (c_1, c_2, c_3 + 1, c_4, c_5, c_6, c_7) = (c_1, c_2, \bar{c}_3, c_4, c_5, c_6, c_7),
$$

trong đó $$\bar{0} = 1$$, $$\bar{1} = 0$$. Số $$3$$ trong trường hợp này là *vị trí lỗi*. Để xác định vị trí lỗi (tức là tìm ra chính lỗi đó), có thể tính các *tổng kiểm tra*:

$$
\begin{aligned}
S_1 &= r_1 + r_3 + r_4 + r_5, \\
S_2 &= r_1 + r_2 + r_4 + r_6, \\
S_3 &= r_1 + r_2 + r_3 + r_7.
\end{aligned}
$$

Trực quan hóa tất cả các tổng này được minh họa trên Hình 1 trong bản gốc (ba đường tròn giao nhau $$S_1, S_2, S_3$$: tâm chung chứa $$r_1$$, các vùng giao đôi chứa $$r_4, r_3, r_2$$, các vùng riêng chứa $$r_5, r_6, r_7$$). Mỗi tổng nằm trong đường tròn của mình. Theo ngôn ngữ ma trận, thủ tục này tương đương với việc nhân ma trận với vectơ:

$$
\begin{pmatrix}
1 & 0 & 1 & 1 & 1 & 0 & 0 \\
1 & 1 & 0 & 1 & 0 & 1 & 0 \\
1 & 1 & 1 & 0 & 0 & 0 & 1
\end{pmatrix}
\begin{pmatrix}
r_1 \\ r_2 \\ r_3 \\ r_4 \\ r_5 \\ r_6 \\ r_7
\end{pmatrix}
=
\begin{pmatrix}
S_1 \\ S_2 \\ S_3
\end{pmatrix}.
$$

Ma trận $$H$$ trên được gọi là *ma trận kiểm tra* của mã. Trong ký hiệu rút gọn, phép nhân ma trận $$H$$ với vectơ $$r^T$$ được viết là $$S = H r^T$$ (trong đó $$S$$ là vectơ cột $$(S_1, S_2, S_3)^T$$).

Nhận xét rằng ma trận $$H$$ được chọn sao cho $$H c^T = 0$$ (trong đó $$0$$ là vectơ cột không) với mọi vectơ mã $$c$$. Điều này có thể kiểm tra trực tiếp (thậm chí không cần dùng ma trận, chỉ việc thay $$x_5, x_6, x_7$$ trong ba tổng $$S_i$$ bằng biểu thức của chúng qua $$(x_1, x_2, x_3, x_4)$$). Theo ngôn ngữ ma trận, điều này cũng dễ thấy. Nhận xét rằng ma trận $$M$$ có thể viết dưới dạng

$$
\begin{pmatrix} E \\ A \end{pmatrix},
$$

trong đó $$E$$ là ma trận đơn vị[^22] cỡ $$4 \times 4$$, còn $$A$$ là ma trận cỡ $$3 \times 4$$. Ma trận $$H$$ được ghép từ cùng ma trận con $$A$$ và ma trận đơn vị cỡ $$3 \times 3$$, nên

$$
H c^T = A \cdot (x_1, x_2, x_3, x_4)^T + E \cdot (x_5, x_6, x_7)^T = A \cdot (x_1, x_2, x_3, x_4)^T + (x_5, x_6, x_7)^T = 0^T,
$$

vì theo đẳng thức

$$
M \cdot (x_1, x_2, x_3, x_4)^T = (x_1, x_2, x_3, x_4, x_5, x_6, x_7)^T
$$

ta có

$$
A \cdot (x_1, x_2, x_3, x_4)^T = (x_5, x_6, x_7)^T.
$$

Sử dụng các tính chất dễ kiểm tra của phép nhân và phép cộng ma trận, ta thu được

$$
S = H r^T = H(c^T + e^T) = H e^T = H_i,
$$

trong đó $$e$$ là vectơ chỉ có một chữ số $$1$$ tại vị trí thứ $$i$$, và $$H_i$$ là cột thứ $$i$$ của ma trận $$H$$ (đẳng thức này cũng có thể kiểm tra trực tiếp bằng cách thay $$r_j$$ trong các tổng $$S_i$$ bằng $$c_j + e_j = x_j + e_j$$). Nhận xét rằng tất cả các cột của ma trận $$H$$ đều phân biệt và khác không[^23]. Do đó từ cột $$H_i$$ có thể xác định duy nhất chỉ số của nó, tức là vị trí lỗi. Còn nếu không có lỗi thì hiển nhiên $$S = H r^T = H c^T = 0$$, và điều đó kiểm tra được bằng cách so sánh $$S$$ với vectơ cột không (nếu $$S$$ khác không thì chắc chắn đã có lỗi). Để xác định vị trí lỗi từ vectơ $$S$$ đã tính (được gọi là *hội chứng*, syndrome), ta có thể chuẩn bị sẵn một bảng gồm số thứ tự vị trí lỗi, chẳng hạn viết dưới dạng nhị phân. Bảng này có tám dòng, đánh số bằng các bộ nhị phân độ dài $$3$$. Nếu không có lỗi thì coi số thứ tự bằng $$0$$.

Nếu ma trận kiểm tra có dạng

$$
\begin{pmatrix}
1 & 1 & 1 & 1 & 0 & 0 & 0 \\
1 & 1 & 0 & 0 & 1 & 1 & 0 \\
1 & 0 & 1 & 0 & 1 & 0 & 1
\end{pmatrix},
$$

thì thậm chí không cần bảng đó, vì hội chứng $$S$$ trong trường hợp này trùng đúng với biểu diễn nhị phân của vị trí lỗi. Tất nhiên khi đó ma trận $$M$$ cũng phải thay đổi tương ứng.

Mã vừa xây dựng là một trường hợp riêng của *mã Hamming*, sẽ được xét ngay sau đây. Khi độ dài từ mã bằng $$31$$, ý tưởng xây dựng mã rất gần với Bài 5 do nhà toán học Pháp Lucas đề xuất từ thế kỷ XIX (điều này sẽ rõ sau khi đọc § 5). Và ba bài toán sau đây cũng rất gần gũi với nó.

<div class="textbook-statement" markdown="1">
**Bài 23 (từ kho bài Olympic Moscow).** Trong một tập hợp gồm $$n$$ phần tử người ta chọn ra $$5n$$ tập con hai phần tử phân biệt. Chứng minh rằng bằng cách lấy hợp từng cặp chúng với nhau, có thể thu được ít nhất $$45n$$ tập con ba phần tử.
</div>

<div class="textbook-statement" markdown="1">
**Bài 24.** Trong số $$63$$ đồng xu hãy tìm ra đồng xu giả chỉ bằng $$6$$ lần cân, biết rằng nó nhẹ hơn các đồng xu thật. Mỗi lần cân có thể cân đồng thời nhiều đồng xu (trên bàn cân chỉ khối lượng). Kế hoạch cân phải được lập sẵn từ trước.
</div>

<div class="textbook-statement" markdown="1">
**Bài 25 (MMO 1990, 8.5).** Một bảng gồm $$64$$ bóng đèn được điều khiển bởi $$64$$ nút bấm: mỗi bóng đèn ứng với một nút riêng. Trong một lần bật, có thể bấm đồng thời một tập nút bất kỳ và ghi lại những bóng đèn nào sáng lên. Cần ít nhất bao nhiêu lần bật để biết rõ toàn bộ bảng đèn: bóng đèn nào do nút nào điều khiển?
</div>

Hãy chú ý đến một vài tính chất của mã vừa xây dựng. Lực lượng của nó bằng $$2^4 = 16$$, tổng môđun $$2$$ của hai từ mã bất kỳ lại là một từ mã (tức đây là mã tuyến tính), khoảng cách của mã bằng $$3$$. Nó không thể nhỏ hơn $$3$$, nếu không đã không sửa được lỗi; ta cũng có thể tính trực tiếp bằng nhận xét $$d(a, b) = d(a + b, 0)$$. Vì mã chứa từ mã trọng lượng $$0$$ (từ không) và khoảng cách mã bằng $$3$$, nên mã không có từ nào trọng lượng $$1$$ hay $$2$$. Với mỗi từ mã, xét quả cầu bán kính $$1$$ có tâm là từ đó. Quả cầu này chứa, ngoài tâm ra, còn $$7$$ bộ nhị phân khác (các đỉnh của hình lập phương nhị phân bảy chiều) thu được khi đổi đúng một trong bảy ký hiệu của từ tâm thành ký hiệu ngược lại.

*(Trong bản gốc tại trang 160 có Hình 2: Hình lập phương bảy chiều.)*

Các quả cầu có tâm tại các từ mã này không giao nhau[^24] (không có đỉnh chung), do đó gộp lại chứa $$2^4 \cdot 8 = 2^7$$ đỉnh phân biệt của hình lập phương, tức là toàn bộ các đỉnh của nó (hình lập phương bảy chiều có $$2^7$$ đỉnh). Những cách phủ chính xác hình lập phương nhiều chiều bằng các quả cầu không giao nhau như vậy gọi là *hoàn hảo*, và các mã tương ứng gọi là *mã hoàn hảo*.

Trong [4], chỉ xuất phát từ tính hoàn hảo của mã nêu trên, đã giải thích cách xác định duy nhất số đỉnh mã trên lớp thứ ba của hình lập phương bảy chiều[^25] (xem Hình 2).

Ở đó đã tìm ra *phổ trọng lượng* của nó, tức là số lượng từ ứng với mỗi trọng lượng cho trước:

$$
a_0 = 1, \quad a_1 = 0, \quad a_2 = 0, \quad a_3 = 7, \quad a_4 = 7, \quad a_5 = 0, \quad a_6 = 0, \quad a_7 = 1.
$$

Cũng ở đó giải thích rằng các từ mã trọng lượng $$3$$ xác định một cấu hình tổ hợp thú vị — *hệ bộ ba Steiner*[^26], và chỉ ra rằng hệ bộ ba này đẳng cấu với cấu hình bảy đường thẳng ba điểm trong mặt phẳng xạ ảnh trên bảy điểm — gọi là *mặt phẳng Fano*[^27] (Hình 3 trong bản gốc).

Các mã mà mọi đỉnh đều nằm trên cùng một lớp của hình lập phương gọi là *mã cân bằng*. Như vậy mã cực đại trọng lượng $$3$$ có độ dài khối $$7$$ cũng có lực lượng $$7$$. Các từ mã trọng lượng $$4$$ cũng xác định một cấu hình tổ hợp thú vị. Mỗi từ đó xác định một tập con bốn phần tử trong $$\{1, 2, 3, 4, 5, 6, 7\}$$ gồm các chỉ số vị trí có chữ số $$1$$. Hệ gồm bảy bộ bốn này tạo thành một ví dụ về *thiết kế khối* (block design), trong đó mỗi cặp phần tử thuộc về đúng hai bộ bốn[^28].

Hai cấu hình (thiết kế khối) nêu trên của lớp thứ ba và lớp thứ tư còn có một tính chất thú vị nữa: chúng đối ngẫu với nhau, nghĩa là các bộ bốn của thiết kế thứ hai chính là phần bù của các bộ ba trong thiết kế thứ nhất đối với tập $$\{1, \ldots, 7\}$$.

## § 5. Mã Hamming

> *Hai cuối tuần liền tôi đến phòng máy và phát hiện toàn bộ dữ liệu của mình bị đổ ra và chẳng có gì được thực hiện. Tôi điên tiết lên, vì tôi cần kết quả, mà hai cuối tuần lại trôi đi vô ích. Thế là tôi tự nhủ: «Chết tiệt, nếu cái máy có thể phát hiện ra lỗi, thì điều gì ngăn cản nó xác định lỗi xảy ra ở đâu và tự sửa lỗi đó?»*
> — Richard Hamming, theo J. MacCormick, «Chín thuật toán làm thay đổi thế giới»

Hãy bắt đầu từ mã Hamming nhị phân. Ta có thể xây dựng nó chẳng hạn như sau. Cho $$n = 2^m - 1$$, $$k = n - m$$, và gọi $$x_1, \ldots, x_k$$ là vectơ thông tin cần mã hóa. Thêm vào đó các ký hiệu kiểm tra $$x_{k+1}, \ldots, x_n$$, để tính chúng ta nhân vectơ cột $$X = (x_1, \ldots, x_k)^T$$ với ma trận cỡ $$(m, k)$$ là $$M_n$$ (gồm $$m$$ hàng và $$k$$ cột) mà các cột là tất cả các bộ độ dài $$m$$ gồm $$0$$ và $$1$$ có chứa ít nhất hai chữ số $$1$$ (có đúng $$2^m - 1 - m = n - m = k$$ bộ như vậy). Bổ sung thêm vào ma trận này $$m$$ cột mỗi cột chứa đúng một chữ số $$1$$ (có thể coi chúng lập thành ma trận vuông có các số $$1$$ trên đường chéo), ta nhận được ma trận cỡ $$(m, n)$$ là $$H_n$$ mà các cột là tất cả các bộ độ dài $$m$$ khác không gồm $$0$$ và $$1$$. Giống như trong § 4, có thể kiểm tra rằng với mọi từ mã $$x = (x_1, \ldots, x_n)$$ đều có đẳng thức ma trận

$$
H_n x^T = 0.
$$

Ma trận $$H$$ (sau đây bỏ chỉ số $$n$$) được gọi là *ma trận kiểm tra* của mã này. Nó không chỉ cho phép kiểm tra một từ $$c$$ đã cho có phải là từ mã hay không, mà còn tìm được lỗi nếu xảy ra đúng một lỗi. Thật vậy, giống như trong § 4, ta có

$$
S = H r^T = H(c^T + e^T) = H e^T = H_i,
$$

trong đó $$e$$ là vectơ lỗi có đúng một chữ số $$1$$ tại vị trí thứ $$i$$, còn $$H_i$$ là cột thứ $$i$$ của ma trận $$H$$. Vì mọi cột đều phân biệt và khác vectơ không nên từ vectơ hội chứng $$S$$ có thể tìm duy nhất vị trí lỗi.

Giống như trong § 4, xét các tính chất của mã vừa dựng. Lực lượng của nó bằng $$2^k$$, nó tuyến tính, số chiều của nó như một không gian tuyến tính trên trường hai phần tử bằng $$k$$ (vì nếu cơ sở không gian gồm $$k$$ vectơ thì không gian gồm tất cả các tổng có thể của chúng, có đúng $$2^k$$ tổng, kể cả tổng rỗng bằng $$0$$ theo định nghĩa), khoảng cách của mã bằng $$3$$ (không thể nhỏ hơn $$3$$, nếu không nó đã không sửa được lỗi). Vì mã có từ mã trọng lượng $$0$$ (từ không) và khoảng cách bằng $$3$$ nên không có từ mã trọng lượng $$1$$ hay $$2$$. Với mỗi từ mã xét quả cầu bán kính $$1$$ có tâm tại từ đó. Quả cầu này chứa, ngoài tâm ra, còn $$n$$ bộ nhị phân (đỉnh của hình lập phương nhị phân $$n$$ chiều). Các quả cầu có tâm tại các từ mã không giao nhau nên hợp lại chứa $$2^k \cdot (n + 1) = 2^{k+m} = 2^n$$ đỉnh phân biệt của hình lập phương, tức là toàn bộ các đỉnh. Do đó mã Hamming $$H_n$$ là mã *hoàn hảo* (và *xếp chặt*). Hiển nhiên nó cũng nằm trên cận xếp cầu. Ngược lại, mọi mã cực đại có khoảng cách $$3$$ đạt cận đều có cùng các tham số như mã Hamming. Thật vậy, nếu dấu bằng trong đánh giá $$m(n, 3) \leqslant 2^n / (n + 1)$$ đạt được thì $$n + 1 = 2^m$$ (nếu không phân số này không phải số nguyên), suy ra $$m(n, 3) = 2^{n-m}$$. Như vậy Bài 3 đã được giải hoàn toàn, và giờ có thể dễ dàng giải Bài 26.

<div class="textbook-statement" markdown="1">
**Bài 26.** Có phải lúc nào cũng đoán được một số từ $$1$$ đến $$2048$$ bằng $$15$$ câu hỏi «có» hoặc «không», nếu người trả lời có thể nói sai tối đa một lần hay không? Các câu hỏi phải được soạn sẵn từ trước.
</div>

Thêm một bài toán nữa về cùng chủ đề:

<div class="textbook-statement" markdown="1">
**Bài 27 [19, p. 120].** Ba nhà hiền triết đội mũ có một trong hai màu. Người dẫn chương trình đội mũ cho họ sao cho mỗi người nhìn thấy mũ của hai người kia, nhưng không thấy mũ của mình và không biết màu của nó. Theo hiệu lệnh, cả ba đồng thời nói ra màu mũ. Mỗi người chỉ được dựa trên màu mũ mình nhìn thấy ở những người khác, nhưng được phép *bỏ qua* (từ chối đoán). Các nhà hiền triết thắng chỉ khi có ít nhất một người đoán đúng và không có ai đoán sai. Trước khi thi, họ được biết luật chơi và được phép bàn bạc chiến thuật. *Chiến thuật tối ưu* là chiến thuật cho số trường hợp thắng lớn nhất trong tất cả các cách đội mũ có thể.

a) Hãy đề xuất một chiến thuật để các nhà hiền triết thắng trong hơn một nửa số trường hợp.

b) Hãy tìm chiến thuật tối ưu và chứng minh nó tối ưu.
</div>

### 5.1. Mã Hamming $$q$$-phân

> *Tôi là cô gái nghèo, học toán rất dở! Cứ lớn hơn hai là với tôi đã thành toán cao cấp ngay rồi!*
> — Dmitri Emets, «Tanya Grotter»

Trong một số trường hợp cũng tồn tại các mã $$q$$-phân hoàn hảo. Chúng có thể đạt cận Hamming chẳng hạn khi $$1 + (q - 1)n = q^m$$. Khi đó lực lượng của mã sẽ bằng $$q^{n-m}$$, trong đó $$n$$ là độ dài khối. Những mã như vậy có thể xây dựng được nếu tồn tại một trường hữu hạn gồm $$q$$ phần tử[^29].

Một *trường* là một tập hợp bất kỳ trên đó định nghĩa hai phép toán cộng và nhân thỏa mãn cùng các luật như phép cộng và nhân số hữu tỷ, tức là giao hoán: $$a + b = b + a$$, $$ab = ba$$; kết hợp: $$(a + b) + c = a + (b + c)$$, $$(ab)c = a(bc)$$; phân phối: $$a(b + c) = ab + ac$$; thỏa mãn các đồng nhất thức $$a + 0 = a$$, $$a \cdot 1 = a$$; và có các phép toán ngược xác định duy nhất là phép trừ $$a - b$$ và phép chia $$a/b$$ (với $$b \neq 0$$) thỏa mãn $$(a - b) + b = a$$, $$(a/b)b = a$$. Từ đại số ta biết rằng cấp (số phần tử) $$q$$ của mọi trường hữu hạn đều là lũy thừa của một số nguyên tố $$p$$, $$q = p^r$$, và với mọi $$q$$ như thế tồn tại duy nhất[^30] một trường cấp $$q$$ gọi là *trường Galois*[^31], ký hiệu $$\mathrm{GF}(q)$$. Chẳng hạn $$\mathrm{GF}(2) = (\{0, 1\}, \oplus, \cdot)$$.

Hãy xây dựng trên trường $$\mathrm{GF}(q)$$ các mã là tổng quát hóa của mã Hamming. Với mỗi vectơ khác không $$v$$ độ dài $$m$$ trên trường $$\mathrm{GF}(q)$$, xét tập các vectơ cùng phương $$\lambda v$$ với $$\lambda \in \mathrm{GF}(q) \setminus \{0\}$$. Tập hợp này (bổ sung vectơ không) tạo thành một đường thẳng trong không gian $$\mathrm{GF}(q)^m$$ đi qua gốc tọa độ. Trên mỗi đường thẳng như vậy (có tất cả $$n = (q^m - 1)/(q - 1)$$ đường thẳng, vì chúng chỉ có đúng một điểm chung là gốc tọa độ), chọn một điểm khác gốc tọa độ; ví dụ có thể chọn điểm có tọa độ cuối cùng bằng $$1$$. Điều này luôn làm được, trừ khi mọi điểm trên đường thẳng có tọa độ cuối bằng $$0$$. Khi đó chọn điểm có tọa độ kế cuối bằng $$1$$. Nếu vẫn không có thì chọn tọa độ thứ ba từ cuối bằng $$1$$, v.v. Điểm được chọn trên đường thẳng (và vectơ chỉ phương tương ứng) xác định duy nhất. Mọi vectơ khác trên đường thẳng thu được bằng cách nhân với phần tử của trường (nhân với $$0$$ ra vectơ không). Hiển nhiên mọi vectơ khác không của $$\mathrm{GF}(q)^m$$ đều nhận được từ đúng một trong các vectơ $$v_1, \ldots, v_n$$ kể trên bằng cách nhân với một phần tử khác không của trường, và biểu diễn này là duy nhất.

Xét ma trận cỡ $$(m, n)$$ là $$H_n$$ trên trường $$\mathrm{GF}(q)$$ có các cột là các vectơ $$v_1, \ldots, v_n$$ đó. Định nghĩa mã là tập tất cả các vectơ $$c$$ sao cho $$H c^T = 0$$ (tức là không gian nhân của ma trận này). Khi đó $$H_n$$ là ma trận kiểm tra của mã. Mã sửa được một lỗi, vì giống như trong § 4, ta có

$$
S = H r^T = H(c^T + e^T) = H e^T = e_i H_i,
$$

trong đó $$e$$ là vectơ lỗi có một ký hiệu khác không $$e_i$$ ở vị trí thứ $$i$$, còn $$H_i$$ là cột thứ $$i$$ của ma trận $$H$$. Vì mọi cột đều phân biệt, khác không, và tích của chúng với các phần tử khác không của trường cũng đều phân biệt, nên từ vectơ $$S$$ có thể tìm duy nhất cả vị trí lỗi $$i$$ lẫn độ lớn lỗi $$e_i$$. Vì ma trận $$H_n$$ (sau một phép hoán vị thích hợp các cột) chứa ma trận con đơn vị cỡ $$(m, m)$$, nên số chiều của mã (số chiều không gian nhân) bằng $$n - m$$, suy ra lực lượng của nó bằng $$q^{n-m}$$ (tập mọi tổ hợp tuyến tính của các vectơ cơ sở trên trường $$\mathrm{GF}(q)$$ có lực lượng $$q^{n-m}$$), tức là mã nằm đúng trên cận xếp cầu và do đó là *mã hoàn hảo*. Như vậy câu d) của Bài 4 đã được giải. Lời giải câu b) bạn đọc có thể tìm trong [2, tr. 165–166].

## § 6. Mã Reed – Solomon

> *Trong những trường Galois đầy hoa, các căn nguyên thủy khiêu vũ hàng giờ liền.[^32]*
> — S. B. Weinstein (*IEEE Transactions on Information Theory*, 1971)

Cho $$q > 2$$ là một số nguyên tố (hoặc lũy thừa số nguyên tố). Nhắc lại rằng một *mã tuyến tính $$q$$-phân* $$C$$ độ dài $$n$$ và số chiều $$k$$ (viết tắt là $$[n, k]$$-mã) là một không gian con tuyến tính $$k$$ chiều bất kỳ $$C$$ của không gian $$\mathrm{GF}(q)^n$$ gồm tất cả các vectơ $$n$$ chiều trên trường $$\mathrm{GF}(q)$$. Dễ thấy khoảng cách mã của mã tuyến tính bằng trọng lượng nhỏ nhất của một từ mã khác không. Nếu $$[n, k]$$-mã có khoảng cách mã $$d$$ thì gọi là $$[n, k, d]$$-mã.

Cách đơn giản nhất để xây dựng *mã Reed – Solomon*[^33] trên trường $$\mathrm{GF}(q)$$ (viết tắt là RS-mã) như sau. Cho $$k < n \leqslant q$$. Cho tương ứng mỗi vectơ $$a = (a_0, \ldots, a_{k-1}) \in \mathrm{GF}(q)^k$$ với đa thức

$$
a(x) = a_0 + a_1 x + \cdots + a_{k-1} x^{k-1}
$$

bậc không quá $$k - 1$$ trên trường $$\mathrm{GF}(q)$$. Cho $$x_1, \ldots, x_n \in \mathrm{GF}(q)$$ là các phần tử phân biệt của trường này. Xét ánh xạ (tuyến tính) $$l \colon \mathrm{GF}(q)^k \to \mathrm{GF}(q)^n$$ xác định bởi

$$
l(a) = (a(x_1), \ldots, a(x_n)) \in \mathrm{GF}(q)^n.
$$

Ảnh $$l(\mathrm{GF}(q)^k) \subset \mathrm{GF}(q)^n$$ của ánh xạ này là một mã tuyến tính $$C$$ gọi là *RS-mã*. Do bất đẳng thức $$n > k$$, đa thức $$a(x)$$ bậc không quá $$k - 1$$ được khôi phục duy nhất từ các giá trị của nó tại $$n$$ điểm, nên ánh xạ $$l \colon \mathrm{GF}(q)^k \to C$$ là song ánh. Suy ra lực lượng của mã $$C$$ bằng $$q^k$$, do đó số chiều bằng $$k$$. Khoảng cách mã $$d(C) \geqslant n - k + 1$$, vì với mọi đa thức khác không $$a(x)$$, vectơ giá trị $$(a(x_1), \ldots, a(x_n)) \in C \subset \mathrm{GF}(q)^n$$ có trọng lượng không nhỏ hơn $$n - k + 1$$, do một đa thức khác không bậc không quá $$k - 1$$ có tối đa $$k - 1$$ nghiệm.

Thực ra $$d(C) = n - k + 1$$, vì theo *cận Singleton*, đối với mọi $$[n, k]$$-mã ta đều có $$d(C) \leqslant n - k + 1$$. Các mã nằm trên cận này gọi là *mã có khoảng cách cực đại* (*maximum-distance separable*, MDS-mã). RS-mã chính là các mã như vậy. Các mã nhị phân không tầm thường không đạt được cận này.

Định lý tương ứng còn có thể phát biểu như sau (định nghĩa $$m_q(n, d)$$ xem ở § 2):

**Định lý 4 (cận Singleton[^34], hay cận chiếu).**

$$
m_q(n, d) \leqslant q^{n - d + 1}.
$$

*Chứng minh.* Chỉ cần chiếu tất cả $$q^k$$ từ mã xuống không gian con $$\mathrm{GF}(q)^{k-1}$$ bằng cách xóa (hay thay bằng $$0$$) $$n - k + 1$$ tọa độ cuối cùng của từ mã và giữ nguyên $$k - 1$$ tọa độ đầu. Theo nguyên lý Dirichlet, có hai từ mã nào đó cho cùng hình chiếu, tức là $$k - 1$$ tọa độ đầu của chúng trùng nhau, do đó khoảng cách giữa chúng không quá $$n - k + 1$$. Vậy $$d \leqslant n - k + 1$$ (điều này cũng đúng cho cả mã phi tuyến có lực lượng lớn hơn $$q^{k-1}$$). $$\square$$

Bây giờ có thể giải dễ dàng Bài 28 và Bài 29.

<div class="textbook-statement" markdown="1">
**Bài 28.** Trên bàn cờ $$k$$-phân $$n$$ chiều đặt $$k^m + 1$$ quân xe. Chứng minh rằng tồn tại hai quân xe có tọa độ khác nhau ở không quá $$n - m$$ vị trí. Đặc biệt, nếu $$m = n - 1$$ thì có hai quân xe tấn công lẫn nhau.
</div>

<div class="textbook-statement" markdown="1">
**Bài 29.** Nếu $$k$$ là lũy thừa của một số nguyên tố và $$n > m + 1$$, thì trong Bài 28 có thể đặt $$k^{m+1}$$ quân xe sao cho tọa độ của hai quân bất kỳ khác nhau ở ít nhất $$n - m$$ vị trí. Đặc biệt, nếu $$m = n - 2$$ thì trên bàn cờ $$k$$-phân $$n$$ chiều có thể đặt $$k^{n-1}$$ quân xe không tấn công lẫn nhau. (Khi $$n = 2$$ điều này hiển nhiên.)
</div>

Còn với Bài 30 chúng tôi đưa ra đáp số và chỉ dẫn.

<div class="textbook-statement" markdown="1">
**Bài 30.** Bạn bước vào một căn phòng, trên bàn có một bàn cờ vua mà một số ô đang đặt quân cờ. Người ta báo cho bạn tọa độ một ô trên bàn cờ và giao nhiệm vụ truyền thông tin về ô đó cho người bạn sẽ bước vào phòng sau bạn. Việc nhấc một quân cờ ra hoặc đặt một quân cờ vào ô trống được tính là một nước đi. Sau khi rời phòng bạn không có cơ hội gặp hay liên lạc gì với bạn mình. Trước khi bạn mình vào phòng, thế cờ không thay đổi. Nhưng trước khi bạn vào phòng, hai người được phép bàn bạc thống nhất kế hoạch. Cần ít nhất bao nhiêu nước đi để hoàn thành nhiệm vụ?
</div>

**Đáp số:** chỉ cần một nước đi.

*Chỉ dẫn.* Tọa độ của ô có thể «mã hóa» bằng một bộ nhị phân độ dài $$6$$. Vị trí các quân trên bàn cờ xác định một bộ nhị phân độ dài $$64$$. Hãy dùng ma trận kiểm tra của mã tuyến tính $$[64, 58]$$, tức là mã Hamming mở rộng thêm tọa độ thứ $$0$$. Đây là ma trận nhị phân cỡ $$(6, 64)$$ mà tất cả các cột đều phân biệt (có thể bỏ cột không và dùng ma trận cỡ $$(6, 63)$$ — ma trận kiểm tra của mã Hamming thường). Khi nhân bộ nhị phân độ dài $$64$$ với ma trận này, bằng cách đổi nó tại một vị trí, ta có thể nhận được bất kỳ vectơ đích nào cho trước. Vectơ đó được chọn để «mã hóa» đúng ô cần truyền.

Thêm một bài toán nữa về cùng chủ đề:

<div class="textbook-statement" markdown="1">
**Bài 31 [19, p. 121].** Một điệp viên được cài vào nước ngoài chỉ có thể liên lạc với trung tâm nhờ đài phát thanh địa phương, mỗi ngày phát đi một bản tin dài $$255$$ bit. Điệp viên tiếp cận được nội dung bản tin trước khi phát sóng, nhưng tất cả những gì anh ta có thể làm là sửa đúng một bit trong bản tin (hoặc không sửa gì). Mỗi ngày điệp viên có thể truyền được tối đa bao nhiêu bit thông tin về trung tâm? (Tất nhiên anh ta có thể và nên bàn trước với trung tâm về cách mã hóa/giải mã.)
</div>

## § 7. Định lý Zarankiewicz và giải mã

> *Hamilton mở bừa một trang sách và thấy rằng cuốn sách, nhìn bề ngoài, là một tuyển tập những ý tưởng điên rồ nhất...*
> — Richard Tierney, «Tiếng thét trong bóng tối»

Một mã $$C$$ độ dài khối $$n$$ được gọi là *giải mã theo danh sách $$ (e, l) $$* nếu với mọi từ $$y$$ độ dài $$n$$, trong quả cầu Hamming $$B(y, e)$$ bán kính $$e$$ tâm $$y$$ có không quá $$l$$ từ mã, tức là $$\lvert B(y, e) \cap C \rvert \leqslant l$$. Sudan và Guruswami[^35] [18] đã chứng minh[^36] định lý sau:

**Định lý 5.** *Mọi $$(n, k, d)$$-mã đều giải mã theo danh sách $$(e, n(d - e))$$ khi $$e < n - \sqrt{(n - d)n}$$. Đặc biệt, mọi $$RS(n, k)_q$$-mã đều giải mã theo danh sách $$(e, n(d - e))$$ khi $$e < n - \sqrt{(k - 1)n}$$.*

*Chứng minh.* Hiển nhiên rằng

$$
n - d = \sqrt{n - d}\sqrt{n - d} < \sqrt{(n - d)n} \quad \text{và} \quad n - \sqrt{(n - d)n} \geqslant \frac{d}{2},
$$

vì

$$
n - \frac{d}{2} = \frac{n + (n - d)}{2} \geqslant \sqrt{(n - d)n}
$$

theo bất đẳng thức giữa trung bình cộng và trung bình nhân.

Định lý 5 được suy ra từ định lý Zarankiewicz phát biểu ở Bài 6. Gọi $$c_j \in B(y, e) \cap C$$, $$j \leqslant m$$, là tất cả các từ mã nằm trong quả cầu $$B(y, e)$$, trong đó $$y = (y_1, \ldots, y_n)$$ là một từ tùy ý độ dài $$n$$ trong bảng chữ cái mã. Cần chứng minh rằng $$m \leqslant n(d - e)$$.

Định nghĩa ma trận cỡ $$(n, m)$$ là $$A$$ gồm các số $$0$$ và $$1$$ sao cho $$a_{i, j} = 1 \Leftrightarrow y_i = c_{j, i}$$, trong đó $$c_{j, i}$$ là tọa độ thứ $$i$$ của vectơ $$c_j$$. Vì với mọi $$j_1 \neq j_2$$, theo định nghĩa khoảng cách mã tối thiểu $$d(c_{j_1}, c_{j_2}) \geqslant d$$, nên số tọa độ trùng nhau của hai vectơ này không quá $$n - d$$; do đó trong hai cột $$j_1$$ và $$j_2$$ của ma trận $$A$$ có không quá $$n - d$$ chữ số $$1$$ chung. Như vậy ma trận không chứa ma trận con cỡ $$(n - d + 1, 2)$$ toàn là số $$1$$. Do đó số lượng $$k$$ chữ số $$1$$ trong ma trận, theo định lý Zarankiewicz, thỏa mãn

$$
n \frac{\frac{k}{n}\left(\frac{k}{n} - 1\right)}{2} \leqslant \frac{m(m - 1)(n - d)}{2},
$$

suy ra

$$
k(k - n) \leqslant nm(m - 1)(n - d).
$$

Hai từ $$y, c_j$$ trùng nhau ở ít nhất $$t = n - e > \sqrt{(n - d)n}$$ vị trí, vì theo giả thiết $$d(c_j, y) \leqslant e$$, do đó mỗi cột của ma trận $$A$$ có không ít hơn $$t$$ chữ số $$1$$, suy ra $$k \geqslant mt$$. Có thể giả thiết $$k > n$$, nếu không thì

$$
m < \sqrt{\frac{n}{n - d}} \leqslant \sqrt{n} \leqslant n(d - e).
$$

Vì thế

$$
mt(mt - n) \leqslant k(k - n) \leqslant m(m - 1)n(n - d),
$$

suy ra

$$
m^2 t^2 - mnt \leqslant m(m - 1)n(n - d).
$$

Do đó

$$
m^2 (t^2 - n(n - d)) \leqslant mn(t - n + d),
$$

$$
m \leqslant \frac{n(t - n + d)}{t^2 - n(n - d)} \leqslant n(t + d - n) = n(d - e) < n^2.
$$

Định lý được chứng minh. $$\square$$

## § 8. Mã hóa bảng chữ cái

> *Các bảng chữ cái trở nên quen thuộc hơn, và giờ đây ngoài chữ cái, bắt đầu xuất hiện cả chữ số — theo những thứ tự mà tôi không nhận ra ngay.*
> — Scarlett Thomas, «Nỗi ám ảnh của Lumas»

Lý thuyết mã hóa là một lĩnh vực rộng lớn, có mối liên hệ chặt chẽ với đại số, lý thuyết số, tổ hợp, lý thuyết đồ thị, lý thuyết xác suất và lý thuyết thông tin. Nó không chỉ giới hạn ở lý thuyết mã sửa lỗi. Một nhánh quan trọng khác của nó chẳng hạn là *mã hóa bảng chữ cái* (alphabetic coding). Nó được dùng không phải để sửa lỗi, mà chẳng hạn để nén văn bản[^37], và thời xưa còn dùng để mã hóa mật thư[^38]. Cái gọi là *mã di truyền*[^39] cũng có thể được xem như một sơ đồ mã hóa bảng chữ cái. Các Bài 32, 33, 34 thuộc đúng lĩnh vực này.

<div class="textbook-statement" markdown="1">
**Bài 32 (MMO 1962, vòng hai, 9.5).** Cho $$2^n$$ dãy hữu hạn gồm các số $$0$$ và $$1$$, trong đó không có dãy nào là tiền tố (phần đầu) của một dãy khác. Chứng minh rằng tổng độ dài của các dãy này không nhỏ hơn $$n \cdot 2^n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 33.** Trong gia phả của công tước Rurik, không có hậu duệ nào của ông có quá $$k$$ người con trai. Nhân dịp kỷ niệm ngày sinh công tước, tất cả $$n$$ vương tử tụ họp lại và tính tổng độ dài các nhánh gia phả của mình. Chứng minh rằng tổng đó không nhỏ hơn $$n \log_k n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 34 (Olympic sinh viên Khoa Toán – Cơ MGU).** Trong một danh sách gồm $$n$$ từ lập từ bảng chữ cái gồm $$k$$ chữ cái, không có từ nào là phần đầu của từ khác, số lượng từ có độ dài $$l$$ bất kỳ ($$l = 1, 2, \ldots, m$$) bằng $$n_l$$. Chứng minh rằng $$n_1 / k + \cdots + n_m / k^m \leqslant 1$$. Bất đẳng thức có thể trở thành đẳng thức[^40].
</div>

Trong Bài 32 thực chất ta đang nói đến độ dài trung bình của từ mã cơ bản khi mã hóa một bảng chữ cái $$2^n$$ chữ bằng bảng chữ cái hai chữ. Quy trình mã hóa các từ trong một bảng chữ cái $$n$$ chữ cho trước, chẳng hạn bằng các từ nhị phân, là thay mỗi chữ cái bằng một từ mã nhị phân. Nếu không có từ mã nào là phần đầu của từ mã khác thì cách mã hóa đó gọi là *mã tiền tố* (prefix code). Điều kiện này giúp việc giải mã rất dễ dàng[^41]. Trong Bài 32 thực chất ta tìm mã tiền tố có độ dài trung bình nhỏ nhất.

Bài toán này có thể giải trong cách đặt vấn đề tổng quát hơn — khi mỗi chữ cái của bảng chữ cái được gắn với một số $$p_i > 0$$ sao cho $$p_1 + \cdots + p_n = 1$$ ($$p_i$$ là xác suất xuất hiện của chữ cái đó), và dùng bảng chữ cái $$k$$-phân để mã hóa. Khi đó độ dài trung bình của từ mã cơ bản bằng $$l_c = p_1 l_1 + \cdots + p_n l_n$$, với $$l_i$$ là độ dài từ mã thứ $$i$$. Shannon đã thu được đánh giá sau:

**Định lý 6.** *Ta có bất đẳng thức $$l_c \geqslant H_k(p_1, \ldots, p_n)$$, trong đó*

$$
H_k(p_1, \ldots, p_n) = -(p_1 \log_k p_1 + \cdots + p_n \log_k p_n)
$$

*là entropy Shannon.*

Chứng minh sẽ xuất hiện ngay sau đây, còn trước hết hãy chỉ ra mối liên hệ giữa mã tiền tố trong bảng chữ cái $$k$$-phân và *cây $$k$$-phân có gốc*[^42]. Đó là những cây có cạnh định hướng sao cho từ gốc (đỉnh duy nhất ở tầng $$0$$) và từ mọi đỉnh trong ở tầng $$i$$ có không quá $$k$$ cạnh đi ra hướng tới các đỉnh ở tầng $$i + 1$$.

Bằng quy nạp theo số tầng dễ dàng chứng minh rằng số đỉnh ở tầng $$i$$ không vượt quá $$k^i$$. Theo định nghĩa, mỗi đỉnh trừ gốc có đúng một cạnh đi vào. Những đỉnh không có cạnh đi ra gọi là *lá*[^43]. Với mỗi lá có duy nhất một đường đi từ gốc tới nó. Số cạnh trên đường đi đó ký hiệu là $$l_i$$, với $$i$$ là chỉ số của lá (theo cách đánh số tùy ý). Nếu tại mỗi đỉnh trong ta gán cho các cạnh đi ra từ nó các số (nhãn) phân biệt từ tập (bảng chữ cái) $$A_k = \{0, \ldots, k - 1\}$$, thì đường đi từ gốc tới lá $$i$$ ứng với một từ $$w_i$$ độ dài $$l_i$$ trên bảng chữ cái $$A_k$$, thu được bằng cách viết lần lượt các nhãn cạnh dọc theo đường đi bắt đầu từ gốc. Tập hợp các từ $$w_i$$ tạo thành bộ các từ mã cơ bản của một sơ đồ mã hóa bảng chữ cái gắn với cây đó. Hiển nhiên đây là mã tiền tố.

Điều ngược lại cũng đúng: từ bất kỳ sơ đồ mã hóa tiền tố nào trên bảng chữ cái $$k$$-phân đều có thể dựng một cây có gốc ứng với đúng sơ đồ đó theo cách nêu trên. Chứng minh chặt chẽ khẳng định này tiến hành bằng quy nạp và dành lại cho bạn đọc như một bài toán thêm. Nhờ mối liên hệ giữa mã tiền tố và cây, các mệnh đề về mã tiền tố có thể phát biểu lại thành mệnh đề về cây. Do đó từ Định lý 6 suy ra đánh giá không chỉ của Bài 32 mà cả Bài 33 (có thể xem là tổng quát hóa của Bài 32). Còn Bài 34 có thể coi là hệ quả của Định lý 7:

**Định lý 7 (bất đẳng thức Kraft[^44]).** *Trong một cây $$k$$-phân có gốc, gọi độ dài các đường đi từ gốc đến các lá là $$l_i$$, $$i = 1, \ldots, n$$. Khi đó*

$$
k^{-l_1} + \cdots + k^{-l_n} \leqslant 1.
$$

*Chứng minh.* Hãy tưởng tượng từ mỗi lá $$i$$, coi như một gốc, mọc ra một nhánh có dạng cây $$k$$-phân đầy đủ chiều cao $$l - l_i$$, trong đó $$l = \max_i l_i$$ (ta gọi cây $$k$$-phân là *đầy đủ* chiều cao $$h$$ nếu từ mọi đỉnh trong có đúng $$k$$ cạnh đi ra và tất cả lá nằm ở tầng $$h$$). Khi đó trên nhánh này có $$k^{l - l_i}$$ lá, và toàn bộ lá của cây đã «nở hoa» đều nằm ở tầng $$l$$. Tổng số lá sẽ là $$k^{l - l_1} + \cdots + k^{l - l_n} \leqslant k^l$$, vì ở tầng $$l$$ không thể có nhiều hơn $$k^l$$ lá. Chỉ việc chia hai vế cho $$k^l$$. $$\square$$

Bây giờ ta có thể chứng minh Định lý 6. Sử dụng thực tế rằng đối với hàm $$\log_k x$$, với giá trị thích hợp[^45] của $$K$$ ta có bất đẳng thức $$\log_k x \leqslant K(x - 1)$$, mang ý nghĩa hình học đơn giản: đồ thị hàm số (trừ tiếp điểm) nằm dưới tiếp tuyến kẻ tại điểm $$(x = 1, y = \log_k 1 = 0)$$. Thay $$x = k^{-l_i} / p_i$$ vào bất đẳng thức, ta nhận được

$$
-l_i + \log_k \left(\frac{1}{p_i}\right) \leqslant K \left(\frac{k^{-l_i}}{p_i} - 1\right),
$$

suy ra

$$
l_i \geqslant K \left(1 - \frac{k^{-l_i}}{p_i}\right) + \log_k \left(\frac{1}{p_i}\right).
$$

Tiếp theo, nhân hai vế với $$p_i$$:

$$
p_i l_i \geqslant K (p_i - k^{-l_i}) + p_i \log_k \left(\frac{1}{p_i}\right).
$$

Cộng tất cả các bất đẳng thức này lại, ta có

$$
\begin{aligned}
p_1 l_1 + \cdots + p_n l_n &\geqslant K(p_1 + \cdots + p_n - k^{-l_1} - \cdots - k^{-l_n}) + p_1 \log_k \left(\frac{1}{p_1}\right) + \cdots + p_n \log_k \left(\frac{1}{p_n}\right) \\
&= K(1 - k^{-l_1} - \cdots - k^{-l_n}) + H_k(p_1, \ldots, p_n) \geqslant H_k(p_1, \ldots, p_n)
\end{aligned}
$$

theo Định lý 7. Như vậy Định lý 6 đã được chứng minh. $$\square$$

## Lời cảm ơn

Tác giả cảm ơn A. V. Ustinov và người phản biện của ban biên tập vì những góp ý hữu ích.

## Chú thích

[^1]: MMO viết tắt cho Olympic Toán học Moscow (Московская математическая олимпиада), còn VMO viết tắt cho Olympic Toán học Toàn Liên bang (Всесоюзная математическая олимпиада).
[^2]: Bài toán này lấy từ cuốn sách toán giải trí xuất bản thế kỷ XIX của nhà toán học Pháp É. Lucas (1842–1891), tác giả của nhiều bài toán và định lý đẹp.
[^3]: K. Zarankiewicz (1902–1959) — nhà toán học Ba Lan đã nêu bài toán về chủ đề này vào những năm 1950. Chính định lý này xuất hiện lần đầu trong các bài báo của nhà toán học Hungary P. Erdős (1913–1996). Một vài bài toán Olympic thực chất là trường hợp riêng của định lý này có thể tìm thấy trong [4].
[^4]: Sau đây $$\binom{x}{y}$$ ký hiệu số tổ hợp chập $$y$$ của $$x$$ (một ký hiệu phổ biến khác là $$C_x^y$$).
[^5]: Mã $$C$$ có thể được xem như tập con của tập đỉnh hình lập phương $$n$$ chiều nhị phân $$B^n = \{0, 1\}^n$$.
[^6]: Theo định nghĩa, $$x_1 \oplus \cdots \oplus x_n$$ bằng số dư khi chia tổng thông thường $$x_1 + \cdots + x_n$$ cho $$2$$. Phép cộng theo môđun $$2$$ chỉ khác phép cộng thông thường ở đẳng thức $$1 \oplus 1 = 0$$.
[^7]: Nó thường được dùng để kiểm tra tính toàn vẹn của thông tin: phát hiện được sự có mặt của lỗi nhưng không tìm ra và không sửa được lỗi.
[^8]: Giải mã là một quá trình không đơn giản và sẽ không được xét sâu hơn ở đây.
[^9]: Lực lượng của một mã là số phần tử của nó.
[^10]: Richard Hamming (1915–1998) — nhà toán học Mỹ; Calyampudi Radhakrishna Rao (sinh 1920) — chuyên gia thống kê toán học người Ấn Độ.
[^11]: Edgar Gilbert (E. Gilbert, 1923–2013) — chuyên gia toán rời rạc nổi tiếng người Mỹ. Không nên nhầm lẫn E. Gilbert với nhà toán học Đức lừng danh D. Hilbert (1862–1943).
[^12]: Nhà toán học Liên Xô R. R. Varshamov (1927–1999) đã làm chặt hơn một chút đánh giá này cho mọi mã tuyến tính, nên nó thường được gọi là cận Varshamov – Gilbert.
[^13]: Các bất đẳng thức Blichfeldt cho mật độ xếp cầu trong không gian, xem [15].
[^14]: Để thiết lập các bất đẳng thức giữa entropy và dung lượng của không gian mêtric.
[^15]: M. Plotkin — chuyên gia lý thuyết mã hóa người Mỹ, chứng minh định lý này vào khoảng năm 1960.
[^16]: Vladimir Iosifovich Levenshtein (1935–2017) — chuyên gia lý thuyết mã hóa nổi tiếng người Nga.
[^17]: Chỉ cần không quên kiểm tra tính trực giao của các cột.
[^18]: Cách xây dựng này đã được J. Sylvester (1814–1897) đề xuất từ trước cả Hadamard, nên các ma trận đó còn có thể gọi là ma trận Hadamard – Sylvester.
[^19]: Bài 19 thực chất là phiên bản đơn giản hóa của Bài 20 và gần với Bài 18.
[^20]: Bài toán do nhà toán học nổi tiếng A. V. Zelevinsky (1953–2013) đề xuất cho kỳ Olympic; ông từng đoạt giải tại IMO và khi ấy là sinh viên năm hai.
[^21]: Claude Elwood Shannon (1916–2001) — nhà toán học và kỹ sư Mỹ, người sáng lập lý thuyết thông tin.
[^22]: Một ma trận vuông gọi là *ma trận đơn vị* nếu trên đường chéo chính gồm các số $$1$$, còn lại đều là $$0$$. Đường chéo chính đi từ góc trên bên trái đến góc dưới bên phải. Nhân ma trận đơn vị với một vectơ cho ra chính vectơ đó.
[^23]: Điều này làm được là nhờ có tất cả $$8$$ cột nhị phân phân biệt có chiều cao $$3$$.
[^24]: Nếu hai quả cầu tâm $$a, b$$ có chung một đỉnh $$c$$ thì $$d(a, b) \leqslant d(a, c) + d(c, b) \leqslant 2$$, vô lý.
[^25]: Lớp thứ $$k$$ của hình lập phương gồm tất cả các đỉnh có trọng lượng $$k$$ và hiển nhiên chứa $$\binom{7}{k}$$ đỉnh.
[^26]: Jakob Steiner (1796–1863) — nhà hình học Thụy Sĩ lỗi lạc.
[^27]: Gino Fano (1871–1951) — nhà toán học Ý lỗi lạc.
[^28]: Về thiết kế khối, xem chẳng hạn [4, 14, 16].
[^29]: Có giả thuyết cho rằng khi $$q$$ không phải lũy thừa của một số nguyên tố thì các mã hoàn hảo như vậy không tồn tại.
[^30]: Chính xác đến đẳng cấu.
[^31]: Évariste Galois (1811–1832) — nhà toán học Pháp vĩ đại.
[^32]: *In Galois Fields, full of flowers, primitive elements dance for hours.*
[^33]: Irving Reed (1923–2012) và Gustav Solomon (1930–1996) — hai chuyên gia lý thuyết mã hóa người Mỹ.
[^34]: Richard Collom Singleton (1928–2007) — chuyên gia lý thuyết mã hóa người Mỹ.
[^35]: Madhu Sudan (sinh 1966), Venkatesan Guruswami (sinh 1976) — hai nhà khoa học máy tính gốc Ấn Độ – Mỹ.
[^36]: Thực ra họ đã chứng minh nhiều hơn thế, tức là còn đề xuất một thuật toán hiệu quả liệt kê cho mọi từ nhận được danh sách tất cả các từ mã cách nó không quá $$e$$.
[^37]: Có lẽ lần đầu tiên được dùng cho mục đích này là mã Morse, có thể xem như một sơ đồ mã hóa bảng chữ cái, tuy không phải mã tiền tố và không có tính giải mã duy nhất.
[^38]: Ví dụ mã thay thế đơn giản, mã Polybius, mã Bacon đều có thể xem là sơ đồ mã hóa bảng chữ cái.
[^39]: Phép cho tương ứng các axit amin với các bộ ba ký hiệu từ bảng chữ cái A, G, C, T.
[^40]: Bài toán này được đề nghị tại Olympic vào những năm 1980, khi chưa có giáo trình toán rời rạc hay sách giáo khoa [17].
[^41]: Tất nhiên thay vì mã tiền tố có thể dùng mã hậu tố (không có từ mã cơ bản nào là phần cuối của từ mã khác). Điều ít hiển nhiên hơn là tồn tại cả những mã không phải tiền tố lẫn hậu tố nhưng vẫn có tính giải mã duy nhất.
[^42]: Loại cây được nói đến trong Bài 33.
[^43]: Còn gọi là «đỉnh treo».
[^44]: Cùng bất đẳng thức đó đối với một mã giải mã duy nhất bất kỳ có chứng minh phức tạp hơn và gọi là bất đẳng thức McMillan.
[^45]: Công thức chính xác của $$K$$ về sau không quan trọng (thực ra $$K = 1 / \ln k$$).

## Tài liệu tham khảo

1. Берлекэмп Э. Р. *Алгебраическая теория кодирования.* М.: Мир, 1971.
2. Васильев Н. Б., Егоров А. А. *Задачи Всесоюзных математических олимпиад.* М.: Наука, 1988.
3. Гальперин Г. А., Толпыго А. К. *Московские математические олимпиады.* М.: Просвещение, 1986.
4. Гашков С. Б. Разностные множества, конечные геометрии, матрицы Заранкевича и экстремальные графы // *Математическое просвещение*. Сер. 3. Вып. 21. М.: МЦНМО, 2017. С. 145–185.
5. Гашков С. Б. Графы-расширители и их применения в теории кодирования // *Математическое просвещение*. Сер. 3. Вып. 13. М.: МЦНМО, 2009. С. 104–126.
6. Левенштейн В. И. Элементы теории кодирования // *Дискретная математика и математическая кибернетика*. Т. 1. М.: Наука, 1974.
7. Мак-Вильямс Ф. Дж., Слоэн Н. Дж. А. *Теория кодов, исправляющих ошибки.* М.: Связь, 1979.
8. Прасолов В. В. и др. *Московские математические олимпиады 1935–1957 гг.* М.: МЦНМО, 2010.
9. Прасолов В. В. и др. *Московские математические олимпиады 1958–1967 гг.* М.: МЦНМО, 2013.
10. Бегунц А. В. и др. *Московские математические олимпиады 1981–1992 гг.* М.: МЦНМО, 2017.
11. Фёдоров Р. М. и др. *Московские математические олимпиады 1993–2005 гг.* / 3-е изд. М.: МЦНМО, 2017.
12. Садовничий В. А., Григорьян А. А., Конягин С. В. *Задачи студенческих математических олимпиад.* М.: МГУ, 1987.
13. Сидельников В. М. *Теория кодирования.* М.: Физматлит, 2008.
14. Таранников Ю. В. *Комбинаторные свойства дискретных структур и приложения к криптологии.* М.: МЦНМО, 2011.
15. Фейеш Тот Л. *Расположения на плоскости, на сфере и в пространстве.* М.: Физматгиз, 1958.
16. Холл М. *Комбинаторика.* М.: Мир, 1970.
17. Чашкин А. В. *Дискретная математика.* М.: Академия, 2012.
18. Guruswami V., Sudan M. Improved decoding of Reed – Solomon and algebraic-geometric codes // *IEEE Trans. Inform. Theory*. 1999. Vol. 45. P. 1757–1767.
19. Winkler P. *Mathematical puzzles: a connoisseur’s collection.* Natick, USA: Taylor and Francis Inc., 2004.

*Sergei Borisovich Gashkov, Khoa Toán – Cơ MGU (sbgashkov@gmail.com)*

<p class="mp-credit">Nguồn: S. B. Gashkov, «Коды и олимпиады», <em>Математическое просвещение</em> (Khai sáng Toán học), loạt 3, số 23, năm 2019, trang 145–173. MCCME. Bản dịch tiếng Việt.</p>
