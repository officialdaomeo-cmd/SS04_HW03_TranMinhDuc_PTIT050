# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

## 1. Đoạn phân tích lý do prompt thô dễ bỏ sót lỗi
Prompt chung chung như *"Mã này bị lỗi gì?"* cực kỳ dễ khiến AI bỏ sót lỗi logic biên trong đoạn mã nguồn này vì những lý do sau:

1.  **Cú pháp hoàn toàn hợp lệ (Syntactically Correct)**: Mã nguồn của class `DuplicateFinder` không vi phạm bất kỳ quy tắc cú pháp nào của ngôn ngữ Java, không có lỗi thời gian biên dịch (compile-time error), cũng không sử dụng sai các API. Do đó, các mô hình AI nếu chỉ phân tích tĩnh cấu trúc mã nguồn sẽ dễ dàng đánh giá mã này là "an toàn".
2.  **Thiếu điểm tựa kiểm thử (Test Cases)**: Nếu không có một ca kiểm thử cụ thể (Test Case), AI sẽ phải tự suy diễn mục đích của người viết và chạy thử "khô" (dry-run) trong đầu. AI thường giả định rằng luồng chạy (control flow) được viết bởi con người là đúng hướng và chỉ tập trung tìm lỗi runtime (như `NullPointerException`, `IndexOutOfBoundsException`).
3.  **Lỗi logic ngữ nghĩa ẩn (Semantic Error)**: Vòng lặp bên trong bắt đầu từ `j = i` thay vì `j = i + 1`. Tại lượt chạy đầu tiên (`i = 0`, `j = 0`), biểu thức so sánh `arr[0] == arr[0]` luôn luôn đúng. Hàm lập tức trả về `arr[0]` và thoát ra. Do lỗi này nằm ở tư duy thuật toán rẽ nhánh chứ không nằm ở cú pháp, AI cần một ngữ cảnh lỗi (như đầu ra sai của một mảng cụ thể) để kích hoạt khả năng phân tích logic từng bước (Chain of Thought).

---

## 2. Nội dung Prompt tối ưu mới thiết kế
Dưới đây là prompt tối ưu áp dụng cấu trúc 5 thành phần kết hợp ca kiểm thử lỗi thực tế:

```text
Hãy đóng vai trò là một Chuyên gia Kiểm toán Mã nguồn (Code Auditor). Tôi có một hàm Java tìm phần tử trùng lặp đầu tiên trong mảng, nhưng nó đang chạy sai logic nghiêm trọng.

Dưới đây là mã nguồn lỗi:
public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}

Ca thử nghiệm thực tế (Bug Case):
Khi truyền vào mảng arr = {1, 2, 3, 4} (mảng hoàn toàn không có phần tử trùng lặp), hàm vẫn lập tức trả về giá trị là 1 (tức arr[0]) thay vì trả về null.

Nhiệm vụ của bạn:
1. Chỉ ra điểm bất hợp lý trong logic vòng lặp của đoạn mã trên dẫn đến bug này. Giải thích cơ chế chạy từng bước của vòng lặp i và j khiến nó luôn trả về phần tử đầu tiên.
2. Tái cấu trúc (refactor) lại hàm này. Sử dụng cấu trúc dữ liệu HashSet để lưu trữ các phần tử đã duyệt qua nhằm tối ưu hóa hiệu năng thời gian từ O(N^2) xuống O(N).
3. Đảm bảo giữ nguyên kiểu trả về Integer (trả về null nếu không tìm thấy phần tử trùng lặp). Cung cấp mã nguồn Java đã sửa hoàn chỉnh và giải thích ngắn gọn.
```

---

## 3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet do AI sinh ra
Dưới đây là mã nguồn Java tối ưu sử dụng `HashSet` để tìm phần tử trùng lặp đầu tiên với độ phức tạp $O(N)$:

```java
import java.util.HashSet;
import java.util.Set;

/**
 * Lớp tìm kiếm phần tử trùng lặp đầu tiên trong mảng.
 * Đã sửa lỗi logic vòng lặp và tối ưu hóa hiệu năng bằng cấu trúc dữ liệu Set.
 */
public class DuplicateFinder {

    /**
     * Tìm phần tử trùng lặp đầu tiên xuất hiện trong mảng.
     * Độ phức tạp thời gian: O(N) vì chỉ cần duyệt qua mảng 1 lần.
     * Độ phức tạp không gian: O(N) để lưu trữ các phần tử trong HashSet.
     *
     * @param arr mảng số nguyên đầu vào
     * @return phần tử trùng lặp đầu tiên được phát hiện, hoặc null nếu không có trùng lặp
     */
    public static Integer findDuplicate(int[] arr) {
        // Kiểm tra điều kiện biên để tránh NullPointerException hoặc mảng rỗng
        if (arr == null || arr.length == 0) {
            return null;
        }

        // Sử dụng HashSet để lưu trữ các phần tử duy nhất đã duyệt qua
        Set<Integer> seenNumbers = new HashSet<>();

        for (int num : arr) {
            // Nếu phần tử đã tồn tại trong Set, nghĩa là đây là phần tử trùng lặp đầu tiên xuất hiện
            if (seenNumbers.contains(num)) {
                return num;
            }
            // Nếu chưa tồn tại, thêm phần tử đó vào Set để theo dõi ở các lượt duyệt sau
            seenNumbers.add(num);
        }

        // Trả về null nếu đi qua hết mảng mà không phát hiện phần tử trùng lặp nào
        return null;
    }
}
```

### So sánh hiệu năng và giải pháp:
1.  **Sửa lỗi logic**: Việc loại bỏ hoàn toàn cấu trúc hai vòng lặp lồng nhau lạm dụng chỉ số `i` và `j` đã triệt tiêu hoàn toàn lỗi tự so sánh phần tử với chính nó.
2.  **Tối ưu độ phức tạp thời gian ($O(N)$)**:
    *   *Thuật toán cũ*: Duyệt hai vòng lặp lồng nhau mất chi phí tệ nhất là $O(N^2)$ phép so sánh.
    *   *Thuật toán mới*: Chỉ duyệt qua mảng đúng một lần ($N$ phần tử). Với mỗi phần tử, thao tác `.contains()` và `.add()` của `HashSet` có độ phức tạp trung bình là $O(1)$. Do đó tổng thời gian thực thi giảm xuống $O(N)$, giúp chương trình chạy mượt mà ngay cả khi mảng có hàng triệu phần tử.
