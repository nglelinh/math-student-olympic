---
layout: page
title: "Chương 12: Tổ hợp II — Tài liệu ôn luyện IMC"
lang: vi
permalink: /tuyen-tap/imc-training/ch12-combinatorics-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">Tài liệu ôn luyện IMC</a> / <strong>Chương 12: Tổ hợp II</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chương 12 &middot; Trang 91–99
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Ta tạm gác lại việc đếm đơn thuần để khám phá một số kỹ thuật ứng dụng rộng rãi cho các bài toán tổ hợp.

## 12.1 Các kỹ thuật tổ hợp

Có một số kỹ thuật phổ quát trong tổ hợp tỏa sáng ở cả các kỳ thi Olympic trung học lẫn kỳ thi IMC. Phần lớn chúng đều đã quen thuộc với nhiều người, vì vậy ta chỉ nhắc lại ngắn gọn các ý tưởng chính.

**Nhận xét 12.1.** *(Nguyên lý Dirichlet / Chuồng bồ câu)* *Cho $$k, n \in \mathbb{N}$$. Giả sử có nhiều hơn $$kn$$ đồ vật được xếp vào nhiều nhất $$n$$ nhóm khác nhau. Khi đó có ít nhất một nhóm chứa nhiều hơn $$k$$ đồ vật.*

Nhận xét này hiển nhiên đến mức hầu như không cần chứng minh. Tuy nhiên, nó mang tính tổng quát cao đến mức vẫn có thể dùng để chứng minh nhiều kết quả mạnh và không tầm thường. Một ý tưởng có sự đơn giản tương tự được minh họa ngay sau đây.

**Nhận xét 12.2.** *(Nguyên lý cực hạn)* *Mọi tập hợp hữu hạn các số thực đều chứa một phần tử lớn nhất và một phần tử nhỏ nhất.*

Điều mà nhận xét này muốn truyền tải là đôi khi rất hữu ích khi tập trung sự chú ý vào số hoặc đối tượng lớn nhất hay nhỏ nhất trong tập hợp của bạn, vì chúng thường thỏa mãn những tính chất đẹp.

Một kỹ thuật phổ biến khác là tìm một *bất biến*. Đôi khi một bài toán tổ hợp mô tả một quá trình nào đó và hỏi liệu một trạng thái nhất định có thể đạt được hay không, hoặc chắc chắn phải đạt được tại một thời điểm nào đó. Đôi khi có những đại lượng ẩn luôn không đổi một cách bí mật, hoặc yếu hơn một chút, luôn thay đổi theo một chiều duy nhất, dù tình huống bề ngoài có vẻ ít cấu trúc. Chẳng hạn, nếu ta có một dãy số xác định bởi $$2a_{n+2} = a_{n+1} + a_n$$, thì thậm chí chưa cần khảo sát dãy số, ta có thể nhận thấy $$2a_{n+2} + a_{n+1} = 2a_{n+1} + a_n$$; nói cách khác, dãy $$b_n = 2a_{n+1} + a_n$$ là hằng số, nên chưa cần phân tích dãy $$(a_n)$$, ta biết giới hạn duy nhất có thể có là $$(2a_1 + a_0)/3$$.

Khi bài toán liên quan đến một tình huống diễn ra trên lưới ô vuông hoặc trên một đồ thị, việc xét các cách *tô màu* để phân tích tình huống thường là một ý tưởng hay. Điều này đôi khi có thể biến những bài toán trông phức tạp thành một nhận xét gần như tầm thường. Ví dụ, các quân domino không thể phủ kín một bàn cờ vua bị bỏ hai ô góc đối diện, đơn giản vì số ô trắng và số ô đen không còn bằng nhau. Tuy nhiên, nếu không dùng cách tô màu thì điều đó chẳng hề dễ thấy.

## 12.2 Các ví dụ

**Ví dụ 12.3.** Cho $$n + 2$$ số nguyên. Chứng minh rằng có hai số trong đó sao cho tổng hoặc hiệu của chúng chia hết cho $$2n$$.

**Lời giải:** Xét $$2n$$ lớp đồng dư khác nhau theo modulo $$2n$$ và nhóm chúng lại như sau:

$$\{0\}, \{1, 2n - 1\}, \{2, 2n - 2\}, \dots, \{n - 1, n + 1\}, \{n\}.$$

Tổng cộng ta đã tạo ra $$n + 1 < n + 2$$ nhóm, nên theo nguyên lý Dirichlet, ít nhất một trong các nhóm này phải chứa ít nhất hai số. Nếu có hai số đồng dư nhau theo modulo $$2n$$ thì ta xong (hiệu của chúng chia hết cho $$2n$$). Nếu không, nhóm chứa ít nhất hai số phải có dạng $$\{k, 2n - k\}$$. Nhưng khi đó tổng của hai số này là bội của $$2n$$ và bài toán được chứng minh. $$\triangle$$

