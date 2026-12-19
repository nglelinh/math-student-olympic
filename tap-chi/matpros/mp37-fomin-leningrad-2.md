---
layout: smo_article
title: "Các bài toán nghiên cứu tại các kỳ Olympic của các trường chuyên Toán – Lý Leningrad. II"
title_ru: "Исследовательские задачи на олимпиадах ленинградских физматшкол. II"
authors: "D. V. Fomin"
issue: 37
year: 2026
pages: "119–148"
article_slug: "mp37-fomin-leningrad-2"
lang: vi
permalink: /tap-chi/matpros/mp37-fomin-leningrad-2/
---

*Tiếp theo. Phần đầu xem số 36, trang 143–153.*

## Lời giải các bài 1–6

## Bài 1 [1978] («Đa thức và phép hợp thành»)

<div class="textbook-statement" markdown="1">
**Bài 1. [1978] («Đa thức và phép hợp thành»).** Nếu cho ta một hàm số $$f \colon \mathbb{R} \to \mathbb{R}$$, thì qua $$f^{(n)}$$ ta ký hiệu hàm $$f(f(f(\ldots f(x) \ldots)))$$ ($$n$$ cặp ngoặc[^1]). Nếu

$$
P(t) = a_n t^n + a_{n-1} t^{n-1} + \ldots + a_1 t + a_0
$$

là một đa thức nào đó với hệ số thực, thì qua $$P(f)$$ ta ký hiệu hàm số

$$
a_n f^{(n)}(x) + a_{n-1} f^{(n-1)}(x) + \ldots + a_1 f^{(1)}(x) + a_0 x.
$$

(a) Cho $$P(t) = t^2 - t + 1$$, $$P(f) = 0$$. Chứng minh rằng $$f^{(7)} = f$$.

(b) Cho $$P, Q, R$$ là các đa thức, $$Q = P \cdot R$$, $$P(f) = 0$$. Chứng minh rằng $$Q(f) = 0$$.

(c) Chứng minh rằng với đa thức $$P$$ ở câu (a) tồn tại một hàm số $$f$$ sao cho $$P(f) = 0$$.

(d)\*\* Điều này có đúng với mọi đa thức (khác hằng) hay không?[^2]

(e)\*\* Cho $$Q, P$$ là các đa thức, sao cho $$\{f : P(f) = 0\} \subset \{f : Q(f) = 0\}$$. Chứng minh rằng tồn tại đa thức $$R$$ sao cho $$Q = P \cdot R$$. Nói riêng, hãy thử chứng minh điều này khi $$Q(t) = t^n - 1$$.

*(Ban giám khảo Olympic trường FMS số 45)*
</div>

### Lời giải Bài 1

**(a)** Nói một cách đơn giản hơn, ta được cho rằng hàm $$f$$ thỏa mãn phương trình

$$
f(f(x)) - f(x) + x = 0.
$$

Điều này cũng có thể viết lại thành $$f(f(x)) = f(x) - x$$ hoặc $$f(f(x)) - f(x) = -x$$. Với giá trị $$x$$ tùy ý, đặt $$y = f(x)$$, khi đó ta nhận được $$f(y) - y = -x$$. Mặt khác, $$f(y) - y = f(f(y))$$, tức là $$f(f(y)) = -x$$ hay $$f^{(3)}(x) = -x$$. Áp dụng đồng nhất thức này hai lần, ta thu được $$f^{(6)}(x) = x$$, và áp dụng hàm $$f$$ thêm một lần nữa, ta có $$f^{(7)}(x) = f(x)$$, đúng điều cần chứng minh. *(D. V. Fomin)*

**(b)** Chỉ cần chứng minh khẳng định này cho trường hợp đơn thức, tức là $$R(t) = t^k$$. Sau đó đồng nhất thức cần thiết thu được bằng cách cộng vài đồng nhất thức đối với các đơn thức.

Vậy, giả sử $$Q = P \cdot R$$. Khi đó

$$
Q(f) = \sum_{i=0}^{n} a_i f^{(i+k)},
$$

và đồng nhất thức $$Q(f) = 0$$ suy ra ngay từ đẳng thức

$$
P(f) = \sum_{i=0}^{n} a_i f^{(i)}(t) = 0
$$

đối với giá trị $$t = f^{(k)}(x)$$. *(D. V. Fomin)*

**(c)** Ta bắt đầu bằng cách chia nửa trục thực dương thành các nửa đoạn rời nhau dạng $$[5^k;\, 5^{k+1})$$ với mọi số nguyên $$k$$, và với mỗi số $$x \in [5^k;\, 2 \cdot 5^k)$$ ta xét các số $$y = x + 5^k$$ và $$z = x + y = 2x + 5^k$$. Ta thu được các bộ ba $$(x, y, z = x + y)$$ lấp kín hoàn toàn nửa đoạn $$[5^k;\, 5^{k+1})$$. Như vậy, ta đã xây dựng được một phân hoạch toàn bộ nửa trục dương thành các bộ ba như thế.

Bây giờ ta định nghĩa hàm số $$f \colon \mathbb{R} \to \mathbb{R}$$ như sau. Đặt $$f(0) = 0$$. Tiếp theo, với mỗi bộ ba thuộc dạng nêu trên trên nửa trục dương, ta định nghĩa giá trị của hàm $$f$$ tại các phần tử của bộ ba đó, cũng như tại các số đối xứng với chúng qua số $$0$$, theo các công thức đơn giản sau:

$$
\begin{aligned}
f(x) &= z, & f(z) &= y, & f(y) &= -x, \\
f(-x) &= -z, & f(-z) &= -y, & f(-y) &= x.
\end{aligned}
$$

Điều này cũng có thể minh họa bằng hình vẽ đơn giản sau đây, cho thấy sáu số $$\pm x, \pm y$$ và $$\pm z$$ được ánh xạ vào nhau theo một chuỗi khép kín (xem Hình 1).

<figure class="thtt-fig">
  <svg viewBox="0 0 280 220" width="280" height="220" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Hình 1: Chu trình ánh xạ sáu số">
    <defs>
      <marker id="arr1" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor"/>
      </marker>
    </defs>
    <g font-family="serif" font-style="italic" font-size="16" text-anchor="middle" dominant-baseline="middle" fill="currentColor">
      <text x="228" y="110">x</text>
      <text x="184" y="34">z</text>
      <text x="96" y="34">y</text>
      <text x="52" y="110">−x</text>
      <text x="96" y="186">−z</text>
      <text x="184" y="186">−y</text>
    </g>
    <g fill="none" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr1)">
      <line x1="216" y1="92" x2="195" y2="52"/>
      <line x1="166" y1="34" x2="115" y2="34"/>
      <line x1="85" y1="52" x2="64" y2="92"/>
      <line x1="64" y1="128" x2="85" y2="168"/>
      <line x1="115" y1="186" x2="166" y2="186"/>
      <line x1="195" y1="168" x2="216" y2="128"/>
    </g>
  </svg>
  <figcaption>Hình 1: Chu trình ánh xạ sáu số $$\pm x, \pm y, \pm z$$ dưới tác động của hàm $$f$$.</figcaption>
</figure>

Không khó để thấy rằng mỗi số trong chuỗi này bằng hiệu giữa số liền trước (láng giềng theo chiều kim đồng hồ) và số đứng trước số liền trước đó, tức là với mọi số $$a$$ trong bộ sáu này đều có đẳng thức $$f(f(a)) = f(a) - a$$. Như vậy, ta đã định nghĩa giá trị của hàm $$f$$ cho mọi số thực sao cho $$f(f(a)) = f(a) - a$$ với mọi số thực $$a$$, đúng điều cần chứng minh. *(D. V. Fomin)*

**(d)** *Đáp số:* có, điều này đúng với mọi đa thức khác hằng.

Một hướng tiếp cận khả dĩ như sau: như đã biết, mọi đa thức khác hằng với hệ số thực đều có thể biểu diễn dưới dạng tích các đa thức bậc nhất và bậc hai với hệ số thực (điều này suy ra từ định lý cơ bản của đại số và việc nếu đa thức $$P$$ với hệ số thực có nghiệm phức $$z$$, thì số phức liên hợp $$\bar{z}$$ của nó cũng là nghiệm của $$P$$). Do đó, theo câu (b), chỉ cần chứng minh khẳng định cho một tam thức bậc hai tùy ý $$P(t) = a_2 t^2 + a_1 t + a_0$$ không có nghiệm thực.

Đáng tiếc là không thể tìm được một cách xây dựng trực tiếp hàm số cần thiết ngay cả trong trường hợp «đơn giản» như vậy. Vì thế ta sẽ dùng những ý tưởng khác, bản thân chúng rất không sơ cấp, nhưng đổi lại áp dụng được cho đa thức bậc bất kỳ. Chúng còn hay ở chỗ từ chứng minh câu (d) có thể suy ra gần như ngay lập tức câu (e).

*Lời giải số 1.* Ta sẽ xét đa thức

$$
P(t) = \sum_{i=0}^{n} a_i t^i
$$

bậc $$n$$ sao cho $$a_n \neq 0$$ và $$a_0 \neq 0$$. Nếu hệ số $$a_0$$ bằng $$0$$, thì nghiệm hàm của $$P$$ là hàm $$f(x) \equiv 0$$. Tuy nhiên, ta sẽ đi theo con đường khác và tìm nghiệm hàm của đa thức $$P(t)/t^m$$ (trong đó $$a_0 = a_1 = \ldots = a_{m-1} = 0$$, $$a_m \neq 0$$).

Với một bộ $$n$$ số thực phân biệt tùy ý $$\{x_1, x_2, \ldots, x_n\}$$, ta xây dựng dãy $$(x_k)$$ bắt đầu bằng $$n$$ số này, còn mỗi số hạng tiếp theo được xác định bởi công thức

$$
x_k = -\frac{1}{a_n}(a_{n-1} x_{k-1} + a_{n-2} x_{k-2} + \ldots + a_0 x_{k-n}).
$$

Sau khi biến đổi ta nhận được

$$
a_n x_k + a_{n-1} x_{k-1} + a_{n-2} x_{k-2} + \ldots + a_0 x_{k-n} = 0. \qquad \langle * \rangle
$$

Ta gọi dãy như vậy là *quỹ đạo* của bộ $$\{x_1, x_2, \ldots, x_n\}$$, và cũng là quỹ đạo của bất kỳ số nào thuộc bộ đó. Quỹ đạo có thể hữu hạn hoặc vô hạn, tùy thuộc vào các hệ số $$(a_k)$$ và các số hạng đầu $$x_1, x_2, \ldots, x_n$$.

Không khó để thấy rằng bài toán quy về việc chứng minh trục thực $$\mathbb{R}$$ có thể biểu diễn như hợp của một họ các quỹ đạo đôi một không giao nhau. Khi đó hàm $$f$$ — nghiệm của phương trình $$P(f) = 0$$ — có thể định nghĩa như sau. Với mỗi số $$x \in \mathbb{R}$$ tùy ý, lấy quỹ đạo duy nhất $$(x_k)$$ chứa nó, trong đó một số hạng nào đó có chỉ số $$m$$ bằng $$x$$, tức là $$x = x_m$$. Đặt $$f(x) = x_{m+1}$$. Dễ thấy rằng khi áp dụng hàm $$f$$, mỗi quỹ đạo dịch chuyển «trong chính nó» đúng một vị trí. Khi đó từ đẳng thức $$\langle * \rangle$$ suy ra $$P(f) = 0$$.

Chứng minh sự tồn tại của một phân hoạch $$\mathbb{R}$$ như vậy thành các quỹ đạo sẽ mang tính *không kiến thiết* — tức là ta chỉ chứng minh sự tồn tại chứ không chỉ ra ví dụ cụ thể. Ngoài ra, ta sẽ dùng một cấu trúc logic không sơ cấp (và rõ ràng vượt ra ngoài phạm vi không chỉ chương trình phổ thông mà cả các câu lạc bộ Olympic thông thường) — *quy nạp siêu hạn*. Để hiểu phần tiếp theo của chứng minh, bạn đọc cần có một số kiến thức nhất định về lý thuyết tập hợp và logic toán (xem chẳng hạn [1]).

Trước hết, ta dùng sự kiện rằng mọi tập hợp $$A$$ đều có thể được sắp thứ tự tốt (*well-ordered*), tức là đưa vào một quan hệ thứ tự $$\prec$$ sao cho với mọi $$x \in A$$, «khoảng» có đầu mút phải là $$x$$, tức tập $$\{y \in A : y \prec x\}$$, có lực lượng nhỏ hơn lực lượng của chính tập $$A$$. Cả sự kiện này lẫn khả năng thực hiện quy nạp siêu hạn đều là hệ quả trực tiếp của *tiên đề chọn*.

Xét một sắp thứ tự tốt tùy ý của tập $$\mathbb{R}$$ có phần tử nhỏ nhất là điểm $$0$$. Ta cũng sẽ cần một sắp thứ tự tốt của không gian $$\mathbb{R}^n$$, mà ta có thể chẳng hạn xây dựng từ sắp thứ tự sẵn có của $$\mathbb{R}$$ (nhưng không nhất thiết).

Bây giờ ta chứng minh bổ đề sau.

**Bổ đề.** *Tồn tại một ánh xạ $$\mathscr{C}$$ gán cho mỗi số $$x \in \mathbb{R}$$ một quỹ đạo $$T_x$$ sao cho:*
*(1) quỹ đạo $$T_x$$ chứa điểm $$x$$;*
*(2) với mọi $$x, y \in \mathbb{R}$$, hai quỹ đạo $$T_x$$ và $$T_y$$ hoặc trùng nhau, hoặc không giao nhau.*

*Chứng minh.* Ta bắt đầu bằng việc xét phần tử nhỏ nhất trong $$\mathbb{R}$$ theo sắp thứ tự tốt (số không), cùng với tập hợp tất cả các dãy gồm $$n$$ số thực đôi một khác nhau bắt đầu bằng số không. Chọn phần tử nhỏ nhất trong tập con khác rỗng này của $$\mathbb{R}^n$$ và dùng nó để xây dựng quỹ đạo $$T_0$$.

