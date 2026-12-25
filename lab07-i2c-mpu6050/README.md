# Lab 07: Giao tiếp I2C và cảm biến góc MPU6050

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Cấu hình I2C1 (PB6/PB7, 100000 Hz) trên STM32CubeMX | Chưa hoàn thành |
| 1 | Kiểm tra thanh ghi `0x75` để xác nhận địa chỉ `0x68` của MPU6050 | Chưa hoàn thành |
| 2 | Cấu hình thanh ghi nguồn `0x6B` và đọc dữ liệu gia tốc, con quay hồi chuyển | Chưa hoàn thành |
| 3 | Tính góc Pitch/Roll, tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Hiểu giao tiếp đồng bộ 2 dây I2C (`SCL`, `SDA`) và cơ chế địa chỉ thiết bị trên bus.
- Biết tra cứu datasheet MPU6050 và thao tác thanh ghi bằng `HAL_I2C_Mem_Read` / `HAL_I2C_Mem_Write`.
- Đọc giá trị gia tốc kế, con quay hồi chuyển và tính toán góc nghiêng Pitch/Roll.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- Module cảm biến góc MPU6050
- Board trắng và dây cắm
- STM32CubeMX, Keil C v5 (MDK-ARM)

> **Lưu ý:** Trong các hàm I2C của thư viện HAL (`HAL_I2C_Mem_Read`, `HAL_I2C_Mem_Write`), địa chỉ thiết bị 7 bit của MPU6050 (`0x68`) cần được dịch trái 1 bit thành `0x68 << 1` (tức `0xD0`).

## Tổng quan kiến thức

- **Chuẩn I2C trên STM32F103C8T6**: Giao tiếp đồng bộ 2 dây sử dụng chân `PB6 (SCL)` và `PB7 (SDA)` ở tốc độ chuẩn **100000** (100 kHz).
- **Các thanh ghi chính của MPU6050**:

| Thanh ghi | Địa chỉ | Chức năng / Ghi chú |
| :--- | :--- | :--- |
| `WHO_AM_I` | `0x75` | Kiểm tra kết nối, giá trị trả về `0x68` |
| `PWR_MGMT_1` | `0x6B` | Cấu hình nguồn (đánh thức cảm biến khỏi chế độ sleep) |
| `ACCEL_XOUT_H..ZOUT_L` | `0x3B - 0x40` | Dữ liệu gia tốc 3 trục (chia `16384` ở dải `±2g`) |
| `GYRO_XOUT_H..ZOUT_L` | `0x43 - 0x48` | Dữ liệu con quay hồi chuyển 3 trục (chia `131` ở dải `250°/s`) |

## Các bước thực hiện

### Bước 0: Cấu hình và đấu nối

Cấu hình `I2C1` trên CubeMX với chân `PB6 (SCL)`, `PB7 (SDA)` ở tốc độ `100000` Hz. Đấu nối nguồn, `GND`, `SCL` và `SDA` từ Blue Pill sang module MPU6050.

### Bước 1: Kiểm tra nhận diện thiết bị

Dùng `HAL_I2C_Mem_Read` đọc thanh ghi `0x75` và xác nhận giá trị đọc được là `0x68`.

### Bước 2: Đọc dữ liệu thô và tính góc

Dùng `HAL_I2C_Mem_Write` cấu hình thanh ghi nguồn `0x6B`, sau đó đọc 6 byte gia tốc (`0x3B - 0x40`) và 6 byte gyroscope (`0x43 - 0x48`). Quy đổi theo hệ số `16384` (`±2g`) và `131` (`250°/s`), rồi tính góc **Pitch** và **Roll**.

## Giải thích nguyên lý (Tự điền)

### 1. Cơ chế truyền nhận I2C và ý nghĩa của việc đọc/ghi thanh ghi `0x75`, `0x6B`

> <!-- TODO: Tự trình bày cơ chế địa chỉ trên bus I2C, START/STOP/ACK và lý do phải ghi thanh ghi 0x6B trước khi đọc -->
> _Chưa có nội dung._

### 2. Cách ghép byte cao/thấp, quy đổi đơn vị và công thức tính góc Pitch/Roll

> <!-- TODO: Tự giải thích cách ghép 2 byte thành int16_t, ý nghĩa hệ số 16384 / 131 và công thức tính Pitch/Roll bạn áp dụng -->
> _Chưa có nội dung._

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh đấu nối MPU6050 và dữ liệu góc Pitch/Roll trên Watch Window hoặc terminal UART vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Đấu nối STM32 và MPU6050](./images/mpu6050-wiring.jpg)
![Dữ liệu gia tốc và góc Pitch/Roll](./images/mpu6050-data.png)
-->

_Chưa có hình ảnh thí nghiệm._

### Video minh họa

<!-- TODO: Gắn liên kết video hoặc kéo thả clip ngắn nghiêng cảm biến và xem góc thay đổi
[![Xem video thí nghiệm](./images/video-thumb.jpg)](https://duong-dan-video)
-->

_Chưa có video thí nghiệm._

## Sự cố gặp phải và cách khắc phục

| Hiện tượng | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| _Chưa ghi nhận_ | | |

## Mã nguồn

Toàn bộ mã nguồn và file `.ioc` của bài này được lưu trong [`./code/`](./code/).
