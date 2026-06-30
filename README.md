# Session 11 - Bài 2: Tối ưu prompt sinh Docstring và giải thích logic

## 1. Phân tích lỗ hổng của prompt cũ

Prompt cũ là:

```text
Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]
```

Các lỗ hổng chính:

- Không cung cấp vai trò cho AI, nên AI có thể giải thích theo hướng chung chung thay vì theo chuẩn bảo trì code Java.
- Không nêu ngữ cảnh nghiệp vụ của dự án, khiến AI khó hiểu các biến như `b` và `c` đại diện cho hạng thành viên hoặc voucher freeship.
- Không cung cấp mapping bắt buộc giữa biến và nghiệp vụ, ví dụ `b = 1` là Silver, `b = 2` là Gold, `c` là voucher freeship.
- Không yêu cầu Javadoc chuẩn, nên kết quả có thể chỉ là vài dòng comment ngắn.
- Không có ràng buộc giữ nguyên logic cũ, dễ khiến AI tự ý refactor làm thay đổi hành vi.
- Không có định dạng đầu ra, nên AI có thể trộn giải thích và code, gây khó dùng trong dự án.

## 2. Prompt tối ưu mới

```text
Vai trò:
Bạn là Senior Java Developer phụ trách bảo trì hệ thống TechShop và có kinh nghiệm viết Javadoc cho code legacy.

Mục tiêu:
Hãy đọc hàm Java legacy tên cD, giải thích logic nghiệp vụ, sau đó sinh lại mã nguồn có Javadoc chuẩn và comment inline cho các dòng xử lý phức tạp.

Ngữ cảnh:
Đây là hàm tính số tiền cuối cùng sau chiết khấu cho đơn hàng. Developer cũ đặt tên biến khó hiểu:
- a là tổng tiền đơn hàng trước chiết khấu.
- b là hạng thành viên: b = 1 là Silver, b = 2 là Gold, các giá trị khác là khách thường.
- c là trạng thái có sử dụng voucher freeship hay không.

Đoạn code cần phân tích:
public double cD(double a, int b, boolean c) {
    double d = 0;
    if (b == 1) {
        d = 0.05;
    } else if (b == 2) {
        d = 0.10;
    }
    if (a > 1000000) {
        d += 0.03;
    }
    double e = a * (1 - d);
    if (c) {
        e -= 30000;
    }
    return e < 0 ? 0 : e;
}

Ràng buộc:
- Không thay đổi hành vi tính toán của hàm.
- Giữ lại tên hàm cD vì hệ thống cũ đang gọi trực tiếp.
- Có thể thêm hằng số để comment dễ hiểu hơn nếu không làm đổi logic.
- Bắt buộc có Javadoc mô tả mục đích hàm, tham số, giá trị trả về và ý nghĩa nghiệp vụ.
- Bắt buộc có comment inline ở các đoạn: xác định hạng thành viên, cộng chiết khấu đơn hàng lớn, áp dụng voucher freeship và chặn kết quả âm.
- Sau phần code, giải thích ngắn gọn mapping biến sang nghiệp vụ.

Định dạng đầu ra:
1. Trả về mã nguồn Java trong code block.
2. Sau code block, trả về phần "Giải thích nghiệp vụ" dạng bullet points.
```

## 3. Kết quả AI sinh ra

```java
public class DiscountCalculator {

    private static final int MEMBERSHIP_SILVER = 1;
    private static final int MEMBERSHIP_GOLD = 2;
    private static final double SILVER_DISCOUNT_RATE = 0.05;
    private static final double GOLD_DISCOUNT_RATE = 0.10;
    private static final double LARGE_ORDER_THRESHOLD = 1_000_000;
    private static final double LARGE_ORDER_EXTRA_DISCOUNT_RATE = 0.03;
    private static final double FREESHIP_VOUCHER_VALUE = 30_000;

    /**
     * Calculates the final payable amount after applying membership discount,
     * large-order discount, and freeship voucher value.
     *
     * <p>Business meaning of legacy parameters:</p>
     * <ul>
     *     <li>{@code a}: original order amount before discount.</li>
     *     <li>{@code b}: membership level, where {@code 1} means Silver and {@code 2} means Gold.</li>
     *     <li>{@code c}: whether the customer uses a freeship voucher.</li>
     * </ul>
     *
     * @param a original order amount before discount
     * @param b membership level; 1 is Silver, 2 is Gold, other values are treated as normal customer
     * @param c true if the customer applies a freeship voucher; otherwise false
     * @return final payable amount, never less than 0
     */
    public double cD(double a, int b, boolean c) {
        double d = 0;

        // Apply membership discount based on the legacy membership code.
        if (b == MEMBERSHIP_SILVER) {
            d = SILVER_DISCOUNT_RATE;
        } else if (b == MEMBERSHIP_GOLD) {
            d = GOLD_DISCOUNT_RATE;
        }

        // Add an extra discount for large orders above 1,000,000 VND.
        if (a > LARGE_ORDER_THRESHOLD) {
            d += LARGE_ORDER_EXTRA_DISCOUNT_RATE;
        }

        double e = a * (1 - d);

        // Subtract the freeship voucher value when the customer applies the voucher.
        if (c) {
            e -= FREESHIP_VOUCHER_VALUE;
        }

        // Prevent the final payable amount from becoming negative.
        return e < 0 ? 0 : e;
    }
}
```

## 4. Giải thích nghiệp vụ

- `a` là tổng tiền đơn hàng trước khi áp dụng chiết khấu.
- `b = 1` nghĩa là khách hàng hạng Silver và được giảm 5%.
- `b = 2` nghĩa là khách hàng hạng Gold và được giảm 10%.
- Nếu `b` khác 1 và 2 thì khách hàng được xem là khách thường, không có chiết khấu thành viên.
- Nếu đơn hàng lớn hơn 1.000.000 VNĐ, hệ thống cộng thêm 3% chiết khấu.
- `c = true` nghĩa là khách hàng dùng voucher freeship, nên số tiền cuối cùng được trừ thêm 30.000 VNĐ.
- Dòng `return e < 0 ? 0 : e;` bảo đảm số tiền thanh toán cuối cùng không bị âm.
