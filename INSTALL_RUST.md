# Hướng dẫn cài đặt Rust & Cargo cho ESP32-C3

Tài liệu này hướng dẫn chi tiết cách cài đặt môi trường **Rust**, **Cargo**, toolchain và target cần thiết để lập trình nhúng cho dòng vi điều khiển **ESP32-C3** (kiến trúc RISC-V) trên hệ điều hành Windows.

---

## 1. Cài đặt Rust qua Rustup

Nếu máy tính của bạn chưa có Rust, hãy cài đặt thông qua trình quản lý chính thức `rustup`:

### Cách 1: Cài đặt tự động bằng winget (khuyến nghị trên Windows)

Mở PowerShell và chạy lệnh:

```powershell
winget install Rustlang.Rustup
```

### Cách 2: Tải trình cài đặt thủ công

1. Tải bộ cài `rustup-init.exe` từ trang chủ: [https://rustup.rs/](https://rustup.rs/)
2. Chạy file `rustup-init.exe` và làm theo hướng dẫn trên màn hình.

---

## 2. Cấu hình Toolchain GNU và MinGW Binutils trên Windows

Dự án này sử dụng toolchain `stable-x86_64-pc-windows-gnu` nhằm hoạt động độc lập và không phụ thuộc vào bộ cài đặt Visual Studio C++ Build Tools nặng nhiều GB.

### Bước 2.1: Thiết lập toolchain mặc định

```powershell
rustup default stable-x86_64-pc-windows-gnu
```

### Bước 2.2: Cài đặt MinGW Binutils (WinLibs)

Để hệ thống có sẵn các công cụ `as.exe`, `ld.exe`, `dlltool.exe`, hãy cài đặt WinLibs qua winget:

```powershell
winget install --id BrechtSanders.WinLibs.POSIX.UCRT -e --accept-source-agreements --accept-package-agreements
```

_Lưu ý: Sau khi cài đặt, hãy khởi động lại cửa sổ PowerShell/Terminal để hệ thống nhận biến môi trường `PATH` mới._

---

## 3. Cài đặt Target và Components cho ESP32-C3

ESP32-C3 sử dụng vi xử lý lõi **RISC-V 32-bit (RV32IMC)**, do đó cần target `riscv32imc-unknown-none-elf` và component `rust-src` để build thư viện lõi (`core` / `build-std`):

```powershell
# Thêm target RISC-V cho ESP32-C3
rustup target add riscv32imc-unknown-none-elf

# Thêm component rust-src
rustup component add rust-src
```

---

## 4. Kiểm tra cài đặt hoàn tất

Chạy các lệnh sau trong PowerShell để kiểm tra xem môi trường đã sẵn sàng chưa:

```powershell
# Kiểm tra phiên bản rustc và cargo
rustc --version
cargo --version

# Kiểm tra các target đã cài đặt
rustup target list --installed
```

Kết quả cần hiển thị target `riscv32imc-unknown-none-elf`.

---

## 5. Xem thêm

- Hướng dẫn cài đặt công cụ nạp và monitor ESP32: [INSTALL_ESPFLASH.md](INSTALL_ESPFLASH.md)
- Tài liệu tổng quan dự án và lệnh chạy: [README.md](README.md)