**Ví dụ 12.4.** Cho $$G$$ là một đồ thị có hướng hữu hạn có tính chất: với mọi cặp đỉnh $$v$$ và $$w$$ bất kỳ, tồn tại một đường đi từ $$v \to w$$ hoặc một đường đi từ $$w \to v$$. Chứng minh rằng tồn tại một đỉnh có thể đi đến được từ mọi đỉnh khác.

**Lời giải:** Giả sử không tồn tại đỉnh như vậy. Gọi $$v$$ là đỉnh có thể đi đến được từ số lượng đỉnh khác nhiều nhất. Theo giả thiết, tồn tại một đỉnh $$w$$ nào đó mà từ đó ta không thể đi đến $$v$$. Tuy nhiên, khi đó từ $$v$$ ta phải có thể đi đến $$w$$. Ta khẳng định rằng $$w$$ có thể đi đến được từ nhiều đỉnh hơn $$v$$, dẫn đến mâu thuẫn. Thật vậy, qua trung gian $$v$$, đỉnh $$w$$ có thể đi đến được từ tất cả các đỉnh có thể đi đến $$v$$, và thêm nữa $$w$$ còn đi đến được từ chính $$v$$; vậy số đỉnh nghiêm ngặt nhiều hơn. Hoàn tất chứng minh. $$\triangle$$

**Ví dụ 12.5.** Cho trước một bộ ba số. Một bước biến đổi gồm việc chọn hai số trong đó, giả sử là $$a$$ và $$b$$, rồi thay chúng bằng $$(a + b)/\sqrt{2}$$ và $$(a - b)/\sqrt{2}$$. Ta có thể biến đổi bộ ba $$(1, \sqrt{2}, 1 + \sqrt{2})$$ thành bộ ba $$(2, 2, \sqrt{2})$$ qua một dãy hữu hạn các bước như vậy không?

**Lời giải:** Ta khẳng định rằng tổng bình phương của ba số là một bất biến trong suốt quá trình. Thật vậy, nếu bắt đầu từ bộ ba $$(a, b, c)$$ và chọn hai số $$a, b$$, ta tính được

$$\begin{aligned}
\left(\frac{a + b}{\sqrt{2}}\right)^2 + \left(\frac{a - b}{\sqrt{2}}\right)^2 + c^2 &= \frac{a^2 + 2ab + b^2}{2} + \frac{a^2 - 2ab + b^2}{2} + c^2 \\
&= a^2 + b^2 + c^2.
\end{aligned}$$

Kiểm tra trực tiếp ta thấy với bộ ba đầu, tổng bình phương bằng $$6 + 2\sqrt{2}$$, trong khi với bộ ba sau, tổng bình phương bằng $$10$$. Do đó không tồn tại dãy bước biến đổi nào như vậy. $$\triangle$$

## 12.3 Bài tập

**Bài 12.1.** *Chứng minh rằng tại mọi bữa tiệc có ít nhất hai người, luôn tồn tại hai vị khách quen biết cùng một số người khác.*

**Bài 12.2.** *Cho $$n \geqslant 1$$. Chứng minh rằng một lưới vuông $$2^n \times 2^n$$ bị bỏ đi một ô góc có thể được lát kín bởi các quân L-triomino (gồm ba ô vuông đơn vị liền kề xếp thành hình chữ L).*

**Bài 12.3.** *Xét một dãy gồm $$2023$$ số $$1$$ và $$2024$$ số $$0$$. Một bước biến đổi gồm xóa hai số và viết thêm một số mới: nếu hai số bị xóa giống nhau thì viết số $$0$$, ngược lại viết số $$1$$. Liệu ta có luôn kết thúc với cùng một chữ số duy nhất ở cuối cùng hay không?*

**Bài 12.4.** *Trên bàn có $$2023$$ tấm thẻ ghi các số $$1, \dots, 2023$$. Một nước đi gồm chọn hai thẻ, giả sử ghi các số $$p$$ và $$q$$, rồi thay chúng bằng một thẻ duy nhất ghi số $$pq + p + q$$. Những giá trị nào có thể xuất hiện trên tấm thẻ cuối cùng?*

**Bài 12.5.** *Ba người chơi ngồi quanh một bàn tròn với số xu lần lượt là $$3, 4$$ và $$5$$. Mỗi lượt, mọi người chơi hoặc đưa $$2$$ xu cho người bên phải, hoặc đưa $$1$$ xu cho người bên trái. Họ thắng nếu cuối cùng mỗi người có số xu bằng nhau, và thua nếu có ai đó hết xu. Họ có thể thắng trò chơi này không?*

**Bài 12.6.** *Xét một* quân mã tổng quát*; quân cờ này di chuyển trên bàn cờ vua vô hạn luôn theo quy tắc đi $$p$$ ô theo một phương rồi đi $$q$$ ô theo phương vuông góc. Chứng minh rằng quân mã tổng quát này chỉ có thể quay về ô xuất phát sau một số chẵn bước đi.*

**Bài 12.7.** *Cho $$\alpha > 0$$ là số vô tỉ và $$\epsilon > 0$$. Chứng minh rằng tồn tại các số nguyên dương $$k$$ và $$n$$ sao cho $$\lvert k\alpha - n \rvert < \epsilon$$.*

