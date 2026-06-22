# Bài 1: Phân tích & Lựa chọn prompt tối ưu hóa mã nguồn

## Đáp án lựa chọn

**Chọn phương án B**

## Vì sao phương án B là tối ưu nhất?

Phương án B là tốt nhất vì nó đầy đủ 5 thành phần của một prompt hiệu quả:

1. **Vai trò (Role)**  
   Prompt yêu cầu AI đóng vai trò là **Java Senior Developer**, giúp AI hiểu rằng cần viết theo chuẩn chuyên nghiệp, dễ đọc và dễ bảo trì.

2. **Mục tiêu (Goal)**  
   Prompt nêu rõ mục đích là **tái cấu trúc logic rẽ nhánh lồng nhau** thành cấu trúc dễ hiểu hơn.

3. **Ngữ cảnh (Context)**  
   Prompt đã chỉ rõ đây là lớp `DiscountService` cần xử lý, nên AI biết đúng đối tượng cần tối ưu.

4. **Ràng buộc (Constraints)**  
   Đây là điểm mạnh nhất của phương án B:
   - Giữ nguyên logic nghiệp vụ ban đầu.
   - Không thay đổi kiểu dữ liệu đầu vào/đầu ra.
   - Sử dụng **Java 11**.

   Những ràng buộc này giúp tránh lỗi logic và đảm bảo kết quả vẫn đúng với yêu cầu ban đầu.

5. **Định dạng đầu ra (Format)**  
   Prompt yêu cầu kết quả dưới dạng **khối mã Java hoàn chỉnh** và có **giải thích ngắn bằng tiếng Việt**. Điều này giúp người đọc dễ kiểm tra và hiểu được cách sửa.

## Vì sao không chọn phương án A?

Phương án A:

> “Tái cấu trúc code Java trên để nó đẹp hơn.”

Nhược điểm:

- Quá mơ hồ, vì “đẹp hơn” không có nghĩa cụ thể.
- Không nói rõ AI phải dùng **guard clauses** hay **return sớm**.
- Không chỉ rõ phải giữ nguyên logic nghiệp vụ.
- Không nêu định dạng đầu ra rõ ràng.

Do đó, AI có thể hiểu sai hoặc chỉ sửa theo cảm tính, không đảm bảo đúng yêu cầu bài toán.

## Vì sao không chọn phương án C?

Phương án C:

> “Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng Stream API...”

Nhược điểm:

- Đề tài chính của bài là **guard clauses / return sớm**, không phải bắt bu dùng Stream API.
- `Stream API` không phù hợp với bài toán này vì logic tính chiết khấu là điều kiện đơn giản, không phải xử lý dữ liệu dạng dòng.
- Nếu ép dùng Stream API, code có thể trở nên phức tạp hơn và khó đọc hơn.
- Prompt này cũng không nhấn mạnh đủ các ràng buộc nghiệp vụ quan trọng.

## Kết luận

Phương án **B** là tối ưu nhất vì nó có đầy đủ các yếu tố giúp AI hiểu đúng yêu cầu, tránh sai logic và tạo ra kết quả phù hợp với bài toán.
