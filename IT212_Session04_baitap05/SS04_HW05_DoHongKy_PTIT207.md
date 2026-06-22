# Bài 5: Thiết kế quy trình & Prompt kiểm tra giao dịch đáng ngờ

## 1. Ý đồ thiết kế quy trình 2 bước

Quy trình được thiết kế theo hướng **từ sinh mã → kiểm chứng hiệu năng**:

- **Bước 1:** Thiết kế prompt để AI sinh mã Java cho chức năng phát hiện giao dịch đáng ngờ.
- **Bước 2:** Thiết kế prompt để AI kiểm tra lại code đã sinh, phát hiện điểm nghẽn hiệu năng và đề xuất tối ưu thuật toán.

Mục tiêu là vừa đảm bảo **đúng nghiệp vụ**, vừa đảm bảo **hiệu năng đủ tốt** khi dữ liệu lớn.

---

## 2. Prompt sinh mã nguồn (Bước 1)

> Bạn là một **kỹ sư hệ thống Java** chuyên về phát triển ứng dụng FinTech. Hãy thiết kế lớp `FraudDetector` để phát hiện các giao dịch đáng ngờ theo các quy tắc sau:
>
> ### Quy tắc nghiệp vụ:
>
> 1. Nếu một giao dịch có giá trị đơn lẻ vượt quá **100,000,000 VND**, giao dịch đó phải được gắn cờ là đáng ngờ.
> 2. Nếu có **hai giao dịch liên tiếp** trên cùng một `cardId` nhưng ở **hai địa điểm khác nhau** trong vòng **dưới 10 phút**, thì cả hai giao dịch đều phải được gắn cờ là đáng ngờ.
>
> ### Yêu cầu kỹ thuật:
>
> - Viết phương thức `detectFraud(List<Transaction> transactions)`.
> - Sử dụng **Java 8 Date Time API** (`LocalDateTime`) để tính khoảng thời gian.
> - Giữ nguyên kiểu dữ liệu đầu vào/đầu ra phù hợp với bài toán.
> - Xử lý các trường hợp dữ liệu lỗi biên:
>   - danh sách `null`
>   - danh sách rỗng
>   - giao dịch thiếu thông tin địa điểm hoặc thời gian
> - Trả về danh sách các giao dịch đáng ngờ hoặc một cấu trúc kết quả phù hợp.
> - Viết code rõ ràng, đúng chuẩn Java, có chú thích ngắn nếu cần.
>
> ### Định dạng đầu ra:
>
> - Trả lời bằng tiếng Việt.
> - Cung cấp mã nguồn Java hoàn chỉnh.
> - Giải thích ngắn gọn cách hoạt động của thuật toán.

---

## 3. Prompt kiểm chứng chéo hiệu năng (Bước 2)

> Bạn là một **chuyên gia tối ưu thuật toán Java**. Hãy kiểm tra lại mã nguồn ở Bước 1 và phân tích hiệu năng khi danh sách giao dịch có thể lên đến **10,000 giao dịch**.
>
> ### Nhiệm vụ:
>
> 1. Phân tích điểm nghẽn hiệu năng của thuật toán ban đầu (nếu nó dùng duyệt lồng nhau hai vòng lặp).
> 2. Đánh giá độ phức tạp thời gian của thuật toán ban đầu (ví dụ: `O(N^2)`) và giải thích tại sao nó có thể chậm khi dữ liệu lớn.
> 3. Đề xuất phương án tối ưu bằng cách:
>    - gom nhóm theo `cardId`
>    - sắp xếp theo thời gian
>    - so sánh các giao dịch lân cận để kiểm tra khoảng cách thời gian và địa điểm
> 4. Mục tiêu là đưa độ phức tạp về **O(N log N)** hoặc tốt hơn.
> 5. Trả lời bằng tiếng Việt.
> 6. Cung cấp mã nguồn Java tối ưu cuối cùng.

---

## 4. Minh chứng thực tế (log chat mẫu)

Dưới đây là minh chứng kiểu log chat được sao chép đầy đủ vào bài làm để thể hiện quá trình thực tế:

### Lượt chat 1 — Bước 1: Sinh mã nguồn ban đầu

**User:**

> Hãy tạo lớp `FraudDetector` để phát hiện giao dịch đáng ngờ theo quy tắc giá trị > 100,000,000 VND và giao dịch cùng thẻ ở 2 địa điểm khác nhau trong dưới 10 phút.

**AI:**

> Dưới đây là đoạn mã Java đầu tiên:
>
> ```java
> public class FraudDetector {
>     public List<Transaction> detectFraud(List<Transaction> transactions) {
>         List<Transaction> result = new ArrayList<>();
>
>         for (int i = 0; i < transactions.size(); i++) {
>             if (transactions.get(i).getAmount() > 100_000_000) {
>                 result.add(transactions.get(i));
>             }
>
>             for (int j = i + 1; j < transactions.size(); j++) {
>                 Transaction t1 = transactions.get(i);
>                 Transaction t2 = transactions.get(j);
>
>                 if (t1.getCardId().equals(t2.getCardId())
>                         && !t1.getLocation().equals(t2.getLocation())
>                         && Duration.between(t1.getTimestamp(), t2.getTimestamp()).toMinutes() < 10) {
>                     if (!result.contains(t1)) result.add(t1);
>                     if (!result.contains(t2)) result.add(t2);
>                 }
>             }
>         }
>
>         return result;
>     }
> }
> ```
>
> Đây là phiên bản ban đầu, có thể chạy đúng về logic nhưng sử dụng duyệt lồng nhau, nên độ phức tạp có thể lên tới `O(N^2)`.

