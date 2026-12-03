## 1. Phân tích lỗi

### a. Chạy tay ví dụ

Với số dư 1.000.000đ, mục tiêu 5.000.000đ, góp 800.000đ/tháng.

| Lần gọi | Số dư |
|---|---:|
| 1 | 1.000.000đ |
| 2 | 1.800.000đ |
| 3 | 2.600.000đ |
| 4 | 3.400.000đ |
| 5 | 4.200.000đ |
| 6 | 5.000.000đ |

Khi số dư đạt 5.000.000đ, hàm trả về 0. Nhưng ở các lần gọi phía trên, hàm thiếu `return` nên không trả kết quả về. Vì vậy, hàm nhận giá trị `None`. Khi thực hiện `None + 1` thì xảy ra lỗi `TypeError`.

### b. Lỗi điều kiện dừng

Với số dư 0đ, mục tiêu 1.000.000đ và góp 300.000đ/tháng, số dư sẽ là:

0 → 300.000 → 600.000 → 900.000 → 1.200.000.

Điều kiện `balance == goal` không đúng vì số dư nhảy từ 900.000đ lên 1.200.000đ.

Cần sửa thành `balance >= goal` để khi số dư bằng hoặc vượt mục tiêu thì hàm dừng.

### c. Lỗi khi góp 0đ hoặc số âm

Nếu góp 0đ thì số dư không thay đổi. Nếu góp số âm thì số dư giảm xuống.

Như vậy, hàm cứ gọi lại chính nó mà không đến được điều kiện dừng.

Cần kiểm tra `monthly <= 0` ở đầu hàm và trả về `None`.

### d. Lỗi khi mục tiêu cần nhiều tháng

Với mục tiêu 100 triệu và góp 50.000đ/tháng:

100.000.000 / 50.000 = 2.000 tháng.

Nếu dùng đệ quy, chương trình cần khoảng 2.001 lần gọi hàm. Python có giới hạn số lần gọi đệ quy nên sẽ xảy ra lỗi `RecursionError`.

### e. Viết lại bằng vòng lặp

Em sử dụng vòng lặp `while` để cộng tiền mỗi tháng cho đến khi đạt mục tiêu.

Cách này giúp chương trình chạy được với mục tiêu cần nhiều tháng mà không bị lỗi giới hạn đệ quy.

### f. So sánh bộ nhớ

- Đệ quy: O(n) vì mỗi lần gọi hàm sẽ tạo thêm một tầng trên bộ nhớ.
- Vòng lặp: O(1) vì chỉ sử dụng một số biến để tính toán.

Trong đó n là số tháng cần tiết kiệm.

### g. Vì sao không tăng giới hạn đệ quy?

Không nên dùng `sys.setrecursionlimit(100000)` vì chương trình vẫn phải lưu nhiều lần gọi hàm trên bộ nhớ. Điều này có thể gây tốn bộ nhớ hoặc lỗi tràn stack.

Sử dụng vòng lặp sẽ phù hợp hơn với bài toán này.

## 2. Bốn bộ dữ liệu kiểm thử

| STT | Số dư | Mục tiêu | Tiền góp/tháng | Kết quả |
|---|---:|---:|---:|---:|
| 1 | 6.000.000 | 5.000.000 | 800.000 | 0 tháng |
| 2 | 0 | 1.000.000 | 300.000 | 4 tháng |
| 3 | 1.000.000 | 5.000.000 | 0 | None |
| 4 | 0 | 20.000.000 | 1.000 | 20.000 tháng |

## 3. Kết luận

Qua bài này, em hiểu được khi viết đệ quy cần có điều kiện dừng và phải trả về kết quả bằng `return`. Nếu không, chương trình có thể bị lỗi hoặc chạy mãi.

Ngoài ra, với bài toán cần nhiều lần lặp, sử dụng vòng lặp `while` sẽ phù hợp hơn vì không bị giới hạn số tầng đệ quy và tiết kiệm bộ nhớ.