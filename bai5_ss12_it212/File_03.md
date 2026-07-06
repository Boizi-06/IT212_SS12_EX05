# File 03 — Mã nguồn sau khi Refactor

Cấu trúc các lớp mới:

```
controller/AuthController.java
dto/RegisterRequest.java
dto/LoginRequest.java
dto/ErrorResponse.java
exception/ValidationException.java
exception/DuplicateUserException.java
exception/InvalidCredentialsException.java
exception/GlobalExceptionHandler.java
validator/RegisterRequestValidator.java
service/AuthService.java
```

---

## 1. AuthController.java (chỉ điều phối)

```java
package com.example.demo.controller;

import com.example.demo.dto.LoginRequest;
import com.example.demo.dto.RegisterRequest;
import com.example.demo.model.User;
import com.example.demo.service.AuthService;
import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

// ==========================================================================
// SAU REFACTOR: Controller chỉ điều phối request/response.
// Không còn if-else validate tay, không còn try-catch, không tự build lỗi.
// ==========================================================================
@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthController {

    private static final Logger log = LoggerFactory.getLogger(AuthController.class);

    private final AuthService authService;

    @PostMapping("/register")
    public ResponseEntity<User> register(@RequestBody RegisterRequest request) {
        log.info("Nhan request dang ky cho username='{}'", request.getUsername());
        User created = authService.register(request);
        log.info("Dang ky thanh cong cho username='{}'", created.getUsername());
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }

    @PostMapping("/login")
    public ResponseEntity<User> login(@RequestBody LoginRequest request) {
        log.info("Nhan request dang nhap cho username='{}'", request.getUsername());
        User user = authService.login(request);
        log.info("Dang nhap thanh cong cho username='{}'", user.getUsername());
        return ResponseEntity.ok(user);
    }
}
```

---

## 2. dto/RegisterRequest.java

```java
package com.example.demo.dto;

import lombok.Data;

@Data
public class RegisterRequest {
    private String username;
    private String password;
    private String email;
}
```

---

## 3. dto/LoginRequest.java

```java
package com.example.demo.dto;

import lombok.Data;

@Data
public class LoginRequest {
    private String username;
    private String password;
}
```

---

## 4. dto/ErrorResponse.java (chuẩn lỗi duy nhất)

```java
package com.example.demo.dto;

import lombok.Getter;

import java.time.LocalDateTime;

/**
 * Cấu trúc lỗi DUY NHẤT cho toàn bộ API.
 * Mọi Exception (validation, business, 401/403, 500...) đều được
 * GlobalExceptionHandler map về class này để FE luôn nhận 1 định dạng.
 */
@Getter
public class ErrorResponse {

    private final LocalDateTime timestamp;
    private final int status;
    private final String error;   // Loại lỗi, vd: "VALIDATION_ERROR", "UNAUTHORIZED"
    private final String message; // Nội dung mô tả cho người dùng / FE
    private final String path;    // Endpoint gây lỗi, phục vụ truy vết log

    public ErrorResponse(int status, String error, String message, String path) {
        this.timestamp = LocalDateTime.now();
        this.status = status;
        this.error = error;
        this.message = message;
        this.path = path;
    }
}
```

---

## 5. exception/ValidationException.java

```java
package com.example.demo.exception;

/** Ném ra khi dữ liệu đầu vào không hợp lệ (do Validator phát hiện). */
public class ValidationException extends RuntimeException {
    public ValidationException(String message) {
        super(message);
    }
}
```

---

## 6. exception/DuplicateUserException.java

```java
package com.example.demo.exception;

/** Ném ra khi username đăng ký đã tồn tại trong hệ thống. */
public class DuplicateUserException extends RuntimeException {
    public DuplicateUserException(String message) {
        super(message);
    }
}
```

---

## 7. exception/InvalidCredentialsException.java

```java
package com.example.demo.exception;

/** Ném ra khi username không tồn tại hoặc sai mật khẩu (dùng chung để tránh lộ thông tin). */
public class InvalidCredentialsException extends RuntimeException {
    public InvalidCredentialsException(String message) {
        super(message);
    }
}
```

---

## 8. exception/GlobalExceptionHandler.java (@RestControllerAdvice)