Bây giờ ta xét vấn đề về sự tồn tại của ánh xạ $$\mathscr{C}^{(x)}$$ có các tính chất (1) và (2) trên đoạn đóng $$\mathscr{R}_x = \{t \in \mathbb{R} : t \preceq x\}$$. Ta thêm một yêu cầu nữa — cụ thể là ánh xạ này có tính chất:

*(3) với mỗi $$y \in \mathscr{R}_x$$, quỹ đạo $$T_y$$ hoặc là một trong các quỹ đạo đi trước (tức là trùng với quỹ đạo $$T_z$$ với một $$z \prec y$$ nào đó), hoặc được sinh bởi dãy gồm $$n$$ số $$y_1 = y, y_2, \ldots, y_n$$ ứng với điểm nhỏ nhất trong tất cả các điểm $$(y_1, \ldots, y_n) \in \mathbb{R}^n$$ xác định một quỹ đạo thỏa mãn (1) và (2) trên đoạn $$\mathscr{R}_y$$ (ta gọi quỹ đạo tương ứng là quỹ đạo nhỏ nhất của điểm $$y$$).*

Sự tồn tại của các ánh xạ $$\mathscr{C}^{(x)}$$ với mọi số thực $$x$$ được chứng minh bằng quy nạp siêu hạn. Bước cơ sở cho $$x = 0$$ là hiển nhiên (xem cách xây dựng quỹ đạo $$T_0$$ ở trên).

Giả sử với một số $$x \in \mathbb{R}$$ nào đó ánh xạ $$\mathscr{C}^{(x)}$$ không tồn tại, và xét số $$z$$ nhỏ nhất sao cho điều đó xảy ra. Do tính nhỏ nhất của $$z$$, ánh xạ $$\mathscr{C}^{(y)}$$ tồn tại với mọi số $$y \prec z$$; tập các số $$y$$ như vậy khác rỗng vì $$0 \prec z$$.

Với mọi cặp số $$x, y$$ sao cho $$x \prec y \prec z$$, các ánh xạ tương ứng $$\mathscr{C}^{(x)}$$ và $$\mathscr{C}^{(y)}$$ trùng nhau trên đoạn $$\mathscr{R}_x \subset \mathscr{R}_y$$. Thật vậy, xét $$t \preceq x$$ nhỏ nhất sao cho

$$
\mathscr{C}^{(x)}(t) \neq \mathscr{C}^{(y)}(t).
$$

Số này khác không, và với tất cả các số đứng trước nó, hai ánh xạ này trùng nhau và do đó cho ta cùng một họ các quỹ đạo đứng trước. Nếu điểm $$t$$ đã bị phủ bởi một trong các quỹ đạo $$\sigma$$ đó, thì cả hai quỹ đạo $$\mathscr{C}^{(x)}(t)$$ và $$\mathscr{C}^{(y)}(t)$$ đều phải trùng với $$\sigma$$, nên chúng bằng nhau. Còn nếu điểm $$t$$ chưa bị phủ bởi bất kỳ quỹ đạo đứng trước nào, thì theo tính chất (3), giá trị của cả hai ánh xạ $$\mathscr{C}^{(x)}(t)$$ và $$\mathscr{C}^{(y)}(t)$$ đều được xác định duy nhất bởi họ tất cả các quỹ đạo đứng trước và do đó cũng phải trùng nhau.

Điều đó có nghĩa là bằng cách gộp tất cả các ánh xạ $$\mathscr{C}^{(y)}(t)$$ với $$y \prec z$$, ta có thể định nghĩa đúng đắn ánh xạ $$\mathscr{C}^{(z)}$$ cho tất cả các điểm của nửa khoảng $$\{y \prec z\}$$. Chỉ còn lại việc xác định quỹ đạo $$T_z$$ sao cho cả ba tính chất (1), (2) và (3) vẫn được thỏa mãn.

<figure class="thtt-fig">
  <svg viewBox="0 0 320 220" width="320" height="220" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Hình 2: Minh họa các quỹ đạo bao quanh">
    <g transform="translate(160,110) rotate(-25)" fill="none" stroke="currentColor">
      <ellipse cx="0" cy="0" rx="135" ry="62" stroke-width="1.2"/>
      <ellipse cx="0" cy="0" rx="115" ry="52" stroke-width="1.1"/>
      <ellipse cx="0" cy="0" rx="95" ry="42" stroke-width="1.1"/>
      <ellipse cx="0" cy="0" rx="75" ry="33" stroke-width="1.1"/>
      <ellipse cx="0" cy="0" rx="56" ry="24" stroke-width="1.0"/>
      <circle cx="0" cy="0" r="38" fill="#1f2937" stroke="currentColor" stroke-width="1.5"/>
      <path d="M -36 -10 Q 0 -22 36 -10" stroke="#fff" stroke-width="3" fill="none"/>
      <path d="M -37 6 Q 0 -6 37 6" stroke="#fff" stroke-width="2.5" fill="none"/>
      <path d="M -32 20 Q 0 12 32 20" stroke="#fff" stroke-width="2" fill="none"/>
      <circle cx="-62" cy="18" r="3.5" fill="#fff" stroke="currentColor" stroke-width="1.2"/>
      <circle cx="88" cy="-16" r="3" fill="#fff" stroke="currentColor" stroke-width="1.2"/>
      <circle cx="28" cy="-39" r="3" fill="#fff" stroke="currentColor" stroke-width="1.2"/>
      <circle cx="-98" cy="24" r="2.8" fill="#fff" stroke="currentColor" stroke-width="1.2"/>
      <circle cx="110" cy="16" r="2.8" fill="#fff" stroke="currentColor" stroke-width="1.2"/>
      <circle cx="-38" cy="48" r="3" fill="#fff" stroke="currentColor" stroke-width="1.2"/>
    </g>
    <text x="115" y="160" font-family="serif" font-style="italic" font-size="14" fill="currentColor">z</text>
  </svg>
  <figcaption>Hình 2: Hình minh họa các quỹ đạo rời nhau và điểm $$z$$ nằm trên một quỹ đạo (trong bản gốc là tranh vẽ hành tinh có vành đai).</figcaption>
</figure>

Nếu điểm $$z$$ đã bị phủ bởi một trong các quỹ đạo đi trước $$T_y$$, thì tất nhiên ta đặt $$T_z = T_y$$, thu được ánh xạ $$\mathscr{C}^{(z)}$$ cần thiết và dẫn tới mâu thuẫn.

Xét tập hợp $$T^*$$ có các phần tử là tất cả các quỹ đạo đi trước, tức là $$T^* = \bigcup_{y \prec z} \{T_y\}$$.

Giả sử điểm $$z$$ chưa bị phủ bởi bất kỳ quỹ đạo nào trong số đó. Ta chỉ cần tìm được ít nhất một quỹ đạo chứa $$z$$ và không giao với bất kỳ quỹ đạo nào trong $$T^*$$. Khi đó tồn tại quỹ đạo nhỏ nhất $$\sigma$$ của điểm $$z$$ có các tính chất đó, và bằng cách đặt $$T_z = \sigma$$, ta xây dựng được ánh xạ $$\mathscr{C}^{(z)}$$, mâu thuẫn với giả thiết ban đầu.

Vậy ta có một họ quỹ đạo $$T^*$$ mà lực lượng không vượt quá lực lượng của đoạn $$\mathscr{R}_z$$ theo sắp thứ tự đã cho; do đó, nó nhỏ hơn nghiêm ngặt lực lượng continuum $$\mathfrak{c}$$. Vì mỗi quỹ đạo là hữu hạn hoặc đếm được, tập $$\Omega$$ gồm tất cả các điểm trên trục thực được phủ bởi các quỹ đạo trong $$T^*$$ cũng có lực lượng nhỏ hơn $$\mathfrak{c}$$. Giả thiết của ta nói rằng $$z \notin \Omega$$. Xét tập $$\mathscr{X}$$ gồm tất cả các dãy gồm $$(n-1)$$ phần tử $$x_1, x_2, \ldots, x_{n-1}$$ sao cho tất cả các số này đôi một khác nhau và khác $$z$$. Mỗi dãy như vậy xác định một quỹ đạo $$\sigma$$ chứa số $$x_0 = z$$. Lưu ý rằng tập $$\mathscr{X}$$ chính là toàn bộ không gian $$\mathbb{R}^{n-1}$$ bị loại bỏ một số hữu hạn siêu phẳng.

Giả sử số hạng thứ $$k$$ của quỹ đạo $$\sigma$$ bằng $$y$$, với $$y \in \Omega$$. Công thức biểu diễn số hạng thứ $$k$$ của quỹ đạo qua $$n$$ số hạng đầu tiên (với $$k > n$$) là một tổ hợp tuyến tính của các số $$x_i$$ ($$i = 0, \ldots, n-1$$) với các hệ số chỉ phụ thuộc vào chỉ số $$k$$, số $$n$$ và các số $$(a_i)$$. Chính xác hơn, dãy các hệ số này chính là hàng cuối cùng của ma trận $$A^{k-n}$$, trong đó $$A$$ là ma trận biến vectơ $$(x_0, x_1, \ldots, x_{n-1})$$ thành vectơ $$(x_1, x_2, \ldots, x_n)$$ với

$$
x_n = -\frac{1}{a_n}(a_{n-1} x_{n-1} + a_{n-2} x_{n-2} + \ldots + a_0 x_0).
$$

Do đó,

$$
A = \begin{Vmatrix}
0 & 1 & 0 & \ldots & 0 \\
0 & 0 & 1 & \ldots & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
0 & 0 & 0 & \ldots & 1 \\
-\dfrac{a_0}{a_n} & -\dfrac{a_1}{a_n} & -\dfrac{a_2}{a_n} & \ldots & -\dfrac{a_{n-1}}{a_n}
\end{Vmatrix}.
$$

Định thức của ma trận $$A$$ bằng $$(-1)^n a_0 / a_n$$, nên khác không. Giả sử hàng cuối cùng của ma trận $$A^{k-n}$$ gồm các số $$\alpha_0, \ldots, \alpha_{n-1}$$. Khi đó

$$
x_k = \alpha_0 x_0 + \alpha_1 x_1 + \ldots + \alpha_{n-1} x_{n-1} = \alpha_0 z + \alpha_1 x_1 + \ldots + \alpha_{n-1} x_{n-1}. \qquad \langle ** \rangle
$$

Vì các số $$\alpha_i$$ không thể đồng thời bằng không (nếu không định thức của $$A^{k-n}$$ sẽ bằng không), ánh xạ $$\varphi_k \colon \mathbb{R}^{n-1} \to \mathbb{R}$$ xác định bởi công thức $$\langle ** \rangle$$ là một hàm tuyến tính không tầm thường, và do đó nghịch ảnh $$\varphi_k^{-1}(y)$$ là một siêu phẳng số chiều $$n - 2$$. Hơn nữa, nghịch ảnh $$\varphi_k^{-1}(\Omega)$$ là hợp của một họ siêu phẳng có lực lượng nhỏ hơn $$\mathfrak{c}$$. Hiển nhiên rằng hợp của một số đếm được các tập như vậy — với $$k = n, n+1, n+2, \ldots$$ — không thể phủ toàn bộ tập $$\mathscr{X}$$. Thật vậy, nếu tồn tại một phủ như thế, ta bổ sung vào nó vài siêu phẳng nữa và thu được một họ mở rộng các siêu phẳng phủ toàn bộ không gian $$\mathbb{R}^{n-1}$$ (xem mô tả tập $$\mathscr{X}$$ ở trên). Việc không gian $$\mathbb{R}^{n-1}$$ không thể bị phủ bởi một họ siêu phẳng $$(n-2)$$-chiều có lực lượng nhỏ hơn $$\mathfrak{c}$$ được dành lại cho bạn đọc như một bài tập không quá khó. *Gợi ý:* hãy xét một siêu phẳng không song song với bất kỳ siêu phẳng nào trong họ đã cho.

Do đó, tồn tại một dãy $$x_1, x_2, \ldots, x_{n-1}$$ sao cho quỹ đạo của số $$x_0 = z$$ do nó xác định không giao với tập $$\Omega$$, đúng điều ta cần.

Vậy ánh xạ $$\mathscr{C}^{(x)}$$ có các tính chất (1), (2) và (3) tồn tại cho mọi đoạn $$\mathscr{R}_x$$. Hơn nữa, như đã chứng minh ở trên, với mọi cặp $$x \prec y$$ các ánh xạ tương ứng $$\mathscr{C}^{(x)}$$ và $$\mathscr{C}^{(y)}$$ trùng nhau trên đoạn $$\mathscr{R}_x \subset \mathscr{R}_y$$. Do đó, gộp tất cả các ánh xạ này lại, ta nhận được ánh xạ $$\mathscr{C}$$ cần tìm.

Từ bổ đề suy ra ngay rằng họ các quỹ đạo $$T_x$$ là một phân hoạch của $$\mathbb{R}$$ thành các quỹ đạo đôi một không giao nhau, đúng điều ta cần.

**(e)** Giả sử điều này không đúng, và ta chia $$Q$$ cho $$P$$ có dư: $$Q(t) = P(t)R(t) + S(t)$$, trong đó bậc của đa thức dư (đa thức khác không $$S$$) nhỏ hơn nghiêm ngặt bậc của đa thức $$P$$. Từ câu (b) suy ra điều kiện của câu này — tức là tập tất cả các nghiệm hàm của $$Q$$ chứa tập tất cả các nghiệm hàm của $$P$$ — cũng đúng đối với $$S$$. Nói cách khác, nếu hàm $$f$$ là nghiệm của $$P$$, thì nó nhất thiết cũng là nghiệm của $$S$$. Chỉ còn phải chứng minh điều đó là không thể.

Thật vậy, giả sử bậc của đa thức $$P$$ bằng $$n$$, và

