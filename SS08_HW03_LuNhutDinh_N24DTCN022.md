# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

**Họ và tên:** Lu Nhựt Đình
**Mã sinh viên:** N24DTCN022

## 1. Phân tích các điểm vi phạm Clean Code của mã thô ban đầu
Đoạn mã `LedgerBalanceCalculator` ban đầu chứa nhiều "Code Smell" (Mùi mã thối):
- **Tên biến tối nghĩa:** Tên phương thức `calc`, các biến `list`, `a`, `total` rất mơ hồ, không phản ánh được nghiệp vụ tài chính của Class.
- **Mũi tên phản mẫu (Arrow Anti-Pattern):** Việc lồng ghép 5-6 tầng `if` chui sâu vào nhau tạo ra một hình khối mã nguồn giống hình mũi tên nhọn hoắt hướng về bên phải. Điều này khiến não bộ lập trình viên cực kỳ mệt mỏi khi đọc code và khó phân tích logic nghiệp vụ.
- **Lặp code (Duplication):** Dòng `if (a.getBalance() > 0) { total += a.getBalance(); }` xuất hiện lặp lại ở 2 nhánh của biến `activeOnly`.
- **Thiếu Logging:** Khi làm việc liên quan đến tính toán tiền tệ ngân hàng (Ledger), nếu không ghi vết lại số liệu hợp lệ và tổng tiền, khi xảy ra thất thoát sẽ không có cơ sở truy vết.

## 2. Chi tiết nội dung 3 lượt Prompt (Refinement Chain)

**Vòng 1 (Robustness & Clean Code):**
```text
Đoạn code trên đang vi phạm Clean Code do if-else lồng nhau quá sâu (Arrow Anti-Pattern) và đặt tên biến viết tắt. Hãy tối ưu bằng kỹ thuật "Return Early" (Kiểm tra biên và thoát sớm) hoặc "Guard Clauses". 
Đồng thời, đổi toàn bộ tên biến và tên hàm thành tiếng Anh rõ nghĩa mang tính chất tài chính.
```

**Vòng 2 (Maintainability & OOP):**
```text
Tuyệt vời. Tiếp theo, thay vì dùng vòng lặp `for` truyền thống cồng kềnh, hãy tối ưu hóa logic tính toán bằng cách sử dụng Java 17 Stream API (sử dụng các toán tử `filter` và `mapToDouble`) để code ngắn gọn, hiện đại hơn. 
Bổ sung thêm annotation `@Transactional(readOnly = true)` trên đầu phương thức để tương thích với Spring Boot.
```

**Vòng 3 (Logging & Context Tuning):**
```text
Bước cuối cùng, hãy tích hợp thư viện Lombok bằng annotation `@Slf4j` cho class này. 
Yêu cầu: Ghi một dòng log ở cấp độ `info` thể hiện rõ "số lượng tài khoản hợp lệ được duyệt qua" và "tổng tiền tính được" ngay trước khi return giá trị.
```

## 3. Minh chứng chạy thực tế (Log Code ở Lượt Chat 3)

```text
Dưới đây là mã nguồn Java 17 chuẩn doanh nghiệp, đã vượt qua 3 vòng sàng lọc, áp dụng triệt để Stream API và Logging:

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
public class LedgerBalanceCalculator {

    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts, String targetBranch, boolean activeOnly) {
        
        // Vòng 1: Kỹ thuật Guard Clauses - Trả về sớm nếu đầu vào rỗng
        if (accounts == null || accounts.isEmpty()) {
            log.info("Danh sách tài khoản trống, tổng số dư tại chi nhánh '{}' là 0.0", targetBranch);
            return 0.0;
        }

        // Vòng 2: Áp dụng Java Stream API để lọc dữ liệu sạch sẽ, loại bỏ if-else lồng nhau
        List<Account> validAccounts = accounts.stream()
                .filter(Objects::nonNull) // Lọc các tài khoản null
                .filter(account -> targetBranch.equals(account.getBranch())) // Cùng chi nhánh
                .filter(account -> !activeOnly || "ACTIVE".equals(account.getStatus())) // Lọc trạng thái
                .filter(account -> account.getBalance() > 0) // Số dư phải dương
                .toList();

        // Tính tổng tiền bằng mapToDouble
        double totalBalance = validAccounts.stream()
                .mapToDouble(Account::getBalance)
                .sum();

        // Vòng 3: Ghi log kiểm toán nghiệp vụ rõ ràng
        log.info("Đã xử lý thành công {} tài khoản hợp lệ tại chi nhánh '{}'. Tổng số dư tính được: {}", 
                 validAccounts.size(), targetBranch, totalBalance);

        return totalBalance;
    }
}
```
```
