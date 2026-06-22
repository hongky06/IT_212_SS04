# Bài 3: Đọc hiểu & Dò lỗi qua Prompt

## 1. Vì sao prompt chung chung dễ bỏ sót lỗi?

Prompt như **"Mã này bị lỗi gì?"** thường dễ khiến AI bỏ sót lỗi logic vì:

- Nó **không cung cấp ngữ cảnh cụ thể** về đầu vào, đầu ra và hành vi mong đợi.
- Code trong ví dụ **không bị lỗi cú pháp** nên AI có thể dễ dàng bỏ qua vấn đề về logic.
- Không có **test case cụ thể** để kiểm tra, nên AI khó phát hiện trường hợp sai.
- Lỗi nằm ở **ý nghĩa vòng lặp**, chứ không phải ở cú pháp, nên nếu không được yêu cầu kiểm tra kỹ, AI có thể chỉ nhìn bề mặt.

Ví dụ điển hình:

- Với mảng `{1, 2, 3, 4}`
- Hàm vẫn có thể trả về `1`
- Điều này cho thấy chương trình đang sai logic, dù không lỗi compile.

## 2. Prompt tối ưu mới

> Bạn là một **Code Auditor** chuyên nghiệp về Java. Hãy phân tích đoạn code sau để tìm lỗi logic, đặc biệt là lỗi liên quan đến vòng lặp và cách so sánh phần tử.
>
> **Ngữ cảnh:**
>
> - Mục tiêu của chương trình là tìm phần tử bị lặp đầu tiên trong mảng số nguyên.
> - Nếu không có phần tử nào lặp lại, hàm nên trả về `null`.
> - Đoạn code dưới đây có vẻ đúng cú pháp nhưng có thể sai về logic.
>
> **Đoạn mã lỗi:**
>
> ```java
> public class DuplicateFinder {
>     public static Integer findDuplicate(int[] arr) {
>         for (int i = 0; i < arr.length; i++) {
>             for (int j = i; j < arr.length; j++) {
>                 if (arr[i] == arr[j]) {
>                     return arr[i];
>                 }
>             }
>         }
>         return null;
>     }
> }
> ```
>
> **Ca kiểm thử quan trọng:**
>
> - Input: `{1, 2, 3, 4}`
> - Kết quả đúng mong đợi: `null`
> - Nhưng nếu code bị lỗi logic, nó có thể trả về `1`.
>
> **Yêu cầu:**
>
> 1. Phân tích rõ lỗi logic ở đây.
> 2. Chỉ ra vì sao vòng lặp hiện tại gây ra kết quả sai.
> 3. Sửa lại mã bằng cách sử dụng `HashSet` để đạt hiệu năng `O(N)`.
> 4. Trả lời bằng tiếng Việt, ngắn gọn nhưng rõ ràng.
> 5. Cung cấp mã nguồn Java hoàn chỉnh sau khi sửa.

## 3. Mã nguồn Java đã sửa

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {
        if (arr == null || arr.length == 0) {
            return null;
        }

        Set<Integer> seen = new HashSet<>();

        for (int value : arr) {
            if (!seen.add(value)) {
                return value;
            }
        }

        return null;
    }
}
```

## 4. Giải thích ngắn

- Lỗi logic nằm ở việc vòng lặp bên trong bắt đầu từ `j = i`, khiến chương trình so sánh phần tử với chính nó.
- Với trường hợp mảng `{1, 2, 3, 4}`, điều này dẫn đến việc `arr[i] == arr[j]` có thể đúng ở lần đầu tiên, làm hàm trả về `1` sai.
- Sử dụng `HashSet` giúp kiểm tra nhanh hơn và giảm độ phức tạp từ `O(N^2)` xuống `O(N)`.