$$
S(x) = b_m x^m + \ldots + b_1 x + b_0.
$$

Vì $$m < n$$, không khó để chọn ra một bộ các số đôi một khác nhau $$x_0 = 0, x_1, x_2, \ldots, x_{n-1}$$ sao cho

$$
b_m x_m + \ldots + b_1 x_1 + b_0 x_0 \neq 0. \qquad \langle *** \rangle
$$

Thật vậy, $$b_m \neq 0$$, nên có thể lấy tùy ý các số khác nhau $$x_i$$ ($$i \neq m$$), rồi chọn số $$x_m$$ (khác tất cả các số $$x_i$$ còn lại) sao cho biểu thức $$\langle *** \rangle$$ khác không.

Bây giờ ta xét một sắp thứ tự tốt của không gian $$\mathbb{R}^n$$ sao cho điểm $$(x_0, \ldots, x_{n-1})$$ là phần tử nhỏ nhất, sau đó làm theo cách xây dựng ở câu (d) để dựng hàm $$f$$ tương ứng là nghiệm của đa thức $$P$$. Thay số không vào hàm $$Q(f)$$ (chính xác hơn là $$S(f)$$), ta nhận được

$$
b_m f^{(m)}(x_0) + \ldots + b_1 f(x_0) + b_0 x_0 \neq 0.
$$

Như vậy, tồn tại hàm $$f$$ là nghiệm của đa thức $$P$$ nhưng không phải là nghiệm của đa thức $$S$$, điều cần chứng minh.

Ở đây có một chi tiết tế nhị bổ sung: hệ số tự do của đa thức $$P$$ có thể bằng không (tức là $$P(t) \vdots t^k$$ với một $$k \geqslant 1$$ nào đó) và vì vậy kết quả của câu (d) chỉ có thể áp dụng trực tiếp cho đa thức $$P(t)/t^k$$ chứ không phải cho $$P$$. Để vượt qua trở ngại này, hãy chứng minh rằng trong trường hợp đó đa thức $$Q(t)$$ cũng chia hết cho $$t^k$$. *(D. V. Fomin)*

*Lời giải số 2.* Lời giải này ngắn hơn lời giải đầu, nhưng chẳng hề sơ cấp hơn chút nào — nó cũng sử dụng tiên đề chọn bên cạnh một loạt ý tưởng «ngoài trường phổ thông» của đại số trừu tượng.

Xét một nghiệm không thực bất kỳ[^3] $$\zeta = a + bi$$ của đa thức $$P(t)$$ và ma trận $$M$$ cỡ $$2 \times 2$$

$$
M = \begin{pmatrix} a & b \\ -b & a \end{pmatrix}.
$$

Ma trận này, được xem như một toán tử tuyến tính $$\varphi \colon \mathbb{R}^2 \to \mathbb{R}^2$$, chính là phép nhân với số phức $$\zeta$$ viết trong tọa độ thực. Do đó nó thỏa mãn phương trình ma trận

$$
a_n M^n + a_{n-1} M^{n-1} + \ldots + a_1 M + a_0 I = 0 \qquad \langle \# \rangle
$$

($$I$$ là ma trận đơn vị cấp 2), điều này tương đương với đẳng thức

$$
a_n \varphi^{(n)}(z) + a_{n-1} \varphi^{(n-1)}(z) + \ldots + a_1 \varphi(z) + a_0 z = 0 \qquad \langle \#\# \rangle
$$

với mọi $$z \in \mathbb{R}^2$$.

Đặt $$\mathbb{F} = \mathbb{Q}(a_0, a_1, \ldots, a_n)$$ là mở rộng của trường số hữu tỷ $$\mathbb{Q}$$ sinh bởi các số thực $$(a_k)$$, tức là tập hợp tất cả các số thực biểu diễn được dưới dạng

$$
\frac{F(a_0, a_1, \ldots, a_n)}{G(a_0, a_1, \ldots, a_n)},
$$

trong đó $$F, G$$ là hai đa thức tùy ý của $$n + 1$$ biến với hệ số hữu tỷ ($$G \not\equiv 0$$). Lưu ý rằng trường $$\mathbb{F}$$ là đếm được.

Khi đó $$\mathbb{R}^2$$, được xem như không gian tuyến tính trên trường $$\mathbb{F}$$, đẳng cấu với không gian tuyến tính $$\mathbb{R}$$ trên cùng trường $$\mathbb{F}$$. Điều này suy ra ngay từ lập luận khá tiêu chuẩn liên quan đến cái gọi là *cơ sở Hamel* của một không gian tuyến tính (chứng minh sự tồn tại của cơ sở Hamel dựa vào tiên đề chọn). Nếu lực lượng của cơ sở Hamel của $$\mathbb{R}$$ trên $$\mathbb{F}$$ bằng bản số $$\aleph$$, thì lực lượng của cơ sở Hamel của $$\mathbb{R}^2$$ trên $$\mathbb{F}$$ bằng $$2\aleph = \aleph$$ (vì cơ sở Hamel của không gian tuyến tính này tất nhiên là vô hạn). Do đó, tồn tại một song ánh từ cơ sở này sang cơ sở kia, tạo cho ta một đẳng cấu $$h \colon \mathbb{R}^2 \to \mathbb{R}$$ giữa hai không gian tuyến tính nêu trên qua trường $$\mathbb{F}$$.

Chỉ còn lại việc chuyển toán tử $$\varphi$$ sang không gian $$\mathbb{R}$$, tức là xét $$f = h \circ \varphi \circ h^{-1} \colon \mathbb{R} \to \mathbb{R}$$. Vì cả ba song ánh ở vế phải đều tuyến tính trên $$\mathbb{F}$$ (toán tử $$\varphi$$ thậm chí còn tuyến tính trên toàn bộ trường $$\mathbb{R}$$), phương trình hàm $$\langle \#\# \rangle$$ cho $$\varphi$$ với các hệ số nằm trong trường $$\mathbb{F}$$ được «ánh xạ» thành phương trình tương ứng cho $$f$$, tức là

$$
a_n f^{(n)}(x) + a_{n-1} f^{(n-1)}(x) + \ldots + a_1 f(x) + a_0 x = 0,
$$

đúng điều ta cần.

Ở đây cần nhắc lại rằng ánh xạ $$f$$ chỉ tuyến tính trên trường $$\mathbb{F}$$ chứ không phải trên toàn bộ trường số thực $$\mathbb{R}$$. Không khó để thấy rằng ánh xạ này thực ra phi tuyến trên $$\mathbb{R}$$, và tất nhiên là gián đoạn.

Để bây giờ chứng minh câu (e), ta dùng các ký hiệu từ lời giải thứ nhất. Định nghĩa trường $$\mathbb{F}$$ là mở rộng của trường $$\mathbb{Q}$$ sinh bởi các số $$a_0, \ldots, a_n, b_0, \ldots, b_m$$. Giờ ta cần dùng phiên bản tổng quát hóa của cách xây dựng câu (d) cho không gian $$\mathbb{R}^n$$ (thay vì $$\mathbb{R}^2$$). Nó gần như tương tự những gì trình bày ở trên — chẳng hạn, $$\mathbb{R}^n$$ và $$\mathbb{R}$$ cũng đẳng cấu với nhau như các không gian vectơ trên trường $$\mathbb{F}$$. Ta bắt đầu bằng việc xét ma trận $$A$$ trong lời giải thứ nhất. Dễ thấy nó thỏa mãn phương trình ma trận $$\langle \# \rangle$$, và hoàn toàn hiển nhiên rằng nếu $$\vec{v}$$ là vectơ tọa độ thứ nhất, thì bộ $$n$$ vectơ

$$
\vec{v}, A\vec{v}, A^2\vec{v}, \ldots, A^{n-1}\vec{v} \qquad \langle \#\#\# \rangle
$$

độc lập tuyến tính trên $$\mathbb{R}$$.

Ma trận $$A$$ cho ta một toán tử tuyến tính $$\varphi \colon \mathbb{R}^n \to \mathbb{R}^n$$ thỏa mãn phương trình hàm $$\langle \#\# \rangle$$. Dùng đẳng cấu $$h \colon \mathbb{R}^n \to \mathbb{R}$$ (trên trường $$\mathbb{F}$$) nói trên và chuyển toán tử $$\varphi$$, ta thu được hàm $$f = h \circ \varphi \circ h^{-1} \colon \mathbb{R} \to \mathbb{R}$$ là một toán tử tuyến tính trên trường $$\mathbb{F}$$. Nó cũng là nghiệm hàm của đa thức $$P(t)$$, nhưng không thể là nghiệm hàm của đa thức $$S(t)$$ bậc $$m < n$$, vì $$m + 1 \leqslant n$$ vectơ đầu tiên trong bộ $$\langle \#\#\# \rangle$$ độc lập tuyến tính trên $$\mathbb{F}$$. *(I. Zakharevich)*

*Nhận xét.* Chắc chắn sẽ nảy sinh câu hỏi — liệu ban giám khảo Olympic có thực sự dự định sử dụng tiên đề chọn và các phương pháp không tầm thường tương tự như định lý sắp thứ tự tốt và quy nạp siêu hạn, hay không gian tuyến tính trên các mở rộng của trường số hữu tỷ hay không? Hay dù sao họ vẫn có một lời giải đơn giản hơn (và quan trọng hơn là sơ cấp hơn) cho bài toán này? Ta không có câu trả lời cho câu hỏi này, cũng như không có lời giải «sơ cấp hơn» đó, mà sự tồn tại của nó thực sự rất đáng ngờ.

---

## Bài 2 [1987] («Bắt trộm!»)

<div class="textbook-statement" markdown="1">
**Bài 2. [1987] («Bắt trộm!»).** Đội lính canh đang đuổi bắt tên trộm thành Baghdad lẻn vào cung điện của quốc vương. Để bắt được tên trộm, một người lính canh cần có mặt cùng phòng với hắn. Cung điện gồm 1000 phòng thông nhau bằng các cánh cửa. Thiết kế của cung điện sao cho từ một phòng muốn sang phòng kề nó không thể đi bằng cách nào khác ngoài cánh cửa (luôn duy nhất) nối chúng.

(a) Chứng minh rằng với mọi thiết kế của cung điện, 10 lính canh có thể lập kế hoạch hành động đảm bảo bắt được tên trộm.

(b) Chứng minh rằng 5 lính canh có thể không làm được điều đó.

(c)\* Chứng minh rằng 6 lính canh chắc chắn đủ để bắt được tên trộm.

*(N. Yu. Netsvetaev)*
</div>

### Lời giải Bài 2

**(a)** Không khó để thấy rằng trong cung điện luôn tồn tại một phòng, sau đây gọi là *phòng then chốt*, mà khi đóng nó lại ta sẽ chia cung điện thành các phần cô lập, mỗi phần chứa không quá một nửa tổng số phòng. Đặt một người lính canh vào phòng then chốt, và để những người còn lại lùng sục các khu vực vừa tạo thành, bởi tên trộm không thể chạy từ khu này sang khu khác. Bằng quy nạp, dễ chứng minh rằng $$n$$ lính canh luôn có thể bắt được tên trộm trong cung điện gồm không quá $$2^n$$ phòng.

**(b)** Xét dãy số $$(a_n)$$ xác định bởi điều kiện $$a_1 = 4$$, $$a_{n+1} = 3a_n + 1$$. Ta xây dựng bằng quy nạp một cung điện gồm $$a_n$$ phòng mà $$n$$ lính canh không thể bắt được tên trộm. Khi $$n = 1$$, cung điện gồm bốn phòng mà một lính canh không thể bắt được tên trộm được vẽ ở Hình 3. Nếu đã dựng được cung điện gồm $$a_n$$ phòng, ta đặt cạnh nhau ba cung điện như vậy là $$A, B, C$$ và xây ở giữa một phòng thông với cả ba cung điện đó. Chứng minh rằng trong cung điện gồm $$3a_n + 1$$ phòng này, $$n + 1$$ lính canh không thể bắt được tên trộm. Có thể coi rằng ban đầu các lính canh ở phòng trung tâm và định hành động theo một kế hoạch nào đó mà tên trộm đã biết. Theo giả thiết quy nạp, các lính canh chỉ có thể bắt được tên trộm khi cùng có mặt với hắn trong một trong các cung điện cũ, chẳng hạn $$A$$. Có thể coi rằng ban đầu tên trộm không ở trong cung điện $$A$$. Khi đó ở giai đoạn đầu của kế hoạch, các lính canh không bắt được tên trộm. Tiếp theo tên trộm xem kế hoạch và biết cung điện cũ nào mà các lính canh định tập hợp ở lần kế tiếp. Giả sử đó là cung điện $$B$$. Khi đó, trong lúc các lính canh chưa rời khỏi cung điện $$A$$, tên trộm chạy sang cung điện $$C$$. Sau khi các lính canh tập hợp ở cung điện $$B$$, tên trộm lại xem kế hoạch và biết họ định tìm hắn ở cung điện cũ nào tiếp theo, rồi nếu cần lại chạy sang cung điện cũ an toàn cho giai đoạn tìm kiếm đó. Cứ như thế mãi.

<figure class="thtt-fig">
  <svg viewBox="0 0 220 180" width="220" height="180" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Hình 3: Cung điện bốn phòng cho n = 1">
    <g fill="none" stroke="currentColor" stroke-width="1.3">
      <circle cx="110" cy="40" r="24"/>
      <circle cx="62" cy="128" r="24"/>
      <circle cx="158" cy="128" r="24"/>
      <circle cx="110" cy="94" r="30" fill="#fff"/>
    </g>
    <!-- Erase internal arcs to depict doorways -->
    <g stroke="#fff" stroke-width="4.5" fill="none">
      <line x1="100" y1="64" x2="120" y2="64"/>
      <line x1="78" y1="108" x2="90" y2="122"/>
      <line x1="130" y1="122" x2="142" y2="108"/>
    </g>
    <g font-family="serif" font-style="italic" font-size="16" text-anchor="middle" dominant-baseline="middle" fill="currentColor">
      <text x="110" y="40">C</text>
      <text x="62" y="128">A</text>
      <text x="158" y="128">B</text>
    </g>
  </svg>
  <figcaption>Hình 3: Cung điện bốn phòng với $$n = 1$$ (phòng trung tâm thông với $$A, B, C$$).</figcaption>
