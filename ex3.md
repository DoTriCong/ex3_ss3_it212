# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

## Phân tích lý do thất bại của prompt thô
Prompt mẫu: *"Code này có chạy được không?"* quá chung chung, chỉ tập trung vào cú pháp và khả năng biên dịch.  
- **Không có Role:** AI không được yêu cầu đóng vai trò kiểm thử, nên chỉ kiểm tra cú pháp.  
- **Không có Goal rõ ràng:** Mục tiêu chỉ là “chạy được hay không”, bỏ qua kiểm tra logic.  
- **Thiếu Context:** Không nêu tình huống đầu vào rỗng hoặc null.  
- **Thiếu Constraint:** Không yêu cầu AI tìm lỗi biên hoặc ngoại lệ.  
- **Thiếu Format:** Không yêu cầu AI đưa ra mã sửa lỗi hoặc test case.  

→ Hệ quả: AI trả lời rằng code chạy bình thường, bỏ qua lỗi logic chia cho 0 (ArithmeticException) và NullPointerException.

---

## Prompt tối ưu mới
"Hãy đóng vai là một **Chuyên gia Kiểm thử (QA/Tester)** sắc bén. Nhiệm vụ của bạn là:  
1. Phân tích đoạn code Java dưới đây để tìm ra các trường hợp biên có thể làm sập chương trình (ví dụ: danh sách null, danh sách trống).  
2. Chỉ ra lỗi logic tiềm ẩn.  
3. Sinh mã nguồn Java đã sửa lỗi hoàn chỉnh cho lớp `AverageCalculator`.  
4. Viết thêm JUnit test case để kiểm thử các trường hợp biên đó.  

Code cần kiểm tra:
```java
public class AverageCalculator {
    public static double calculateAverage(List<Integer> numbers) {
        int sum = 0;
        for (int num : numbers) {
            sum += num;
        }
        return (double) sum / numbers.size();
    }
}
```"

---

## Mã nguồn Java đã sửa lỗi + JUnit Test Case

```java
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {
        if (numbers == null) {
            throw new IllegalArgumentException("Danh sách không được null");
        }
        if (numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách không được rỗng");
        }

        int sum = 0;
        for (int num : numbers) {
            sum += num;
        }
        return (double) sum / numbers.size();
    }
}