**Bài 12.8.** *Hai người chơi một trò chơi với $$2n$$ lá bài được đánh số từ $$1$$ đến $$2n$$. Các lá bài được xào trộn và chia đều cho hai người. Hai người lần lượt đặt các lá bài lên bàn; nếu một người có thể làm cho tổng các số trên bàn là bội của $$2n + 1$$ thì người đó thắng. Người chơi nào có chiến thuật thắng?*

**Bài 12.9.** *Cho trước $$n$$ số nguyên. Chứng minh rằng tồn tại một tập con khác rỗng gồm các số trong đó sao cho tổng của chúng chia hết cho $$n$$.*

**Bài 12.10.** *Cho $$a_j, b_j, c_j$$ là các số nguyên với mọi $$1 \leqslant j \leqslant n$$ sao cho với mỗi $$j$$, ít nhất một trong ba số $$a_j, b_j, c_j$$ là số lẻ. Chứng minh rằng tồn tại các số nguyên $$r, s, t$$ sao cho biểu thức $$ra_j + sb_j + tc_j$$ là số lẻ với ít nhất $$4n/7$$ giá trị khác nhau của $$j$$.*

**Bài 12.11.** *Các số $$1, 2, \dots, 2025$$ được viết trên bảng đen. Một bước biến đổi gồm thay hai số bất kỳ bởi giá trị tuyệt đối hiệu của chúng. Ta có thể đạt tới trạng thái trên bảng chỉ còn các số $$0$$ không?*

**Bài 12.12.** *Cho $$m, n \in \mathbb{N}$$ và $$a_0, \dots, a_{mn}$$ là các số thực phân biệt. Chứng minh rằng tồn tại một dãy con tăng độ dài $$m + 1$$ hoặc một dãy con giảm độ dài $$n + 1$$.*

**Bài 12.13.** *Ta có một đống gồm $$1001$$ viên sỏi. Một nước đi gồm chọn một đống có ít nhất $$3$$ viên sỏi, bỏ ra ngoài $$1$$ viên và chia phần còn lại thành hai đống nhỏ hơn. Ta có thể kết thúc với tất cả các đống đều chứa đúng $$3$$ viên sỏi không?*

**Bài 12.14.** *Chứng minh rằng với mọi $$n \geqslant 2$$, đa thức $$(1 + X + X^2)^n \in \mathbb{Z}[X]$$ chứa ít nhất một hệ số chẵn.*

**Bài 12.15.** *Tại một bữa tiệc có $$n \geqslant 4$$ người, với mọi nhóm bốn vị khách bất kỳ, ta đều có thể tìm được ba người đôi một quen nhau hoặc ba người đôi một không quen nhau. Chứng minh rằng ta có thể chia tất cả các vị khách vào hai phòng sao cho hai người bất kỳ ở hai phòng khác nhau đều không quen nhau.*

**Bài 12.16.** *Cho $$n \geqslant 1$$ và $$0 < a_1 < \dots < a_n$$ là các số thực. Chứng minh rằng tập hợp*

$$\{\pm a_1 \pm a_2 \pm \dots \pm a_n\}$$

*chứa ít nhất $$n(n + 1)/2$$ phần tử.*

**Bài 12.17.** *Cho $$n$$ điểm trên một đường tròn và vẽ tất cả các dây cung nối giữa chúng. Giả sử không có ba dây cung nào đồng quy tại một điểm bên trong đường tròn. Có bao nhiêu giao điểm nằm bên trong đường tròn?*

**Bài 12.18.** *Trên một tờ giấy ghi một vài số thực dương sao cho tổng tất cả các tích của từng cặp số bằng $$1$$. Chứng minh rằng ta có thể xóa một số sao cho tổng các số còn lại không vượt quá $$\sqrt{2}$$.*

**Bài 12.19.** *Một nhóm học sinh thỏa mãn tính chất: nếu hai học sinh có cùng số bạn trong nhóm thì hai người đó không có bạn chung nào. Biết rằng có ít nhất một cặp học sinh là bạn của nhau, chứng minh rằng tồn tại một học sinh có đúng một người bạn.*

**Bài 12.20.** *Trong một nhóm $$2n$$ người, mỗi người quen nhiều nhất $$n - 1$$ người khác. Chứng minh rằng ta có thể xếp mọi người ngồi quanh một bàn tròn sao cho không ai ngồi cạnh người mình quen.*

**Bài 12.21.** *Xét một tập gồm $$2n$$ điểm trên mặt phẳng, trong đó đúng một nửa là điểm đỏ và một nửa là điểm xanh. Chứng minh rằng ta có thể ghép cặp song ánh các điểm đỏ và điểm xanh sao cho các đoạn thẳng nối từng cặp điểm đỏ – xanh không cắt nhau.*