</figure>

Như vậy, ngay trong cung điện gồm $$a_5 = 364$$ phòng, năm lính canh đã không phải lúc nào cũng bắt được tên trộm.

**(c)** Ta gọi một chuỗi các phòng kề nhau trong cung điện là một *dãy thông phòng* (*anfilada*). Ta chứng minh rằng trong cung điện tồn tại một dãy thông phòng, gọi là *dãy then chốt*, chia cung điện thành các khu vực mà mỗi khu chứa ít hơn một phần ba tổng số phòng.

Nếu trong cung điện có một phòng $$X$$ sao cho trong các khu vực ứng với nó có hai khu chứa không ít hơn một phần ba tổng số phòng của cung điện, thì ta bắt đầu từ phòng $$X$$, xem nó là dãy thông phòng ban đầu gồm một phòng. Nếu không có phòng như vậy, ta bắt đầu từ một dãy thông phòng một phòng tùy ý.

Bây giờ ta xét các khu vực ứng với dãy thông phòng ban đầu. Trong trường hợp có một khu nào đó chứa không ít hơn một phần ba tổng số phòng (rõ ràng có không quá hai khu như vậy), ta nối thêm vào dãy thông phòng hiện có căn phòng kề với nó nằm trong khu vực đó. Các khu vực của dãy thông phòng mới sẽ có kích thước nhỏ hơn. Tiếp tục kéo dài dãy thông phòng theo cách đó, cuối cùng ta sẽ biến nó thành dãy thông phòng then chốt $$R_1\text{–}R_2\text{–}\ldots\text{–}R_k$$ (xem Hình 4).

<figure class="thtt-fig">
  <svg viewBox="0 0 460 210" width="460" height="210" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Hình 4: Dãy thông phòng then chốt">
    <g fill="none" stroke="currentColor" stroke-width="1.1">
      <ellipse cx="115" cy="52" rx="52" ry="32"/>
      <ellipse cx="48" cy="112" rx="28" ry="20"/>
      <ellipse cx="95" cy="172" rx="40" ry="24"/>
      <ellipse cx="192" cy="172" rx="40" ry="24"/>
      <ellipse cx="215" cy="68" rx="30" ry="28"/>
    </g>
    <!-- Connections from R1 and R2 -->
    <g stroke="currentColor" stroke-width="1">
      <line x1="108" y1="118" x2="112" y2="84"/>
      <line x1="108" y1="118" x2="76" y2="114"/>
      <line x1="108" y1="118" x2="100" y2="148"/>
      <line x1="196" y1="124" x2="210" y2="96"/>
      <line x1="196" y1="124" x2="194" y2="148"/>
      <!-- Branches from R3, R4, R_{k-1}, R_k -->
      <line x1="274" y1="158" x2="262" y2="114"/>
      <line x1="274" y1="158" x2="305" y2="164"/>
      <line x1="274" y1="158" x2="255" y2="190"/>
      <line x1="274" y1="158" x2="294" y2="192"/>
      <line x1="312" y1="48" x2="286" y2="18"/>
      <line x1="312" y1="48" x2="275" y2="56"/>
      <line x1="312" y1="48" x2="320" y2="92"/>
      <line x1="382" y1="126" x2="344" y2="128"/>
      <line x1="382" y1="126" x2="376" y2="88"/>
      <line x1="382" y1="126" x2="360" y2="162"/>
      <line x1="406" y1="168" x2="432" y2="152"/>
      <line x1="406" y1="168" x2="380" y2="188"/>
      <line x1="406" y1="168" x2="418" y2="202"/>
    </g>
    <!-- Key enfilade thick path -->
    <g stroke="currentColor" stroke-width="2.2" fill="none">
      <line x1="108" y1="118" x2="196" y2="124"/>
      <line x1="196" y1="124" x2="274" y2="158"/>
      <line x1="274" y1="158" x2="312" y2="48"/>
      <line x1="382" y1="126" x2="406" y2="168"/>
    </g>
    <line x1="312" y1="48" x2="382" y2="126" stroke="currentColor" stroke-width="1.6" stroke-dasharray="5,4"/>
    <!-- Vertices -->
    <g fill="currentColor">
      <circle cx="108" cy="118" r="2.6"/>
      <circle cx="196" cy="124" r="2.6"/>
      <circle cx="274" cy="158" r="2.6"/>
      <circle cx="312" cy="48" r="2.6"/>
      <circle cx="382" cy="126" r="2.6"/>
      <circle cx="406" cy="168" r="2.6"/>
    </g>
    <g font-family="serif" font-size="13" fill="currentColor">
      <text x="115" y="56" text-anchor="middle">Khu #1</text>
      <text x="48" y="116" text-anchor="middle">#2</text>
      <text x="95" y="176" text-anchor="middle">#3</text>
      <text x="192" y="176" text-anchor="middle">#4</text>
      <text x="215" y="72" text-anchor="middle">#5</text>
      <text x="95" y="133" font-style="italic">R₁</text>
      <text x="180" y="139" font-style="italic">R₂</text>
      <text x="255" y="172" font-style="italic">R₃</text>
      <text x="319" y="45" font-style="italic">R₄</text>
      <text x="390" y="122" font-style="italic">Rₖ₋₁</text>
      <text x="415" y="174" font-style="italic">Rₖ</text>
    </g>
  </svg>
  <figcaption>Hình 4: Dãy thông phòng then chốt $$R_1\text{–}R_2\text{–}\ldots\text{–}R_k$$ và các khu vực kề với nó.</figcaption>
</figure>

Để bắt tên trộm, ta đặt lính canh thứ nhất vào phòng đầu mút của dãy then chốt, trong khi những người còn lại lùng sục các khu vực kề với phòng đó ứng với dãy này. Sau đó lính canh thứ nhất chuyển sang phòng tiếp theo của dãy then chốt và quá trình được lặp lại.

Do đó, nếu $$n$$ lính canh có thể tìm thấy tên trộm trong cung điện gồm không quá $$a_n$$ phòng, thì $$n + 1$$ lính canh có thể tìm thấy tên trộm trong cung điện gồm không quá $$a_{n+1} = 3(a_n + 1)$$ phòng. Một lính canh luôn tìm thấy tên trộm trong cung điện ba phòng, nên $$a_1 = 3$$. Chỉ còn nhận xét rằng $$a_6 = 1092 > 1000$$. *(N. Yu. Netsvetaev)*

---

## Bài 3 [1987] («Các dãy ngẫu nhiên»)

<div class="textbook-statement" markdown="1">
**Bài 3. [1987][^4] («Các dãy ngẫu nhiên»).** Cho một tập $$U$$ gồm các hàm tăng ngặt ánh xạ $$\mathbb{N}$$ vào $$\mathbb{N}$$. Ta nói rằng dãy $$(a_n)$$ gồm các chữ số $$0$$ và $$1$$ là *$$U$$-ngẫu nhiên*, nếu với mọi hàm $$f \in U$$, trong dãy con $$(a_{f(n)})$$ mật độ của chữ số $$1$$ tồn tại và bằng $$1/2$$.

Mật độ của chữ số $$1$$ trong dãy gồm các chữ số $$0$$ và $$1$$ là $$(x_n)$$ được định nghĩa là giới hạn

$$
\lim_{n \to \infty} \frac{x_1 + x_2 + \ldots + x_n}{n}.
$$

(a) Chứng minh rằng nếu $$U$$ là tập hữu hạn các hàm thì tồn tại ít nhất một dãy $$U$$-ngẫu nhiên.

(b) Hãy xây dựng một dãy $$U$$-ngẫu nhiên nếu $$U$$ là tập tất cả các hàm tuyến tính $$y = ax + b$$, trong đó $$a$$ và $$b$$ là các số tự nhiên.

(c)\*\* Hãy xây dựng một dãy $$U$$-ngẫu nhiên nếu $$U$$ là tập tất cả các đa thức với hệ số tự nhiên.

(d)\*\* Chứng minh rằng nếu $$U$$ là tập đếm được các hàm thì tồn tại ít nhất một dãy $$U$$-ngẫu nhiên.

*(D. V. Fomin)*
</div>

### Lời giải Bài 3

**(a)** Giả sử ta có một tập hữu hạn các hàm $$f_k \colon \mathbb{N} \to \mathbb{N}$$, $$k = 1, \ldots, m$$. Thay cho mỗi hàm $$f_k$$ như vậy, ta có thể xét tập $$U_k$$ gồm tất cả các giá trị của nó trên mọi số tự nhiên. Thật vậy, nếu cho một tập con vô hạn $$A \subset \mathbb{N}$$, thì ứng duy nhất với nó là một hàm tăng ngặt $$f \colon \mathbb{N} \to \mathbb{N}$$ có tập giá trị là $$A$$: hàm này được xác định bởi $$f(n)$$ bằng phần tử thứ $$n$$ của $$A$$ theo thứ tự tăng dần. Tương tự, có thể xem dãy $$(a_n)$$ gồm $$0$$ và $$1$$ đại diện cho một tập con của $$\mathbb{N}$$ — chính là tập các chỉ số $$n$$ sao cho $$a_n = 1$$.

Theo thuật ngữ đó, tập con $$A \subset \mathbb{N}$$ là $$U$$-ngẫu nhiên đối với họ $$U$$ gồm các tập con của $$\mathbb{N}$$ khi và chỉ khi

$$
\lim_{n \to \infty} \frac{|U_\alpha \cap A \cap \mathbb{N}_n|}{|U_\alpha \cap \mathbb{N}_n|} = \frac{1}{2}
$$

với mọi tập $$U_\alpha \in U$$ (ở đây $$\mathbb{N}_n$$ ký hiệu đoạn số tự nhiên từ $$1$$ đến $$n$$).

Bây giờ ta định nghĩa $$2^m - 1$$ tập hợp — cụ thể là với mỗi dãy khác không gồm $$m$$ chữ số $$0$$ và $$1$$ là $$(\varepsilon_1, \varepsilon_2, \ldots, \varepsilon_m)$$, đặt

$$
\mathscr{U}_{\varepsilon_1, \varepsilon_2, \ldots, \varepsilon_m} = U_1^{\varepsilon_1} \cap U_2^{\varepsilon_2} \cap \ldots \cap U_m^{\varepsilon_m},
$$

trong đó $$X^\varepsilon$$ ký hiệu chính tập $$X$$ khi $$\varepsilon = 1$$, hoặc phần bù $$\overline{X}$$ của nó khi $$\varepsilon = 0$$.

Rõ ràng không có hai tập nào trong các tập $$\mathscr{U}_{\varepsilon_1, \varepsilon_2, \ldots, \varepsilon_m}$$ giao nhau, còn hợp của chúng trùng với hợp của các tập $$U_k$$. Bây giờ ta định nghĩa tập $$A \subset U_1 \cup U_2 \cup \ldots \cup U_m$$ như sau: nếu $$n \in \mathscr{U}_{\varepsilon_1, \varepsilon_2, \ldots, \varepsilon_m}$$, thì $$n$$ được đưa vào $$A$$ khi và chỉ khi $$n$$ có thứ tự lẻ trong $$\mathscr{U}_{\varepsilon_1, \varepsilon_2, \ldots, \varepsilon_m}$$ (theo thứ tự tăng dần chuẩn).

Điều này có nghĩa là trong mỗi tập trong số $$2^m - 1$$ tập $$\mathscr{U}_{\varepsilon_1, \varepsilon_2, \ldots, \varepsilon_m}$$, tập $$A$$ ta vừa xây dựng phủ «đúng» một nửa số phần tử. Từ đó suy ra ngay rằng $$A$$ thỏa mãn tính chất $$U$$-ngẫu nhiên. *(D. V. Fomin)*

**(b)** Trong «ngôn ngữ» vừa đưa vào (xem mọi hàm và dãy như các tập con của $$\mathbb{N}$$), điều này có nghĩa là $$U$$ là họ tất cả các cấp số cộng không hằng gồm các số tự nhiên.

Ta định nghĩa dãy $$(a_n)$$ như sau. Mười hai số hạng đầu của $$(a_n)$$ là $$0, 1, 0, 1, \ldots, 0, 1$$. Tiếp theo, đoạn của dãy $$(a_n)$$ gồm các số hạng từ chỉ số $$13 = 2 \cdot 3! + 1$$ đến $$48 = 2 \cdot 4!$$ được định nghĩa là chín cặp đoạn xen kẽ gồm hai số $$0$$ và hai số $$1$$, tức là $$0, 0, 1, 1, 0, 0, 1, 1, \ldots$$ Sau đó từ $$49 = 2 \cdot 4! + 1$$ đến $$240 = 2 \cdot 5!$$ là mười sáu cặp đoạn xen kẽ gồm sáu số $$0$$ và sáu số $$1$$ ($$6 = 3!$$), và cứ thế. Nói cách khác, đoạn thứ $$k$$ của dãy $$(a_n)$$ gồm các số hạng có chỉ số từ $$2 \cdot k! + 1$$ đến $$2 \cdot (k+1)!$$ và bao gồm $$k^2$$ cặp đoạn xen kẽ gồm $$(k-1)!$$ số $$0$$ và $$(k-1)!$$ số $$1$$.

Việc kiểm tra xem dãy $$(a_n)$$ xác định như vậy có phải là $$U$$-ngẫu nhiên hay không — tức là với mọi cấp số cộng không hằng gồm các số tự nhiên $$(d_k)$$, trong dãy $$a_{d_k}$$ mật độ của chữ số $$1$$ bằng $$1/2$$ — được dành lại cho những bạn đọc kiên trì.

