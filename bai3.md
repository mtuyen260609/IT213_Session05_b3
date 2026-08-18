# BÀI 3: Đọc hiểu & Dò lỗi - Lập trình phòng thủ chống ảo tưởng tham số

**Phân tích các lỗi logic và điểm yếu:**
1. **Lỗi NullPointerException do tham số thô:** Các biến `checkIn`, `checkOut`, `roomType` kiểu `String` thô có thể bị truyền giá trị `null` từ LLM nếu khách hàng không cung cấp đủ ngữ cảnh. Việc gọi trực tiếp `.equalsIgnoreCase()` hoặc `LocalDate.parse()` trên các biến chưa được kiểm tra sẽ lập tức ném ra `NullPointerException`.
2. **Lỗi DateTimeParseException do ảo tưởng định dạng:** Nếu LLM bị ảo tưởng (hallucination) và truyền vào chuỗi "15/07/2026" hoặc "July 15th" (thay vì "2026-07-15"), việc gọi `LocalDate.parse(checkIn)` mà không có vòng an toàn Try-Catch sẽ trực tiếp phát sinh lỗi `DateTimeParseException`.
3. **Lỗi nghiệp vụ làm gián đoạn hội thoại:** Dùng `throw new IllegalArgumentException` để bắt lỗi logic (ngày nhận sau ngày trả) là một Bad Practice trong giao tiếp AI. Bất kỳ Exception nào quăng ra chưa được xử lý sẽ làm sập Spring AI Engine, ngắt toàn bộ chuỗi hội thoại, trả về mã lỗi HTTP 500 thay vì nói cho LLM biết tham số nào sai để nó tự động hỏi lại người dùng bổ sung/sửa đổi thông tin.
4. **Thiếu JSON Schema chặt chẽ:** Việc sử dụng các biến đơn lẻ kiểu `String` làm tham số hàm khiến Spring AI sinh ra JSON Schema kém ràng buộc. Điều này làm giảm khả năng cấu trúc hóa dữ liệu của LLM.

**Giải trình giải pháp validate dữ liệu phòng thủ:**
- **Đóng gói DTO (Record):** Chuyển sang sử dụng hai Record `RoomCheckRequest` và `RoomCheckResponse`. Điều này cho phép Spring AI tự động sinh JSON Schema tĩnh chặt chẽ hơn, hướng dẫn LLM tạo tham số một cách có cấu trúc.
- **Kiểm chứng (Validation) thủ công & Try-Catch:** Kiểm tra nghiêm ngặt null và rỗng đầu vào. Sử dụng `try-catch` bọc quanh `LocalDate.parse()` để bắt lỗi định dạng ngày an toàn thay vì để lỗi rò rỉ ra ngoài và làm sập tiến trình.
- **Phản hồi lỗi an toàn (Fail-Safe Response):** Khởi tạo `RoomCheckResponse` với cờ `isSuccess = false` và thuộc tính `message` chứa thông báo lỗi chi tiết (ví dụ: "Ngày không hợp lệ, vui lòng hỏi lại khách hàng..."). LLM sẽ đọc được thông báo này như một phản hồi nội bộ và tự động xử lý, tiếp tục chat lại với người dùng một cách trơn tru để đính chính mà không hề bị sập hệ thống.

**Mã nguồn Java sau khi refactor thành công:**
```java
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.time.format.DateTimeParseException;

// 1. Đóng gói tham số đầu vào
public record RoomCheckRequest(String checkIn, String checkOut, String roomType) {}

// 2. Đóng gói kết quả đầu ra
public record RoomCheckResponse(boolean isSuccess, boolean isAvailable, double pricePerNight, String message) {}

@Service
public class BookingService {

    @Tool(description = "Kiểm tra tình trạng còn phòng trống của khách sạn dựa trên ngày nhận phòng (checkIn, định dạng yyyy-MM-dd), ngày trả phòng (checkOut, định dạng yyyy-MM-dd) và loại phòng (roomType).")
    public RoomCheckResponse getRoomAvailability(RoomCheckRequest request) {
        // Kiểm tra Request Null (tránh NullPointerException)
        if (request == null) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Không có thông tin đặt phòng. Vui lòng yêu cầu khách hàng cung cấp ngày nhận, trả phòng và loại phòng.");
        }

        // Kiểm tra các trường dữ liệu Null hoặc Rỗng
        if (request.checkIn() == null || request.checkIn().trim().isEmpty() || 
            request.checkOut() == null || request.checkOut().trim().isEmpty() || 
            request.roomType() == null || request.roomType().trim().isEmpty()) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Dữ liệu đầu vào bị thiếu. Vui lòng hỏi lại khách hàng để lấy đầy đủ ngày nhận phòng, ngày trả phòng và loại phòng.");
        }

        LocalDate start;
        LocalDate end;

        // Phòng thủ lỗi định dạng ngày bằng Try-Catch (tránh DateTimeParseException)
        try {
            start = LocalDate.parse(request.checkIn());
            end = LocalDate.parse(request.checkOut());
        } catch (DateTimeParseException e) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Định dạng ngày không hợp lệ. Vui lòng định dạng lại ngày theo chuẩn yyyy-MM-dd hoặc hỏi lại khách hàng.");
        }

        // Logic kiểm tra ngày hợp lệ (không throw Exception)
        if (start.isAfter(end) || start.isEqual(end)) {
            return new RoomCheckResponse(false, false, 0.0, 
                "Ngày nhận phòng phải diễn ra trước ngày trả phòng. Vui lòng yêu cầu khách hàng kiểm tra lại lịch trình.");
        }

        // Logic giả lập truy vấn database an toàn
        boolean isAvailable = "Deluxe".equalsIgnoreCase(request.roomType());
        double pricePerNight = isAvailable ? 1500000.0 : 0.0;
        String message = isAvailable ? "Còn phòng trống loại " + request.roomType() : "Đã hết phòng loại " + request.roomType() + " trong khoảng thời gian này.";

        // Trả kết quả thành công
        return new RoomCheckResponse(true, isAvailable, pricePerNight, message);
    }
}
```
