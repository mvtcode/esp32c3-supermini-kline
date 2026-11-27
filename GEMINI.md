# GEMINI.md

## Project Rules & Guidelines for ESP32-C3 K-Line (Rust no_std)

Dự án này phát triển firmware **Rust (no_std)** sử dụng hệ sinh thái **`esp-hal` (v1.2.x)** trên vi điều khiển **ESP32-C3 Super Mini** phục vụ giao tiếp chẩn đoán ô tô qua đường **K-Line** (ISO 9141-2 / ISO 14230 KWP2000 / OBD-II).

---

### 1. Cargo & espflash Command Execution Rules
- **Chỉ để người dùng chạy lệnh nạp firmware và mở Serial Monitor**:
  - `cargo run` (lưu ý: runner mặc định gọi `espflash flash --monitor` sẽ chiếm cổng COM và mở monitor tương tác)
  - `espflash flash ...`
  - `espflash monitor ...`
- **Quy tắc cho AI**:
  - **TUYỆT ĐỐI KHÔNG** tự ý chạy `cargo run`, `espflash flash` hay `espflash monitor` qua terminal. Việc này sẽ chiếm cổng COM (ví dụ: `COM15`), làm gián đoạn thiết bị hoặc gây treo terminal của AI.
  - Khi cần nạp firmware hoặc theo dõi log qua cổng COM, AI chỉ cung cấp và hướng dẫn câu lệnh chính xác để người dùng tự thực thi trên terminal của họ.
  - **Quyền hạn build test**: AI được phép chạy các lệnh biên dịch để kiểm tra cú pháp và đảm bảo code build thành công trước khi hoàn thành task:
    - `cargo build`
    - `cargo check`
    - `cargo clippy`

---

### 2. Architecture & Code Structure Guidelines (Rust no_std)
- **Tách biệt tính năng (Modularity)**:
  - Tách các module riêng biệt trong thư mục `src/` (hoặc `src/kline/`, `src/obd/`, v.v.):
    - Quản lý chân GPIO: `src/config.rs` hoặc `src/pins.rs`
    - Giao tiếp K-Line vật lý (UART + Fast/Slow Init): `src/kline/mod.rs` / `src/kline/driver.rs`
    - Giao thức (ISO 14230 KWP2000, ISO 9141, OBD-II PID): `src/obd/`
    - Xử lý trạng thái và bộ đệm (Ring Buffer / FIFO): `src/buffer.rs`
  - Tránh dồn toàn bộ logic vào `src/bin/main.rs`. File `main.rs` chỉ đóng vai trò entrypoint: khởi tạo ngoại vi và điều phối vòng lặp chính.
- **Quản lý bộ nhớ trong môi trường `no_std` (No Memory Leak)**:
  - Ưu tiên sử dụng static buffers, mảng cố định kích thước, hoặc crate `heapless` (`heapless::Vec`, `heapless::Deque`) khi cần lưu trữ danh sách có giới hạn.
  - Tuân thủ nguyên tắc RAII và Ownership của Rust: Tận dụng cơ chế `Drop` trait để tự động giải phóng hoặc đưa ngoại vi (UART, Timer, GPIO) về trạng thái an toàn khi ra khỏi scope.

---

### 3. Hardware & Pin Configuration (Quản lý chân GPIO tập trung)
- **Quản lý chân tập trung**:
  - Toàn bộ định nghĩa chân GPIO (K-Line TX, K-Line RX, LED onboard GPIO 8, chân điều khiển transceiver...) phải được tập trung vào **duy nhất 1 file cấu hình** (ví dụ: `src/config.rs` hoặc `src/pins.rs`).
  - **Tuyệt đối không hardcode** số chân GPIO rải rác bên trong các module driver hoặc hàm con.
  - Lưu ý giới hạn chân của ESP32-C3 Super Mini: Một số chân có tính năng strapping (GPIO 8, 9, 2) hoặc USB/JTAG (GPIO 18, 19). Cần chú thích rõ ràng trong file cấu hình.

---

### 4. K-Line Bus Specifics & Timing Rules
- **Xử lý Echo Byte (K-Line Half-Duplex Loopback)**:
  - Bus K-Line là đường truyền 1 dây vật lý (half-duplex). Qua các IC transceiver (L9637D, MC33660, SI9241,...) hoặc mạch transistor, mọi byte truyền đi trên TX **đều sẽ bị vọng lại (loopback/echo) trên chân RX**.
  - Driver K-Line **bắt buộc phải có cơ chế đọc và lọc bỏ hoặc kiểm tra xác thực (validate) byte echo** này. Tuyệt đối không được nhầm lẫn byte echo với byte dữ liệu phản hồi từ ECU.