*Gợi ý.* Thứ nhất, có thể coi rằng cấp số cộng $$D = (d_k)$$ với công sai $$s$$ bắt đầu ngay từ đầu, tức là số hạng đầu tiên của nó không vượt quá $$s$$. Điều này không ảnh hưởng đến sự tồn tại và giá trị của giới hạn tương ứng. Thứ hai, với mọi $$k$$ bắt đầu từ $$s + 1$$, xét đoạn thứ $$k$$ của dãy $$(a_n)$$ định nghĩa ở trên và ký hiệu nó là $$J_k$$. Rõ ràng số chữ số $$0$$ trong các số hạng của $$J_k$$ có chỉ số thuộc $$D$$ trùng với số chữ số $$1$$ trong các số hạng của $$J_k$$ có chỉ số thuộc $$D$$, vì cả hai số đó đều bằng $$\frac{\vert J_k\vert}{2s}$$ (bản gốc ghi $$\vert J_k\vert/s$$ — *ND*).

*Bài tập.* Định nghĩa $$(a_n)$$ là dãy tăng gồm tất cả các số tự nhiên có trọng số nhị phân lẻ (trọng số nhị phân của một số tự nhiên là số chữ số khác $$0$$ trong biểu diễn nhị phân của nó). Dãy này có phải là $$U$$-ngẫu nhiên không? *(D. V. Fomin)*

**(c)** Xét dãy $$d_k = \left[e^{\sqrt{k}}\right]$$. Dãy này có hai tính chất sau:

$$
\lim_{k \to \infty} \frac{d_k}{d_1 + d_2 + \ldots + d_k} = 0 \qquad \text{và} \qquad \lim_{k \to \infty} \frac{P(k)}{d_k} = 0 \qquad (*)
$$

đối với mọi đa thức $$P$$ với hệ số thực.

Bây giờ ta định nghĩa dãy $$(a_n)$$ gồm các chữ số $$0$$ và $$1$$ theo quy tắc sau: đầu tiên là $$d_1$$ số $$1$$, tiếp theo là $$d_2$$ số $$0$$, rồi $$d_3$$ số $$1$$, $$d_4$$ số $$0$$, và cứ tiếp tục.

Cố định một đa thức khác hằng $$P(x)$$ với hệ số tự nhiên (chỉ cần đa thức có hệ số cao nhất dương). Ta chứng minh mật độ của chữ số $$1$$ trong dãy $$(a_{P(n)})$$ bằng $$1/2$$.

Đặt $$m_k$$ là số giá trị của đa thức $$P$$ (tại các số tự nhiên) nằm trong nửa khoảng $$(s_{k-1};\, s_k]$$, trong đó $$s_k = d_1 + d_2 + \ldots + d_k$$ (với $$k = 0$$ ta quy ước $$s_0 = 0$$).

**Bổ đề.** *Dãy các số không âm $$(m_k)$$ có cả hai tính chất $$(*)$$, và cũng «gần như không giảm», theo nghĩa dãy $$m_{k+1} - m_k$$ bị chặn dưới bởi một hằng số $$\sigma$$ nào đó chỉ phụ thuộc vào đa thức $$P$$.*

*Chứng minh.* Chứng minh chặt chẽ cho bổ đề kỹ thuật này được dành lại cho những bạn đọc chăm chỉ.

Không khó để thấy rằng giờ đây ta chỉ cần chứng minh cả hai trung bình

$$
\alpha_k = \frac{m_1 + m_3 + m_5 + \ldots + m_{2k-1}}{m_1 + m_2 + m_3 + \ldots + m_{2k-1}} \qquad \text{và} \qquad \beta_k = \frac{m_1 + m_3 + m_5 + \ldots + m_{2k-1}}{m_1 + m_2 + m_3 + \ldots + m_{2k}}
$$

đều tiến về $$1/2$$ khi $$k \to \infty$$. Vì dãy $$(m_i)$$ gần như không giảm, ta thu được

$$
2(m_1 + m_3 + m_5 + \ldots + m_{2k-1}) \geqslant m_1 + m_2 + \ldots + m_{2k} - k\sigma.
$$

Chia bất đẳng thức này cho $$m_1 + m_2 + m_3 + \ldots + m_{2k-1}$$, ta nhận được rằng $$(\alpha_k)$$ có giới hạn dưới không nhỏ hơn $$1/2$$. Tương tự có thể chỉ ra rằng $$(\beta_k)$$ có giới hạn trên không lớn hơn $$1/2$$. Chỉ còn phải chứng minh hiệu của hai trung bình này tiến về không. Vì hiệu hai nghịch đảo của chúng bằng $$m_{2k} / (m_1 + m_3 + \ldots + m_{2k-1})$$, từ tính chất $$(*)$$ và việc $$(m_k)$$ gần như không giảm suy ra ngay rằng hiệu đó tiến về không. Mọi số $$\alpha_k$$ và $$\beta_k$$ đều không vượt quá $$1$$, nên điều tương tự cũng đúng cho hiệu của chính hai biểu thức đó. *(M. P. Ivanov)*

**(d)** Ta bắt đầu bằng vài định nghĩa hữu ích.

Định nghĩa mật độ của tập hữu hạn $$B \subset \mathbb{N}$$ trong tập hữu hạn $$A \subset \mathbb{N}$$ là thương $$\vert B \cap A\vert / \vert A\vert$$.

Bây giờ định nghĩa *mật độ tiệm cận* của tập $$B \subset \mathbb{N}$$ trong tập $$A \subset \mathbb{N}$$ là giới hạn của mật độ $$B \cap \mathbb{N}_n$$ trong $$A \cap \mathbb{N}_n$$:

$$
\lim_{n \to \infty} \frac{|B \cap A \cap \mathbb{N}_n|}{|A \cap \mathbb{N}_n|},
$$

nếu nó tồn tại. Rõ ràng với các tập hữu hạn, mật độ tiệm cận trùng với mật độ «thông thường».

Điều này cho phép ta phát biểu lại bài toán như sau (có lẽ đáng lẽ nên làm thế ngay từ đầu).

*Cho một họ đếm được $$\{A_k\}$$ gồm các tập con vô hạn của $$\mathbb{N}$$. Chứng minh rằng tồn tại tập con $$B \subset \mathbb{N}$$ sao cho mật độ tiệm cận của nó trong mỗi tập $$A_k$$ xác định và bằng $$1/2$$.*

Bây giờ ta dùng quy nạp theo $$n$$ và chứng minh tồn tại một dãy các tập vô hạn $$B_n \subset \mathbb{N}$$ và một dãy tăng ngặt các số $$M_n$$ thỏa mãn điều kiện sau:

$$\langle * \rangle$$ *Mật độ của $$B_n \cap \mathbb{N}_m$$ trong tất cả các tập $$A_1 \cap \mathbb{N}_m, A_2 \cap \mathbb{N}_m, \ldots, A_n \cap \mathbb{N}_m$$ nằm trong khoảng $$\mathscr{E}_n$$ với mọi $$m \geqslant M_n$$. Ở đây $$\mathscr{E}_n$$ ký hiệu $$1/n$$-lân cận của điểm $$1/2$$, tức là khoảng $$(1/2 - 1/n;\, 1/2 + 1/n)$$.*

*Bước cơ sở.* Định nghĩa $$B_1$$ là $$A_1$$, và đặt $$M_1 = 1$$.

Giả sử tính chất $$\langle * \rangle$$ đã đúng với một $$n$$ nào đó. Định nghĩa $$B_{n+1}$$ sao cho:

(a) bên trong đoạn $$I_{M_n}$$, tập $$B_{n+1}$$ trùng với $$B_n$$;

(b) mật độ tiệm cận của $$B_{n+1}$$ trong các tập $$A_1, A_2, \ldots, A_{n+1}$$ bằng $$1/2$$.

Sự tồn tại của một tập như vậy là hệ quả trực tiếp của (a) cùng với nhận xét rằng mật độ tiệm cận của tập vô hạn $$B$$ trong tập vô hạn $$A$$ không thay đổi khi sửa đổi bất kỳ tập nào trong hai tập đó bằng một tập con hữu hạn của $$\mathbb{N}$$[^5].

Theo định nghĩa mật độ tiệm cận, ta có thể chọn số $$M_{n+1}$$ đủ lớn sao cho $$B_{n+1} \cap \mathbb{N}_m$$ có mật độ nằm trong khoảng $$\mathscr{E}_{n+1}$$ trong tất cả các tập $$A_1 \cap \mathbb{N}_m, A_2 \cap \mathbb{N}_m, \ldots, A_{n+1} \cap \mathbb{N}_m$$ với mọi $$m \geqslant M_{n+1}$$.

Như vậy tính chất $$\langle * \rangle$$ đã được kiểm chứng cho $$n + 1$$, và bước chuyển quy nạp đã được chứng minh.

Cuối cùng, ta định nghĩa $$B$$ theo công thức

$$
B = \bigcup_{n=1}^{\infty} B_n \cap (\mathbb{N}_{M_{n+1}} \setminus \mathbb{N}_{M_n}),
$$

từ đó suy ra riêng rằng trong đoạn số tự nhiên từ $$M_n + 1$$ đến $$M_{n+1}$$, tập $$B$$ trùng với tập $$B_n$$.

Bây giờ không khó để kiểm tra (tuy vẫn cần kỹ thuật cẩn thận nhưng hoàn toàn tiêu chuẩn) rằng tập $$B$$ vừa dựng có mật độ tiệm cận bằng $$1/2$$ trong mỗi tập $$A_n$$. *(E. V. Abakumov)*

---

## Bài 4 [1987] («Khôi phục bộ số»)

<div class="textbook-statement" markdown="1">
**Bài 4. [1987] («Khôi phục bộ số»).** Ai đó nghĩ ra $$n$$ số, rồi viết lên $$n(n-1)/2$$ tấm thẻ tất cả các tổng từng cặp của chúng và xáo trộn bộ bài thu được. Có thể khôi phục duy nhất bộ số ban đầu từ bộ thẻ này hay không?

(a) $$n = 3, 4$$.

(b) Chứng minh rằng điều này nhìn chung là không thể nếu $$n$$ là lũy thừa của hai.

(c)\* Chứng minh rằng điều này luôn làm được nếu $$n$$ không phải là lũy thừa của hai.

(d)\*\* Có thể khôi phục bộ số ban đầu[^6] từ bộ tất cả $$n(n-1)(n-2)/6$$ tổng của ba số khác nhau hay không?

(e)$$\oplus$$ Có thể khôi phục bộ số ban đầu từ bộ $$\binom{n}{k}$$ tất cả các tổng của $$k$$ số khác nhau hay không?

*(L. Moser, D. V. Fomin)*
</div>

### Lời giải Bài 4

**(a)** Đáp số là khẳng định với $$n = 3$$ và phủ định với $$n = 4$$.

Thật vậy, nếu ta cộng tất cả các tổng từng cặp trong một bộ gồm ba số, ta nhận được hai lần tổng cả ba số của bộ đó. Chia đôi kết quả rồi trừ đi từng tổng từng cặp — ta sẽ thu được bộ các số ban đầu.

Còn về bốn số, phản ví dụ rất đơn giản. Trước hết xét hai bộ $$A$$ và $$B$$ gồm hai số có tổng bằng nhau. Chẳng hạn, $$A = \{1, 2\}$$, $$B = \{0, 3\}$$. Bây giờ xét hai bộ $$C = A \cup (B + 4)$$ và $$D = (A + 4) \cup B$$, tức là[^7]

$$
C = \{1, 2, 4, 7\} \qquad \text{và} \qquad D = \{0, 3, 5, 6\}.
$$

Không khó kiểm tra rằng các bộ tổng từng cặp của $$C$$ và $$D$$ trùng nhau. *(L. Moser, J. Selfridge, E. Straus)*

**(b)** Từ cách xây dựng phản ví dụ ở câu (a), ta thấy ngay cách dựng phản ví dụ bằng quy nạp cho $$n = 2^k$$ tùy ý. Theo giả thiết quy nạp, tồn tại hai bộ phân biệt $$A$$ và $$B$$, mỗi bộ gồm $$2^k$$ số, sao cho các bộ tổng từng cặp của chúng trùng nhau. Bây giờ lấy một số $$s$$ đủ lớn và dựng hai bộ $$C = A \cup (B + s)$$ và $$D = (A + s) \cup B$$. Mỗi bộ gồm $$2^{k+1}$$ số, và dễ thấy các bộ tổng từng cặp của $$C$$ và $$D$$ cũng trùng nhau. *(L. Moser, J. Selfridge, E. Straus)*

**(c)** Còn câu này không còn đơn giản nữa, và lời giải của nó không mấy sơ cấp. Ý tưởng chính của lời giải là sử dụng **đa thức đối xứng** (bạn đọc có thể tìm hiểu về chúng trong [2]).

Để chứng minh rằng hai bộ số nào đó $$A = \{a_i\}$$ và $$B = \{b_i\}$$ ($$i = 1, 2, \ldots, n$$) trùng nhau (sai khác một phép hoán vị các phần tử), điều kiện cần và đủ là hai đa thức sau trùng nhau:

$$
P_A(x) = \prod_{i=1}^{n} (x - a_i) \qquad \text{và} \qquad P_B(x) = \prod_{i=1}^{n} (x - b_i).
$$

Như đã biết, các hệ số của đa thức

$$
P(x) = \prod_{i=1}^{n} (x - a_i)
$$

là các đa thức đối xứng cơ bản của các nghiệm $$a_i$$ của nó, cụ thể là hệ số của $$x^{n-k}$$ bằng biểu thức

$$
\sigma_k(a_1, a_2, \ldots, a_n) = \sum_{1 \leqslant i_1 < i_2 < \ldots < i_k \leqslant n} a_{i_1} a_{i_2} \cdots a_{i_k}
$$

lấy với dấu $$(-1)^k$$.

Nếu ta chứng minh được rằng giá trị của các đa thức $$\sigma_k$$ đối với bộ $$A = \{a_i\}$$ được xác định duy nhất bởi giá trị của các đa thức đối xứng tương tự tính trên bộ tất cả các tổng từng cặp $$A^{(2)} = \{a_i + a_j\}$$, thì kết quả cần tìm sẽ suy ra. Tuy nhiên, vấn đề là tính giá trị $$\sigma_k(a_1 + a_2, \ldots, a_i + a_j, \ldots, a_{n-1} + a_n)$$ không hề dễ.

