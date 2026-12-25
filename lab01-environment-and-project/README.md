# Lab 01: Khởi tạo môi trường và quy trình tạo project

| Bước | Nội dung | Trạng thái |
| :--- | :--- | :--- |
| 0 | Cài đặt STM32CubeMX, Keil C v5 và driver ST-Link V2 | Chưa hoàn thành |
| 1 | Tạo project mới cho STM32F103C8T6 trên STM32CubeMX | Chưa hoàn thành |
| 2 | Xuất code sang MDK-ARM và biên dịch (Build) không lỗi trên Keil C v5 | Chưa hoàn thành |
| 3 | Tự giải thích nguyên lý và cập nhật ảnh/video | Chưa hoàn thành |

## Mục tiêu học tập

- Hiểu cấu trúc tổng quan của kit STM32F103C8T6 (Blue Pill) và các chân header kết nối với mạch nạp ST-Link V2.
- Hiểu vai trò của thư viện chuẩn HAL do STMicroelectronics cung cấp.
- Thực hiện thành thạo quy trình tạo project trên STM32CubeMX, chọn trình biên dịch MDK-ARM và mở biên dịch trên Keil C v5.

## Chuẩn bị phần cứng và phần mềm

- Kit STM32F103C8T6 (Blue Pill)
- Mạch nạp/debug ST-Link V2 và dây cắm
- STM32CubeMX, Keil C v5 (MDK-ARM) và driver ST-Link V2

> **Cảnh báo:** Trước khi cấp nguồn và nạp code, kiểm tra kỹ đúng thứ tự chân trên ST-Link V2 và header SWD của Blue Pill (`3.3V`, `SWDIO`, `SWCLK`, `GND`). Đấu ngược chân nguồn có thể làm hỏng vi điều khiển hoặc mạch nạp.

## Tổng quan kiến thức

- **Kit STM32F103C8T6 (Blue Pill)**: Sử dụng vi điều khiển lõi ARM Cortex-M3 với 20 KB RAM và 128 KB Flash, có các hàng chân GPIO và header nạp chuẩn SWD.
- **Giao tiếp nạp ST-Link V2**: Kết nối tối thiểu 4 chân (`3.3V`, `GND`, `SWDIO` - `PA13`, `SWCLK` - `PA14`) để nạp chương trình và debug.
- **Thư viện HAL (Hardware Abstraction Layer)**: Lớp trừu tượng hóa phần cứng do hãng ST cung cấp, giúp cấu hình và thao tác với ngoại vi thông qua các hàm API chuẩn thay vì thao tác trực tiếp toàn bộ ở mức thanh ghi.

## Các bước thực hiện

### Bước 0: Kiểm tra môi trường

Đảm bảo máy tính đã cài đặt STM32CubeMX, Keil C v5 (kèm gói hỗ trợ dòng STM32F1) và nhận đúng driver ST-Link V2 trong Device Manager.

### Bước 1: Tạo project trên STM32CubeMX

1. Tạo project mới và chọn đúng mã chip **STM32F103C8T6**.
2. Trong mục `Project Manager`, đặt tên project, chọn đường dẫn lưu vào thư mục [`./code/`](./code/).
3. Tại mục `Toolchain / IDE`, chọn **MDK-ARM** rồi nhấn `GENERATE CODE`.

### Bước 2: Biên dịch trên Keil C v5

Mở file project vừa sinh trong Keil C v5 và thực hiện `Build`. Kết quả đạt yêu cầu khi quá trình biên dịch báo `0 Error(s)`.

## Giải thích nguyên lý (Tự điền)

### 1. Chức năng các chân kết nối giữa ST-Link V2 và kit STM32F103C8T6

> <!-- TODO: Tự trình bày chức năng từng chân 3.3V, GND, SWDIO (PA13), SWCLK (PA14) bằng lời của bạn -->
> _Chưa có nội dung._

### 2. Vai trò của STM32CubeMX và thư viện chuẩn HAL trong quy trình phát triển

> <!-- TODO: Tự giải thích sự khác nhau giữa bước cấu hình trên CubeMX và bước viết/biên dịch code trên Keil C v5 -->
> _Chưa có nội dung._

## Hình ảnh và video thí nghiệm

### Hình ảnh

Đặt ảnh chụp màn hình CubeMX, kết quả `Build` không lỗi trên Keil C v5 và ảnh đấu nối ST-Link V2 với Blue Pill vào [`./images/`](./images/).

<!-- TODO: Bỏ comment và cập nhật đường dẫn ảnh thật
![Kết quả Build trên Keil C v5](./images/keil-build-ok.png)
![Đấu nối ST-Link V2 và STM32F103C8T6](./images/stlink-wiring.jpg)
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
