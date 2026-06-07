# BT05 - Chiến lược kiểm thử cho Booking System

## Phần 1: Thách thức kiểm thử hệ thống nhiều service

### Tại sao chỉ Unit Test là không đủ?

- **Unit Test** chỉ kiểm tra từng class/method riêng lẻ, mock tất cả dependency bên ngoài.
- **Không kiểm tra được** tương tác thực tế giữa các service (serialization, network, timeout, auth, thứ tự gọi API).
- **Không phát hiện** lỗi tích hợp: sai contract API, sai schema JSON, sai thứ tự gọi, lỗi database migration.
- ⮕ Cần Integration Test, API Test và E2E Test để phủ các tầng cao hơn.

### Vai trò từng loại test

| Loại test | Vai trò | Ví dụ trong Booking System |
|---|---|---|
| **Unit Test** | Kiểm tra logic từng class riêng biệt | Test `BookingService.createBooking()` với mock `UserRepository`, `NotificationService` |
| **Integration Test** | Kiểm tra tương tác giữa các module thật (có DB thật hoặc nhẹ) | Test `BookingService` + `UserRepository` thật với H2 database |
| **API Test** | Kiểm tra endpoint REST hoạt động đúng (gửi HTTP request thật) | Test `POST /api/bookings` trả về 201, kiểm tra response body |
| **E2E Test** | Kiểm tra toàn bộ luồng nghiệp vụ từ đầu đến cuối | Đặt lịch → nhận email xác nhận → kiểm tra lịch trong DB → hủy lịch |

---

## Phần 2: Chiến lược kiểm thử

### 1. Test Pyramid

```
            ╱ E2E ╲          ~10%   - Kiểm tra luồng nghiệp vụ chính
           ╱  API  ╲         ~20%   - Kiểm tra REST endpoints
          ╱Integration╲      ~30%   - Kiểm tra service + DB/cache thật
         ╱  Unit Tests  ╲    ~40%   - Kiểm tra logic thuần
```

**Tỷ lệ khuyến nghị**: 40% Unit / 30% Integration / 20% API / 10% E2E

### 2. Công cụ kiểm thử

- **JUnit 5**: Framework test nền tảng
- **Mockito**: Mock dependency cho Unit Test (`@Mock`, `@InjectMocks`)
- **AssertJ**: Assertion fluent, dễ đọc (`assertThat(x).isEqualTo(y)`)
- **Spring Boot Test**: Test context Spring (`@SpringBootTest`)
- **@DataJpaTest**: Test JPA repository với H2 (integration)
- **@WebMvcTest**: Test controller layer riêng biệt (API test nhẹ)
- **REST Assured**: Gửi HTTP request thực đến API, kiểm tra status/body/header

### 3. JaCoCo và ngưỡng coverage

```gradle
jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                minimum = 0.80  // 80% line coverage
            }
        }
        rule {
            limit {
                counter = 'BRANCH'
                minimum = 0.70  // 70% branch coverage
            }
        }
    }
}
```

**Lý do cần ngưỡng**: Tự động chặn build nếu coverage thấp hơn yêu cầu, đảm bảo chất lượng không bị suy giảm theo thời gian.

### 4. Kiểm thử giao tiếp giữa các service qua API

- **MockMvc** (Spring): Giả lập HTTP request đến controller, không cần khởi chạy server.
- **REST Assured**: Gửi request thật đến server đang chạy, kiểm tra full stack.
- **WireMock**: Giả lập response từ service bên ngoài khi service đang test gọi ra ngoài.
- **@SpringBootTest + TestRestTemplate**: Integration test đầy đủ với embedded server.

### 5. Tự động chạy test trong quá trình build

Tích hợp vào Gradle build lifecycle:
```gradle
tasks.named('test') {
    useJUnitPlatform()
    finalizedBy jacocoTestReport
}
```

Kết hợp CI/CD (GitHub Actions, Jenkins):
```yaml
- name: Build and Test
  run: ./gradlew build test jacocoTestReport
```

**Lợi ích**:
- Phát hiện lỗi ngay khi push code (fail fast)
- Giảm phụ thuộc vào kiểm thử thủ công
- Tự động sinh báo cáo coverage mỗi lần build
- Block merge nếu test fail hoặc coverage dưới ngưỡng