Nhưng ở đây ta có thêm một ý tưởng nữa. Tồn tại những công thức không quá phức tạp (*đồng nhất thức Newton*) biểu diễn các đa thức đối xứng tổng lũy thừa

$$
p_k(x_1, x_2, \ldots, x_n) = \sum_{i=1}^{n} x_i^k
$$

qua các đa thức đối xứng cơ bản; cũng có các công thức tương tự cho phép biến đổi ngược lại. Vì vậy, thay vì tính giá trị của các đa thức $$\sigma_k$$, ta sẽ tính các tổng lũy thừa. Nhiệm vụ của ta bây giờ là chứng minh rằng khi $$n$$ khác lũy thừa của hai, với mọi bộ $$A = \{a_i\}$$ gồm $$n$$ số, các giá trị $$p_k(A)$$ được xác định duy nhất bởi các giá trị $$p_k(A^{(2)})$$ với $$1 \leqslant k \leqslant n$$.

Ta tiến hành chứng minh bằng quy nạp theo $$k$$. Với $$k = 1$$, rõ ràng

$$
p_1(A^{(2)}) = (n - 1) p_1(A),
$$

và do đó

$$
p_1(A) = \frac{p_1(A^{(2)})}{n - 1}.
$$

Đối với bước chuyển quy nạp, nhận xét rằng

$$
\begin{aligned}
p_k(A^{(2)}) &= \sum_{i < j} (a_i + a_j)^k = \frac{1}{2} \sum_{i \neq j} (a_i + a_j)^k = \frac{1}{2} \sum_{i \neq j} \sum_{r=0}^{k} \binom{k}{r} a_i^r a_j^{k-r} = \\
&= \frac{1}{2} \sum_{r=0}^{k} \binom{k}{r} \sum_{i \neq j} a_i^r a_j^{k-r} = \frac{1}{2} \sum_{r=0}^{k} \binom{k}{r} \bigl[p_r(A) p_{k-r}(A) - p_k(A)\bigr] = \\
&= \left[\frac{1}{2} \sum_{r=1}^{k-1} \binom{k}{r} p_r(A) p_{k-r}(A)\right] + (n - 2^{k-1}) p_k(A)
\end{aligned}
$$

(ta dùng $$p_0(A) = n$$; lưu ý ở dòng cuối bản gốc in nhầm $$p_k(A) p_{k-r}(A)$$ thay vì $$p_r(A) p_{k-r}(A)$$ — *ND*). Theo giả thiết quy nạp, các giá trị $$p_r(A)$$ với $$r < k$$ đã được xác định duy nhất từ các giá trị $$p_r(A^{(2)})$$. Vì $$n$$ không phải là lũy thừa của hai, hệ số $$(n - 2^{k-1})$$ của $$p_k(A)$$ trong công thức tính $$p_k(A^{(2)})$$ khác không. Do đó $$p_k(A)$$ cũng được xác định duy nhất từ các giá trị $$p_r(A^{(2)})$$ với $$r \leqslant k$$, nghĩa là bước chuyển quy nạp đã được chứng minh. *(L. Moser, J. Selfridge, E. Straus)*

**(d)** Trước hết, hiển nhiên khi $$n = 3$$ chỉ tồn tại duy nhất một tổng ba số, và tất nhiên không thể xác định toàn bộ bộ số từ nó. Bây giờ ta coi $$n > 3$$.

Ta dùng cùng hướng tiếp cận với đa thức đối xứng như ở câu (c). Sau những phép tính dài (và thành thật mà nói, không thú vị lắm), ta thu được rằng một bộ gồm $$n$$ số luôn có thể khôi phục từ bộ các tổng ba số của nó nếu không có số tự nhiên $$k \leqslant n$$ nào thỏa mãn đẳng thức

$$
n^2 - (2^k + 1)n + 2 \cdot 3^{k-1} = 0.
$$

Tiếp theo, có thể chứng minh rằng các đa thức

$$
f_k(x) = x^2 - (2^k + 1)x + 2 \cdot 3^{k-1}
$$

chỉ có nghiệm tự nhiên lớn hơn cả hai số $$3$$ và $$k$$ đối với các giá trị $$k = 3, 5$$ và $$9$$. Khi đó giá trị của các nghiệm này lần lượt bằng $$6, 27$$ và $$486$$, và do đó đối với mọi giá trị $$n$$ khác thì đáp số là khẳng định. Phản ví dụ cho $$n = 6$$ không khó, và ta dành lại làm bài tập hữu ích cho bạn đọc. Còn việc tìm phản ví dụ cho $$n = 27$$ và $$n = 486$$ không có máy tính thì rất không dễ, nhưng vẫn làm được. Với $$n = 27$$ cần xét bộ[^8] $$C = \{0^1, 1^{16}, 2^{10}\}$$ và bộ đối xứng với nó (qua trọng tâm $$a = 36/27$$) là $$D = 2a - C$$. Còn với $$n = 486$$ dùng được[^9] bộ $$C = \{0^{22}, 1^{176}, 2^{231}, 3^{56}, 4^1\}$$ và bộ đối xứng với nó $$D = 2a - C$$ với $$a = 5/3$$. *(D. V. Fomin)*

**(e)** Câu này vẫn là một bài toán mở chưa được giải (và xem ra cực kỳ khó). Một bài tổng quan ngắn về lịch sử của nó cùng danh sách các kết quả đã đạt được về vấn đề này có thể đọc trong [3].

---

## Bài 5 [1987] («Đỏ và đen»)

<div class="textbook-statement" markdown="1">
**Bài 5. [1987][^10] («Đỏ và đen»).** Trên mặt phẳng cho $$a$$ điểm ở vị trí tổng quát, $$a = 3n + 1$$. Chứng minh rằng có thể tô màu chúng bằng màu xám và màu đen sao cho khi bỏ đi bất kỳ $$n - 1$$ điểm nào của tập hợp, bao lồi của các điểm xám còn lại và bao lồi của các điểm đen còn lại vẫn giao nhau.

(a) Chứng minh khẳng định này với $$n = 1, 2$$.

(b) Chứng minh rằng với $$n = 2$$ không thể thay số $$a$$ trong đề bài bằng $$3n$$.

(c)\*\* Chứng minh khẳng định của bài toán với $$n$$ tùy ý.

(d)\*\* Có đúng không rằng với mọi $$n$$ không thể thay số $$a$$ trong đề bài bằng $$3n$$? Hãy thử đưa ra một đánh giá dưới nào đó cho số $$a$$.

*(G. Ya. Perelman)*
</div>

### Lời giải Bài 5[^11]

**(a)** Với $$n = 1$$, khẳng định này rất đơn giản và ta dành lại cho bạn đọc làm bài tập hữu ích.

Với $$n = 2$$, ta có 7 điểm — cần tô màu chúng bằng hai màu xám và đen sao cho khi bỏ đi một điểm bất kỳ, bao lồi của các điểm xám còn lại và các điểm đen còn lại có giao khác rỗng.

Ở đây cần kiên nhẫn xét vài trường hợp — theo số đỉnh $$m$$ của bao lồi của tập điểm đã cho. Các trường hợp đơn giản nhất là $$m \geqslant 6$$ và $$m = 3$$. Trong trường hợp trong tập hợp có sáu điểm nằm ở các đỉnh của một lục giác lồi, ta tô màu chúng xen kẽ xám và đen. Nếu bao lồi là một tam giác, ta tô cả ba đỉnh của nó bằng màu xám. Nếu bốn điểm bên trong tạo thành một tứ giác lồi, thì tô các đỉnh đó xen kẽ xám và đen; còn nếu chúng tạo thành thêm một tam giác nữa với điểm thứ bảy bên trong, thì ba đỉnh của tam giác này tô màu đen, còn điểm bên trong (số 7) lại tô màu xám.

Các trường hợp $$m = 4$$ và $$m = 5$$ có phần không tầm thường hơn đôi chút, nhưng vẫn chỉ là việc xét trực tiếp các khả năng vị trí của các điểm còn lại so với các đỉnh của bao lồi. Ta dành lại phép xét trường hợp này cho các bạn đọc dũng cảm.

**(b)** Hãy chứng minh rằng tập hợp gồm các đỉnh của một ngũ giác đều và tâm của nó không thể được tô bằng hai màu thỏa mãn yêu cầu bài toán.

**(c)** Ta phát biểu lại khẳng định của mình như sau.

*Với mọi số tự nhiên $$n$$ và mọi tập $$X$$ gồm $$3n + 1$$ điểm ở vị trí tổng quát trên mặt phẳng, tồn tại cách tô màu các điểm này bằng màu xám và màu đen sao cho cần phải loại bỏ khỏi $$X$$ ít nhất $$n$$ điểm để bao lồi của tập các điểm xám không giao với bao lồi của tập các điểm đen (ta gọi thủ tục loại bỏ như vậy là phép thu gọn của tập $$X$$).*

Ta chứng minh bằng quy nạp theo $$n$$. Bước cơ sở quy nạp ($$n = 1$$ và $$n = 2$$) đã được chứng minh. Chỉ còn bước chuyển quy nạp, chứng minh của nó sẽ theo đại khái những ý tưởng giống câu (a).

Đặt $$m$$ là số đỉnh của bao lồi $$P$$ của tập $$X$$ gồm $$3n + 1$$ điểm đã cho.

*Trường hợp 1.* Giả sử $$m \geqslant 6$$.

Khi đó trong tập điểm đã cho có sáu điểm nằm ở các đỉnh của một lục giác lồi $$P$$. Theo giả thiết quy nạp, $$3n - 5$$ điểm còn lại có thể tô màu sao cho phép thu gọn chúng đòi hỏi ít nhất $$n - 2$$ điểm. Còn sáu đỉnh của $$P$$ ta tô xen kẽ hai màu (xem Hình 5). Hiển nhiên từ sáu đỉnh này cần phải bỏ đi ít nhất hai đỉnh. Tổng cộng, phải bỏ đi ít nhất $$(n - 2) + 2 = n$$ điểm.

<figure class="thtt-fig">
  <svg viewBox="0 0 220 190" width="220" height="190" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Hình 5: Lục giác lồi tô hai màu xen kẽ">
    <!-- Vertices of hexagon -->
    <!-- P0(82,22) black, P1(172,28) grey, P2(188,118) black, P3(156,162) grey, P4(92,160) black, P5(46,98) grey -->
    <g fill="none" stroke="currentColor" stroke-width="1.1" stroke-dasharray="4,3">
      <!-- Black triangle: P0, P2, P4 -->
      <polygon points="82,22 188,118 92,160"/>
      <!-- Grey triangle: P1, P3, P5 -->
      <polygon points="172,28 156,162 46,98"/>
    </g>
    <!-- Black vertices -->
    <g fill="currentColor">
      <circle cx="82" cy="22" r="3.6"/>
      <circle cx="188" cy="118" r="3.6"/>
      <circle cx="92" cy="160" r="3.6"/>
    </g>
    <!-- Grey vertices -->
    <g fill="#fff" stroke="currentColor" stroke-width="1.3">
      <circle cx="172" cy="28" r="3.6"/>
      <circle cx="156" cy="162" r="3.6"/>
      <circle cx="46" cy="98" r="3.6"/>
    </g>
  </svg>
  <figcaption>Hình 5: Sáu đỉnh lục giác lồi tô xen kẽ hai màu đen và xám.</figcaption>
</figure>

*Trường hợp 2.* Giả sử $$m = 3$$.

Vậy có một tam giác $$P$$ mà bên trong nó chứa tất cả $$3n - 2$$ điểm còn lại của tập $$X$$. Theo giả thiết quy nạp, các điểm này có thể tô bằng hai màu sao cho để thu gọn cần bỏ đi ít nhất $$n - 1$$ trong số chúng. Có một màu nào đó, chẳng hạn màu xám, trong cách tô này có không ít hơn $$(3n - 2)/2$$ điểm — và khi đó ta tô cả ba đỉnh của tam giác $$P$$ bằng màu đen. Nếu không có đỉnh nào trong ba đỉnh này bị bỏ đi, thì hiển nhiên ta buộc phải bỏ tất cả các điểm màu xám, mà số lượng của chúng không nhỏ hơn

$$
\frac{3n - 2}{2} = \frac{3n}{2} - 1 \geqslant n \qquad \text{với } n \geqslant 2.
$$

Chỉ còn xét phương án khi ít nhất một trong các đỉnh của $$P$$ bị bỏ đi. Nhớ lại rằng theo giả thiết quy nạp, trong $$3n - 2$$ điểm còn lại ta cần bỏ đi ít nhất $$n - 1$$ điểm. Vậy ta lại nhận được rằng phải bỏ đi ít nhất $$n$$ điểm.

*Trường hợp 3.* Giả sử $$m = 4$$.

Đặt $$P = ABCD$$. Hai đường chéo $$AC$$ và $$BD$$ cắt nhau tại điểm $$O$$, chia tứ giác $$P$$ thành bốn tam giác. Giả sử tìm được hai điểm $$R$$ và $$S$$ thuộc tập $$X$$ nằm trong hai tam giác đối đỉnh nhau (xem Hình 6).

