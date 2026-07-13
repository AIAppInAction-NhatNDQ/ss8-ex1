BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

PHẦN 1: PHÂN TÍCH CÁC TRƯỜNG HỢP BIÊN

Khi đọc chuỗi JSON từ hệ thống Core Banking cũ, có thể gặp các trường hợp biên sau:

1. JSON bị lỗi cú pháp (malformed JSON): thiếu dấu ngoặc, dấu phẩy, hoặc sai cấu trúc.
2. Dòng giao dịch thiếu trường bắt buộc: id bị null hoặc rỗng, amount bị thiếu.
3. Amount không hợp lệ: là chuỗi ký tự không phải số (vd: "abc"), số âm, hoặc số 0.
4. Status không hợp lệ: khác "SUCCESS" hoặc "FAILED" (vd: "PENDING", "null", "PROCESSING").
5. transactionDate sai định dạng: không phải ISO-8601, hoặc ngày không tồn tại (vd: 2024-13-01).
6. Kiểu dữ liệu sai: amount là chuỗi thay vì số, id là số thay vì chuỗi.
7. Dữ liệu bị nhiễm ký tự đặc biệt: dấu xuống dòng, tab trong các trường text.
8. JSON rỗng hoặc danh sách rỗng.
9. Trùng lặp ID giao dịch.

PHẦN 2: NỘI DUNG PROMPT TỐI ƯU

--- BẮT ĐẦU PROMPT ---

Bạn là Senior Java Developer chuyên về xử lý dữ liệu tài chính tại SecureBank. Hãy sinh mã nguồn cho class TransactionParser với các yêu cầu sau:

[ĐẦU VÀO - INPUT]
Một chuỗi JSON thô (Raw JSON string) đại diện cho danh sách giao dịch từ hệ thống Core Banking cũ, có cấu trúc:
[
  {
    "id": "TXN001",
    "amount": 1500000,
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T10:30:00"
  }
]
Dữ liệu có thể chứa các dòng lỗi biên như: id bị rỗng, amount là chuỗi "abc", status "PENDING", transactionDate sai định dạng.

[ĐẦU RA - OUTPUT]
Phương thức parse(String rawJson) trả về List<TransactionDTO>.
TransactionDTO là Java record với các trường: String id, BigDecimal amount, String status, LocalDateTime localDateTime.

[RÀNG BUỘC KỸ THUẬT]
1. Sử dụng com.fasterxml.jackson.databind.ObjectMapper (Jackson) từ Spring Boot để parse JSON.
2. Số tiền amount phải > 0 (lớn hơn 0, kiểu BigDecimal).
3. Status chỉ nhận giá trị "SUCCESS" hoặc "FAILED" (so sánh chính xác, không phân biệt hoa-thường).
4. transactionDate phải parse được thành LocalDateTime theo định dạng ISO-8601.
5. Nếu bất kỳ dòng nào không hợp lệ, bỏ qua dòng đó, ghi log lỗi chi tiết (dùng SLF4J Logger) nhưng không làm sập toàn bộ tiến trình.
6. Dùng Java 17, Spring Boot style, xử lý ngoại lệ bằng try-catch trên từng dòng, không dùng xử lý ngoại lệ toàn bộ danh sách.
7. TransactionParser phải là @Component để inject được vào các service khác.

[DRY-RUN - CHUỖI SUY LUẬN CoT]
Trước khi viết code, hãy trình bày:
Bước 1: Phân tích cấu trúc JSON đầu vào, xác định các field cần đọc.
Bước 2: Xác định các điểm có thể gây lỗi (null pointer, parse lỗi, kiểu dữ liệu sai).
Bước 3: Thiết kế luồng xử lý: đọc từng phần tử trong JSON array -> try-catch từng dòng -> validate từng field -> chuyển đổi sang TransactionDTO -> thêm vào danh sách kết quả.
Bước 4: Phác thảo các lớp cần tạo: TransactionDTO (record), TransactionParser (class với 2 phương thức: parse và validateTransaction).
Bước 5: Xác định cách dùng Jackson ObjectMapper: readValue với TypeReference<List<Map<String, Object>>> để linh hoạt xử lý lỗi từng dòng.
Bước 6: Chiến lược ghi log: dùng LoggerFactory.getLogger() với thông báo rõ dòng nào bị lỗi và lý do.

Sau dry-run, sinh toàn bộ mã nguồn Java hoàn chỉnh.

--- KẾT THÚC PROMPT ---

PHẦN 3: MINH CHỨNG PHẢN HỒI CỦA AI

--- BẮT ĐẦU PHẢN HỒI CỦA AI ---

DUỚI ĐÂY LÀ PHÂN TÍCH DRY-RUN (CHUỖI SUY LUẬN CoT):

Bước 1: Phân tích cấu trúc JSON
Input là một JSON array, mỗi phần tử là object chứa 4 field: id (String), amount (Number trong JSON), status (String), transactionDate (String dạng ISO-8601). Tuy nhiên hệ thống cũ có thể gửi dữ liệu sai kiểu, thiếu field hoặc sai định dạng.

Bước 2: Các điểm có thể gây lỗi
- JSON tổng thể bị malformed -> bắt bằng JsonProcessingException.
- Một phần tử không phải là JSON object (vd: null, số, chuỗi).
- id null hoặc rỗng -> bỏ qua.
- amount null, không phải số, <= 0 -> bỏ qua.
- status null hoặc không phải "SUCCESS"/"FAILED" -> bỏ qua.
- transactionDate null hoặc sai format -> bỏ qua.

