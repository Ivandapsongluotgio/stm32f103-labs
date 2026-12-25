# Lab 08: Giao tiếp SPI và màn hình màu TFT LCD ST7735

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Cấu hình SPI và các chân điều khiển ST7735 trên STM32CubeMX | Chưa hoàn thành |
| 1 | Đấu nối và khởi tạo controller ST7735 (128x160) | Chưa hoàn thành |
| 2 | Hiển thị màu nền, ký tự và hình ảnh tĩnh không tràn RAM | Chưa hoàn thành |
| 3 | Tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Hiểu nguyên lý giao tiếp nối tiếp đồng bộ tốc độ cao SPI (`SCK`, `MOSI`, `CS` và các chân điều khiển phụ như `DC/A0`, `RST`).
- Tích hợp và điều khiển chip controller ST7735 trên màn hình màu TFT LCD 128x160.
- Nhận thức và xử lý giới hạn 20 KB RAM của STM32F103C8T6 khi lưu trữ dữ liệu hình ảnh hoặc bộ đệm hiển thị.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- Màn hình màu TFT LCD ST7735 (128x160)
- Board trắng và dây cắm
- STM32CubeMX, Keil C v5 (MDK-ARM)

> **Cảnh báo:** STM32F103C8T6 chỉ có **20 KB RAM**. Nếu cấp phát một khung hình (framebuffer) đầy đủ độ phân giải `128 x 160` với màu 16 bit RGB565, dung lượng cần thiết sẽ là `128 * 160 * 2 = 40960` byte (~40 KB), vượt quá RAM và gây lỗi biên dịch hoặc tràn bộ nhớ. Dữ liệu hình ảnh tĩnh cần được lưu hợp lý (ví dụ khai báo `const` để đặt trong Flash, hoặc dùng bộ đệm từng phần).

## Tổng quan kiến thức

- **Chuẩn SPI**: Giao tiếp đồng bộ sử dụng xung clock (`SCK`), đường dữ liệu từ Master sang Slave (`MOSI`), chân chọn chip (`CS`) và các chân bổ sung riêng của màn hình TFT như `DC` (phân biệt lệnh/dữ liệu) và `RST` (reset controller ST7735).
- **Controller ST7735**: Nhận chuỗi lệnh khởi tạo, thiết lập vùng cửa sổ vẽ (`column`/`row address`) và ghi dữ liệu màu cho từng điểm ảnh trên màn hình 128x160.

## Các bước thực hiện

### Bước 0: Cấu hình SPI và đấu nối

Cấu hình một bộ SPI ở chế độ `Transmit Only Master` (hoặc `Full-Duplex Master`), cấu hình các chân GPIO Output cho `CS`, `DC`, `RST`. Ghi lại sơ đồ chân thực tế giữa Blue Pill và module ST7735 của bạn.

| Chân ST7735 | Chân STM32F103C8T6 | Ghi chú |
| :--- | :--- | :--- |
| VCC / BL | | Kiểm tra mức nguồn của module |
| GND | GND | |
| SCK / SCL | | |
| SDA / MOSI | | |
| CS | | |
| DC / A0 | | |
| RST / RES | | |

### Bước 1: Khởi tạo và hiển thị

Viết hoặc tích hợp thư viện điều khiển ST7735, xóa màn hình bằng màu nền, vẽ hình cơ bản, hiển thị chuỗi chữ và thử hiển thị một ảnh tĩnh được lưu hợp lý trong Flash.

## Giải thích nguyên lý (Tự điền)

### 1. Cách giao tiếp SPI điều khiển chip ST7735 (vai trò chân `SCK`, `MOSI`, `CS`, `DC`, `RST`)

> <!-- TODO: Tự trình bày cách phân biệt gửi lệnh và gửi dữ liệu màu pixel qua chân DC -->
> _Chưa có nội dung._

### 2. Cách xử lý giới hạn 20 KB RAM khi hiển thị hình ảnh tĩnh lên màn hình 128x160

> <!-- TODO: Tự giải thích dung lượng ảnh, lý do đặt const trong Flash hoặc ghi theo từng dòng/vùng -->
> _Chưa có nội dung._

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh đấu nối và màn hình TFT LCD ST7735 hiển thị chữ/hình ảnh vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Màn hình TFT ST7735 hiển thị kết quả](./images/st7735-demo.jpg)
-->

_Chưa có hình ảnh thí nghiệm._

### Video minh họa

<!-- TODO: Gắn liên kết video hoặc kéo thả clip ngắn trên GitHub web
[![Xem video thí nghiệm](./images/video-thumb.jpg)](https://duong-dan-video)
-->

_Chưa có video thí nghiệm._

## Sự cố gặp phải và cách khắc phục

| Hiện tượng | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| _Chưa ghi nhận_ | | |

## Mã nguồn

Toàn bộ mã nguồn và file `.ioc` của bài này được lưu trong [`./code/`](./code/).
