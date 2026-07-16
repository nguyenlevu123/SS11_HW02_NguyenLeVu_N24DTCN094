# SS11_HW02_NguyenLeVu_N24DTCN094

# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## 1. Phân tích lỗ hổng của prompt thô sơ hiện tại

Prompt thô hiện tại:

```text
Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]
```

Prompt này chưa hiệu quả vì còn nhiều lỗ hổng:

- **Thiếu vai trò rõ ràng**
  - Không yêu cầu AI đóng vai Senior Java Developer, Tech Lead hoặc Business Analyst.
  - Vì vậy AI có thể chỉ giải thích code ở mức kỹ thuật đơn giản, không diễn giải theo nghiệp vụ chiết khấu.

- **Thiếu mục tiêu cụ thể**
  - Prompt chỉ nói “giải thích hàm này làm gì” nhưng không nói rõ cần giải thích để phục vụ bảo trì, giảm regression bug hay chuẩn hóa tài liệu code.
  - AI dễ trả lời chung chung, không đủ dùng cho team đang bảo trì hệ thống.

- **Thiếu ngữ cảnh nghiệp vụ**
  - Không nói hàm `cD` đang xử lý chiết khấu trong hệ thống bán hàng/thương mại điện tử.
  - Không mô tả ý nghĩa các biến `a`, `b`, `c`.
  - Đặc biệt không cài map biến:
    - `b = 1` là Silver.
    - `b = 2` là Gold.
    - `c` là voucher freeship.

- **Thiếu ràng buộc kỹ thuật**
  - Không yêu cầu giữ nguyên logic cũ.
  - Không yêu cầu không tự ý refactor làm thay đổi hành vi.
  - Không yêu cầu Javadoc chuẩn.
  - Không yêu cầu comment inline cho các dòng phức tạp.
  - Không yêu cầu giải thích rủi ro hoặc ý nghĩa nghiệp vụ của từng nhánh điều kiện.

- **Thiếu định dạng đầu ra**
  - Không nói rõ AI cần trả về các phần nào.
  - Không yêu cầu bảng map biến.
  - Không yêu cầu code Java hoàn chỉnh.
  - Không yêu cầu đặt phần giải thích tách biệt với phần mã nguồn.

Vì vậy, prompt thô dễ làm AI sinh câu trả lời chung chung, không khớp ngôn ngữ nghiệp vụ và khó dùng lại trong tài liệu bảo trì.

---

## 2. Prompt tối ưu mới

