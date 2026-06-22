# Bài 4: Phân tích & Lựa chọn kỹ thuật Prompt lặp tối ưu hóa thuật toán

## Đáp án lựa chọn

**Chọn phương án B**

## Vì sao phương án B là tối ưu nhất?

Phương án B là lựa chọn tốt nhất vì nó **cụ thể, đúng trọng tâm và có ràng buộc rõ ràng**.

### 1. Nêu rõ vấn đề hiện tại

Prompt đã chỉ ra rằng hàm đệ quy ban đầu có độ phức tạp là **O(2^N)**, khiến chương trình dễ bị treo khi tính với `n = 50`.

### 2. Yêu cầu đúng kỹ thuật cần dùng

Prompt yêu cầu chuyển sang **Quy hoạch động (Dynamic Programming)** bằng **Tabulation hoặc Memoization**.

### 3. Nêu rõ mục tiêu về hiệu năng

Prompt xác định rõ mục tiêu:

- giảm thời gian xuống **O(N)**
- giữ nguyên kiểu trả về là `long`

### 4. Có ràng buộc kỹ thuật rõ ràng

Prompt không chỉ nói “viết lại nhanh hơn”, mà còn đặt rõ:

- phải tối ưu thuật toán
- phải giữ đúng kiểu dữ liệu đầu ra
- phải phù hợp với yêu cầu bài toán thực tế

## Vì sao không chọn phương án A?

Phương án A:

> “Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi.”

### Nhược điểm:

- Quá **mơ hồ**.
- Không nói rõ thuật toán cần dùng là gì.
- Không chỉ rõ **độ phức tạp** cần cải thiện.
- Không xác định đúng yêu cầu kỹ thuật, nên AI có thể chọn thuật toán khác không phù hợp.

## Vì sao không chọn phương án C?

Phương án C:

> “Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song.”

### Nhược điểm:

- **Sai trọng tâm**: bài toán yêu cầu tối ưu thuật toán, không phải ép dùng một kỹ thuật lập trình cụ thể.
- `Stream API` và xử lý song song **không phải cách tối ưu nhất** cho Fibonacci.
- Chạy song song không đảm bảo cải thiện rõ ràng với bài toán này, đặc biệt khi số lượng phép tính không lớn đủ.
- Không nhấn mạnh đúng mục tiêu là **giảm độ phức tạp từ đệ quy sang O(N)**.

## Kết luận

Phương án **B** là tối ưu nhất vì nó có đủ:

- **vấn đề cụ thể**
- **mục tiêu rõ ràng**
- **thuật toán cần dùng đúng**
- **ràng buộc kỹ thuật hợp lý**

> Nói ngắn gọn: phương án B giúp AI hiểu chính xác điều cần sửa và cách sửa đúng.