**Bài 12.22.** *Trong một nhóm $$3n$$ người, biết rằng mỗi người từng đánh nhiều nhất một người khác trong nhóm. Chứng minh rằng có thể tìm được một nhóm con gồm $$n$$ người sao cho không ai trong đó từng đánh ai khác.*

**Bài 12.23.** *Ba trường học khác nhau mỗi trường có $$n$$ học sinh. Biết rằng mỗi học sinh có đúng $$n + 1$$ người bạn ở ngoài trường của mình. Chứng minh rằng có thể tìm được ba học sinh, mỗi người ở một trường, sao cho cả ba đôi một là bạn.*

**Bài 12.24.** *Mỗi đỉnh của một $$n$$-giác được đặt một chồng xu. Lặp lại thao tác chọn một đỉnh có ít nhất hai xu và chia cho mỗi đỉnh kề của nó $$1$$ xu. Hóa ra sau đúng $$k$$ bước, ta quay trở lại đúng cấu hình ban đầu. Chứng minh rằng $$n \mid k$$.*

**Bài 12.25.** *Một nhóm $$2024$$ người đứng quanh một vòng tròn lớn. Alice cầm bóng đầu tiên và mỗi lượt, người cầm bóng chuyền cho một trong hai người đứng cạnh hoặc người đứng đối diện trực tiếp với mình. Họ chuyền bóng trong $$2023$$ lượt sao cho mỗi người cầm bóng đúng một lần. Hỏi có bao nhiêu người có thể là người cuối cùng cầm bóng?*

**Bài 12.26.** *Cho một lưới $$2023 \times 2023$$ bóng đèn đều đang sáng. Khi chạm vào một bóng đèn, chính nó và tất cả các bóng cùng hàng và cùng cột sẽ đổi trạng thái. Số lượng bóng đèn ít nhất cần chạm để tắt hết tất cả bóng đèn là bao nhiêu?*

**Bài 12.27.** *Cho $$k \geqslant 1$$. Ta có một dãy gồm $$4k$$ đồng xu, trong đó có đúng $$2k$$ mặt ngửa và $$2k$$ mặt sấp. Một nước đi gồm hoán đổi một nhóm mặt ngửa liên tiếp với một nhóm mặt sấp liên tiếp có cùng số lượng. Tìm số $$n$$ nhỏ nhất sao cho ta chắc chắn có thể đưa mọi dãy ban đầu về dãy bắt đầu bằng $$2k$$ mặt ngửa sau nhiều nhất $$n$$ nước đi.*

**Bài 12.28.** *Một họ các tập con của $$\{1, 2, \dots, n\}$$ có tính chất hai tập con bất kỳ trong họ đều giao nhau khác rỗng. Họ đó có thể có nhiều nhất bao nhiêu phần tử?*

**Bài 12.29.** *Cho $$n + 1$$ số được chọn từ tập $$\{1, 2, \dots, 2n\}$$. Chứng minh rằng tồn tại một số chia hết cho một số khác trong đó.*

**Bài 12.30.** *Một bàn cờ $$2023 \times 2023$$ bị mất một ô góc có thể được phủ kín bởi một số lượng bằng nhau các quân domino ngang và dọc hay không?*

**Bài 12.31.** *Trên mỗi ô của lưới $$9 \times 9$$ có một con kiến. Cùng một lúc, mọi con kiến di chuyển sang một ô kề chéo với ô hiện tại của nó. Hỏi số ô trống ít nhất có thể sau đó là bao nhiêu?*

**Bài 12.32.** *Xét một tập gồm $$2023$$ số nguyên dương, không có số nào chứa ước nguyên tố lớn hơn $$23$$. Chứng minh rằng tập này chứa bốn số có tích là một lũy thừa bậc bốn.*

**Bài 12.33.** *Xét một bảng $$n \times n$$, trong đó một số ô bị coi là nhiễm bệnh. Nếu một ô khỏe mạnh tiếp giáp cạnh với ít nhất hai ô nhiễm bệnh, nó cũng sẽ bị nhiễm bệnh. Khi dịch bệnh kết thúc, toàn bộ bảng đều bị nhiễm bệnh. Hỏi ban đầu phải có ít nhất bao nhiêu ô nhiễm bệnh?*

**Bài 12.34.** *Xét một quân tốt đặt tại gốc tọa độ $$(0, 0)$$ trên mặt phẳng. Một bước đi gồm bỏ quân tốt tại điểm $$(a, b)$$ và đặt hai quân tốt tại $$(a + 1, b)$$ và $$(a, b + 1)$$, miễn là hai ô này đang trống. Chứng minh rằng luôn tồn tại ít nhất một quân tốt cách gốc tọa độ một khoảng không vượt quá $$\sqrt{5}$$.*

**Bài 12.35.** *Một kỳ thủ cờ vua chuẩn bị cho giải đấu trong $$77$$ ngày tới. Mỗi ngày anh ta chơi ít nhất một ván, nhưng tổng cộng không quá $$132$$ ván. Chứng minh rằng tồn tại một chuỗi ngày liên tiếp trong đó anh ta chơi đúng $$21$$ ván.*

