# File 02 — Mã nguồn trước khi Refactor (Bài 3 gốc)

File duy nhất: `AuthController.java` — ôm cả validation, business logic và xử lý lỗi.

```java
package com.example.demo.controller;

import com.example.demo.model.User;
import com.example.demo.repository.UserRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.HashMap;
import java.util.Map;

// ==========================================================================
// BÀI 3 - PHIÊN BẢN GỐC (CHƯA REFACTOR)
// Toàn bộ logic: validate + business + exception handling đều gom vào đây.
// ==========================================================================
@RestController
@RequestMapping("/api/auth")
public class AuthController {

    @Autowired
    private UserRepository userRepository;

    // ---------------- ĐĂNG KÝ ----------------
    @PostMapping("/register")
    public ResponseEntity<?> register(@RequestBody User user) {
        // Validation viết tay, lẫn ngay trong Controller
        if (user.getUsername() == null || user.getUsername().trim().isEmpty()) {
            Map<String, String> err = new HashMap<>();
            err.put("message", "Username khong duoc de trong");
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(err);
        }
        if (user.getPassword() == null || user.getPassword().length() < 6) {
            Map<String, String> err = new HashMap<>();
            err.put("message", "Password phai >= 6 ky tu");
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(err);
        }
        if (user.getEmail() == null || !user.getEmail().contains("@")) {
            Map<String, String> err = new HashMap<>();
            err.put("message", "Email khong hop le");
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(err);
        }

        try {
            // Business logic + truy cập DB ngay trong Controller
            User existed = userRepository.findByUsername(user.getUsername());
            if (existed != null) {
                Map<String, String> err = new HashMap<>();
                err.put("message", "Username da ton tai");
                return ResponseEntity.status(HttpStatus.CONFLICT).body(err);
            }
            // Không hash password, không log lại thao tác
            userRepository.save(user);
            Map<String, String> ok = new HashMap<>();
            ok.put("message", "Dang ky thanh cong");
            return ResponseEntity.ok(ok);
        } catch (Exception e) {
            // Bắt Exception chung chung, format lỗi khác hoàn toàn so với phía trên
            e.printStackTrace(); // dùng printStackTrace thay vì logging chuẩn
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                    .body("Loi he thong: " + e.getMessage());
        }
    }

    // ---------------- ĐĂNG NHẬP ----------------
    @PostMapping("/login")
    public ResponseEntity<?> login(@RequestBody User user) {
        if (user.getUsername() == null || user.getPassword() == null) {
            // Lỗi trả về dạng String thô, không đồng nhất với /register
            return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                    .body("Thieu username hoac password");
        }

        User found = userRepository.findByUsername(user.getUsername());
        if (found == null) {
            // 401 nhưng lại trả body dạng Map khác nữa -> 3 kiểu response khác nhau trong 1 file
            Map<String, Object> err = new HashMap<>();
            err.put("code", 401);
            err.put("desc", "User khong ton tai");
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(err);
        }

        if (!found.getPassword().equals(user.getPassword())) {
            return ResponseEntity.status(HttpStatus.FORBIDDEN)
                    .body("{\"error\":\"Sai mat khau\"}"); // JSON viết tay bằng String!
        }

        return ResponseEntity.ok(found);
    }
}

/*
 * GHI CHÚ CÁC VẤN ĐỀ (sẽ phân tích chi tiết ở File 04):
 * 1. Controller ôm luôn validation + business + truy cập repository (vi phạm SRP).
 * 2. Mỗi nhánh lỗi trả về một cấu trúc JSON khác nhau (Map, String thô, JSON viết tay).
 * 3. Không có class Exception nghiệp vụ riêng -> catch Exception chung chung.
 * 4. Không có logging chuẩn (dùng e.printStackTrace()).
 * 5. Không tách Validator -> khó tái sử dụng cho các API khác (vd UpdateProfile).
 * 6. Không mã hoá mật khẩu, so sánh plain text (vấn đề bảo mật - ngoài phạm vi bài,
 *    nhưng cũng là một dạng nợ kỹ thuật cần ghi nhận).
 */
```
