# Lab 06: Giao tiếp UART với máy tính qua CH340

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Cài driver CH340 và cấu hình UART trên STM32CubeMX | Chưa hoàn thành |
| 1 | Đấu nối STM32F103C8T6 với mạch USB-TTL CH340 | Chưa hoàn thành |
| 2 | Truyền và nhận dữ liệu giữa STM32 và máy tính qua terminal | Chưa hoàn thành |
| 3 | Tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Hiểu nguyên lý truyền nhận nối tiếp bất đồng bộ (UART) giữa vi điều khiển và máy tính.
- Đấu nối đúng mạch chuyển đổi USB-TTL CH340 với kit STM32F103C8T6.
- Thực hành truyền và nhận dữ liệu hai chiều bằng thư viện HAL và quan sát trên phần mềm terminal.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill) và mạch nạp ST-Link V2
- Mạch chuyển đổi USB-TTL CH340
- Dây cắm
- STM32CubeMX, Keil C v5 (MDK-ARM), driver CH340 và phần mềm terminal (ví dụ Hercules)

> **Cảnh báo:** Nối chéo chân dữ liệu (**TX của STM32 nối RX của CH340**, **RX của STM32 nối TX của CH340**), nối chung **GND**, và kiểm tra jumper chọn mức logic trên mạch CH340 ở mức **3.3V** (nếu mạch có jumper chọn 3.3V/5V).

## Tổng quan kiến thức

- **UART (Universal Asynchronous Receiver-Transmitter)**: Chuẩn giao tiếp nối tiếp bất đồng bộ gồm hai đường tín hiệu chính `TX` (truyền) và `RX` (nhận), không dùng đường xung clock chung.
- **Thông số khung truyền**: Hai thiết bị phải thống nhất cùng tốc độ **Baud rate** (ví dụ `115200`), độ dài dữ liệu (`8 bit`), bit chẵn lẻ (`None`) và số bit dừng (`1 stop bit`).
- **Mạch USB-TTL CH340**: Đóng vai trò cầu nối chuyển đổi tín hiệu USB trên máy tính thành cổng COM ảo và mức logic TTL UART để giao tiếp với STM32.

## Các bước thực hiện

### Bước 0: Cấu hình UART trên STM32CubeMX

Kích hoạt một bộ USART (ví dụ `USART1` trên `PA9 - TX` và `PA10 - RX`) ở chế độ `Asynchronous`, thiết lập baud rate, word length, parity và stop bits.

### Bước 1: Đấu nối mạch

Đấu nối chéo `TX` - `RX` giữa STM32 và CH340, nối chung `GND`. Cắm CH340 vào máy tính và xác định đúng cổng COM trong Device Manager.

### Bước 2: Lập trình truyền/nhận dữ liệu

Sử dụng các hàm HAL (như `HAL_UART_Transmit` / `HAL_UART_Receive`) để gửi chuỗi thông báo lên terminal máy tính và nhận lệnh gửi ngược lại từ terminal.

## Giải thích nguyên lý (Tự điền)

### 1. Cơ chế truyền nhận bất đồng bộ của UART và vai trò của Baud rate

> <!-- TODO: Tự trình bày khung truyền (start bit, data bits, parity, stop bit) và lý do hai bên phải khớp baud rate -->
> _Chưa có nội dung._

### 2. Lý do phải nối chéo TX-RX và nối chung GND khi giao tiếp với CH340

> <!-- TODO: Tự giải thích bằng lời của bạn -->
> _Chưa có nội dung._

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh đấu nối STM32 - CH340 và ảnh màn hình terminal hiển thị dữ liệu truyền/nhận vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Đấu nối STM32 với USB-TTL CH340](./images/uart-ch340-wiring.jpg)
![Dữ liệu truyền nhận trên terminal](./images/uart-terminal.png)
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
