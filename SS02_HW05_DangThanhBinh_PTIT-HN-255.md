# BÀI 5: SÁNG TẠO (THIẾT KẾ QUY TRÌNH & PROMPT KIỂM CHỨNG ĐẦU RA - AI VERIFIER)

# 1. Bối cảnh và ý đồ thiết kế

Trong phát triển phần mềm thực tế, AI có thể hỗ trợ sinh mã nguồn rất nhanh nhưng vẫn có nguy cơ tạo ra các lỗi logic tiềm ẩn. Vì vậy, thay vì chỉ sử dụng một AI để sinh code rồi đưa vào sử dụng ngay, quy trình an toàn hơn là áp dụng mô hình:

**AI Generator → AI Auditor → Final Code**

Mục tiêu của quy trình này là:

- Bước 1: AI đóng vai trò lập trình viên sinh mã nguồn.
- Bước 2: AI đóng vai trò kiểm toán viên độc lập để phản biện và tìm lỗi.
- Sau khi phát hiện lỗi, tiến hành chỉnh sửa để tạo ra phiên bản cuối cùng đáng tin cậy hơn.

Đây là mô hình phổ biến trong các hệ thống AI hiện đại nhằm giảm thiểu lỗi logic và tăng chất lượng phần mềm.

---

# 2. Bước 1 - Prompt sinh mã nguồn (Code Generation Prompt)

```text
Bạn là một Senior Java Developer.

Hãy viết lớp TicketValidator bằng Java để kiểm tra tính hợp lệ của mã vé xe khách GreenBus.

Quy tắc:

1. Mã vé không được null.
2. Mã vé không được rỗng hoặc chỉ chứa khoảng trắng.
3. Mã vé phải có định dạng:

BUS-XX-YYMMDD

Trong đó:

- BUS là tiền tố cố định.
- XX là đúng 2 ký tự chữ in hoa A-Z.
- YYMMDD là ngày đi xe.

Ví dụ:

BUS-HN-260615
BUS-SG-260801

4. Phải kiểm tra ngày hợp lệ:
- Không được có tháng > 12.
- Không được có ngày > số ngày thực tế của tháng.
- Phải xử lý năm nhuận.

5. Ngày đi xe phải lớn hơn hoặc bằng ngày hiện tại.

6. Không được gây NullPointerException.

7. Trả về:
- true nếu hợp lệ.
- false nếu không hợp lệ.

8. Viết đầy đủ:
- class TicketValidator
- phương thức validateTicketCode()
- hàm main() minh họa sử dụng.

9. Chú thích rõ từng bước xử lý.
```

---

# 3. Bước 2 - Prompt kiểm chứng độc lập (AI Auditing Prompt)

```text
Bạn là một Software Architect và Security Auditor độc lập.

Nhiệm vụ của bạn KHÔNG PHẢI viết lại code ngay lập tức.

Hãy phân tích và phản biện mã nguồn Java được cung cấp.

Kiểm tra các nhóm lỗi sau:

1. NullPointerException
2. Sai định dạng Regex
3. Lỗi xử lý ngày tháng
4. Lỗi năm nhuận
5. Lỗi chuyển giao năm mới
6. Lỗi so sánh ngày hiện tại
7. Lỗi múi giờ hệ thống
8. Lỗi khi người dùng nhập dữ liệu bất thường
9. Lỗi bảo trì trong tương lai
10. Vi phạm Java Best Practices

Yêu cầu:

- Liệt kê từng lỗi phát hiện được.
- Đánh giá mức độ nghiêm trọng.
- Đưa ví dụ đầu vào gây lỗi.
- Đề xuất cách sửa.
- Nếu không phát hiện lỗi hãy giải thích lý do.

Sau đó tạo phiên bản TicketValidator tối ưu hơn sử dụng thư viện java.time.LocalDate thay vì tự xử lý ngày tháng thủ công.
```

---

# 4. Minh chứng thực tế

## 4.1. Hội thoại Bước 1 (AI sinh mã nguồn lần đầu)

### Prompt

```text
(Hoàn toàn giống Prompt ở Bước 1)
```

### Kết quả AI sinh ra

