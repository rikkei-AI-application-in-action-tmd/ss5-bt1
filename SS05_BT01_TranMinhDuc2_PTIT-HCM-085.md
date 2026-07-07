# Bài 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

## Đáp án lựa chọn
**Phương án B**

## Phân tích lý do chọn phương án B
Phương án B là prompt tối ưu nhất vì nó tuân thủ cấu trúc của một Prompt chuyên nghiệp và áp dụng hiệu quả kỹ thuật Chain-of-thought (CoT):

1. **Role (Vai trò):** "Java Developer chuyên nghiệp kiêm chuyên gia tài chính" giúp AI định hình văn phong và hiểu rõ cả ngữ cảnh kỹ thuật lẫn nghiệp vụ.
2. **Context & Constraints (Ngữ cảnh & Ràng buộc):** Cung cấp rõ ràng yêu cầu sử dụng Java 17 và `BigDecimal` (để tránh sai số làm tròn tiền tệ – một lỗi cực kỳ phổ biến nếu dùng `double`/`float`). Đồng thời, prompt cung cấp bảng tham chiếu thuế cụ thể (các bậc và tỷ lệ) giúp AI không bị ảo giác sinh ra các mức thuế sai.
3. **Chain-of-thought (CoT - Suy luận theo các bước):** Yêu cầu AI "Đừng viết code ngay. Hãy phân tích và suy luận từng bước..." là cốt lõi của CoT. Nhờ việc bị ép buộc phải:
   - Phân tích khoản giảm trừ (bản thân 11M, người phụ thuộc 4.4M, bảo hiểm 10.5%)
   - Liệt kê công thức tính thuế cho từng bậc
   - *Dry-run* (chạy thử bằng tay) với ví dụ cụ thể (30M, 1 người phụ thuộc, không bảo hiểm)
   AI sẽ tự kiểm tra lại logic tính toán của chính nó (self-correction) trước khi bắt tay vào viết code. Điều này ngăn ngừa triệt để các lỗi logic ranh giới (boundary conditions) rất hay xảy ra trong bài toán bậc thang.
4. **Format/Output:** Cuối cùng mới "sinh ra mã nguồn Java hoàn chỉnh", đảm bảo mã nguồn dựa trên nền tảng logic đã được kiểm chứng ở các bước trước.

## Phân tích lý do loại trừ các phương án còn lại
- **Phương án A (Zero-shot):**
  - **Nhược điểm:** Quá chung chung (zero-shot), thiếu ngữ cảnh, không quy định kiểu dữ liệu chuyên biệt cho tiền tệ, không cung cấp biểu thuế để tham chiếu.
  - **Nguy cơ lỗi:** AI có thể sử dụng kiểu `double` gây sai số tính toán tài chính; tự "bịa" ra biểu thuế không chính xác (hallucination); hoặc viết ra cấu trúc rẽ nhánh `if-else` dễ sai sót ở các mốc ranh giới.
- **Phương án C:**
  - **Nhược điểm:** Mặc dù có Role và chỉ định kỹ thuật (Stream API), nhưng việc dùng Stream API cho bài toán tính thuế của một biến số duy nhất là **sai mục đích (over-engineering)**. Stream API sinh ra để xử lý song song các Collection dữ liệu, không phải để tính các điều kiện rẽ nhánh tuần tự.
  - **Nguy cơ lỗi:** Khiến mã nguồn phức tạp không cần thiết, làm giảm tính dễ đọc (maintainability). Hơn nữa, phương án này bỏ quên yêu cầu sống còn về độ chính xác (BigDecimal).