**Bài 12.36.** *Trên mỗi ô của bảng $$m \times n$$ đặt một đồng xu mặt ngửa. Một bước gồm chọn một đồng xu mặt ngửa, lấy nó ra khỏi bảng và lật ngược tất cả các đồng xu ở các ô kề cạnh. Với những giá trị nào của $$m$$ và $$n$$ thì có thể lấy hết tất cả đồng xu ra khỏi bảng?*

**Bài 12.37.** *Cho $$n_1 < \dots < n_{2000} < 10^{100}$$. Chứng minh rằng ta có thể chia các số này thành hai tập rời nhau có cùng số phần tử sao cho tổng các phần tử và tổng bình phương các phần tử của hai tập đều bằng nhau.*

**Bài 12.38.** *Cho $$n$$ là một số nguyên dương lẻ và tô màu bảng $$n \times n$$ kiểu bàn cờ vua sao cho cả bốn ô góc đều có màu đen. Với những giá trị $$n$$ nào thì có thể đặt các quân L-triomino lên bảng sao cho tất cả các ô đen đều bị phủ kín?*

**Bài 12.39.** *Cho chín đường thẳng mà mỗi đường thẳng chia một hình vuông cho trước thành hai tứ giác có tỉ số diện tích là $$2 : 3$$. Chứng minh rằng ba trong số các đường thẳng này đồng quy tại một điểm.*

**Bài 12.40.** *Với một phân hoạch $$\pi$$ của tập $$S = \{1, 2, \dots, 9\}$$, ký hiệu $$\pi(x)$$ là kích thước của khối chứa $$x$$ trong $$\pi$$. Chứng minh rằng với hai phân hoạch $$\pi$$ và $$\pi'$$ bất kỳ, tồn tại hai phần tử phân biệt $$x, y \in S$$ sao cho $$\pi(x) = \pi(y)$$ và $$\pi'(x) = \pi'(y)$$.*

**Bài 12.41.** *Cho dãy $$(x_n)$$ xác định bởi $$x_n = n$$ với mọi $$n \leqslant 2023$$ và $$x_{n+1} = x_n + x_{n-2023}$$ với mọi $$n \geqslant 2023$$. Chứng minh rằng dãy này chứa $$2022$$ số hạng liên tiếp đều chia hết cho $$2023$$.*

**Bài 12.42.** *Ta xây dựng một dãy bắt đầu bởi $$1, 0, 1, 0, 1, 0, \dots$$ và số hạng tiếp theo luôn bằng phần dư khi chia cho $$10$$ của tổng sáu số hạng ngay trước nó. Chứng minh rằng bộ $$0, 1, 0, 1, 0, 1$$ không bao giờ xuất hiện trong dãy.*

**Bài 12.43.** *Trong một nhóm người, mỗi người có nhiều nhất ba kẻ thù. Chứng minh rằng ta có thể chia nhóm người này vào hai phòng sao cho mỗi người có nhiều nhất một kẻ thù ở cùng phòng với mình.*

**Bài 12.44.** *Cho $$k \in \mathbb{N}$$ và xét một $$12$$-giác đều với một đỉnh đặc biệt. Tại mỗi đỉnh đặt một đồng xu sao cho chỉ đồng xu tại đỉnh đặc biệt úp mặt sấp. Một bước đi gồm chọn $$k$$ đồng xu liên tiếp và lật tất cả chúng. Ta có thể đạt tới trạng thái trong đó chỉ một đỉnh kề với đỉnh đặc biệt có đồng xu úp mặt sấp không, nếu $$k = 3$$? Nếu $$k = 4$$? Và nếu $$k = 5$$?*

**Bài 12.45.** *Một bảng hình chữ nhật được phủ kín bởi các miếng ghép cỡ $$1 \times 4$$ và $$2 \times 2$$. Giả sử ta bỏ ra một miếng $$2 \times 2$$ và thay bằng một miếng $$1 \times 4$$. Liệu ta còn có thể phủ kín bảng ban đầu nữa hay không?*

**Bài 12.46.** *Một quân tốt trên bàn cờ vua có thể đi sang phải một ô, đi lên trên một ô, hoặc đi chéo xuống dưới bên trái một ô. Nó có thể thực hiện một hành trình đi qua mọi ô đúng một lần và kết thúc ở ô ngay bên phải ô xuất phát hay không?*

**Bài 12.47.** *Cho $$N$$ là một số nguyên dương. Một quân mã có thể đi qua tất cả các ô của bảng $$4 \times N$$, mỗi ô đúng một lần, và quay về ô ban đầu hay không?*

**Bài 12.48.** *Tại $$7$$ đỉnh của một hình lập phương ta ghi số $$0$$ và tại đỉnh còn lại ghi số $$1$$. Một bước đi gồm chọn một mặt của hình lập phương và cộng thêm $$1$$ vào số ở cả bốn đỉnh của mặt đó. Ta có thể làm cho số tại tất cả các đỉnh bằng nhau không? Có thể làm cho tất cả đều chia hết cho $$3$$ không?*

