# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## Mục tiêu

Phân tích hạn chế của Prompt hiện tại, thiết kế Prompt tối ưu theo cấu trúc 5 thành phần và sử dụng AI để sinh Javadoc, comment cũng như giải thích logic nghiệp vụ của đoạn mã nguồn.

---

# Phần 1. Phân tích lỗ hổng của Prompt cũ

Prompt cũ:

```text
Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]
```

### Lỗ hổng của Prompt

- Không xác định vai trò (Role) của AI nên AI không biết phải trả lời dưới góc nhìn của Developer hay Business Analyst.
- Không nêu rõ mục tiêu cần đạt được, chỉ yêu cầu giải thích chung chung.
- Thiếu ngữ cảnh nghiệp vụ của dự án nên AI không hiểu ý nghĩa thực tế của các biến.
- Không cung cấp quy ước ánh xạ dữ liệu nghiệp vụ như:
  - b = 1 tương ứng khách hàng Silver.
  - b = 2 tương ứng khách hàng Gold.
  - c là mã Voucher Freeship.
- Không yêu cầu sinh Javadoc theo chuẩn Java.
- Không yêu cầu bổ sung comment inline cho các đoạn logic phức tạp.
- Không quy định định dạng đầu ra nên AI có thể trả lời dài dòng hoặc thiếu phần mã nguồn hoàn chỉnh.

---

## Lần chạy 1

### Prompt gửi cho AI

```text
Bạn là Senior Java Developer kiêm Software Architect với hơn 10 năm kinh nghiệm bảo trì các hệ thống Java Enterprise.

## Vai trò (Role)

Bạn chịu trách nhiệm phân tích mã nguồn cũ, giải thích nghiệp vụ và chuẩn hóa tài liệu mã nguồn để phục vụ bảo trì.

## Mục tiêu (Objective)

Hãy đọc đoạn mã Java dưới đây và thực hiện các nhiệm vụ sau:

1. Phân tích logic của hàm.
2. Đổi tên các biến nếu cần để dễ hiểu hơn.
3. Giải thích ý nghĩa nghiệp vụ của từng biến.
4. Sinh Javadoc chuẩn cho class và method.
5. Thêm comment inline cho các đoạn logic quan trọng.
6. Giải thích ngắn gọn mục đích của thuật toán.

## Ngữ cảnh (Context)

Đây là module tính toán chiết khấu của hệ thống thương mại điện tử Shop AI.

Ý nghĩa các biến nghiệp vụ:

- b = 1 → Khách hàng Silver.
- b = 2 → Khách hàng Gold.
- c → Voucher Freeship.

Đây là đoạn code cần phân tích:

public double cD(double a, int b, boolean c){
    double d = a;

    if(b == 1){
        d = d * 0.95;
    }

    if(b == 2){
        d = d * 0.90;
    }

    if(c){
        d = d - 30000;
    }

    return d;
}

## Ràng buộc (Constraints)

- Không thay đổi logic xử lý.
- Javadoc phải theo chuẩn Java.
- Comment phải giải thích theo ngôn ngữ nghiệp vụ.
- Các comment chỉ đặt tại các dòng có logic quan trọng.
- Không giải thích lan man.

## Định dạng (Output Format)

Trả về:

1. Giải thích ngắn gọn logic.
2. Mã nguồn Java đã có Javadoc.
3. Comment inline.
4. Chỉ sử dụng một Java code block.
```

### AI Response (Phản hồi của AI)

```java
/**
 * Thực hiện tính giá cuối cùng của đơn hàng sau khi áp dụng
 * chiết khấu theo hạng thành viên và Voucher Freeship.
 *
 * <p>Quy tắc nghiệp vụ:
 * <ul>
 *     <li>Silver (b = 1): Giảm 5% giá trị đơn hàng.</li>
 *     <li>Gold (b = 2): Giảm 10% giá trị đơn hàng.</li>
 *     <li>Nếu có Voucher Freeship thì giảm thêm 30.000 VNĐ.</li>
 * </ul>
 *
 * @param orderAmount Giá trị đơn hàng ban đầu.
 * @param memberLevel Cấp độ thành viên (1 = Silver, 2 = Gold).
 * @param hasFreeShipVoucher Người dùng có Voucher Freeship hay không.
 * @return Giá trị cuối cùng sau khi áp dụng khuyến mãi.
 */
public double calculateDiscount(double orderAmount,
                                int memberLevel,
                                boolean hasFreeShipVoucher) {

    // Khởi tạo giá trị đơn hàng sẽ được tính toán
    double finalAmount = orderAmount;

    // Thành viên Silver được giảm 5%
    if (memberLevel == 1) {
        finalAmount = finalAmount * 0.95;
    }

    // Thành viên Gold được giảm 10%
    if (memberLevel == 2) {
        finalAmount = finalAmount * 0.90;
    }

    // Nếu có Voucher Freeship thì giảm thêm 30.000 VNĐ
    if (hasFreeShipVoucher) {
        finalAmount = finalAmount - 30000;
    }

    return finalAmount;
}
```

### Giải thích logic do AI sinh ra

```text
Hàm calculateDiscount() dùng để tính giá trị cuối cùng của đơn hàng.

Quy trình xử lý:

1. Nhận giá trị đơn hàng ban đầu.
2. Kiểm tra hạng thành viên.
3. Nếu khách hàng là Silver thì giảm 5%.
4. Nếu khách hàng là Gold thì giảm 10%.
5. Nếu khách hàng có Voucher Freeship thì giảm thêm 30.000 VNĐ.
6. Trả về số tiền cuối cùng sau khi áp dụng toàn bộ chương trình khuyến mãi.

Việc bổ sung Javadoc và comment inline giúp lập trình viên dễ hiểu logic nghiệp vụ, giảm nguy cơ phát sinh Regression Bug khi bảo trì hoặc mở rộng chức năng trong tương lai.
```

---

# Kết luận

Prompt mới đã đáp ứng đầy đủ cấu trúc 5 thành phần:

- Vai trò (Role)
- Mục tiêu (Objective)
- Ngữ cảnh (Context)
- Ràng buộc (Constraints)
- Định dạng đầu ra (Output Format)

Ngoài ra, Prompt đã cung cấp đầy đủ ngữ cảnh nghiệp vụ (Silver, Gold, Voucher Freeship), giúp AI sinh ra Javadoc và comment đúng với nghiệp vụ của dự án, từ đó hỗ trợ quá trình bảo trì và nâng cấp mã nguồn hiệu quả hơn.