# Bài 2: Tối ưu Prompt để giải nghĩa Stack Trace và gỡ lỗi

## Prompt tối ưu sau khi cải thiện

**Prompt:**

> Bạn là một **Java Debugger** chuyên nghiệp. Hãy phân tích lỗi trong đoạn code Java sau và giải thích nguyên nhân gốc rễ của lỗi (root cause) dựa trên Stack Trace được cung cấp.
>
> **Ngữ cảnh:**
>
> - Có một class `UserManager` dùng để quản lý danh sách người dùng.
> - Biến `users` là một `List<String>` nhưng chưa được khởi tạo, nên giá trị của nó là `null`.
> - Khi gọi phương thức `addUser`, chương trình sẽ cố gắng gọi `users.add(user)` và gây ra `NullPointerException`.
> - Dưới đây là mã nguồn gây lỗi và Stack Trace thực tế:
>
> **Mã nguồn gây lỗi:**
>
> ```java
> import java.util.List;
>
> public class UserManager {
>     private List<String> users;
>
>     public void addUser(String user) {
>         users.add(user);
>     }
> }
> ```
>
> **Stack Trace:**
>
> ```text
> Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
>     at UserManager.addUser(UserManager.java:7)
>     at Main.main(Main.java:6)
> ```
>
> **Yêu cầu:**
>
> 1. Giải thích rõ nguyên nhân gây lỗi và nơi xảy ra lỗi trong Stack Trace.
> 2. Đề xuất cách sửa chữa an toàn nhất để giữ được tính đóng gói (encapsulation) của OOP.
> 3. Khuyến nghị khởi tạo danh sách bằng `new ArrayList<>()` trong constructor hoặc trong phương thức khởi tạo phù hợp.
> 4. Trả lời bằng tiếng Việt, rõ ràng và dễ hiểu.
> 5. Sau khi phân tích, hãy sinh ra một đoạn mã Java hoàn chỉnh, an toàn và đúng ngữ cảnh.

## Đoạn mã Java hoàn chỉnh và an toàn

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {
    private final List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        if (user == null) {
            throw new IllegalArgumentException("User cannot be null");
        }
        users.add(user);
    }

    public List<String> getUsers() {
        return users;
    }
}
```

## Giải thích ngắn

- Lỗi xảy ra vì biến `users` chưa được khởi tạo, nên khi gọi `users.add(user)` thì chương trình gặp `NullPointerException`.
- Cách sửa an toàn nhất là khởi tạo danh sách trong constructor bằng `new ArrayList<>()`.
- Việc dùng `private final List<String> users` giúp giữ được tính đóng gói và tránh việc danh sách bị thay đổi ngoài ý muốn.