**Bài 12.49.** *Trên mọi điểm nguyên $$(a, b) \in \mathbb{Z}^2$$ với $$b < 0$$ đặt một quân tốt. Một bước đi gồm cho một quân tốt nhảy qua một quân tốt khác (như trong cờ đam) và loại bỏ quân bị nhảy qua. Ta có thể đưa một quân tốt đến những điểm nào trong $$\mathbb{Z}^2$$?*

**Bài 12.50.** *Trên một bàn cờ vua vô hạn, ta có một hình vuông $$n \times n$$ các quân tốt. Một bước đi gồm cho một quân tốt nhảy qua một quân tốt khác (như trong cờ đam) và loại bỏ quân bị nhảy qua. Với những giá trị $$n$$ nào thì ta có thể kết thúc chỉ còn lại duy nhất một quân tốt trên bàn cờ?*

**Bài 12.51.** *Một nhóm $$n$$ người chơi ngồi quanh một bàn tròn, mỗi người có $$1$$ xu. Một người bắt đầu bằng cách đưa $$1$$ xu cho người bên phải. Sau đó người kia đưa $$2$$ xu cho người bên phải. Tiếp theo người kia lại chuyền $$1$$ xu, rồi người kế tiếp chuyền $$2$$ xu, cứ thế tiếp tục. Mỗi khi ai đó hết tiền thì rời khỏi bàn. Tìm vô hạn giá trị của $$n$$ sao cho cuối cùng chỉ còn một người giữ hết toàn bộ số xu.*

**Bài 12.52.** *Xét một khối đa diện có ít nhất năm mặt sao cho tại mỗi đỉnh có đúng $$3$$ mặt gặp nhau. Hai người lần lượt tô màu một mặt bằng màu yêu thích của mình. Ai là người đầu tiên tô được cả ba mặt gặp nhau tại cùng một đỉnh bằng màu của mình thì thắng. Người chơi nào có chiến thuật thắng?*

**Bài 12.53.** *Hai người lần lượt viết số $$0$$ hoặc $$1$$ vào các ô của một ma trận rỗng cỡ $$3 \times 3$$. Người 1 thắng nếu ma trận thu được khả nghịch; ngược lại Người 2 thắng. Ai có chiến thuật thắng? Điều gì xảy ra nếu thay vì chỉ $$0$$ và $$1$$, họ được phép viết bất kỳ số thực nào?*

**Bài 12.54. (*)** *Cho $$V$$ là một tập hữu hạn các điểm trên mặt phẳng không cùng nằm trên một đường thẳng. Chứng minh rằng tồn tại một đường thẳng đi qua đúng hai điểm của $$V$$.*

**Bài 12.55. (*)** *Cho $$m, n > 1$$ là các số nguyên. Alice chia tập số $$\{1, 2, \dots, 2m\}$$ thành $$m$$ cặp. Sau đó Bob chọn một số từ mỗi cặp và tính tổng của chúng. Chứng minh rằng Alice có thể chia cặp sao cho Bob không thể thu được tổng bằng $$n$$.*

**Bài 12.56. (*)** *Cho một đồ thị hữu hạn trong đó mỗi đỉnh được tô màu đỏ hoặc xanh. Một bước đi gồm chọn một đỉnh và đổi màu của chính nó cùng tất cả các đỉnh kề với nó. Giả sử ban đầu tất cả các đỉnh đều màu đỏ. Chứng minh rằng có thể chuyển tất cả các đỉnh thành màu xanh.*

**Bài 12.57. (*)** *Cho $$f : \mathbb{N} \times \mathbb{N} \to \{\pm 1\}$$ là một hàm số. Chứng minh rằng tồn tại một tập con vô hạn $$V \subset \mathbb{N}$$ sao cho $$f$$ là hằng số trên $$V \times V$$.*

**Bài 12.58. (*)** *Cho một ngũ giác đều, tại mỗi đỉnh gắn một số nguyên sao cho tổng của chúng dương. Nếu $$x, y, z$$ là ba số ở ba đỉnh liên tiếp, ta có thể thay chúng tương ứng bởi $$x + y, -y, y + z$$. Nếu cứ tiếp tục thực hiện thao tác này, liệu ta có chắc chắn đạt đến trạng thái mọi số đều không âm hay không?*

**Bài 12.59. (*)** *Cho một đơn đồ thị, ta gọi một tập đỉnh $$S$$ là* tập phủ *nếu với mọi đỉnh, chính nó hoặc đúng một đỉnh kề với nó thuộc $$S$$. Chứng minh rằng nếu tồn tại hai tập phủ bất kỳ thì chúng phải có cùng kích thước.*

## 12.4 Các bài toán IMC