```java
import java.util.regex.Pattern;
import java.util.Calendar;

public class TicketValidator {

    private static final Pattern PATTERN =
            Pattern.compile("^BUS-[A-Z]{2}-\\d{6}$");

    public static boolean validateTicketCode(String code) {

        if(code == null || code.trim().isEmpty()) {
            return false;
        }

        if(!PATTERN.matcher(code).matches()) {
            return false;
        }

        String datePart = code.substring(7);

        int year = Integer.parseInt(datePart.substring(0,2));
        int month = Integer.parseInt(datePart.substring(2,4));
        int day = Integer.parseInt(datePart.substring(4,6));

        if(month < 1 || month > 12) {
            return false;
        }

        if(day < 1 || day > 31) {
            return false;
        }

        return true;
    }

    public static void main(String[] args) {
        System.out.println(
            validateTicketCode("BUS-HN-260615")
        );
    }
}
```

---

## 4.2. Hội thoại Bước 2 (AI Auditor phản biện)

### Prompt

```text
(Hoàn toàn giống Prompt ở Bước 2)
```

### Kết quả kiểm duyệt

#### Lỗi 1 - Không kiểm tra ngày thực tế

Ví dụ:

```text
BUS-HN-261332
```

Tháng 13 vẫn có thể đi qua một số bước xử lý sai.

---

#### Lỗi 2 - Không kiểm tra tháng có bao nhiêu ngày

Ví dụ:

```text
BUS-HN-260231
```

31/02 không tồn tại nhưng vẫn có thể được coi là hợp lệ.

---

#### Lỗi 3 - Không xử lý năm nhuận

Ví dụ:

```text
BUS-HN-240229
```

hoặc

```text
BUS-HN-250229
```

Không phân biệt được năm nhuận và năm không nhuận.

---

#### Lỗi 4 - Không kiểm tra ngày trong quá khứ

Ví dụ:

```text
BUS-HN-250101
```

Nếu ngày hiện tại là năm 2026 thì vé này phải bị từ chối.

---

#### Lỗi 5 - Xử lý ngày thủ công khó bảo trì

Việc tự cắt chuỗi và tự tính toán ngày tháng dễ phát sinh lỗi trong tương lai.

Khuyến nghị:

```text
Sử dụng java.time.LocalDate
DateTimeFormatter
ResolverStyle.STRICT
```

---

# 5. Mã nguồn cuối cùng sau kiểm duyệt

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.format.ResolverStyle;
import java.util.regex.Pattern;

public class TicketValidator {

    private static final Pattern PATTERN =
            Pattern.compile("^BUS-[A-Z]{2}-\\d{6}$");

    private static final DateTimeFormatter FORMATTER =
            DateTimeFormatter.ofPattern("uuMMdd")
                             .withResolverStyle(
                                     ResolverStyle.STRICT);

    public static boolean validateTicketCode(String code) {

        if (code == null || code.trim().isEmpty()) {
            return false;
        }

        if (!PATTERN.matcher(code).matches()) {
            return false;
        }

        String datePart = code.substring(7);

        try {

            LocalDate travelDate =
                    LocalDate.parse(datePart, FORMATTER);

            LocalDate today = LocalDate.now();

            return !travelDate.isBefore(today);

        } catch (DateTimeParseException e) {
            return false;
        }
    }

    public static void main(String[] args) {

        System.out.println(
                validateTicketCode("BUS-HN-260615")
        );

        System.out.println(
                validateTicketCode("BUS-HN-261332")
        );

        System.out.println(
                validateTicketCode("BUS-SG-260231")
        );

        System.out.println(
                validateTicketCode(null)
        );
    }
}
```

---

# 6. Kết luận

Quy trình hai bước:

```text
AI Generator
        ↓
AI Auditor
        ↓
Final Verified Code
```

giúp phát hiện sớm các lỗi logic mà AI sinh mã nguồn ban đầu có thể bỏ sót. Việc tách riêng vai trò "người tạo" và "người kiểm toán" giúp nâng cao độ tin cậy, chất lượng và khả năng bảo trì của phần mềm. Đây là một kỹ thuật AI Verification đang được áp dụng rộng rãi trong phát triển phần mềm hiện đại.