<figure class="thtt-fig">
  <svg viewBox="0 0 420 200" width="420" height="200" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Hình 6: Tứ giác ABCD trong Trường hợp 3">
    <!-- Left quadrilateral -->
    <g transform="translate(0,0)">
      <g fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3">
        <polygon points="50,175 130,165 170,30 40,70"/>
        <line x1="50" y1="175" x2="170" y2="30"/>
        <line x1="40" y1="70" x2="130" y2="165"/>
      </g>
      <g fill="#fff" stroke="currentColor" stroke-width="1.2">
        <circle cx="50" cy="175" r="3.2"/>
        <circle cx="130" cy="165" r="3.2"/>
        <circle cx="170" cy="30" r="3.2"/>
        <circle cx="40" cy="70" r="3.2"/>
      </g>
      <g fill="currentColor">
        <circle cx="88" cy="158" r="3"/>
        <circle cx="110" cy="80" r="3"/>
      </g>
      <g font-family="serif" font-style="italic" font-size="14" fill="currentColor">
        <text x="38" y="185">A</text>
        <text x="135" y="176">B</text>
        <text x="174" y="26">C</text>
        <text x="24" y="72">D</text>
        <text x="94" y="156">R</text>
        <text x="116" y="78">S</text>
      </g>
    </g>
    <!-- Right quadrilateral -->
    <g transform="translate(215,0)">
      <g fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3">
        <polygon points="50,175 130,165 170,30 40,70"/>
        <line x1="50" y1="175" x2="170" y2="30"/>
        <line x1="40" y1="70" x2="130" y2="165"/>
      </g>
      <!-- Smooth region Y enclosing B and interior points -->
      <path d="M 48 64 C 72 42, 128 48, 146 95 C 162 136, 152 178, 126 184 C 98 188, 60 156, 46 122 C 36 96, 36 74, 48 64 Z" fill="none" stroke="currentColor" stroke-width="1.1"/>
      <g fill="currentColor">
        <circle cx="50" cy="175" r="3.2"/>
        <circle cx="170" cy="30" r="3.2"/>
        <circle cx="40" cy="70" r="3.2"/>
      </g>
      <g fill="#ccc" stroke="currentColor" stroke-width="1">
        <circle cx="130" cy="165" r="3.2"/>
        <circle cx="64" cy="82" r="2.8"/>
        <circle cx="88" cy="76" r="2.8"/>
        <circle cx="106" cy="76" r="2.8"/>
        <circle cx="92" cy="112" r="2.8"/>
        <circle cx="72" cy="134" r="2.8"/>
      </g>
      <g font-family="serif" font-style="italic" font-size="14" fill="currentColor">
        <text x="38" y="185">A</text>
        <text x="135" y="159">B</text>
        <text x="174" y="26">C</text>
        <text x="24" y="72">D</text>
        <text x="160" y="140">Y</text>
      </g>
    </g>
  </svg>
  <figcaption>Hình 6: Hai tình huống của Trường hợp 3 ($$m = 4$$): trái — có $$R, S$$ ở hai tam giác đối đỉnh; phải — không có điểm nào trong $$\triangle ABC$$.</figcaption>
</figure>

Điều này cho ta sáu điểm, có thể tô như sau: các điểm $$A, B, C$$ và $$D$$ tô màu xám, còn các điểm $$R$$ và $$S$$ tô màu đen. Các điểm còn lại ($$3n - 5$$ điểm) theo giả thiết quy nạp có thể tô bằng hai màu sao cho mọi phép thu gọn đều loại bỏ ít nhất $$n - 2$$ điểm. Hiển nhiên từ tập $$\{A, B, C, D, R, S\}$$ cần loại bỏ ít nhất hai điểm. Tổng cộng ta có $$(n - 2) + 2 = n$$ điểm bị loại bỏ, đúng điều ta cần.

Do đó, có thể coi rằng trong mỗi cặp tam giác $$(\triangle OAB, \triangle OCD)$$ và $$(\triangle OBC, \triangle ODA)$$ có một tam giác không giao với tập $$X$$. Từ đó suy ra một trong hai đường chéo $$AC$$ hoặc $$BD$$ cắt từ $$P$$ một tam giác không chứa điểm nào của tập $$X$$ — không mất tính tổng quát, giả sử không có điểm nào bên trong tam giác $$ABC$$.

Khi đó tất cả các điểm còn lại (số lượng $$3n - 3$$) nằm bên trong tam giác $$ACD$$. Bây giờ xét tập gồm $$3n - 2$$ điểm là $$Y = X \setminus \{A, C, D\}$$. Theo giả thiết quy nạp, nó có thể được tô hai màu sao cho mọi phép thu gọn $$Y$$ buộc phải loại ít nhất $$n - 1$$ điểm. Xét màu chiếm đa số trong các điểm của $$Y \setminus \{B\}$$ (chẳng hạn, màu đen) và tô cả ba điểm $$A, C, D$$ bằng màu còn lại (tương ứng là màu xám). Nếu ta bỏ ít nhất một trong ba điểm này, thì tổng cộng ta buộc phải bỏ ít nhất $$n$$ điểm. Còn nếu ta không bỏ điểm nào trong số chúng, thì chắc chắn ta phải bỏ tất cả các điểm màu đen bên trong tam giác $$ACD$$, mà số lượng của chúng không thể nhỏ hơn

$$
\frac{3n - 3}{2} \geqslant n \qquad \text{với } n \geqslant 3.
$$

Lập luận này hoàn tất chứng minh Trường hợp 3.

*Trường hợp 4.* Giả sử $$m = 5$$.

Đặt $$P = ABCDE$$. Bây giờ, nếu đối với một tứ giác nào đó có các đỉnh nằm trong năm điểm này xảy ra tình huống mô tả ở đoạn đầu của Trường hợp 3, thì bước chuyển quy nạp được chứng minh hoàn toàn tương tự như trên. Từ đó suy ra mọi tứ giác như thế đều có một đường chéo cắt từ nó một tam giác không chứa điểm nào của tập $$X$$ bên trong (xem Hình 7).

<figure class="thtt-fig">
  <svg viewBox="0 0 240 200" width="240" height="200" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Hình 7: Ngũ giác lồi ABCDE trong Trường hợp 4">
    <!-- Vertices: A(60,174), B(152,168), C(186,90), D(168,26), E(44,82) -->
    <g fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3">
      <polygon points="60,174 152,168 186,90 168,26 44,82"/>
      <line x1="60" y1="174" x2="168" y2="26"/>
      <line x1="152" y1="168" x2="168" y2="26"/>
    </g>
    <!-- Smooth contour Z enclosing E, C, and interior points -->
    <path d="M 32 76 C 48 44, 118 46, 174 60 C 216 70, 222 104, 198 118 C 166 134, 118 168, 86 164 C 54 160, 20 104, 32 76 Z" fill="none" stroke="currentColor" stroke-width="1.1"/>
    <!-- Black vertices A, B, D -->
    <g fill="currentColor">
      <circle cx="60" cy="174" r="3.2"/>
      <circle cx="152" cy="168" r="3.2"/>
      <circle cx="168" cy="26" r="3.2"/>
    </g>
    <!-- Grey vertices E, C and interior points -->
    <g fill="#ccc" stroke="currentColor" stroke-width="1">
      <circle cx="44" cy="82" r="3.2"/>
      <circle cx="186" cy="90" r="3.2"/>
      <circle cx="138" cy="76" r="2.7"/>
      <circle cx="144" cy="100" r="2.7"/>
      <circle cx="132" cy="126" r="2.7"/>
      <circle cx="104" cy="150" r="2.7"/>
      <circle cx="92" cy="150" r="2.7"/>
    </g>
    <g font-family="serif" font-style="italic" font-size="14" fill="currentColor">
      <text x="48" y="188">A</text>
      <text x="156" y="180">B</text>
      <text x="193" y="92">C</text>
      <text x="171" y="20">D</text>
      <text x="29" y="79">E</text>
      <text x="92" y="47">Z</text>
    </g>
  </svg>
  <figcaption>Hình 7: Ngũ giác lồi $$ABCDE$$ và tập $$Z = X \setminus \{A, B, D\}$$ trong Trường hợp 4.</figcaption>
</figure>

Xét vài trường hợp, không khó kiểm tra rằng điều này chỉ có thể xảy ra nếu tất cả các điểm của tập $$Y = X \setminus \{A, B, C, D, E\}$$ nằm bên trong một tam giác duy nhất có các đỉnh thuộc các đỉnh của $$P$$. Không mất tính tổng quát, giả sử đó là tam giác $$ABD$$. Bây giờ xét tập $$Z = X \setminus \{A, B, D\}$$ gồm $$3n - 2$$ điểm, và theo giả thiết quy nạp tô màu nó bằng hai màu sao cho mọi phép thu gọn $$Z$$ đòi hỏi loại bỏ ít nhất $$n - 1$$ điểm. Giả sử trong cách tô này, đa số điểm của tập $$Y$$ có màu xám. Khi đó ta tô các điểm $$A, B$$ và $$D$$ bằng màu đen. Một lần nữa ta chỉ cần kiểm tra trường hợp một phép thu gọn nào đó không loại bỏ bất kỳ điểm nào trong $$A, B, D$$ (nếu không chắc chắn ta có ít nhất $$(n - 1) + 1 = n$$ điểm bị loại). Khi đó tất cả các điểm màu xám trong $$Y$$ phải bị loại, tức là loại bỏ ít nhất $$(3n - 4)/2$$ điểm. Chỉ còn nhận xét rằng với $$n \geqslant 3$$ ta có bất đẳng thức

$$
\left\lceil \frac{3n - 4}{2} \right\rceil \geqslant n,
$$

đúng điều ta cần.

**(d)** Không, không đúng — với $$n$$ đủ lớn, hệ số $$3$$ có thể giảm xuống. Vai trò quan trọng trong việc này thuộc về

**Định lý Erdős–Szekeres.** *Với mọi số tự nhiên $$n$$, tồn tại số tự nhiên $$F_n$$ sao cho trong bất kỳ $$F_n$$ điểm ở vị trí tổng quát nào trên mặt phẳng cũng tìm được $$n$$ điểm nằm ở các đỉnh của một $$n$$-giác lồi.*

Chứng minh định lý nổi tiếng này (nó còn được gọi là *bài toán kết thúc có hậu* tổng quát) dựa trên hai sự kiện. Một trong số đó là định lý Ramsey trong tổ hợp mà ta đã nhắc đến, còn sự kiện kia là một bổ đề đơn giản của hình học lồi nói rằng nếu mọi bộ bốn điểm trong một tập $$n$$ điểm ở vị trí tổng quát đều nằm ở các đỉnh của một tứ giác lồi, thì $$n$$ điểm đó tạo thành một $$n$$-giác lồi.

*Nhận xét.* Còn có giả thuyết vẫn chưa được chứng minh của Erdős rằng giá trị nhỏ nhất của $$F_n$$ bằng $$2^{n-2} + 1$$. Nó đã được chứng minh với $$n \leqslant 6$$. Người ta cũng đã chứng minh bất đẳng thức $$F_n \geqslant 2^{n-2} + 1$$.

Bây giờ xét và cố định một số tự nhiên $$k > 1$$ nào đó. Khi đó bổ đề sau đúng.

**Bổ đề.** *Mọi tập điểm phẳng gồm $$N \geqslant \frac{2k}{k-1} n + F_{2k} + 3$$ điểm ở vị trí tổng quát trên mặt phẳng đều có thể được tô màu xám và đen sao cho khi bỏ đi bất kỳ $$n$$ điểm nào, bao lồi của các điểm xám còn lại và bao lồi của các điểm đen còn lại vẫn giao nhau.*

*Chứng minh.* Ta chứng minh bằng quy nạp theo $$n$$. Thật vậy, với tất cả $$n$$ không vượt quá $$F_{2k}$$, khẳng định này suy ra từ câu (c), vì

$$
N \geqslant 2n + 1 + F_{2k} + 3 \geqslant 3n + 4.
$$

Điều này chứng minh bước cơ sở quy nạp cần thiết. Còn nếu $$n > F_{2k}$$, thì theo định lý Erdős–Szekeres, trong tập điểm của ta chắc chắn tìm được $$2k$$ điểm nằm ở các đỉnh của một $$2k$$-giác lồi $$P$$. Ta tô các điểm này xen kẽ xám và đen. Không khó thấy rằng cần phải bỏ ít nhất $$k - 1$$ đỉnh của đa giác $$P$$ thì bao lồi của các đỉnh xám còn lại và các đỉnh đen còn lại của $$P$$ mới không giao nhau. Chỉ còn áp dụng giả thiết quy nạp cho tập hợp tất cả các điểm không phải là đỉnh của $$P$$, hoàn tất chứng minh bước chuyển quy nạp.

Vì khi $$k$$ đủ lớn, hệ số $$2k/(k - 1)$$ có thể làm gần $$2$$ tùy ý, từ đó suy ra định lý sau:

**Định lý về phép thu gọn.** *Với mọi $$\varepsilon > 0$$, tồn tại số tự nhiên $$N_\varepsilon$$ sao cho với mọi số tự nhiên $$n$$, mọi tập gồm $$(2 + \varepsilon)n + N_\varepsilon$$ điểm ở vị trí tổng quát trên mặt phẳng đều có thể được tô màu xám và đen sao cho khi bỏ đi bất kỳ $$n$$ điểm nào, bao lồi của các điểm xám còn lại và bao lồi của các điểm đen còn lại vẫn giao nhau.*

Vậy, hệ số của $$n$$ trong đánh giá tuyến tính số điểm có thể gần $$2$$ tùy ý.

Rõ ràng nó không thể nhỏ hơn $$2$$, nhưng vẫn còn một câu hỏi không tầm thường: liệu hệ số này có thể bằng $$2$$ hay không? Nói cách khác, định lý về phép thu gọn có đúng với $$\varepsilon = 0$$ hay không?

*Nhận xét.* Các bạn đọc quen thuộc với hình học tổ hợp chắc hẳn nhận ra bài toán này là một biến thể (và tổng quát hóa) của định lý Radon trên mặt phẳng. Câu hỏi tương tự tất nhiên cũng có thể đặt ra trong không gian. *(G. Ya. Perelman, D. V. Fomin)*

---

## Bài 6 [1987] («Tính lũy thừa»)

<div class="textbook-statement" markdown="1">
**Bài 6. [1987] («Tính lũy thừa»).** Có một cỗ máy nhận hai tấm thẻ ghi số $$x$$ và $$y$$, xuất ra một tấm thẻ ghi số $$xy$$ và trả lại hai tấm thẻ đã đưa vào. Một cỗ máy khác nhận tấm thẻ ghi số $$x$$, xuất ra tấm thẻ ghi số $$x^2$$ và cũng trả lại tấm thẻ ban đầu.