**Bài 12.60. (1997)** *Giả sử $$F$$ là một họ các tập con hữu hạn của $$\mathbb{N}$$ có tính chất với mọi $$A, B \in F$$ ta có $$A \cap B \neq \emptyset$$. Có đúng không khi khẳng định luôn tồn tại một tập hữu hạn $$Y \subset \mathbb{N}$$ sao cho với mọi $$A, B \in F$$, ta có $$A \cap B \cap Y \neq \emptyset$$? Điều gì xảy ra nếu ta giả thiết thêm rằng mọi phần tử của $$F$$ có cùng kích thước?*

**Bài 12.61. (1997)** *Cho $$X$$ là một tập hợp và $$f : X \to X$$ là một song ánh. Chứng minh rằng tồn tại các hàm $$g_1, g_2 : X \to X$$ sao cho $$f = g_1 \circ g_2$$ và $$g_1 \circ g_1 = \operatorname{id} = g_2 \circ g_2$$.*

**Bài 12.62. (1999)** *Giả sử $$2n$$ điểm trên một lưới $$n \times n$$ được đánh dấu. Chứng minh rằng với một $$k > 1$$ nào đó, ta có thể chọn ra $$2k$$ điểm được đánh dấu phân biệt, ký hiệu $$a_1, \dots, a_{2k}$$, sao cho $$a_{2i-1}$$ và $$a_{2i}$$ cùng hàng với mọi $$1 \leqslant i \leqslant k$$, $$a_{2i}$$ và $$a_{2i+1}$$ cùng cột với mọi $$1 \leqslant i < k$$, đồng thời $$a_{2k}$$ và $$a_1$$ cùng cột.*

**Bài 12.63. (1999)(*)** *Cho $$S$$ là tập hợp tất cả các từ chỉ sử dụng ba chữ cái $$x, y$$ và $$z$$. Xét một quan hệ tương đương trên $$S$$ sinh bởi các quan hệ $$uu \sim u$$ với mọi $$u \in S$$, và nếu $$v \sim w$$ thì $$uv \sim uw$$ và $$vu \sim wu$$ với mọi $$u, v, w \in S$$. Chứng minh rằng mọi từ trong $$S$$ đều tương đương với một từ có độ dài không quá $$8$$.*

**Bài 12.64. (2000)** *Chứng minh rằng hình vuông đơn vị có thể được phân hoạch thành $$n$$ hình vuông nhỏ hơn với mọi $$n \geqslant 6$$. Hơn nữa, chứng minh rằng với mọi $$d \geqslant 2$$, tồn tại một hằng số $$N(d)$$ sao cho với mọi $$n \geqslant N(d)$$, hình lập phương đơn vị $$d$$ chiều có thể được phân hoạch thành $$n$$ hình lập phương nhỏ hơn.*

**Bài 12.65. (2002)** *Tổng cộng $$200$$ sinh viên tham dự một kỳ thi Olympic toán gồm $$6$$ bài toán. Mỗi bài toán đều có ít nhất $$120$$ sinh viên giải được. Chứng minh rằng tồn tại hai sinh viên mà gộp lại đã giải được tất cả các bài toán.*

**Bài 12.66. (2003)(*)** *Tìm tất cả các số nguyên dương $$n$$ sao cho tồn tại một họ $$\mathcal{F}$$ gồm các tập con $$3$$ phần tử của $$S = \{1, 2, \dots, n\}$$ thỏa mãn: với mọi cặp phần tử phân biệt $$a, b \in S$$, tồn tại duy nhất một tập $$A \in \mathcal{F}$$ chứa cả $$a$$ và $$b$$, đồng thời với mọi $$a, b, c, x, y, z \in S$$ mà $$\{a, b, x\}, \{a, c, y\}, \{b, c, z\} \in \mathcal{F}$$ thì cũng có $$\{x, y, z\} \in \mathcal{F}$$.*

**Bài 12.67. (2004)** *Cho $$k \geqslant 2$$ và $$X$$ là một tập gồm $$\binom{2k-4}{k-2} + 1$$ số thực. Chứng minh rằng tồn tại một dãy đơn điệu $$x_1, \dots, x_k$$ gồm các phần tử của $$X$$ sao cho $$\lvert x_{i+1} - x_1 \rvert \geqslant 2\lvert x_i - x_1 \rvert$$ với mọi $$1 < i < k$$.*

**Bài 12.68. (2006)** *Cho $$V$$ là một đa giác lồi có $$n$$ đỉnh. Chứng minh rằng nếu $$n$$ chia hết cho $$3$$ thì $$V$$ có thể được tam giác phân sao cho mỗi đỉnh của $$V$$ là đỉnh của một số lẻ tam giác. Hơn nữa chứng minh rằng nếu $$n$$ không chia hết cho $$3$$ thì $$V$$ có thể được tam giác phân sao cho có đúng hai đỉnh là đỉnh của một số chẵn tam giác.*

