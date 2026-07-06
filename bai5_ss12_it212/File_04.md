# File 04 — Báo cáo tóm tắt quá trình cải tiến hệ thống (Improvement Summary)

## 1. Code Smell & Technical Debt phát hiện trong bản gốc (Bài 3)

| # | Vấn đề | Mô tả |
|---|--------|-------|
| 1 | **God Class / Long Method** | `AuthController` vừa nhận request, vừa validate, vừa truy cập `UserRepository`, vừa build response lỗi — quá nhiều trách nhiệm trong 1 method. |
| 2 | **Duplicate & Inconsistent Error Format** | Mỗi nhánh lỗi trả về một kiểu dữ liệu khác nhau: `Map<String,String>`, `String` thô, JSON viết tay bằng String — client không thể parse lỗi theo 1 chuẩn duy nhất. |
| 3 | **Exception Handling rải rác** | Dùng `try/catch(Exception e)` chung chung ngay trong Controller, không có Exception nghiệp vụ riêng biệt. |
| 4 | **Thiếu Logging chuẩn** | Dùng `e.printStackTrace()` — không ghi được vào file log, không phân cấp độ (INFO/WARN/ERROR), không thể truy vết khi lên Production. |
| 5 | **Validation logic lẫn trong Controller** | Không thể tái sử dụng logic kiểm tra email/password cho các API khác (ví dụ UpdateProfile). |
| 6 | **Bảo mật yếu** | So sánh password dạng plain text, không mã hoá khi lưu DB. |

## 2. Vi phạm nguyên lý SOLID

| Nguyên lý | Vi phạm trong bản gốc |
|---|---|
| **S — Single Responsibility** | `AuthController` đảm nhiệm cả 3 việc: điều phối HTTP, validate dữ liệu, và xử lý business logic. |
| **O — Open/Closed** | Muốn thêm rule validate mới phải sửa trực tiếp vào Controller, không mở rộng được mà không đụng code cũ. |
| **D — Dependency Inversion** | Controller phụ thuộc trực tiếp vào chi tiết triển khai (`UserRepository`), không qua lớp trừu tượng Service rõ ràng cho nghiệp vụ. |
| **I — Interface Segregation** *(gián tiếp)* | Không tách riêng DTO cho từng use-case (`register` và `login` dùng chung entity `User`), khiến client buộc phải gửi các field không cần thiết. |

## 3. Bảng so sánh: Trước Refactor vs Sau Refactor

| Tiêu chí | Trước Refactor (Bài 3) | Sau Refactor | Cải thiện |
|---|---|---|---|
| **Cấu trúc lớp** | 1 file `AuthController` ôm hết mọi thứ | Tách thành `Controller → Service → Validator → Repository`, thêm `DTO`, `Exception`, `GlobalExceptionHandler` | Áp dụng **SRP**: mỗi lớp 1 nhiệm vụ duy nhất |
| **Validation** | If-else viết tay trong Controller | `RegisterRequestValidator` riêng, ném `ValidationException` | Tái sử dụng được, dễ Unit Test độc lập, tuân thủ **OCP** (thêm rule mới không sửa Controller) |
| **Xử lý lỗi** | 3 kiểu response khác nhau (Map, String, JSON tay) | 1 `ErrorResponse` DTO duy nhất qua `@RestControllerAdvice` | Chuẩn hoá JSON lỗi toàn hệ thống (timestamp, status, error, message, path) |
| **Exception** | `catch (Exception e)` chung chung | `ValidationException`, `DuplicateUserException`, `InvalidCredentialsException` riêng biệt | Dễ debug, dễ mở rộng thêm loại lỗi mới |
| **Logging** | `e.printStackTrace()` | SLF4J với `log.info` (bắt đầu/thành công), `log.warn` (lỗi nghiệp vụ), `log.error` (lỗi hệ thống, kèm stack trace) | Truy vết được lỗi trên Production, có thể tích hợp ELK/Splunk sau này |
| **Bảo mật** | So sánh password plain text | `PasswordEncoder` (BCrypt) mã hoá & so khớp | Giảm rủi ro lộ mật khẩu khi DB bị truy cập trái phép |
| **Response 401/403** | Trả `String`/JSON viết tay, không đồng nhất | Đi qua `GlobalExceptionHandler`, cùng cấu trúc `ErrorResponse` như mọi lỗi khác | Đồng bộ với chuẩn lỗi 401/403 toàn hệ thống, FE xử lý 1 lần cho mọi API |
| **Khả năng mở rộng** | Thêm API mới phải copy lại toàn bộ khối try-catch | Chỉ cần thêm Exception mới + 1 `@ExceptionHandler` tương ứng | Tuân thủ **OCP**, giảm code trùng lặp toàn dự án |
| **Khả năng test** | Khó test vì Controller phụ thuộc trực tiếp Repository | Service/Validator có thể mock dễ dàng qua constructor injection (`@RequiredArgsConstructor`) | Hỗ trợ Unit Test tốt hơn, tuân thủ **DIP** |

## 4. Kết luận

Sau refactor, hệ thống đã:
- Tách bạch rõ 4 tầng trách nhiệm: **Controller – Service – Validator – Exception Handling**.
- Chuẩn hoá toàn bộ lỗi (bao gồm 400/401/403/409/500) về **1 cấu trúc JSON duy nhất**.
- Có **logging đầy đủ** phục vụ truy vết khi triển khai Production.
- Sẵn sàng mở rộng thêm API mới (Update Profile, Change Password...) mà không phải viết lại logic validate hay xử lý lỗi.