Ban đầu chỉ có một tấm thẻ ghi số $$a$$. Qua $$P(n)$$ ta ký hiệu số phép toán ít nhất của các cỗ máy cần thiết để thu được tấm thẻ ghi số $$a^n$$.

(a) Hãy tính $$P(n)$$ với $$n = 1, 2, 3, \ldots, 16$$.

(b) Chứng minh bất đẳng thức $$\log_2 n \leqslant P(n) \leqslant 2\log_2 n$$.

(c) Chứng minh rằng $$P(n) \leqslant \frac{3}{2}\log_2 n + c$$ với một hằng số $$c$$ nào đó.

(d)\* Chứng minh rằng $$P(n) = \log_2 n + o(\log_2 n)$$.

*(F. L. Nazarov)*
</div>

### Lời giải Bài 6

**(a)** Trước hết, hiển nhiên $$P(1) = 0$$ và $$P(2) = 1$$. Tiếp theo, $$P(3) = P(4) = 2$$.

Thay vì các số $$a^n$$, ta sẽ xét lôgarit cơ số $$a$$ của chúng, và thay cho phép nhân các số này là phép cộng các lôgarit. Vì ta không thể thu được gì ngoài các lũy thừa của $$a$$, bài toán tương đương với bài toán về một cỗ máy biết cộng các số trên hai tấm thẻ bất kỳ và nhân đôi số trên một tấm thẻ. Ta được cho tấm thẻ ghi số $$1$$, và nhiệm vụ là thu được tấm thẻ ghi số $$n$$. Giả sử trong thuật toán ngắn nhất để nhận được số $$n$$, phép toán cuối cùng là phép cộng $$x + y = n$$ (ở đây $$x$$ và $$y$$ có thể bằng nhau). Vì trước đó cần có các tấm thẻ ghi số $$x$$ và $$y$$, ta nhận được $$P(n) \geqslant \max(P(x), P(y)) + 1$$ (không được quên rằng trong quá trình tạo thẻ số $$x$$, có thể ta đã tiện tay tạo luôn thẻ số $$y$$ — hoặc ngược lại). Vì cả hai số $$x$$ và $$y$$ đều nhỏ hơn $$n$$ nhưng ít nhất một trong chúng không nhỏ hơn $$n/2$$, ta thu được bất đẳng thức

$$
P(n) \geqslant 1 + \min_{n/2 \leqslant x \leqslant n-1} P(x). \qquad \langle * \rangle
$$

Từ đây suy ra ngay $$P(5) = P(6) \geqslant 3$$. Đẳng thức $$P(5) = P(6) = 3$$ suy ra từ việc sau hai phép toán $$1 \to 2$$, $$(1, 2) \to 3$$ ta có cả hai thẻ $$2$$ và $$3$$.

Tương tự, $$P(7), P(8) \geqslant 3$$. Vì hai phép toán đầu tiên chỉ có thể cho ta tập $$\{1, 2, 3\}$$ hoặc tập $$\{1, 2, 4\}$$ (ta kiên quyết bác bỏ ý tưởng tạo lại thẻ số $$2$$!), không khó thấy rằng $$P(7) > 3$$, còn $$P(8) = 3$$. Hiển nhiên $$P(7) = 4$$, và do đó ta có bảng:

| $$n$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$P(n)$$ | 0 | 1 | 2 | 2 | 3 | 3 | 4 | 3 |

Từ đây suy ra $$P(n) \geqslant 4$$ với các số từ $$9$$ đến $$16$$. Vì sau ba phép toán chỉ có thể thu được các tập $$\{1, 2, 3, 4\}$$, $$\{1, 2, 3, 5\}$$, $$\{1, 2, 3, 6\}$$, $$\{1, 2, 4, 5\}$$, $$\{1, 2, 4, 6\}$$ và $$\{1, 2, 4, 8\}$$, nên sau bốn phép toán trong đoạn này chỉ có thể thu được các số $$9, 10, 12$$ và $$16$$. Nghĩa là đối với các số $$11, 13, 14$$ và $$15$$ cần ít nhất năm phép toán, và hoàn toàn không khó kiểm tra rằng thực sự năm phép toán là đủ cho mỗi số trong số đó. Vậy ta thu được bảng:

| $$n$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$P(n)$$ | 0 | 1 | 2 | 2 | 3 | 3 | 4 | 3 | 4 | 4 | 5 | 4 | 5 | 5 | 5 | 4 |

**(b)** Bất đẳng thức đầu tiên suy ra ngay từ hệ thức $$\langle * \rangle$$. Ta chứng minh bất đẳng thức thứ hai bằng quy nạp theo $$\log_2(n)$$. Bước cơ sở quy nạp suy ra tức thì từ bảng ở câu (a). Giả sử mọi số tự nhiên không vượt quá $$2^k$$ đều có thể thu được sau $$2k$$ phép toán. Ta chứng minh rằng mọi số $$n$$ trong đoạn từ $$2^k$$ đến $$2^{k+1}$$ đều thu được sau $$2k + 2$$ phép toán. Thật vậy, nếu $$n$$ chẵn và bằng $$2m$$, thì số $$m$$ thu được sau $$2k$$ phép toán, sau đó ta chỉ cần đúng một phép toán $$m + m$$ để nhận được $$n$$. Nếu $$n$$ lẻ và bằng $$2m + 1$$, thì sau $$2k + 1$$ phép toán ta thu được số $$2m$$, rồi cộng thêm $$1$$ để được $$n$$.

Một chứng minh khác cho bất đẳng thức thứ hai là đưa ra một cách xây dựng tường minh. Mọi số từ $$1$$ đến $$2^k - 1$$ đều viết được dưới dạng tổng của không quá $$k$$ lũy thừa của hai từ $$1$$ đến $$2^{k-1}$$. Để tạo các tấm thẻ ghi những lũy thừa của hai này chỉ cần $$k - 1$$ phép toán. Để cộng tất cả các lũy thừa của hai đó lại cũng chỉ cần $$k - 1$$ phép toán. Do đó, $$2k - 2$$ phép toán đủ để tạo ra bất kỳ số nào không vượt quá $$2^k - 1$$, từ đó suy ra bất đẳng thức của ta.

**(c)** Ta chứng minh bất đẳng thức này với $$c = 3$$. Bắt đầu bằng việc tốn hai phép toán để in ra hai thẻ $$2$$ và $$3$$. Bây giờ ta chứng minh rằng khi đã có các thẻ $$1, 2$$ và $$3$$, ta có thể in ra thẻ $$n$$ bằng không quá $$\frac{3}{2}\log_2 n + 1$$ phép toán. Ta dùng quy nạp theo $$n$$, bước cơ sở (với mọi $$n \leqslant 4$$) suy ra ngay từ bảng ở câu (a).

Bây giờ xét số $$n \geqslant 4$$ tùy ý và biểu diễn nó dưới dạng $$n = 4m + d$$, trong đó $$m > 0$$, còn $$d$$ là số dư khi chia $$n$$ cho $$4$$, tức là $$d = 0, 1, 2$$ hoặc $$3$$. Lưu ý rằng tất cả các giá trị $$d$$ (trừ số không) đều có sẵn trên các tấm thẻ đã in. Khi có thẻ $$m$$, có thể thu được thẻ $$n$$ bằng không quá ba phép toán, cụ thể là:

$$
m \to 2m \to 4m \to 4m + d = n.
$$

Do đó, vì bất đẳng thức của ta đúng cho $$m$$ (do $$m < n$$), ta thu được

$$
\begin{aligned}
P(n) \leqslant P(m) + 3 &\leqslant \left[\frac{3}{2}\log_2\left(\frac{n - d}{4}\right) + 1\right] + 3 \leqslant \\
&\leqslant \frac{3}{2}(\log_2 n - 2) + 4 = \frac{3}{2}\log_2 n + 1,
\end{aligned}
$$

đúng điều cần chứng minh.

**(d)** Chứng minh này sử dụng phiên bản tổng quát hóa của cách xây dựng trước. Xét số tự nhiên $$p$$ tùy ý. Tốn $$2^p - 2$$ phép toán để tạo ra tất cả các tấm thẻ ghi các số từ $$1$$ đến $$2^p - 1$$.

Bây giờ ta chứng minh bằng quy nạp bất đẳng thức

$$
P^*(n) \leqslant \frac{p + 1}{p}\log_2 n,
$$

trong đó $$P^*(n)$$ ký hiệu số phép toán ít nhất của cỗ máy cần để in ra số $$n$$ khi đã có sẵn các tấm thẻ ghi số từ $$1$$ đến $$2^p - 1$$. Bước cơ sở quy nạp — bất đẳng thức cho các số không vượt quá $$2^p$$ — không cần chứng minh.

Đối với bước chuyển quy nạp, xét số $$n > 2^p$$ tùy ý. Biểu diễn nó dưới dạng $$n = 2^p m + d$$, trong đó $$m \geqslant 1$$, còn $$d$$ là số dư khi chia $$n$$ cho $$2^p$$. Nhắc lại rằng mọi giá trị có thể của $$d$$ (trừ số không) đều đã có trên các tấm thẻ in sẵn. Khi có thẻ $$m$$, ta có thể thu được thẻ $$n$$ bằng không quá $$p + 1$$ phép toán, cụ thể là:

$$
m \to 2m \to 4m \to \ldots \to 2^p m + d = n.
$$

Do đó, vì bất đẳng thức đúng với $$m$$ (do $$m < n$$), ta nhận được

$$
\begin{aligned}
P^*(n) \leqslant P^*(m) + p + 1 &\leqslant \left[\frac{p + 1}{p}\log_2\left(\frac{n - d}{2^p}\right)\right] + (p + 1) \leqslant \\
&\leqslant \frac{p + 1}{p}(\log_2 n - p) + (p + 1) = \frac{p + 1}{p}\log_2 n,
\end{aligned}
$$

đúng điều cần chứng minh.

Như vậy, với mọi số tự nhiên $$p$$ ta có bất đẳng thức

$$
P(n) < P^*(n) + 2^p \leqslant \frac{p + 1}{p}\log_2 n + 2^p = \log_2 n + \frac{1}{p}\log_2 n + 2^p.
$$

Chỉ còn chọn $$p$$ bằng, chẳng hạn, $$\left[\frac{1}{2}\log_2\log_2 n\right]$$ và kiểm chứng rằng vế phải của bất đẳng thức vừa chứng minh có dạng

$$
\log_2 n + o(\log_2 n).
$$

*Nhận xét.* Một ý tưởng khác có thể lấy từ chứng minh thứ hai của câu (b). Từ đó suy ra $$P(n) \leqslant \log_2 n + w(n)$$, trong đó $$w(n)$$ là trọng số nhị phân của số $$n$$, tức là số chữ số $$1$$ trong biểu diễn nhị phân của nó (đôi khi còn gọi là *trọng số Hamming*). Hãy thử tìm một chứng minh cho các bất đẳng thức cần thiết dựa trên hướng tiếp cận này. *(D. V. Fomin)*

## Chú thích

[^1]: Nói cách khác, $$f^{(n)}$$ là phép hợp thành $$n$$ lần của hàm $$f$$.
[^2]: Tức là có đúng không rằng mọi đa thức bậc khác không đều có ít nhất một nghiệm «hàm»?
[^3]: Chúng tôi hy vọng bạn đọc vẫn nhớ cần phải làm gì trong trường hợp đa thức của ta có nghiệm thực.
[^4]: Được công bố như bài toán 35.8 trong *Математическое просвещение*, số 35, trang 242.
[^5]: Sửa đổi tập $$X$$ bằng tập hữu hạn $$F$$ là phép chuyển từ $$X$$ sang một trong hai tập $$X \cup F$$ hoặc $$X \setminus F$$.
[^6]: Ở đây bộ số tất nhiên được hiểu là một đa tập (*multiset*), tức là cho phép cùng một số xuất hiện nhiều lần trong bộ.
[^7]: $$A + s$$ ở đây ký hiệu bộ $$A$$ được tịnh tiến sang phải một đoạn $$s$$.
[^8]: Ở đây ta dùng cách viết tắt, gọi là ký hiệu nhân tính, cho bộ số (đa tập). Phần tử viết là $$x^k$$ có nghĩa số $$x$$ xuất hiện trong bộ đúng $$k$$ lần.
[^9]: Bạn đọc hay hoài nghi chắc sẽ nghi ngờ việc các bộ này có thể tìm được mà không cần máy tính. Thế nhưng người biên soạn đã tận mắt chứng kiến vào năm 1991 người bạn và đồng nghiệp của mình — nhà toán học xuất sắc của Leningrad Oleg Izhboldin (1963–2000) — chỉ với giấy bút đã nghĩ ra cả hai phản ví dụ này sau vài giờ làm việc căng thẳng.
[^10]: Được công bố như bài toán 35.9 trong *Математическое просвещение*, số 35, trang 242–243.
[^11]: Trong lời giải, màu đỏ được thay bằng màu xám. — *Chú thích của ban biên tập.*

## Tài liệu tham khảo

1. N. K. Vereshchagin, A. Kh. Shen. *Начала теории множеств*. M.: MTsNMO, 2002.
2. V. V. Prasolov. *Многочлены*. M.: MTsNMO, 2001.
3. D. V. Fomin. «Определение набора чисел по набору его кратных сумм» // *Математическое просвещение*. Loạt 3. M.: MTsNMO, 2018. Số 22, trang 179–206.

*Dmitry Vladimirovich Fomin — fomin@hotmail.com*

<p class="mp-credit">Nguồn: D. V. Fomin, «Исследовательские задачи на олимпиадах ленинградских физматшкол. II», <em>Математическое просвещение</em> (Khai sáng Toán học), loạt 3, số 37, năm 2026, trang 119–148. MCCME. Bản dịch tiếng Việt.</p>