Bước 3: Luồng xử lý
a) Dùng ObjectMapper đọc toàn bộ chuỗi thành List<Map<String, Object>> thay vì List<TransactionDTO> ngay lập tức để tránh fail toàn bộ khi một phần tử lỗi.
b) Duyệt từng Map trong danh sách, dùng try-catch quanh mỗi phần tử.
c) Với mỗi Map, gọi phương thức validate và convert riêng.
d) Nếu hợp lệ, tạo TransactionDTO và add vào result list.
e) Nếu không hợp lệ, log error và continue.

Bước 4: Các lớp cần tạo
- TransactionDTO: public record TransactionDTO(String id, BigDecimal amount, String status, LocalDateTime localDateTime) {}
- TransactionParser: @Component public class TransactionParser { ... }

Bước 5: Dùng Jackson
ObjectMapper mapper = new ObjectMapper();
mapper.configure(DeserializationFeature.FAIL_ON_NULL_FOR_PRIMITIVES, false);
mapper.configure(DeserializationFeature.FAIL_ON_NUMBERS_FOR_ENUMS, false);
List<Map<String, Object>> rawList = mapper.readValue(json, new TypeReference<List<Map<String, Object>>>() {});

Bước 6: Logging
Logger log = LoggerFactory.getLogger(TransactionParser.class);
log.error("Dòng {} bị bỏ qua do lỗi: {}", index, errorMessage);

MÃ NGUỒN JAVA HOÀN CHỈNH:

package com.securebank.parser;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

@Component
public class TransactionParser {

    private static final Logger log = LoggerFactory.getLogger(TransactionParser.class);
    private static final List<String> VALID_STATUSES = List.of("SUCCESS", "FAILED");
    private static final DateTimeFormatter DATE_FORMATTER = DateTimeFormatter.ISO_LOCAL_DATE_TIME;

    private final ObjectMapper objectMapper;

    public TransactionParser() {
        this.objectMapper = new ObjectMapper();
        this.objectMapper.registerModule(new JavaTimeModule());
        this.objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
    }

    public List<TransactionDTO> parse(String rawJson) {
        List<TransactionDTO> result = new ArrayList<>();

        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Chuoi JSON dau vao null hoac rong");
            return result;
        }

        List<Map<String, Object>> rawList;
        try {
            rawList = objectMapper.readValue(rawJson, new TypeReference<List<Map<String, Object>>>() {});
        } catch (JsonProcessingException e) {
            log.error("JSON dau vao bi loi cu phap, khong the parse: {}", e.getMessage());
            return result;
        }

        if (rawList == null) {
            log.warn("JSON array null sau khi parse");
            return result;
        }

        int index = 0;
        for (Map<String, Object> item : rawList) {
            try {
                TransactionDTO dto = convertToDTO(item, index);
                if (dto != null) {
                    result.add(dto);
                }
            } catch (Exception e) {
                log.error("Loi khong xac dinh tai dong {}: {}", index, e.getMessage());
            }
            index++;
        }

        log.info("Hoan thanh parse: {} giao dich hop le trong tong so {} dong", result.size(), rawList.size());
        return result;
    }

    private TransactionDTO convertToDTO(Map<String, Object> item, int index) {
        if (item == null) {
            log.warn("Dong {} la null, bo qua", index);
            return null;
        }

        String id = extractString(item.get("id"));
        if (id == null || id.isBlank()) {
            log.warn("Dong {}: id null hoac rong, bo qua", index);
            return null;
        }

        BigDecimal amount = extractAmount(item.get("amount"), index);
        if (amount == null) {
            return null;
        }

        String status = extractString(item.get("status"));
        if (status == null || !VALID_STATUSES.contains(status)) {
            log.warn("Dong {}: status '{}' khong hop le, chi chap nhan SUCCESS hoac FAILED, bo qua", index, status);
            return null;
        }

        LocalDateTime localDateTime = extractLocalDateTime(item.get("transactionDate"), index);
        if (localDateTime == null) {
            return null;
        }

        return new TransactionDTO(id, amount, status, localDateTime);
    }

    private String extractString(Object value) {
        if (value == null) return null;
        if (value instanceof String) return (String) value;
        return String.valueOf(value);
    }

    private BigDecimal extractAmount(Object value, int index) {
        if (value == null) {
            log.warn("Dong {}: amount null, bo qua", index);
            return null;
        }

        BigDecimal amount;
        try {
            if (value instanceof Number) {
                amount = BigDecimal.valueOf(((Number) value).doubleValue());
            } else if (value instanceof String) {
                amount = new BigDecimal((String) value);
            } else {
                log.warn("Dong {}: amount co kieu khong ho tro '{}', bo qua", index, value.getClass().getSimpleName());
                return null;
            }
        } catch (NumberFormatException e) {
            log.warn("Dong {}: amount '{}' khong phai so hop le, bo qua", index, value);
            return null;
        }

        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            log.warn("Dong {}: amount '{}' phai lon hon 0, bo qua", index, amount);
            return null;
        }

        return amount;
    }

    private LocalDateTime extractLocalDateTime(Object value, int index) {
        if (value == null) {
            log.warn("Dong {}: transactionDate null, bo qua", index);
            return null;
        }

        String dateStr = extractString(value);
        if (dateStr == null || dateStr.isBlank()) {
            log.warn("Dong {}: transactionDate rong, bo qua", index);
            return null;
        }

        try {
            return LocalDateTime.parse(dateStr, DATE_FORMATTER);
        } catch (DateTimeParseException e) {
            log.warn("Dong {}: transactionDate '{}' sai dinh dang ISO-8601, bo qua", index, dateStr);
            return null;
        }
    }
}

package com.securebank.parser;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime localDateTime
) {}

--- KẾT THÚC PHẢN HỒI CỦA AI ---