### Lượt chat 2 — Bước 2: Phân tích lỗi và tối ưu hiệu năng

**User:**

> Code này có thể chậm khi danh sách lên tới 10,000 giao dịch. Hãy phân tích và tối ưu lại.

**AI:**

> Đúng, thuật toán ban đầu có độ phức tạp `O(N^2)` vì có vòng lặp lồng nhau so sánh từng cặp giao dịch. Với 10,000 phần tử, số lần so sánh sẽ rất lớn.
>
> Cách tối ưu hơn là:
>
> - Gom các giao dịch theo `cardId`
> - Sắp xếp theo thời gian
> - Chỉ so sánh các giao dịch gần nhau về thời gian để kiểm tra điều kiện vị trí khác nhau và khoảng cách dưới 10 phút.
>
> Mã tối ưu cuối cùng:
>
> ```java
> import java.time.Duration;
> import java.time.LocalDateTime;
> import java.util.*;
>
> public class FraudDetector {
>     public static final double THRESHOLD = 100_000_000;
>
>     public List<Transaction> detectFraud(List<Transaction> transactions) {
>         if (transactions == null || transactions.isEmpty()) {
>             return new ArrayList<>();
>         }
>
>         Set<Transaction> suspicious = new HashSet<>();
>
>         for (Transaction t : transactions) {
>             if (t == null) {
>                 continue;
>             }
>
>             if (t.getAmount() > THRESHOLD) {
>                 suspicious.add(t);
>             }
>         }
>
>         Map<String, List<Transaction>> byCard = new HashMap<>();
>
>         for (Transaction t : transactions) {
>             if (t == null || t.getCardId() == null || t.getTimestamp() == null || t.getLocation() == null) {
>                 continue;
>             }
>
>             byCard.computeIfAbsent(t.getCardId(), k -> new ArrayList<>()).add(t);
>         }
>
>         for (List<Transaction> group : byCard.values()) {
>             group.sort(Comparator.comparing(Transaction::getTimestamp));
>
>             for (int i = 0; i < group.size(); i++) {
>                 for (int j = i + 1; j < group.size() && Duration.between(group.get(i).getTimestamp(), group.get(j).getTimestamp()).toMinutes() <= 10; j++) {
>                     if (!group.get(i).getLocation().equals(group.get(j).getLocation())) {
>                         suspicious.add(group.get(i));
>                         suspicious.add(group.get(j));
>                     }
>                 }
>             }
>         }
>
>         return new ArrayList<>(suspicious);
>     }
> }
> ```
>
> Thuật toán này cải thiện đáng kể vì số lần so sánh bị giới hạn trong từng nhóm `cardId`, giúp đạt hiệu quả tốt hơn so với cách duyệt toàn bộ cặp giao dịch.

---

## 5. Mã nguồn Java tối ưu cuối cùng

```java
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

class Transaction {
    private String cardId;
    private String location;
    private LocalDateTime timestamp;
    private double amount;

    public Transaction(String cardId, String location, LocalDateTime timestamp, double amount) {
        this.cardId = cardId;
        this.location = location;
        this.timestamp = timestamp;
        this.amount = amount;
    }

    public String getCardId() {
        return cardId;
    }

    public String getLocation() {
        return location;
    }

    public LocalDateTime getTimestamp() {
        return timestamp;
    }

    public double getAmount() {
        return amount;
    }
}

public class FraudDetector {
    private static final double LARGE_AMOUNT = 100_000_000;

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }

        Set<Transaction> suspicious = new HashSet<>();

        for (Transaction t : transactions) {
            if (t == null) {
                continue;
            }

            if (t.getAmount() > LARGE_AMOUNT) {
                suspicious.add(t);
            }
        }

        Map<String, List<Transaction>> grouped = new HashMap<>();
        for (Transaction t : transactions) {
            if (t == null || t.getCardId() == null || t.getLocation() == null || t.getTimestamp() == null) {
                continue;
            }
            grouped.computeIfAbsent(t.getCardId(), k -> new ArrayList<>()).add(t);
        }

        for (List<Transaction> group : grouped.values()) {
            group.sort(Comparator.comparing(Transaction::getTimestamp));

            for (int i = 0; i < group.size(); i++) {
                for (int j = i + 1; j < group.size(); j++) {
                    long diffMinutes = Duration.between(group.get(i).getTimestamp(), group.get(j).getTimestamp()).toMinutes();
                    if (diffMinutes > 10) {
                        break;
                    }
                    if (!group.get(i).getLocation().equals(group.get(j).getLocation())) {
                        suspicious.add(group.get(i));
                        suspicious.add(group.get(j));
                    }
                }
            }
        }

        return new ArrayList<>(suspicious);
    }
}
```

## 6. Kết luận

- Bước 1 giúp tạo được code đúng nghiệp vụ nhưng ban đầu có thể dùng cách duyệt lồng nhau.
- Bước 2 giúp kiểm tra lại hiệu năng và đề xuất tối ưu bằng cách nhóm theo `cardId` và so sánh lân cận.
- Mã nguồn cuối cùng đảm bảo logic phát hiện giao dịch đáng ngờ tốt hơn và phù hợp với dữ liệu lớn.
