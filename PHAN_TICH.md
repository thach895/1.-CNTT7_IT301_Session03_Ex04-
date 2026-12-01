PHAN_TICH – Hàm months_to_goal
1. Truy vết lỗi TypeError
Với months_to_goal(1_000_000, 5_000_000, 800_000), mã cũ tạo các tầng như sau:
Tầng	Số dư khi gọi	Lời gọi tiếp theo
1	1.000.000đ	1.800.000đ
2	1.800.000đ	2.600.000đ
3	2.600.000đ	3.400.000đ
4	3.400.000đ	4.200.000đ
5	4.200.000đ	5.000.000đ
6	5.000.000đ	Dừng, trả về 0


Khi quay lui, tầng có số dư 4.200.000đ tính được 0 + 1, tức biểu thức có giá trị 1, nhưng không có return để trả giá trị đó về tầng trước. Vì vậy hàm ở tầng 4.200.000đ kết thúc ngầm với giá trị None.

Tầng 3.400.000đ nhận kết quả None từ lời gọi bên trong rồi thực hiện None + 1, gây TypeError: unsupported operand type(s) for +: 'NoneType' and 'int'. Đây là lỗi quên return ở bước đệ quy.
2. Cơ sở phải bao gồm trường hợp vượt mục tiêu
Điều kiện cũ balance == goal chỉ đúng khi số dư chạm đúng mục tiêu. Với số dư 0đ, mục tiêu 1.000.000đ và góp 300.000đ, dãy số dư là:

0 → 300.000 → 600.000 → 900.000 → 1.200.000

Không có số dư nào bằng đúng 1.000.000đ. Điều kiện cơ sở không bao giờ đúng và đệ quy tiếp tục mãi. Cần đổi thành balance >= goal để dừng khi số dư bằng hoặc vượt mục tiêu.
3. Kiểm tra mức góp
Khi monthly == 0, số dư không đổi; khi monthly < 0, số dư còn giảm. Cả hai trường hợp đều không thể tiến tới mục tiêu nếu hiện tại chưa đạt. Cần kiểm tra monthly <= 0 và trả về None.

Kiểm tra này đặt sau điều kiện balance >= goal: nếu người dùng đã đạt mục tiêu thì kết quả vẫn phải là 0 tháng, kể cả mức góp hiện tại không dương.
4. Vì sao 100 triệu vẫn gây RecursionError?
Số tháng cần góp là:

100.000.000 / 50.000 = 2.000 tháng

Cách đệ quy cần khoảng 2.001 tầng lời gọi (2.000 bước góp và một lần gọi chạm điều kiện dừng). Python thường giới hạn độ sâu đệ quy mặc định khoảng 1.000 tầng, nên dù logic đã đúng, chương trình vẫn có thể phát sinh RecursionError.
5. Viết lại bằng vòng lặp và so sánh bộ nhớ
Có thể dùng vòng lặp while balance < goal: mỗi vòng cộng monthly vào balance và tăng biến đếm tháng. Khi số dư đạt mục tiêu, trả về biến đếm.
- Đệ quy: có n lời gọi đang chờ trên call stack, bộ nhớ phụ O(n).
- Vòng lặp: chỉ dùng một vài biến (balance, months), bộ nhớ phụ O(1).
Vòng lặp phù hợp hơn vì số tháng có thể lên đến hàng chục nghìn hoặc hơn mà không làm tăng độ sâu call stack.
6. Vì sao không tăng recursion limit lên 100000?
Tăng giới hạn không sửa lỗi thuật toán và không làm đệ quy tiết kiệm bộ nhớ hơn. Mỗi tầng vẫn chiếm một khung stack; giới hạn quá cao có thể làm tiêu thụ nhiều bộ nhớ, khiến chương trình chậm hoặc thậm chí làm tiến trình Python bị lỗi do cạn stack. Với bài toán đếm số tháng tuần tự, vòng lặp đơn giản và an toàn hơn.
7. Bốn bộ dữ liệu kiểm thử bổ sung
Trường hợp	balance	goal	monthly	Kết quả mong đợi
Số dư vượt mục tiêu	6.000.000	5.000.000	800.000	0
Góp vượt ở tháng cuối	4.500.000	5.000.000	800.000	1
Góp 0đ	1.000.000	5.000.000	0	None
Mục tiêu cần 20.000 tháng	0	100.000.000	5.000	20000


8. Kết luận
Hàm được sửa theo thứ tự: kiểm tra đã đạt mục tiêu (balance >= goal), kiểm tra mức góp không dương (monthly <= 0), sau đó dùng vòng lặp để đếm số tháng. Cách này xử lý đúng số dư vượt mục tiêu, khoản góp vượt mục tiêu ở tháng cuối, mức góp không hợp lệ và mục tiêu dài hạn mà không phụ thuộc giới hạn đệ quy.