- **Độ chính xác Timing khi Khởi tạo K-Line (Wake-up / Initialization)**:
  - **Slow Init (5-baud init / ISO 9141-2)**: Bit time là 200ms ± 1ms (5 baud). Cần độ trễ chính xác cao.
  - **Fast Init (ISO 14230 KWP2000)**: Xung Low 25ms ± 1ms, tiếp theo High 25ms ± 1ms trước khi bắt đầu gửi Start Communication request ở 10400 bps.
  - Phải sử dụng hardware timer của chip (`esp_hal::time::Instant`, timer peripheral) để đo đạc và tạo trễ chính xác.
- **Non-blocking Execution**:
  - Hạn chế tối đa việc blocking CPU bằng các vòng lặp rỗng kéo dài. Sử dụng state-machine kết hợp non-blocking timer (`Instant::now()`) để duy trì khả năng đáp ứng của hệ thống.
- **Logging tập trung**:
  - Sử dụng macro của crate `log` (`info!`, `warn!`, `error!`, `debug!`, `trace!`) đã được tích hợp qua `esp_println::logger`.
  - Không sử dụng `println!` tùy tiện ở code thư viện driver.

---

### 5. Stack Safety & Clippy Policies
- **An toàn Stack trong `no_std`**:
  - Luôn tuân thủ `#![deny(clippy::large_stack_frames)]` và `#![deny(clippy::mem_forget)]`.
  - Stack của bare-metal ESP32-C3 rất giới hạn; tuyệt đối không tạo các mảng dữ liệu lớn (> 512 bytes) trên stack cục bộ của hàm.
  - Không gọi hàm đệ quy không giới hạn.

---

### 6. Timeouts & Inter-byte Timing (Chống treo vĩnh viễn)
- **Giới hạn thời gian chờ bắt buộc (Timeout)**:
  - Mọi thao tác chờ UART K-Line (chờ byte kế tiếp, chờ frame header, chờ phản hồi từ ECU theo chuẩn P1/P2/P3/P4) **bắt buộc phải có explicit timeout**.
  - **Tuyệt đối không** viết các vòng lặp chờ vô hạn như `while !uart.is_rx_ready() {}` mà không có điều kiện timeout.
  - Khi ECU không phản hồi hoặc đứt kết nối, hàm phải trả về lỗi `KlineError::Timeout` kịp thời.

---

### 7. Fault Tolerance & Graceful Degradation (Chịu lỗi & Tự phục hồi)
- **Xử lý lỗi idiomatic Rust**:
  - Mọi hàm có khả năng thất bại phải trả về `Result<T, KlineError>`.
  - Định nghĩa enum lỗi chi tiết: `Timeout`, `ChecksumMismatch`, `EchoMismatch`, `FramingError`, `BufferOverflow`, `EcuNegativeResponse`.
  - **Tuyệt đối không lạm dụng `unwrap()` hoặc `expect()`** trong luồng xử lý runtime của firmware vì sẽ gây `panic!` và reset vi điều khiển.
- **Cơ chế tự phục hồi (Self-Healing)**:
  - Khi mất liên lạc với ECU (mất bus, rút giắc OBD, ECU ngủ), hệ thống chuyển module K-Line về trạng thái IDLE / UNINITIALIZED và định kỳ thử khởi tạo lại sau mỗi khoảng thời gian định trước (ví dụ 3-5 giây) mà không làm sập toàn bộ firmware.
  - Đèn LED trạng thái (GPIO 8) nên được điều khiển để báo trạng thái hoạt động: nhấp nháy nhanh khi khởi tạo, sáng/tắt đều đặn khi kết nối thành công, báo lỗi khi bus K-Line bị treo.

---

### 8. Naming & Coding Conventions (Rust Idiomatic)
- **Tên File & Module**: Dùng `snake_case` (ví dụ: `kline_driver.rs`, `iso14230.rs`, `pin_config.rs`).
- **Tên Struct, Enum & Trait**: Dùng `PascalCase` (ví dụ: `KlineDriver`, `ObdFrame`, `KwpCommand`).
- **Giá trị Enum Variant**: Dùng `PascalCase` (ví dụ: `KlineError::Timeout`, `KlineError::ChecksumMismatch`).
- **Hằng số & Static**: Dùng `UPPER_SNAKE_CASE` (ví dụ: `KLINE_DEFAULT_BAUD = 10400`, `P2_MAX_TIMEOUT_MS = 50`).
- **Tên Hàm & Method**: Dùng `snake_case` bắt đầu bằng động từ (ví dụ: `init()`, `send_frame()`, `read_response()`, `calc_checksum()`).
- **Tên Biến & Tham số**: Dùng `snake_case` (ví dụ: `rx_byte`, `start_time`, `frame_len`).