```text
Vai trò:
Bạn là Senior Java Developer kiêm Business Analyst có kinh nghiệm đọc hiểu mã nguồn cũ, dịch ngược logic nghiệp vụ và viết Javadoc/comment phục vụ bảo trì hệ thống thương mại điện tử.

Mục tiêu:
Hãy phân tích hàm Java cũ tên cD dùng để tính toán số tiền sau chiết khấu. Nhiệm vụ của bạn là:
1. Dịch ngược logic code sang ngôn ngữ nghiệp vụ dễ hiểu.
2. Map lại ý nghĩa các biến viết tắt.
3. Sinh Javadoc chuẩn cho hàm.
4. Thêm comment inline vào các dòng logic phức tạp.
5. Giữ nguyên hành vi tính toán của code cũ, không tự ý thay đổi thuật toán.

Ngữ cảnh:
Đây là hệ thống bán hàng TechShop. Hàm cD được một developer cũ viết để tính số tiền cuối cùng sau khi áp dụng chiết khấu thành viên và voucher freeship. Code không có comment, biến đặt tên khó hiểu nên team hiện tại lo ngại regression bug nếu chỉnh sửa.

Quy ước nghiệp vụ bắt buộc:
- Biến a: tổng tiền đơn hàng ban đầu.
- Biến b: hạng thành viên.
  - b = 1 tương ứng Silver.
  - b = 2 tương ứng Gold.
  - các giá trị khác được xem là khách thường.
- Biến c: trạng thái voucher freeship.
  - c = true nghĩa là khách có voucher freeship.
  - c = false nghĩa là khách không có voucher freeship.
- Chiết khấu thành viên:
  - Silver được giảm 5%.
  - Gold được giảm 10%.
  - Khách thường không được giảm theo hạng.
- Nếu tổng tiền đơn hàng lớn hơn hoặc bằng 1,000,000 VND thì được giảm thêm 50,000 VND.
- Nếu có voucher freeship thì được trừ thêm 30,000 VND phí vận chuyển.
- Tổng mức giảm tối đa không được vượt quá 30% tổng tiền đơn hàng ban đầu.

Mã nguồn cần phân tích:

public double cD(double a, int b, boolean c) {
    double d = 0;

    if (b == 1) {
        d = a * 0.05;
    } else if (b == 2) {
        d = a * 0.10;
    }

    if (a >= 1000000) {
        d = d + 50000;
    }

    if (c) {
        d = d + 30000;
    }

    if (d > a * 0.30) {
        d = a * 0.30;
    }

    return a - d;
}

Ràng buộc:
1. Không được thay đổi logic tính toán hiện tại.
2. Không được đổi kiểu dữ liệu hoặc refactor sang BigDecimal trong bước này.
3. Chỉ được thêm Javadoc, comment inline và giải thích nghiệp vụ.
4. Nếu phát hiện rủi ro kỹ thuật như dùng double để tính tiền, hãy ghi chú trong phần nhận xét, nhưng không sửa code.
5. Javadoc phải mô tả:
   - Mục đích hàm.
   - Ý nghĩa từng tham số.
   - Giá trị trả về.
   - Các quy tắc chiết khấu.
   - Lưu ý về giới hạn tổng giảm giá tối đa 30%.
6. Comment inline phải được đặt ở các đoạn:
   - Xác định chiết khấu theo hạng thành viên.
   - Giảm thêm khi đơn hàng đạt ngưỡng 1,000,000 VND.
   - Áp dụng voucher freeship.
   - Chặn tổng giảm giá vượt quá 30%.
7. Giải thích phải viết bằng tiếng Việt, rõ ràng, đúng ngôn ngữ nghiệp vụ.

Định dạng đầu ra:
Hãy trả lời theo đúng cấu trúc sau:

1. Bảng map biến cũ sang ý nghĩa nghiệp vụ.
2. Giải thích logic nghiệp vụ của hàm theo từng bước.
3. Mã nguồn Java đã thêm Javadoc và comment inline.
4. Nhận xét rủi ro kỹ thuật còn tồn tại, nhưng không sửa code.
```

---

## 3. Kết quả đầu ra do AI sinh ra

### 3.1. Bảng map biến cũ sang ý nghĩa nghiệp vụ

| Biến cũ | Ý nghĩa nghiệp vụ | Ghi chú |
|---|---|---|
| `a` | Tổng tiền đơn hàng ban đầu | Đơn vị giả định là VND |
| `b` | Hạng thành viên của khách hàng | `1 = Silver`, `2 = Gold`, giá trị khác là khách thường |
| `c` | Trạng thái voucher freeship | `true = có voucher freeship`, `false = không có voucher freeship` |
| `d` | Tổng số tiền được giảm | Bao gồm giảm theo hạng, giảm theo ngưỡng đơn hàng và freeship |

---

### 3.2. Giải thích logic nghiệp vụ theo từng bước

- Bước 1: Khởi tạo biến `d = 0` để lưu tổng số tiền được giảm.
- Bước 2: Kiểm tra hạng thành viên:
  - Nếu `b == 1`, khách hàng là Silver và được giảm 5% tổng tiền đơn hàng.
  - Nếu `b == 2`, khách hàng là Gold và được giảm 10% tổng tiền đơn hàng.
  - Nếu không thuộc hai giá trị trên, khách hàng không được giảm theo hạng thành viên.
- Bước 3: Nếu tổng tiền đơn hàng từ 1,000,000 VND trở lên, hệ thống giảm thêm 50,000 VND.
- Bước 4: Nếu khách hàng có voucher freeship, hệ thống giảm thêm 30,000 VND.
- Bước 5: Hệ thống kiểm tra tổng giảm giá. Nếu tổng giảm giá vượt quá 30% tổng tiền ban đầu, hệ thống giới hạn mức giảm bằng đúng 30%.
- Bước 6: Hàm trả về số tiền cuối cùng khách hàng cần thanh toán:

```text
Số tiền cuối cùng = Tổng tiền ban đầu - Tổng số tiền giảm
```

---

## 4. Mã nguồn Java đã có Javadoc và comment inline