**Bài 12.69. (2008)(*)** *Ta nói một bộ ba $$(a_1, a_2, a_3)$$ các số thực không âm là* tốt hơn *bộ ba $$(b_1, b_2, b_3)$$ nếu có ít nhất hai trong ba bất đẳng thức $$a_1 > b_1$$, $$a_2 > b_2$$ và $$a_3 > b_3$$ xảy ra. Ta gọi một bộ ba $$(x, y, z)$$ các số thực không âm là* đặc biệt *nếu $$x + y + z = 1$$. Tìm tất cả các số tự nhiên $$n$$ sao cho tồn tại một tập $$S$$ gồm $$n$$ bộ ba đặc biệt mà với mọi bộ ba đặc biệt cho trước, ta luôn tìm được ít nhất một bộ ba trong $$S$$ tốt hơn nó.*

**Bài 12.70. (2009)** *Tại một thị trấn, hai cư dân bất kỳ không phải bạn bè đều có ít nhất một người bạn chung, và không ai là bạn của tất cả mọi người còn lại. Đánh số các cư dân từ $$1$$ đến $$n$$ và gọi $$a_i$$ là số bạn của cư dân thứ $$i$$. Giả sử $$\sum_{i=1}^n a_i^2 = n^2 - n$$. Gọi $$k \geqslant 3$$ là số cư dân ít nhất có thể xếp quanh một bàn tròn sao cho hai người ngồi cạnh bất kỳ đều là bạn. Tìm tất cả các giá trị có thể có của $$k$$.*

**Bài 12.71. (2011)** *Một chủng tộc ngoài hành tinh có ba giới tính: nam, nữ và emale. Một bộ ba kết hôn gồm ba người thuộc ba giới tính khác nhau mà tất cả đều thích lẫn nhau. Mỗi người chỉ được thuộc tối đa một bộ ba kết hôn. Một đặc điểm của chủng tộc này là tình cảm luôn song phương; nếu $$x$$ thích $$y$$ thì $$y$$ cũng thích $$x$$. Họ cử một đoàn thám hiểm gồm $$n$$ nam, $$n$$ nữ và $$n$$ emale đi định cư trên một hành tinh mới. Biết rằng mỗi thành viên đoàn đều thích ít nhất $$k$$ người thuộc mỗi giới tính còn lại. Chứng minh rằng nếu $$n$$ chẵn và $$2k = n$$ thì có thể không tạo được dù chỉ một bộ ba kết hôn. Cũng chứng minh rằng nếu $$4k \geqslant 3n$$ thì luôn có thể tạo được $$n$$ bộ ba kết hôn rời nhau.*

**Bài 12.72. (2013)** *Một trường học có $$2n \geqslant 4$$ học sinh. Mỗi tuần, $$n$$ học sinh đi dã ngoại cùng nhau. Sau một vài chuyến đi, điều kiện sau được thỏa mãn: hai học sinh bất kỳ đều đã từng đi cùng nhau ít nhất một chuyến. Hỏi cần tối thiểu bao nhiêu chuyến đi để điều này xảy ra?*

**Bài 12.73. (2016)(*)** *Cho $$n \geqslant k$$ là các số nguyên dương và $$\mathcal{F}$$ là một họ các tập hữu hạn có tính chất: $$\mathcal{F}$$ chứa ít nhất $$\binom{n}{k} + 1$$ tập phân biệt kích thước $$k$$, và với mọi $$A, B \in \mathcal{F}$$, hợp của chúng [nguyên bản PDF ghi ký hiệu $$A \cap B$$] cũng thuộc $$\mathcal{F}$$. Chứng minh rằng $$\mathcal{F}$$ chứa ít nhất ba tập có ít nhất $$n$$ phần tử.*

**Bài 12.74. (2017)** *Một thành phố có $$n$$ người và mỗi người có đúng $$1000$$ người bạn; may mắn là quan hệ bạn bè có tính đối xứng. Chứng minh rằng có thể chọn ra một nhóm $$S$$ sao cho có ít nhất $$n/2017$$ người trong $$S$$ có đúng hai người bạn trong $$S$$.*

**Bài 12.75. (2022)(*)** *Cho $$n > 3$$ là một số nguyên và $$\Omega$$ là tập hợp tất cả các bộ ba phần tử phân biệt của $$\{1, 2, \dots, n\}$$. Gọi $$m$$ là số màu ít nhất đủ để tô màu $$\Omega$$ sao cho mỗi khi $$1 \leqslant a < b < c < d \leqslant n$$ thì hai bộ ba $$\{a, b, c\}$$ và $$\{b, c, d\}$$ có màu khác nhau. Chứng minh rằng*

$$\frac{1}{100} \log\log n \leqslant m \leqslant 100 \log\log n.$$

**Bài 12.76. (2023)(*)** *Ta gọi một số thực $$V$$ là* tốt *nếu tồn tại hai tập con lồi đóng $$X$$ và $$Y$$ của hình lập phương đơn vị trong $$\mathbb{R}^3$$, mỗi tập có thể tích $$V$$, sao cho với mỗi trong ba mặt phẳng tọa độ (tức là các mặt phẳng sinh bởi hai trong ba trục tọa độ), hình chiếu của $$X$$ và $$Y$$ lên mặt phẳng đó rời nhau. Tìm $$\sup\{V \mid V \text{ là số tốt}\}$$.*

</article>
