# Dự án Rust cho ESP32-C3 Super Mini (Blink LED)

Dự án này được thiết lập bằng **Rust (no_std)** sử dụng hệ sinh thái chính thức **`esp-hal` (v1.2.x)** cho vi điều khiển **ESP32-C3 Super Mini**.

---

## Hướng dẫn cài đặt môi trường

Trước khi bắt đầu, hãy đảm bảo máy tính của bạn đã được cài đặt đầy đủ môi trường theo các hướng dẫn sau:

- [INSTALL_RUST.md](INSTALL_RUST.md): Hướng dẫn chi tiết cài đặt Rust, Cargo, GNU toolchain và target RISC-V cho ESP32-C3.
- [INSTALL_ESPFLASH.md](INSTALL_ESPFLASH.md): Hướng dẫn cài đặt và sử dụng công cụ nạp firmware và serial monitor `espflash`.

---

## 1. Cấu hình phần cứng

- **Chip:** ESP32-C3 (RISC-V 32-bit core RV32IMC)
- **Onboard LED:** Chân **GPIO 8** (trên board Super Mini, LED onboard kết nối với GPIO 8, kích hoạt mức LOW hoặc HIGH tùy đợt sản xuất).
- **Cổng COM kết nối:** `COM15`

---

## 2. Cấu trúc thư mục

- `Cargo.toml`: Định nghĩa các thư viện: `esp-hal`, `esp-println`, `esp-backtrace`, `esp-bootloader-esp-idf`, `log`.
- `rust-toolchain.toml`: Cấu hình toolchain GNU (`stable-x86_64-pc-windows-gnu`) và target `riscv32imc-unknown-none-elf`.
- `.cargo/config.toml`: Cấu hình target biên dịch và runner tự động nạp qua `espflash` trên cổng `COM15`.
- [src/bin/main.rs](src/bin/main.rs): Mã nguồn chính của ứng dụng Blink LED.

---

## 3. Các lệnh thường dùng

### Biên dịch & Nạp firmware kèm Serial Monitor

Chỉ cần chạy lệnh:

```bash
cargo run
```

Lệnh trên sẽ tự động:

1. Biên dịch mã nguồn Rust sang file nhị phân RISC-V (`.cargo/config.toml`).
2. Gọi `espflash flash --monitor --chip esp32c3 --port COM15`.
3. Nạp firmware vào chip và mở serial monitor xem log trực tiếp.

> **Thoát Monitor:** Nhấn `Ctrl + C`  
> **Reset board từ Monitor:** Nhấn `Ctrl + R`

### Chỉ biên dịch

```bash
cargo build
```

### Chỉ nạp firmware (không mở monitor)

```bash
espflash flash --chip esp32c3 --port COM15 .\target\riscv32imc-unknown-none-elf\debug\esp32-c3-blink
```

### Mở Serial Monitor riêng biệt

```bash
espflash monitor --port COM15
```

---

## 4. Thay đổi cấu hình

Nếu bạn cắm ESP32-C3 sang cổng USB khác (không còn là `COM15`), bạn có thể cập nhật trong file [.cargo/config.toml](.cargo/config.toml):

```toml
[target.riscv32imc-unknown-none-elf]
runner = "espflash flash --monitor --chip esp32c3 --port COM<Số_Cổng>"
```

hoặc bỏ cờ `--port COM...` để `espflash` tự động hỏi chọn cổng COM khi chạy `cargo run`.