## Mã nguồn Java hoàn chỉnh (Sinh từ Prompt B)

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION = new BigDecimal("4400000");
    
    // Các bậc thuế lũy tiến: {Giới hạn dưới, Giới hạn trên, Thuế suất}
    // Giới hạn trên là null tương đương với "trên mức giới hạn dưới"
    private static final BigDecimal[][] TAX_BRACKETS = {
            {BigDecimal.ZERO, new BigDecimal("5000000"), new BigDecimal("0.05")},
            {new BigDecimal("5000000"), new BigDecimal("10000000"), new BigDecimal("0.10")},
            {new BigDecimal("10000000"), new BigDecimal("18000000"), new BigDecimal("0.15")},
            {new BigDecimal("18000000"), new BigDecimal("32000000"), new BigDecimal("0.20")},
            {new BigDecimal("32000000"), new BigDecimal("52000000"), new BigDecimal("0.25")},
            {new BigDecimal("52000000"), new BigDecimal("80000000"), new BigDecimal("0.30")},
            {new BigDecimal("80000000"), null, new BigDecimal("0.35")} 
    };

    /**
     * Tính thuế TNCN lũy tiến
     * @param totalIncome Tổng thu nhập
     * @param dependents Số người phụ thuộc
     * @param insuranceAmount Số tiền bảo hiểm bắt buộc đã nộp (VD: 0 nếu không đóng)
     * @return Số tiền thuế phải nộp
     */
    public static BigDecimal calculateTax(BigDecimal totalIncome, int dependents, BigDecimal insuranceAmount) {
        if (totalIncome == null || totalIncome.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Tổng thu nhập không hợp lệ");
        }

        // 1. Tính tổng giảm trừ người phụ thuộc
        BigDecimal totalDependentDeduction = DEPENDENT_DEDUCTION.multiply(new BigDecimal(dependents));

        // 2. Tính thu nhập chịu thuế = Tổng thu nhập - Bản thân - NPT - Bảo hiểm
        BigDecimal taxableIncome = totalIncome
                .subtract(PERSONAL_DEDUCTION)
                .subtract(totalDependentDeduction)
                .subtract(insuranceAmount);

        // Nếu thu nhập chịu thuế <= 0, không phải nộp thuế
        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        // 3. Tính thuế lũy tiến từng phần
        BigDecimal totalTax = BigDecimal.ZERO;
        
        for (BigDecimal[] bracket : TAX_BRACKETS) {
            BigDecimal lowerBound = bracket[0];
            BigDecimal upperBound = bracket[1];
            BigDecimal taxRate = bracket[2];

            // Nếu thu nhập chịu thuế vượt qua giới hạn dưới của bậc này
            if (taxableIncome.compareTo(lowerBound) > 0) {
                BigDecimal incomeInThisBracket;
                
                // Nếu chưa vượt quá giới hạn trên, hoặc đây là bậc cao nhất
                if (upperBound == null || taxableIncome.compareTo(upperBound) <= 0) {
                    incomeInThisBracket = taxableIncome.subtract(lowerBound);
                } else {
                    // Nếu vượt quá giới hạn trên, lấy full phần của bậc này
                    incomeInThisBracket = upperBound.subtract(lowerBound);
                }
                
                BigDecimal taxForThisBracket = incomeInThisBracket.multiply(taxRate);
                totalTax = totalTax.add(taxForThisBracket);
            } else {
                // Đã tính hết phần thu nhập chịu thuế nằm ở các bậc dưới
                break; 
            }
        }

        // Làm tròn số tiền thuế (quy tròn đến đồng)
        return totalTax.setScale(0, RoundingMode.HALF_UP);
    }

    public static void main(String[] args) {
        // Dry-run ví dụ: Tổng thu nhập 30 triệu VND, 1 người phụ thuộc, không bảo hiểm
        BigDecimal totalIncome = new BigDecimal("30000000");
        int dependents = 1;
        BigDecimal insuranceAmount = BigDecimal.ZERO; // Không bảo hiểm

        BigDecimal taxToPay = calculateTax(totalIncome, dependents, insuranceAmount);
        
        System.out.println("====== KẾT QUẢ DRY-RUN ======");
        System.out.println("Tổng thu nhập: " + totalIncome + " VND");
        System.out.println("Người phụ thuộc: " + dependents);
        System.out.println("Thuế TNCN phải nộp: " + taxToPay + " VND");
    }
}
```
