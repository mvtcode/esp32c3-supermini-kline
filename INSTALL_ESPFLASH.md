# Hướng dẫn cài đặt và sử dụng espflash

Tài liệu này hướng dẫn cài đặt và sử dụng công cụ CLI **`espflash`** và **`cargo-espflash`** từ Espressif (`esp-rs`) để nạp (flash) firmware và đọc log Serial (monitor) cho vi điều khiển ESP32 / ESP32-C3.

---

## 1. Giới thiệu espflash

`espflash` là công cụ mã nguồn mở chính thức của Espressif dành cho hệ sinh thái Rust. Các tính năng nổi bật:

- Tự động nhận diện dòng chip (`esp32`, `esp32c3`, `esp32s3`,...).
- Nạp trực tiếp file nhị phân RISC-V / Xtensa được sinh ra từ `cargo build`.
- Tích hợp sẵn Serial Monitor xem log thời gian thực.
- Hỗ trợ làm "runner" cho Cargo: chỉ cần gõ `cargo run` là tự động nạp và mở monitor.

---

## 2. Cách cài đặt espflash

### Cách 1: Cài đặt cực nhanh qua cargo-binstall (Khuyến nghị - mất vài giây)

`cargo-binstall` tự động tải file binary đã biên dịch sẵn từ GitHub Releases mà không cần compile mã nguồn:

1. Cài đặt `cargo-binstall` (nếu chưa có):
   ```powershell
   iex (iwr -useb https://raw.githubusercontent.com/cargo-bins/cargo-binstall/main/install-from-binstall-release.ps1)
   ```
2. Cài đặt `espflash` và `cargo-espflash`:
   ```powershell
   cargo binstall -y espflash cargo-espflash
   ```

---

### Cách 2: Cài đặt từ mã nguồn qua Cargo

Nếu không dùng binary cài sẵn, bạn có thể build từ nguồn (cần đợi khoảng 5-10 phút):

```powershell
cargo install espflash --locked
cargo install cargo-espflash --locked
```

---

### Cách 3: Tải file thực thi trực tiếp từ GitHub

Truy cập trang [Releases của esp-rs/espflash](https://github.com/esp-rs/espflash/releases/latest), tải file zip bản Windows (ví dụ: `espflash-x86_64-pc-windows-msvc.zip`), giải nén và đưa vào thư mục trong `PATH` của bạn (ví dụ: `C:\Users\<Tên_User>\.cargo\bin`).

---

## 3. Hướng dẫn sử dụng espflash

### 3.1. Kiểm tra thông tin bo mạch (Board Info)

Kiểm tra xem máy tính đã nhận diện được ESP32-C3 trên cổng COM hay chưa:

```powershell
espflash board-info --port COM15
```

_(Nếu không chỉ định `--port COM15`, `espflash` sẽ liệt kê danh sách các cổng COM để bạn chọn)._

Kết quả mẫu:

```text
Chip type:         esp32c3 (revision v0.4)
Crystal frequency: 40 MHz
Flash size:        4MB
Features:          WiFi, BLE
MAC address:       90:da:72:90:ef:b8
```

### 3.2. Nạp firmware (Flash)

```powershell
espflash flash --chip esp32c3 --port COM15 .\target\riscv32imc-unknown-none-elf\debug\esp32-c3-blink
```

### 3.3. Nạp firmware và mở Monitor ngay

Thêm cờ `--monitor`:

```powershell
espflash flash --monitor --chip esp32c3 --port COM15 .\target\riscv32imc-unknown-none-elf\debug\esp32-c3-blink
```

### 3.4. Chỉ mở Serial Monitor

Để đọc log từ chip đang chạy mà không cần nạp lại firmware:

```powershell
espflash monitor --port COM15
```

---

## 4. Các phím tắt trong Serial Monitor

Khi đang ở trong màn hình Monitor:

- **`Ctrl + C`**: Thoát Serial Monitor và giải phóng cổng COM.
- **`Ctrl + R`**: Khởi động lại (hard reset) vi điều khiển ESP32-C3.

---

## 5. Xử lý sự cố thường gặp (Troubleshooting)

### Lỗi: `Access is denied` khi mở cổng COM

- **Nguyên nhân:** Cổng COM đang bị một tiến trình khác chiếm dụng (ví dụ: một tiến trình `espflash monitor` trước đó chưa tắt, VS Code Serial Monitor, Arduino IDE, hoặc PuTTY).
- **Cách khắc phục:**
  1. Đóng các phần mềm đang kết nối vào cổng COM.
  2. Nếu cần tắt tiến trình `espflash` đang chạy ngầm trong PowerShell:
     ```powershell
     Stop-Process -Name espflash -Force
     ```

### Thiết bị không xuất hiện cổng COM

- Đối với ESP32-C3 Super Mini, cổng USB Type-C nối trực tiếp với USB-Serial-JTAG nội bộ của chip. Hãy đảm bảo bạn sử dụng cáp Type-C có đường truyền dữ liệu (Data cable), không phải cáp chỉ sạc (Charge-only).
- Kiểm tra trong **Device Manager** xem có mục `Ports (COM & LPT)` hiển thị `USB JTAG/serial debug unit` hoặc `USB Serial Device` hay không.

---

## 6. Xem thêm

- Hướng dẫn cài đặt Rust & Toolchain: [INSTALL_RUST.md](INSTALL_RUST.md)
- Hướng dẫn dự án: [README.md](README.md)
