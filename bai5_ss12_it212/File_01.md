# File 01 — Prompt yêu cầu Code Review & Refactor

## Prompt gửi cho AI (Antigravity / Claude)

```
Bạn là một Senior Java Backend Developer, đóng vai trò Code Reviewer cho team.

Tôi đính kèm source code của một API Đăng ký / Đăng nhập (Spring Boot) được viết ở
Bài 3. Code chạy được nhưng thiết kế còn thô. Hãy thực hiện các bước sau:

BƯỚC 1 — PHÂN TÍCH CODE (Code Review)
- Liệt kê các "Code Smell" (God Class, Long Method, Magic String/Number,
  Duplicate exception handling, thiếu tách lớp...).
- Chỉ ra "Technical Debt" đang tồn tại (không có logging, không có chuẩn lỗi
  trả về, validation lẫn trong business logic...).
- Chỉ rõ những nguyên lý SOLID đang bị vi phạm, giải thích ngắn gọn vì sao.

BƯỚC 2 — REFACTOR
1. Tách toàn bộ logic kiểm tra dữ liệu đầu vào (validate email, password,
   username trùng...) ra một class Validator riêng, không để trong Service.
2. Tạo cơ chế xử lý lỗi tập trung bằng @RestControllerAdvice
   (GlobalExceptionHandler), gom toàn bộ lỗi (validation lỗi 400, lỗi nghiệp vụ,
   lỗi xác thực 401/403, lỗi hệ thống 500...) về CHUNG một cấu trúc JSON
   (ErrorResponse DTO: timestamp, status, error, message, path).
3. Tạo các Exception nghiệp vụ riêng (không dùng RuntimeException chung chung):
   ValidationException, DuplicateUserException, InvalidCredentialsException...
4. Thêm logging bằng SLF4J tại: lúc bắt đầu nhận request, lúc phát sinh lỗi
   (log ở mức WARN/ERROR kèm thông tin cần thiết, không log password), và lúc
   xử lý thành công (log ở mức INFO).
5. Đảm bảo Controller chỉ đóng vai trò điều phối (delegate), không chứa logic
   nghiệp vụ hay validate tay bằng if-else.

BƯỚC 3 — BÁO CÁO
Lập một bảng so sánh "Trước Refactor vs Sau Refactor", nêu rõ từng vấn đề đã
được cải thiện như thế nào (SOLID nào được áp dụng, giảm code smell nào,
lợi ích khi bảo trì/mở rộng về sau).

Yêu cầu định dạng đầu ra:
- Giữ nguyên chức năng nghiệp vụ (đăng ký / đăng nhập) như bản gốc.
- Code sau refactor phải biên dịch được về mặt logic (đúng cú pháp Java/Spring Boot).
- Trả lời bằng tiếng Việt, code comment có thể dùng tiếng Việt hoặc tiếng Anh.
```

## Ghi chú
Prompt trên được thiết kế theo mô hình 3 bước (Phân tích → Refactor → Báo cáo)
để AI không nhảy thẳng vào sửa code mà phải giải thích lý do trước, giúp sinh
viên hiểu được bản chất vấn đề thay vì chỉ copy code mới.