```java
package com.example.demo.exception;

import com.example.demo.dto.ErrorResponse;
import jakarta.servlet.http.HttpServletRequest;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

/**
 * Điểm hội tụ DUY NHẤT xử lý toàn bộ Exception của ứng dụng.
 * Mọi API (không riêng Auth) đều trả lỗi qua đúng 1 cấu trúc ErrorResponse,
 * giúp FE chỉ cần parse 1 kiểu JSON duy nhất, không phải đoán mò từng endpoint.
 */
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    // ---- 400: dữ liệu đầu vào không hợp lệ ----
    @ExceptionHandler(ValidationException.class)
    public ResponseEntity<ErrorResponse> handleValidation(ValidationException ex, HttpServletRequest req) {
        log.warn("Validation error tai '{}': {}", req.getRequestURI(), ex.getMessage());
        return build(HttpStatus.BAD_REQUEST, "VALIDATION_ERROR", ex.getMessage(), req);
    }

    // ---- 409: xung đột dữ liệu (username đã tồn tại) ----
    @ExceptionHandler(DuplicateUserException.class)
    public ResponseEntity<ErrorResponse> handleDuplicate(DuplicateUserException ex, HttpServletRequest req) {
        log.warn("Conflict tai '{}': {}", req.getRequestURI(), ex.getMessage());
        return build(HttpStatus.CONFLICT, "DUPLICATE_USER", ex.getMessage(), req);
    }

    // ---- 401: sai thông tin đăng nhập ----
    @ExceptionHandler(InvalidCredentialsException.class)
    public ResponseEntity<ErrorResponse> handleInvalidCredentials(InvalidCredentialsException ex,
                                                                    HttpServletRequest req) {
        log.warn("Unauthorized tai '{}': {}", req.getRequestURI(), ex.getMessage());
        return build(HttpStatus.UNAUTHORIZED, "UNAUTHORIZED", ex.getMessage(), req);
    }

    // ---- 403: không đủ quyền truy cập (dùng chung chuẩn cho toàn hệ thống) ----
    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ErrorResponse> handleAccessDenied(AccessDeniedException ex, HttpServletRequest req) {
        log.warn("Forbidden tai '{}': {}", req.getRequestURI(), ex.getMessage());
        return build(HttpStatus.FORBIDDEN, "FORBIDDEN", "Ban khong co quyen truy cap chuc nang nay", req);
    }

    // ---- 500: mọi lỗi hệ thống không lường trước - luôn là lớp bắt cuối cùng ----
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnknown(Exception ex, HttpServletRequest req) {
        log.error("Loi he thong khong xac dinh tai '{}'", req.getRequestURI(), ex);
        return build(HttpStatus.INTERNAL_SERVER_ERROR, "INTERNAL_ERROR",
                "Da co loi xay ra, vui long thu lai sau", req);
    }

    private ResponseEntity<ErrorResponse> build(HttpStatus status, String error, String message,
                                                 HttpServletRequest req) {
        ErrorResponse body = new ErrorResponse(status.value(), error, message, req.getRequestURI());
        return ResponseEntity.status(status).body(body);
    }
}
```

---

## 9. validator/RegisterRequestValidator.java

```java
package com.example.demo.validator;

import com.example.demo.dto.RegisterRequest;
import com.example.demo.exception.ValidationException;
import org.springframework.stereotype.Component;

import java.util.regex.Pattern;

/**
 * Toàn bộ logic kiểm tra dữ liệu đăng ký được tách ra đây (Single Responsibility).
 * AuthService không còn biết "thế nào là 1 password hợp lệ" - chỉ gọi validate().
 * Nhờ tách riêng, Validator này có thể tái sử dụng cho API khác (vd UpdateProfile)
 * và dễ viết Unit Test độc lập, không cần mock Repository.
 */
@Component
public class RegisterRequestValidator {

    private static final Pattern EMAIL_PATTERN =
            Pattern.compile("^[\\w.+-]+@[\\w-]+\\.[a-zA-Z]{2,}$");
    private static final int MIN_PASSWORD_LENGTH = 6;

    public void validate(RegisterRequest request) {
        if (request.getUsername() == null || request.getUsername().trim().isEmpty()) {
            throw new ValidationException("Username khong duoc de trong");
        }
        if (request.getPassword() == null || request.getPassword().length() < MIN_PASSWORD_LENGTH) {
            throw new ValidationException("Password phai co it nhat " + MIN_PASSWORD_LENGTH + " ky tu");
        }
        if (request.getEmail() == null || !EMAIL_PATTERN.matcher(request.getEmail()).matches()) {
            throw new ValidationException("Email khong hop le");
        }
    }
}
```

---

## 10. service/AuthService.java

```java
package com.example.demo.service;

import com.example.demo.dto.LoginRequest;
import com.example.demo.dto.RegisterRequest;
import com.example.demo.exception.DuplicateUserException;
import com.example.demo.exception.InvalidCredentialsException;
import com.example.demo.model.User;
import com.example.demo.repository.UserRepository;
import com.example.demo.validator.RegisterRequestValidator;
import lombok.RequiredArgsConstructor;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

/**
 * AuthService giờ đây CHỈ chịu trách nhiệm nghiệp vụ đăng ký / đăng nhập.
 * - Không còn validate tay (đã giao cho RegisterRequestValidator).
 * - Không còn tự build response lỗi (ném Exception, để GlobalExceptionHandler xử lý).
 * - Có logging tại các điểm quan trọng để phục vụ truy vết (traceability).
 */
@Service
@RequiredArgsConstructor
public class AuthService {

    private static final Logger log = LoggerFactory.getLogger(AuthService.class);

    private final UserRepository userRepository;
    private final RegisterRequestValidator validator;
    private final PasswordEncoder passwordEncoder;

    public User register(RegisterRequest request) {
        validator.validate(request);

        boolean existed = userRepository.findByUsername(request.getUsername()) != null;
        if (existed) {
            log.warn("Dang ky that bai: username='{}' da ton tai", request.getUsername());
            throw new DuplicateUserException("Username da ton tai: " + request.getUsername());
        }

        User user = new User();
        user.setUsername(request.getUsername());
        user.setEmail(request.getEmail());
        user.setPassword(passwordEncoder.encode(request.getPassword())); // mã hoá, không lưu plain text

        User saved = userRepository.save(user);
        log.info("Da tao user moi id={} username='{}'", saved.getId(), saved.getUsername());
        return saved;
    }

    public User login(LoginRequest request) {
        User found = userRepository.findByUsername(request.getUsername());
        if (found == null) {
            log.warn("Dang nhap that bai: username='{}' khong ton tai", request.getUsername());
            // Dùng chung message với sai mật khẩu để tránh lộ thông tin username có tồn tại hay không
            throw new InvalidCredentialsException("Sai username hoac password");
        }

        if (!passwordEncoder.matches(request.getPassword(), found.getPassword())) {
            log.warn("Dang nhap that bai: sai password cho username='{}'", request.getUsername());
            throw new InvalidCredentialsException("Sai username hoac password");
        }

        return found;
    }
}
```