```java
public class DiscountCalculator {

    /**
     * Tính số tiền cuối cùng khách hàng cần thanh toán sau khi áp dụng các chính sách chiết khấu.
     *
     * <p>Hàm này xử lý các nhóm chiết khấu sau:</p>
     * <ul>
     *     <li>Chiết khấu theo hạng thành viên:
     *         <ul>
     *             <li>{@code b = 1}: khách hàng hạng Silver, được giảm 5% tổng tiền đơn hàng.</li>
     *             <li>{@code b = 2}: khách hàng hạng Gold, được giảm 10% tổng tiền đơn hàng.</li>
     *             <li>Các giá trị khác: khách thường, không được giảm theo hạng thành viên.</li>
     *         </ul>
     *     </li>
     *     <li>Giảm thêm 50,000 VND nếu tổng tiền đơn hàng ban đầu từ 1,000,000 VND trở lên.</li>
     *     <li>Giảm thêm 30,000 VND nếu khách hàng có voucher freeship.</li>
     *     <li>Tổng số tiền giảm không được vượt quá 30% tổng tiền đơn hàng ban đầu.</li>
     * </ul>
     *
     * @param a tổng tiền đơn hàng ban đầu, đơn vị giả định là VND
     * @param b hạng thành viên của khách hàng;
     *          {@code 1} là Silver, {@code 2} là Gold, giá trị khác là khách thường
     * @param c trạng thái voucher freeship;
     *          {@code true} nghĩa là có voucher freeship, {@code false} nghĩa là không có
     * @return số tiền cuối cùng khách hàng cần thanh toán sau khi trừ toàn bộ chiết khấu hợp lệ
     */
    public double cD(double a, int b, boolean c) {
        double d = 0;

        // Áp dụng chiết khấu theo hạng thành viên:
        // Silver được giảm 5%, Gold được giảm 10%, khách thường không được giảm theo hạng.
        if (b == 1) {
            d = a * 0.05;
        } else if (b == 2) {
            d = a * 0.10;
        }

        // Nếu tổng tiền đơn hàng đạt ngưỡng từ 1,000,000 VND trở lên,
        // khách hàng được giảm thêm 50,000 VND.
        if (a >= 1000000) {
            d = d + 50000;
        }

        // Nếu khách hàng có voucher freeship,
        // hệ thống quy đổi voucher thành khoản giảm 30,000 VND.
        if (c) {
            d = d + 30000;
        }

        // Chặn tổng tiền giảm vượt quá 30% tổng tiền đơn hàng ban đầu
        // để tránh giảm giá quá mức so với chính sách kinh doanh.
        if (d > a * 0.30) {
            d = a * 0.30;
        }

        // Trả về số tiền cuối cùng khách hàng cần thanh toán.
        return a - d;
    }
}
```

---

## 5. Nhận xét rủi ro kỹ thuật còn tồn tại

- Hàm vẫn sử dụng tên `cD`, đây là tên chưa rõ nghĩa. Trong tương lai có thể đổi thành `calculateDiscountedAmount` hoặc `calculateFinalAmountAfterDiscount`.
- Các biến `a`, `b`, `c`, `d` vẫn chưa rõ nghĩa. Trong giai đoạn refactor tiếp theo có thể đổi thành:
  - `a` → `originalOrderAmount`
  - `b` → `membershipLevel`
  - `c` → `hasFreeShippingVoucher`
  - `d` → `totalDiscount`
- Hàm đang dùng `double` để tính tiền. Trong hệ thống thực tế nên dùng `BigDecimal` để tránh sai số tiền tệ.
- Các số như `0.05`, `0.10`, `50000`, `30000`, `0.30` đang bị hardcode. Nên tách thành hằng số hoặc cấu hình để dễ bảo trì.
- Hàm chưa kiểm tra trường hợp tổng tiền âm hoặc bằng 0. Nếu dùng trong Production, cần bổ sung validation đầu vào.
- Hiện tại prompt yêu cầu không thay đổi logic nên AI chỉ thêm Javadoc và comment, chưa refactor code để tránh regression bug.

---

## 6. Kết luận

Prompt tối ưu cần có đủ 5 thành phần: Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc và Định dạng. Với bài toán đọc hiểu code cũ, prompt không chỉ yêu cầu “giải thích code” mà phải ép AI map biến kỹ thuật sang nghiệp vụ thật của hệ thống.

Việc bổ sung map biến `b = 1` là Silver, `b = 2` là Gold và `c` là voucher freeship giúp AI giải thích đúng ngữ cảnh chiết khấu, sinh Javadoc rõ ràng và tạo comment inline có giá trị bảo trì.
